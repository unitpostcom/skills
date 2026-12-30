# API basics: ids, scopes, pages, errors, limits, retries

Read this before you write REST or SDK code, and when a call answers a 4xx, a
429 or a 5xx you don't recognise. It holds for REST, MCP, the SDKs and the CLI.

Contents: [Ids](#ids) · [Scopes](#scopes) · [Pages](#pages) · [Errors](#errors) ·
[Rate limits](#rate-limits) · [Idempotency](#idempotency) · [Times](#times) ·
[Field names](#field-names) ·
[Accepted but not delivered](#a-message-that-was-accepted-but-not-delivered)

## Ids

Every id starts with its type. Pass it back exactly as returned, and never
build one. Most single-contact and single-suppression calls also take a plain
email address in place of the id.

| Area | Prefixes |
|---|---|
| Email | `email_`, `batch_`, `emev_` (one delivery event of an email), `inb_` (received), `thr_` (inbox conversation), `sndr_` (saved sender) |
| Audience | `con_`, `cf_` (contact field), `tag_`, `imp_` (import), `seg_`, `top_`, `supp_` |
| Content | `cmp_` (campaign), `tmpl_`, `bk_` (Brand Kit), `bki_` (Brand Kit import), `img_` (library image; a template uses its `path`, `/img/…`), `file_` (a file handed over with `POST /files`; operations take it as `file_id`) |
| SMS | `sms_`, `snum_` (number or Sender ID), `sbrand_`, and the setup ids in [sms.md](sms.md#ids-and-scopes) |
| Automations | `atm_`, `run_`, `evt_` (event) |
| Stores | `intc_` (connection), `intd_` (delivery), `inti_` (import), `inth_` (held mass change), `ord_` (a contact's order), `attr_` (one order and the message credited with it) |
| Setup | `dom_`, `wh_`, `msg_` (webhook delivery; its `svix_id` is the `svix-id` header it was sent with), `key_`, `ws_` (workspace), `org_` (organization), `pq_` (an organization's plan quote) |
| Logs | `job_` (background job), `act_` (activity row, `GET /activity`), `rlog_` (API request row, `GET /logs`) |

A deep check of an address or a list is `chk_`.
`GET /whoami` returns the workspace (`ws_`) and its organization (`org_`).

## Scopes

A key carries capabilities: `emails:send`, `emails:read`, `contacts:read`,
`contacts:write`, `campaigns:send`, `domains:write`, `webhooks:manage` and so
on. A call outside them is `403 insufficient_scope`. Tell the user which scope
to add; don't retry. An OAuth sign-in (MCP, the CLI) gets the same 403. Its fix
is to reconnect with that permission ticked on the approval page: a sign-in
never gains permissions by itself.

## Pages

List calls take `limit` (up to 100), `after` and `before`, and return
`{ object: "list", has_more, data }`. While `has_more` is true, pass the last
item's id as `after`.

## Errors

Every error is `{ error: { code, message, details? } }`. Branch on
`error.code`, never on the message. A `422` (validation) and a blocked campaign
send (`409`) carry `details: [{ field, message }]`. On MCP the result also has a
`hint` with the usual next step.

| Status | What it means | Next step |
|---|---|---|
| `403` | Missing scope, plan or approval | Say what is missing. Don't retry. |
| `409` | The record's state refuses it, or a running check or job does | Read `code`. With a `Retry-After`, wait and repeat the call; otherwise fix the state first. |
| `413` | The body is over 30 MB; nothing was processed | Make it smaller. |
| `422` | A field is wrong; nothing happened | Fix the fields in `details`. |
| `429` | Over a limit; nothing happened | Wait `Retry-After` (`retry_after_seconds` on MCP), then repeat the call. |
| `5xx`, timeout | It may or may not have happened | Retry with the same `Idempotency-Key` and body. |

A `409` with code `preflight_pending` and `Retry-After: 15` comes from Send on a
large campaign: the check is still running and nothing was sent. Repeat the same
Send after the wait.

If different calls keep answering `5xx`, read
[status.unitpost.com](https://status.unitpost.com)
([JSON](https://status.unitpost.com/status.json)) and tell the user what it says.

## Rate limits

Requests are counted per workspace, not per key: 10 a second by default. Every
number and what a refusal means:
[Rate limits](https://www.unitpost.com/docs/rate-limits). To send to many people
without hitting it, see [sending.md](sending.md).

## Idempotency

Send an `Idempotency-Key` header (`idempotency_key` on MCP) with every send and
every create you might retry. The same key and body replay the first answer
instead of acting twice; the same key with another body is a `409`. Use a new
key for a new message and the same key for its retry.
[Idempotency](https://www.unitpost.com/docs/idempotency).

## Times

`scheduled_at`, `created_after` and every other time is ISO 8601 with a zone:
`2026-10-24T02:00:00Z` or `2026-10-24T09:00:00+07:00`. They are stored and read
back in UTC. A time without a zone is refused.

## Field names

Spell fields exactly as documented. A misnamed send time (`send_at`,
`schedule_at`, `send_time`) is a `422` on every send and schedule call, and
nothing is sent or saved; the field is `scheduled_at`. Over MCP, an argument
beside `body` instead of inside it is refused too. Other unknown fields are
ignored and the call succeeds: `fields` does not set custom fields
(`custom_fields` does). Check the response. The header `Unitpost-Strict: true`
turns an ignored field into a `422`.

## A message that was accepted but not delivered

When every recipient is suppressed, or their domain takes no mail, `email_get`
reads `failed` with `last_event` `email.suppressed`. Nothing was sent or
charged, and `last_error` says why. "Did you mean gmail.com?" there is a guess:
ask the person before you change an address, and don't send to the same one
again.
