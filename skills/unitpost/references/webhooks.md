# Webhooks

Read this when the user wants to react to what happens in Unitpost: a bounce, a
click, a received email, a new contact.

1. `webhooks_create` with a public `https://` URL and `events`. It answers with
   the signing secret (`whsec_…`), shown once: store it.
2. Verify every delivery on the RAW body before you parse it: HMAC-SHA256 over
   `${svix-id}.${svix-timestamp}.${raw_body}`. Every SDK has a helper
   (`verifyWebhook` in Node), and the svix and Standard Webhooks libraries accept
   the secret as it is. Code in each language:
   [Verifying signatures](https://www.unitpost.com/docs/webhooks#wh-verify).
3. Read the events with the SDK's list helper (`webhookEvents` in Node): a new
   endpoint gets several in one request, see Batches below.
4. Answer with a 2xx within 10 seconds, once they are stored, and do the slow
   work afterwards. Skip an `event_id` you have already handled: a retry or a
   replay carries the same one.
5. `webhooks_test` sends a signed sample. `webhooks_list_deliveries` shows what
   was sent and what the endpoint answered.

**Event names** are `category.event` (`email.delivered`, `email.bounced`,
`contact.created`) or a wildcard, `category.*`. Any other name, such as a bare
`delivered`, is accepted as a custom event and never fires for platform
activity. A connected store's `commerce.*` events have no wildcard: name each
one. The full list:
[Event types](https://www.unitpost.com/docs/webhooks#wh-events).

**Failures.** A delivery is tried up to 8 times over about 19 hours. `400`,
`401`, `403`, `404`, `410` and `422` fail at once with no retry. After 20
deliveries in a row fail for good, over an hour or more, the endpoint is
suspended and the owners get an email; its events are kept until it is enabled
again.

**A new secret** (`webhooks_rotate_secret`) signs at once. For 24 hours each
delivery carries both signatures, so the receiver can switch without a gap.

## Pace

<!-- delivery-pace.ts WEBHOOK_PACE_FACT + WEBHOOK_PACE_GUIDANCE; skill-parity.test.ts holds it equal -->
One endpoint receives at most 30 deliveries a second by default, 108,000 an hour. An endpoint that answers slowly or keeps failing receives fewer, because only a few deliveries to one endpoint are open at a time. Events past that wait and are delivered after: none is dropped or failed for it, so after a large send an endpoint can receive events well after they happened. The body's `created_at` is when the event happened, not when it was delivered. Subscribe an endpoint only to the event types the integration reads: `email.sent` and `email.delivered` alone are up to two deliveries for each recipient of a campaign. Don't read a late event as a lost one, and don't build on events arriving in the order they happened: order by `created_at`.

## Batches

<!-- delivery-pace.ts WEBHOOK_BATCH_FACT + WEBHOOK_BATCH_GUIDANCE; skill-parity.test.ts holds it equal -->
A batched endpoint (`batched: true`) receives its events as `{ "batch_id", "events": [...] }`: up to 100 events and 512 KB in one signed request, each element the body a single-event request carries plus `delivery_id`. An event larger than that goes alone. One answer covers every event of the request: a 2xx delivers them all, a 400, 401, 403, 404, 410 or 422 fails them all, anything else retries them. A retry is a new request with a new `batch_id` (the `svix-id` header) and may carry other events, so the id that identifies an event is its `event_id`. `batched` is set when the endpoint is created and does not change. A new endpoint is batched unless its create call says `batched: false`. Code that reads one event from the body loses every event of a batch and still answers 200, so loop over the SDK helper's list (`webhookEvents`, `webhook_events`), which reads both formats. For a batched endpoint, verify the signature over the raw body, answer 2xx as soon as the request is stored, and process `events` after: a request has 10 seconds. Dedupe on each event's `event_id`, never on `batch_id`. Don't answer 4xx for one bad event: that fails every event of the request.
