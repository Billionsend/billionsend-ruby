# Changelog

## 0.7.0 (2026-12-22)

The OpenAPI snapshot follows the published document (267 operations, up from 264).

- Agent sign-up takes two steps. `agent.signup` now answers `202` with the pending signup (`status` `verification_required`, `id`, `email`, `expires_at`): it mails a six-digit code to `human_email` and no longer returns an inbox or an API key.
- New `agent.verify` (`POST /agent/signup/verify`, no API key): takes the pending signup's `id`, the `code` and an optional `username`, creates the account and answers with the inbox and the API key.
- New `unsubscribes.resubscribe` (`POST /unsubscribes/resubscribe`): sends a confirmation email from a domain the address opted out of; only the recipient pressing Resubscribe removes the opt-out.
- New `broadcasts.estimate` (`POST /broadcasts/{id}/estimate`): runs every pre-send check and estimates when a draft broadcast would finish, without sending.

## 0.6.0 (2026-12-01)

The OpenAPI snapshot follows the document the API now publishes (264 operations, down from 266).

- Removed `agent.wallet` (`get`, `topup`): the API no longer publishes those two operations. An agent pays for its plan with `agent.billing.subscribe` and `agent.billing.pay_invoice`.

## 0.5.0 (2026-11-29)

The OpenAPI snapshot follows the document the API publishes now (266 operations, up from 243). Every one of them has a method.

- New resource `pods` for tenants of a platform: `create`, `list` (and `list_all`, filtered by `client_id`), `get`, `update`, `delete` and `usage.get`. `pod_id` goes in the create requests of domains, claims, API keys, webhooks and inboxes, and in the params of their lists; those objects answer `pod_id`; `deliverability.get` answers `pods`.
- New `agent.wallet` (`get`, `topup`).
- New `templates.ai` (`draft`, `review`), `inboxes.calendar` (`get`, `update`, `list_events`, `create_event`, `get_agenda`, `get_event`, `update_event`, `delete_event`, `list_event_instances`, `respond_to_event`; the writes take `if_match:`, sent as `If-Match`) and `inboxes.identity` (`get`, `update`, `authorize`).
- `inboxes.threads.search` takes `mode:` (`"text"`, `"semantic"`, `"hybrid"`); an inbox and `UpdateInboxRequest` carry `semantic_search`.
- README: sections for pods, the calendar, the AI editor and semantic search, and the test addresses.

## 0.4.0 (2026-11-29)

The OpenAPI snapshot follows the document the API publishes now (243 operations, up from 193). Every one of them has a method.

- New operations: `billing` (`get`, `plans.list`, `plan.change`, `addons.set`, `overage.set`, `portal.create`, `invoices.list`, `subscription.cancel` and `resume`, with `invoices.list_all`) and `agent.billing` (`get`, `subscribe`, `pay_invoice`, `cancel`); `team` (`get`, `update`, `members.list`, `update` and `remove`, `invitations.list`, `create`, `revoke` and `send_again`); `notifications` (`get`, `preferences.set`, `addresses.add`, `remove` and `send_again`); `exports.create` and `get`; `contacts.unreachable.remove`; `domains.connect`; `domains.forge.enable`; `webhooks.test`; `templates.versions.restore`.
- New operations on what is already there: `broadcasts.pause`, `resume`, `unschedule` and `test`; `automations.runs.retry` and `retry_failed`; `events.inbox.replay` and `replay_dead`; `inboxes.filters.set`, `inboxes.webhook.set`, `inboxes.forward_addresses` (`create`, `list`, `delete`, `send_confirmation`), `inboxes.threads.assign` and `inboxes.messages.import`.
- `inboxes.messages.import(inbox_id, message, received_at:, thread_key: nil, read: nil)` sends `message` (a String, or anything that answers `read`) as `message/rfc822`, unchanged. Like an upload it is not repeated after a 5xx or a lost answer; a 429 is still retried. `client.request` takes `raw:` and `content_type:` for the same.
- `domains.verify(id, params = nil)` and `domains.forge.enable(id, params = nil)` take an optional body (`{ scope: ["forge"] }`, `{ custom_return_path: "bounces" }`).
- A list with an `after` cursor but no `before` (`billing.invoices.list`) has its `list_all` too; it walks forward only.
- An inbox answers `signature` and `deactivate_at` and takes both on update; a domain's records answer `routing_policy` and `proxy_status`; an automation run answers `status_reason`; `usage` answers `receiving` and the `by_kind` split of the email counts; a template can be a draft, and its `published_at` may be `nil`; an agent's `status` can be `paid`.
- The snapshot also follows the API's tax and deep-verification billing: `POST /agent/billing/plan` can answer 422 `tax_location_unknown`, the estimate of a verification answers `payment_due`, and `POST /verifications` can answer 403 `verification_payment_due`.

## 0.3.0 (2026-11-28)

The OpenAPI snapshot follows the published document again (193 operations). Every one of them has a method.

