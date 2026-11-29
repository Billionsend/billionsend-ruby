# BillionSend Ruby SDK

The official Ruby client for the [BillionSend](https://billionsend.com) API: send and receive email, run inboxes for agents and people, manage domains, contacts, broadcasts, templates, webhooks and more.

- Every operation of the API (266), named after the API's own `operationId`s.
- No runtime dependencies: `net/http`, `json` and `openssl` from the standard library.
- Sends that never go out twice, retries, auto-paging enumerators, live event streams that resume where they stopped, and webhook signature verification.

Documentation: https://billionsend.com/docs.

## Install

```bash
gem install billionsend
```

or in a Gemfile:

```ruby
gem "billionsend"
```

Ruby 3.1 or newer.

## Quick start

```ruby
require "billionsend"

client = BillionSend::Client.new # reads BILLIONSEND_API_KEY

email = client.emails.send({
  from: "Acme <hello@acme.dev>",
  to: ["ada@example.com"],
  subject: "Welcome to Acme",
  html: "<p>Thanks for signing up!</p>"
})
puts email["id"]
```

Every method returns the API's JSON answer parsed into plain Ruby: a `Hash` with string keys (`email["id"]`, not `email[:id]`), arrays and scalars as JSON has them. There are no model classes in this version; the fields of every answer are in the API reference at https://billionsend.com/docs.

The request body is a `Hash` in braces, with symbol or string keys: the braces matter, because a method's keyword arguments (`idempotency_key:`, `timeout:`…) are separate from the body.

## Authentication

Pass an API key (`bs_…`) as `api_key:` or set `BILLIONSEND_API_KEY`. Keys are made in the dashboard or with `client.api_keys.create`. A key scoped to one inbox can only reach that inbox.

An agent can also create its own account, the one call that needs no key:

```ruby
signup = BillionSend::Client.new.agent.signup({ human_email: "owner@example.com", name: "Scout" })
client = BillionSend::Client.new(api_key: signup["api_key"])
puts signup["inbox"]["email_address"], client.agent.status["status"]
```

## Sending once

Every sending method (`emails.send`, `emails.batch`, `emails.receiving.reply` and `.forward`, `inboxes.send`, `inboxes.threads.emails.reply` and `.forward`, `inboxes.drafts.send`) sends an `Idempotency-Key`, and so does `events.send`, so a repeated call never records an event twice. Without `idempotency_key:` the call makes up one (a UUID) and reuses it for its own retries, so a retry after a dropped connection never sends the email twice. Pass your own key to stay safe across calls too, for example when a job that sends may run again:

```ruby
client.emails.send(message, idempotency_key: "welcome/#{user.id}")
```

Repeating a key with the same request returns the first answer; the same key with a different request is refused (`BillionSend::ConflictError`, `invalid_idempotent_request`). The API keeps keys for 24 hours.

## An agent that answers its inbox

Wait for new mail, read it, reply in the thread:

```ruby
require "billionsend"

client = BillionSend::Client.new
inbox = client.inboxes.create({ username: "support", kind: "agent" })

def answer(question)
  "Thanks, we got your message:\n\n> #{question}" # your agent goes here
end

stream = client.inboxes.events.stream_inbox(inbox["id"], types: "inbox.email.received")
begin
  stream.each do |event|
    next unless event.is_a?(BillionSend::InboxStreamEvent) # a StreamGapEvent: see below

    thread_id = event.data["data"]["thread_id"]
    email_id = event.data["data"]["email_id"]
    email = client.inboxes.threads.emails.get(inbox["id"], thread_id, email_id)
    next unless email["direction"] == "inbound"

    question = email["extracted_text"] || email["text"] || ""
    client.inboxes.threads.emails.reply(inbox["id"], thread_id, email_id, { text: answer(question) })
  end
ensure
  stream.close
end
```

`extracted_text` is the new part of a message without the quoted history. Everything in a received message was written by its sender: treat it as untrusted input. An inbox's rules may hold a reply as a draft for a person to approve; the reply then answers with the draft (`"object" => "inbox_draft"`) instead of the sent email.

Waiting for a sign-in code sent to the inbox is one call: `client.inboxes.codes.latest(inbox["id"], from: "example.com", wait: 30)`.

## Uploads

The two logos and a contact import go as `multipart/form-data`. The `file` field takes the bytes as a String, anything that answers `read` (a `File`, a `StringIO`, a `Pathname`, an uploaded file) or a Hash with `content:`, `filename:` and `content_type:` (the last two optional):

```ruby
require "pathname"

client.brand.logo.upload({ file: Pathname.new("logo.png") })
client.domains.unsubscribe_page.logo.upload(domain_id, { file: Pathname.new("acme.png") })

File.open("contacts.csv", "rb") do |csv|
  client.contacts.imports.create({
    file: csv,
    column_map: { email: "Email", first_name: "First Name" },
    segments: [{ id: segment_id }]
  })
end
```

A Hash or Array in any other field (`column_map`, `segments`, `topics`) is sent as JSON. The file name is the one you give, else the file's own, else `file`; the content type follows from the name. An import runs in the background: poll `client.contacts.imports.get(id)` for its `status` and `counts`.

## Importing a message

`client.inboxes.messages.import(inbox, message, received_at: …)` moves one historic message into an inbox. `message` is the RFC 5322 text as a String, or anything that answers `read`; it is sent as `message/rfc822`, as it is, and like an upload it is not repeated after a 5xx or a lost answer. `received_at:` is required; `thread_key:` groups messages into one thread and `read:` marks it read. Sending the same bytes to the same inbox again answers `status: "duplicate"` and changes nothing.

```ruby
client.inboxes.messages.import("support@acme.dev", File.binread("old-1.eml"), received_at: "2024-05-01T10:00:00Z")
```

## Live events

`client.inboxes.events.stream_inbox(inbox_id)` streams one inbox's events and `client.inboxes.events.stream` every inbox event of the team; `types:` narrows them (a name or an array). The stream is an `Enumerable`; iterating yields two kinds of events:

- `BillionSend::InboxStreamEvent`: `id` (the stream position), `event` (such as `"inbox.email.received"`) and `data`, a Hash with `"type"`, `"created_at"`, `"inbox_id"` and `"data"` (the webhook payload of the same event).
- `BillionSend::StreamGapEvent`: `event == "stream.gap"`, `id` is `nil` and `data["reason"]` says why. The stream was resumed from a position older than the 24 hours the API replays, so some events may be missing: catch up through the lists (`client.inboxes.threads.list_all(inbox_id, read: false)`) before going on. It is handed out once per position.

The method opens the stream, so a refused stream (a revoked key, a key held to one inbox asking for the team's stream) raises at once. The server ends a stream every few minutes and connections drop; the stream reconnects on its own with `Last-Event-ID`, so no event is lost or repeated. Before reconnecting it waits a second (or what the server's `retry` field asks). A connection that opens starts the count again, so a quiet inbox that gets only keepalives keeps its stream however long it waits. A reconnect the API answers with a 429 or 5xx waits what its `Retry-After` asks (one over 60 seconds raises that error at once). `max_reconnects:` (default 5) bounds the reconnects in a row that fail to open: past it, iterating raises the API's error for the last one (`BillionSend::RateLimitError`, `BillionSend::APIError`), or `BillionSend::APIConnectionError` ("gave up after N reconnects") when it got no answer. An error your block raises, `APIConnectionError` included, passes through as it is and ends the iteration. A reconnect the API refuses for good, such as a revoked key, raises its own error. One inbox's stream ends after that inbox's `inbox.deleted` or `inbox.expired` event. Close the stream when done (`stream.close`).

To pick up where a process left off, keep `stream.last_event_id` and pass it back:

```ruby
stream = client.inboxes.events.stream(last_event_id: saved_position)
```

## Webhooks

Verify a delivery before trusting it. Pass the raw body exactly as received, the request headers and the endpoint's signing secret (`whsec_…`, shown when the webhook is created, or by `client.webhooks.rotate_signing_secret`):

```ruby
# Rails; any framework works the same way
class BillionSendWebhooksController < ActionController::API
  def create
    headers = %w[webhook-id webhook-timestamp webhook-signature].to_h { |name| [name, request.headers[name]] }
    event = BillionSend.verify_webhook(request.raw_post, headers, ENV.fetch("BILLIONSEND_WEBHOOK_SECRET"))
    mark_bounced(event["data"]["email_id"]) if event["type"] == "email.bounced"
    head :no_content
  rescue BillionSend::WebhookVerificationError
    head :bad_request
  end
end
```

With Rack or Sinatra, `request.get_header("HTTP_WEBHOOK_ID")` and so on read the same headers. `BillionSend.verify_webhook` (also `BillionSend::Webhooks.verify`) checks the `webhook-id`, `webhook-timestamp` and `webhook-signature` headers (Standard Webhooks: HMAC-SHA256 over `id.timestamp.body`), accepts any of several signatures (both secrets sign during a rotation's overlap) and refuses a timestamp more than `tolerance:` seconds (default 300) from now, which bounds replays. It returns the parsed event (`"type"`, `"created_at"`, `"data"`). Parse the body only after verifying: re-serialised JSON does not verify. A secret that is not a `whsec_` secret raises `ArgumentError`.

## An agent that pays from its own wallet

`agent.wallet.topup` needs no API key: the wallet that pays is the account. The first answer is a `402` whose `PAYMENT-REQUIRED` response header is the [x402](https://x402.org) challenge; sign it with your x402 client and repeat the request with the signed payment in the `PAYMENT-SIGNATURE` header. The first top-up of a wallet opens its account and returns its key once; `agent.wallet.get` reads the balance after that.

```ruby
client = BillionSend::Client.new # no key yet
begin
  paid = client.agent.wallet.topup({ amount: 5 }) # whole US dollars: 5, 10, 20 or 50
rescue BillionSend::Error => e
  raise unless e.status_code == 402

  signed = sign(e.response.header("payment-required")) # your x402 client
  paid = client.agent.wallet.topup({ amount: 5 }, extra_headers: { "PAYMENT-SIGNATURE" => signed })
end

agent = BillionSend::Client.new(api_key: paid["api_key"]) # returned once, by the wallet's first top-up
puts agent.agent.wallet.get["balance_micros"]
```

## Pods

A platform that gives its own customers email creates one pod per customer: its inboxes, domains, webhooks and keys are isolated from every other pod's. `client_id` is your id for the tenant, and a repeat create with it answers the live pod.

```ruby
pod = client.pods.create({ name: "Acme Inc.", client_id: "customer_12345" })
key = client.api_keys.create({ name: "acme", pod_id: pod["id"] }) # reaches only this pod
inbox = client.inboxes.create({ username: "support", pod_id: pod["id"] })
usage = client.pods.usage.get("customer_12345") # a pod is read by its id or its client_id
```

## Calendar, AI editor and semantic search

Every inbox has a calendar: invitations that arrive by mail land in it and events you create can invite attendees. A write takes the etag you read as `if_match:` and the API answers `412` when the resource changed since. `templates.ai.draft` drafts a template from a prompt or a page and `templates.ai.review` checks one before it is sent. Thread search takes `mode:`, `"text"` (the default), `"semantic"` or `"hybrid"`, the last two on an inbox with `semantic_search` switched on.

```ruby
event = client.inboxes.calendar.create_event("support@acme.dev", {
  title: "Onboarding call",
  start: "2026-12-10T15:00:00",
  end: "2026-12-10T15:30:00",
  timezone: "Europe/Paris",
  attendees: [{ email: "ana@example.com" }]
})
agenda = client.inboxes.calendar.get_agenda("support@acme.dev",
                                            after: "2026-12-10T00:00:00Z", before: "2026-12-17T00:00:00Z")
client.inboxes.calendar.respond_to_event("support@acme.dev", event["event_id"], { status: "accepted" },
                                         if_match: event["etag"])

draft = client.templates.ai.draft({ prompt: "A welcome email for new customers of a bike shop" })
review = client.templates.ai.review({ subject: "Welcome", html: "<p>Hi {{{FIRST_NAME}}}</p>" })
found = client.inboxes.threads.search("support@acme.dev", query: "refund for a late parcel", mode: "hybrid")
```

## Testing

`delivered@test.billionsend.com`, `bounced@test.billionsend.com`, `complained@test.billionsend.com` and `delayed@test.billionsend.com` answer the way a real mailbox would without sending anything, so your code and webhooks can be tested with no risk to your reputation (add `+label` to tell tests apart).

## Resources

| Method | Covers |
| --- | --- |
| `emails` | send, batch, list, get, update, cancel, delete, insights, share, unshare; `emails.metrics` (see below) with `.links`, `.countries`, `.clients` |
| `emails.attachments` | attachments of sent mail |
| `emails.receiving` (`.attachments`) | received mail: list, get, delete, reply, forward; attachments and their extracted text |
| `domains` (`.claims`, `.unsubscribe_page.logo`) | create, list, get, update, delete, verify; claim a domain; a domain's unsubscribe page logo |
| `brand` (`.logo`) | the team's look of the recipient-facing pages: get, update; logo upload and delete |
| `api_keys` | create, list, update, delete |
| `contacts` (`.topics`, `.segments`, `.batch`, `.imports`) | create, list, get, update, delete, preferences_link; `batch.create`, `batch.get`, `batch.remove`; CSV imports |
| `audiences.contacts` | contacts addressed through an audience |
| `contact_properties`, `segments` (`.contacts`), `topics` | contact data and grouping |
| `broadcasts` | create, list, get, update, delete, send, duplicate, cancel, pause, resume, unschedule, test, recipients, clicked_links |
| `automations` (`.runs`) | create, list, get, update, remove, duplicate, stop, validate, simulate, metrics; runs: list, get, cancel, retry, retry_failed |
| `events` (`.inbox`) | custom events: create, list, get, update, remove, send; `inbox.replay`, `inbox.replay_dead` |
| `templates` (`.versions`, `.ai`) | create, list, get, update, delete, publish, duplicate; `versions.restore`; `ai.draft`, `ai.review` |
| `webhooks` (`.events`, `.events.attempts`) | create, list, get, update, delete, rotate_signing_secret; event history, replay and delivery attempts |
| `suppressions` (`.batch`) | create, list, get, delete; `batch.add`, `batch.remove`; single addresses and whole domains |
| `unsubscribes` | list, create |
| `verifications` | availability, estimate, create, list, get |
| `usage`, `deliverability` | account usage and sending health |
| `logs` | API request logs: list, get |
| `oauth_grants` | connected apps: list, revoke |
| `inboxes` (`.events`) | create, list, get, update, delete, send; `events.stream`, `events.stream_inbox` |
| `inboxes.agent`, `.safety`, `.labels`, `.codes`, `.quarantine`, `.drafts`, `.filters`, `.webhook`, `.forward_addresses`, `.messages` | inbox settings, labels, verification codes, held mail, drafts, receiving filters, the inbox's webhook, forward addresses, importing historic messages |
| `inboxes.threads` (`.labels`, `.emails`) | list, search, get, update, delete, assign; thread labels; messages, reply and forward |
| `agent` (`.billing`, `.wallet`) | signup, status, claim_email; the agent's own plan: `billing.get`, `subscribe`, `pay_invoice`, `cancel`; its prepaid balance: `wallet.get`, `wallet.topup` (no API key; pays with x402) |
| `billing` (`.plans`, `.plan`, `.addons`, `.overage`, `.portal`, `.invoices`, `.subscription`) | the team's plan and invoices: get, plans, change the plan, add-on packs, overage, the customer portal, invoices (`invoices.list_all`), cancel and resume the subscription |
| `team`, `notifications` | team: get, update, `members`, `invitations`; notification settings: get, `preferences.set`, `addresses` |
| `exports` | create, get |
| `pods` (`.usage`) | create, list (and `list_all`, filtered by `client_id`), get, update, delete; `usage.get` |
| `inboxes.identity`, `inboxes.calendar` | an inbox signing in to another app: `identity.get`, `update`, `authorize`; the inbox's calendar: `get`, `update`, `list_events`, `create_event`, `get_agenda`, `get_event`, `update_event`, `delete_event`, `list_event_instances`, `respond_to_event` (writes take `if_match:`) |

A few resources have a method named `send` (`emails.send`, `events.send`, `inboxes.send`, `broadcasts.send`), as their `operationId`s say; it hides `Object#send` on those objects, so reach other methods of a resource dynamically with `public_send` or `__send__`.

Each method is named after its operation's `operationId` in the API document: `emails.receiving.attachments.list` is `client.emails.receiving.attachments.list`, with camelCase written in snake_case (`agent.claimEmail` is `client.agent.claim_email`). An `operationId` that is also the group of others is that group's `call`: `emails.metrics` (beside `emails.metrics.links`, `.countries` and `.clients`) is `client.emails.metrics.call(metrics: ["sent", "delivered"])`, or `client.emails.metrics.(…)`.

Path parameters are positional (`client.domains.get(domain_id)`), the request body is a Hash (`client.domains.create({ name: "acme.dev" })`) and query parameters are keyword arguments (`client.emails.list(limit: 50)`); a list parameter takes an array. Every method also takes `extra_headers:` and `timeout:`. An empty path parameter, `"."` or `".."` raises `ArgumentError` before anything is sent, and an empty list in a query parameter is left out. Anything the methods do not cover goes through `client.request("GET", "/path", query: {…})`.

## Pagination

List methods return one page (`{"object" => "list", "data" => [...], "has_more" => …}`). Every cursor list also has a `*_all` method (`search_all` for thread search) returning a lazy `Enumerator` that fetches the following pages as you go:

```ruby
client.contacts.list_all(limit: 100).each do |contact|
  puts contact["email"]
end

first_ten = client.domains.list_all.first(10) # fetches only the pages it needs
```

An enumerator walks in the list's own order from `after:` (or the first page); start it with `before:` to walk the other way. It raises the same errors as the methods.

## Errors

Every error is a `BillionSend::Error` with the API's error shape, `status_code`, `name` and `message`, plus `request_id`, the API's id of the request (its `x-request-id` header; quote it when asking for support).

```ruby
begin
  client.domains.get("6a1f1d38-3c55-4a4e-9a57-0f2b3c4d5e6f")
rescue BillionSend::NotFoundError
  puts "no such domain"
rescue BillionSend::RateLimitError => e
  puts "retry in #{e.retry_after}"
rescue BillionSend::Error => e
  puts e.status_code, e.name, e.message, e.request_id
end
```

| Status | Error |
| --- | --- |
| 400, 422 | `ValidationError` |
| 401 | `AuthenticationError` |
| 403 | `PermissionDeniedError` |
| 404 | `NotFoundError` |
| 409 | `ConflictError` |
| 429 | `RateLimitError` (`retry_after` in seconds) |
| 5xx | `APIError` (`retry_after` in seconds, when the API sent one) |
| no answer | `APIConnectionError`, and `APITimeoutError` (a subclass) for timeouts; `status_code` and `request_id` are `nil` |

A success with no body returns `nil`. A header value with a non-ASCII or control character (an `idempotency_key:` such as `"welcome/订单-1"`) raises `BillionSend::Error` with `name` `"invalid_header"` before anything is sent. An answer that is not JSON keeps the same shape, with `name` set to `"application_error"`. `WebhookVerificationError` (`name` `"webhook_verification_error"`) is a `BillionSend::Error` too. `error.to_s` reads `"404 not_found: Domain not found"`.

## Retries

A 429 is retried for every request: the API answers it before it writes anything. A 5xx, no answer (connection failure, timeout) and, for a keyed request, 409 `concurrent_idempotent_requests` (a retry that caught the first attempt still running) are retried when repeating the request is safe: GET, PUT and DELETE, and any request carrying an idempotency key (every send does). An upload (a logo, a contact import) is not repeated after a 5xx or a lost answer. The wait is the answer's `Retry-After` when there is one, otherwise exponential backoff with jitter (0.5 s, 1 s, 2 s… up to 8 s). An answer asking to wait more than 60 seconds, such as a used-up daily quota, is raised at once. `max_retries:` (default 2) bounds the retries of one call; `0` turns them off.

## Configuration

| Argument | Environment | Default |
| --- | --- | --- |
| `api_key:` | `BILLIONSEND_API_KEY` | none; surrounding whitespace is dropped (only `agent.signup` works without one; any other call raises `AuthenticationError`, `missing_api_key`) |
| `base_url:` | `BILLIONSEND_BASE_URL` | `https://api.billionsend.com` |
| `timeout:` | | `60` seconds per attempt (an event stream waits at least 60 s for each read) |
| `max_retries:` | | `2` |
| `default_headers:` | | none |
| `transport:` | | the HTTP layer: anything with `call(request)` and `open_stream(request)` like `BillionSend::NetHTTPTransport` (proxies, instrumentation, tests) |

A client holds no open connections between calls and is safe to share between threads.

## Development

```bash
bundle install
bundle exec rake        # generate:check, then the tests
script/test.sh          # the same in the pinned Ruby image (podman or docker)
```

The SDK is built from a snapshot of the API's OpenAPI document, `openapi/api.openapi.json`. The snapshot is the contract: `script/generate.rb` writes `lib/billionsend/resources.rb` from it (method names from each `operationId`, idempotency keys where an operation declares the `Idempotency-Key` header, enumerators for cursor lists), and the tests check every request the SDK sends and every answer it reads against it through a contract mock (`test/support/contract.rb`). A coverage test fails when an operation of the snapshot has no SDK method, or when the SDK has a method that is not an operation.

When the API changes:

```bash
ruby script/sync_openapi.rb      # or: --from path/to/api.openapi.json
ruby script/generate.rb
bundle exec rake test
```

Whatever fails is what the SDK has to follow. CI runs `script/generate.rb --check` so the generated code never drifts from the snapshot.

## Releasing

Publishing is manual; nothing is published on push.

1. On RubyGems, the owner of the `billionsend` gem adds a Trusted Publisher (for the first version, a pending one under the account's Trusted Publishers): repository `billionsend/billionsend-ruby`, workflow `release.yml`, environment `rubygems`.
2. Set `VERSION` in `lib/billionsend/version.rb`, turn the changelog's `Unreleased` heading into that version, commit, then tag and push: `git tag -a v0.3.0 -m v0.3.0 && git push origin main v0.3.0`.
3. Actions → `release` → Run workflow, on the version tag. The workflow refuses a branch or a tag that differs from `BillionSend::VERSION`, runs every check, builds the gem and pushes it with RubyGems Trusted Publishing (no key stored).

Without Trusted Publishing, the same release from a clean checkout of the tag is `gem build billionsend.gemspec && gem push billionsend-0.3.0.gem` with an API key scoped to pushing the `billionsend` gem in `GEM_HOST_API_KEY`.

## License

MIT