- New operations: broadcast groups, one send from several sending domains (`broadcast_groups.create`, `list`, `get`, `update`, `remove`, `send` and `cancel`, with `broadcast_groups.list_all`).
- `topics.list` and `contacts.topics.list` are cursor-paginated (`limit:`, `after:`, `before:`) and have their `list_all` enumerators.
- `automations.stop` takes an optional body: `{ "cancel_runs" => true }` also cancels the runs still going.
- Broadcasts take `audience_id` on create and update, and answer `audience_id` and `group_id`; domains take `tls` on create and update; an email answers `topic_id` and `tags`.
- `emails.delete` documents the 7-day rule: an email that went out less than 7 days ago answers `409 email_recently_sent`.

## 0.2.0 (2026-11-26)

The OpenAPI snapshot follows the published document (186 operations). Every one of them has a method.

- New operations, named after their `operationId` in snake_case: `automations` (`create`, `list`, `get`, `update`, `remove`, `validate`, `duplicate`, `simulate`, `stop`, `metrics`; `automations.runs.list`, `get`, `cancel`), custom events (`events.create`, `list`, `get`, `update`, `remove`, `send`), `brand.get` and `update`, `brand.logo.upload` and `delete`, `domains.unsubscribe_page.logo.upload` and `delete`, `domains.claims.create`, `get` and `verify`, contact imports (`contacts.imports.create`, `list`, `get`), `contacts.segments.list`, `emails.share` and `unshare`, `emails.attachments.list` and `get`, `broadcasts.recipients` and `clicked_links`, `logs.list` and `get`, `oauth_grants.list` and `revoke`, `webhooks.events.list`, `get`, `replay` and `events.attempts.list`, `webhooks.rotate_signing_secret`, `api_keys.update` and `inboxes.agent.update`. Every new cursor list has its `*_all` enumerator.
- Removed: `unsubscribes.delete` (a recipient's opt-out is permanent) and `webhooks.rotate` (replaced by `webhooks.rotate_signing_secret`).
- `suppressions.list` and `list_all` take `kind:` (`email`, `domain` or `all`).
- `events.send` always sends an `Idempotency-Key`, like the sending methods.
- Multipart uploads (the logos and the contact import's CSV): the `file` field takes a String of bytes, anything that answers `read`, or `{ content:, filename:, content_type: }`; a Hash or Array in another field is sent as JSON. An upload is not repeated after a 5xx, a timeout or a lost connection; a 429 still repeats it. `client.request` takes `form:` and `files:`.
- A 429 is retried for every method, a POST or PATCH without an idempotency key included (the API answers it before it writes anything). 5xx and lost connections are still retried only for requests safe to repeat.
- `APIError` (5xx) carries `retry_after`, like `RateLimitError`.
- A path parameter that is empty, `.` or `..` raises `ArgumentError` before any request.
- An empty list in a query parameter is left out instead of sent as `key=`.
- The API key is read without the whitespace around it, a blank one counts as none, and one with a control character raises `ArgumentError`.
- A header value HTTP cannot carry (non-ASCII or a control character) raises `BillionSend::Error` (`name` `"invalid_header"`, the message names the header and never its value) before any request.
- A success with only whitespace for a body returns `nil`; a body that cannot be decoded (a broken gzip) raises `APIConnectionError` and is retried like a lost answer.
- Event streams: an `id:` line counts only once its block is complete, and the position follows an id sent without data as soon as it is read, so a dropped connection resumes from the right place.
- `BillionSend.verify_webhook` accepts a secret and header values with surrounding whitespace.

## 0.1.0 (2026-11-17)

First release of the BillionSend Ruby SDK.

- `BillionSend::Client` covering every operation of the BillionSend API (139), named after each operation's `operationId` in snake_case and grouped into resources: emails (with metrics, receiving, attachments and their extracted text), domains, API keys, contacts, audiences, contact properties, segments, topics, broadcasts, templates, webhooks, suppressions, unsubscribes, verifications, usage, deliverability, inboxes (agent and safety settings, labels, threads, quarantine, codes, drafts, event streams) and agent signup. An `operationId` that is also the group of others is that group's `call` (`client.emails.metrics.call`).
- Answers returned as parsed JSON: Hashes with string keys.
- Errors raised as `BillionSend::Error` subclasses carrying `status_code`, `name`, `message` and `request_id` (the API's `x-request-id`); a call without an API key raises `AuthenticationError` (`missing_api_key`) before sending.
- Sending methods always send an `Idempotency-Key`: the caller's, or a UUID made up for the call and shared by its retries.
- Retries for requests safe to repeat (GET, PUT, DELETE and keyed requests) on 429, 5xx, failures without an answer and 409 `concurrent_idempotent_requests`, honouring `Retry-After` up to 60 seconds, else exponential backoff with jitter.
- Server-sent event streams yielding `InboxStreamEvent` and `StreamGapEvent` objects, resuming with `Last-Event-ID` after the server closes them or the connection drops, and waiting what a 429 or 5xx's `Retry-After` asks before the next reconnect (over 60 seconds raises that error at once), and after `max_reconnects` reconnects in a row that fail to open raising the API's error for the last one, or `APIConnectionError` when it got no answer (a connection that opens starts the count again, so a quiet inbox keeps its stream); an error the block raises passes through as it is.
- `*_all` methods returning lazy enumerators over every item of a cursor list.
- `BillionSend.verify_webhook` checks a webhook delivery's signature and timestamp and returns the parsed event.
- No runtime dependencies.
