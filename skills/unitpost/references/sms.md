# SMS: send, campaigns, replies

Read this before you send a text, run an SMS campaign or answer a text. To get a
number, a Sender ID or a brand registration, or when a carrier or Unitpost sends
something back, read [sms-setup.md](sms-setup.md).

Contents: [Send safely](#send-safely) · [Different from email](#what-is-different-from-email) ·
[Limits](#limits) · [Paid plans only](#paid-plans-only) ·
[Reach](#reach-numbers-and-sender-ids) · [Templates and topics](#templates-and-topics) ·
[Campaigns](#campaigns) · [Two-way](#two-way-texts-people-send-you) ·
[Skip reasons](#skip-reasons-one-vocabulary) · [Results](#results) ·
[Ids and scopes](#ids-and-scopes) · [CLI](#cli)

SMS uses the same key, errors, pages and idempotency as email
([api-basics.md](api-basics.md)). Reference: [SMS](https://www.unitpost.com/docs/sms).
Guide: [SMS vs email](https://www.unitpost.com/guides/sms-vs-email).

| To | Tool | REST |
|---|---|---|
| Send, read, list | `sms_send`, `sms_get`, `sms_list` | `POST /sms`, `GET /sms/{id}`, `GET /sms` |
| Cancel or move a scheduled text | `sms_update` | `PATCH /sms/{id}` |
| Ask whether you can text a country | `sms_readiness` | `GET /sms/readiness?country=GB` |
| Count results | `sms_stats` | `GET /sms/stats` |
| Read brands and senders | `sms_brands_list`, `sms_numbers_list` | `GET /sms/brands`, `GET /sms/numbers` |
| Read or record consent | `sms_consent_get`, `sms_consent_record` | `GET`, `POST /contacts/{id}/sms-consent` |
| Text "Reply YES" to confirm consent | `sms_consent_request_opt_in` | `POST /contacts/{id}/sms-opt-in-request` |

SDKs: `unitpost.sms.send(...)` and the rest of `unitpost.sms`.

**Before the first text to a country**, call `sms_readiness` (`country: "GB"`,
optional `brand_id`). For `transactional` and `marketing` separately it says
`can_send`, the `sender` that would be used, and `blockers` with `action_by`
(`you`, `carrier`, `unitpost`) and the request that moves each one forward. It
doesn't know the recipient: the send still checks consent, opt-outs and quiet
hours.

## Send safely

- `sms_send` delivers a real message to a real phone and costs money. Show the
  user the sender, the recipient and the body, and get an explicit go-ahead first.
  Never send to a list you have not checked for consent.
- `sms_campaigns_send` texts a whole segment and costs money. Run
  `sms_campaigns_validate` first, show the user the reachable count, the template
  body and the schedule (including a saved `scheduled_at`), and get an explicit
  go-ahead. Over MCP, `body.scheduled_at` is required: a time, or `null` to send
  now.
- The recipient must be E.164 (`+14155550123`).
- Pass an `idempotency_key` on `sms_send` and reuse it on a retry; without one a
  retried call texts (and bills) twice.
- `scheduled_at` on `sms_send` is ISO 8601 with `Z` or an offset, at most 90 days
  ahead (fewer on some plans): a later time is a `422` and nothing is sent or
  scheduled. A time in the past is not refused: the text goes out right away,
  with a `warning` when it is more than a minute old.
- Tag each text with who or what it was for: `tags: [{ "name": "customer",
  "value": "acme" }]` on `sms_send` (at most 10; each half letters, digits, `_` or
  `-`; a 422 on tags sent nothing), then find them with `sms_list`
  `tag=customer:acme` (comma-separate several: texts with all of them). Received
  texts have no tags.
- A `404` from every `sms_*` tool means SMS is switched off for the deployment. Say
  SMS is not available right now; do not retry.

## What is different from email

- **Consent is opt-in.** A marketing text needs the recipient's prior express
  consent on record; email is opt-out by default. Without it, `sms_send` is refused
  with 403 `recipient_not_opted_in` and a campaign skips the recipient as
  `no_marketing_consent`; either way nothing is sent. Transactional texts (receipts,
  alerts, verification codes) don't need marketing consent.
- **Never record consent on the customer's behalf.** `sms_consent_record` is for
  consent the recipient actually gave (their signup form, a keyword), with `source`
  and, when backdated, `occurred_at`. If the user asks you to mark a list as opted
  in, decline and point at a real opt-in flow.
- **The [SMS Messaging Policy](https://unitpost.com/sms-messaging-policy) applies to
  every send**: proof of consent, sender identification, opt-out instructions, quiet
  hours, prohibited content (SHAFT, cannabis, high-risk financial, lead generation,
  fraud) and truthful registration. When a send is refused or held, that page says
  why.
- **STOP, HELP, START are handled for you.** Do not build keyword handling. STOP opts
  the number out of every SMS and never touches the contact's email subscription.
  HELP returns the program help text. START opts the number back in. Each automatic
  answer is billed like a text you send, even when the wallet can't cover it.
- **Quiet hours.** Marketing texts respect recipient-local quiet hours: a message
  queued at midnight goes out in the morning window. It is delayed, not dropped
  (`quiet_hours_deferred`), and there is nothing to fix.
- **Billing is per segment**, from the same monthly sending allowance (the wallet)
  that email draws, at the published rate for the recipient's country. There is one
  balance, not a separate SMS credit. One segment is 160 GSM-7 characters (153 each
  when a message spans several) or 70 Unicode characters (67). A link counts at the
  length it is sent at: short when tracked. A skipped recipient is never billed. Number leases and carrier registration fees come from the wallet too,
  quoted and confirmed first. Sender IDs are free.
- **No opens; taps with link tracking.** Carriers report `sent`, `delivered` and
  `failed` only, so there is no open rate. With link tracking on, links are
  shortened, and a tap sets `clicked_at` on the text, fires `sms.clicked` and counts
  in the click rate. By default marketing texts are tracked and transactional ones
  aren't. `click_tracking` on `sms_send` or on a campaign overrides that
  ([Link tracking](https://www.unitpost.com/guides/sms-senders#sms-link-tracking)).
- **Brand registration comes first.** Before any production number or Sender ID the
  workspace needs an SMS brand that carriers or regulators approve:
  [sms-setup.md](sms-setup.md).

## Limits

`sms_send` (`POST /sms`) is one text per request against the workspace's request
limit, the one email sends share (see
[sending.md](sending.md#pick-the-path); the `RateLimit-Limit` header of every answer
names the workspace's own). A `429` with `Retry-After` means that text was not sent
and nothing queues it. Texts have no batch call.

- **The same text to a list:** propose an SMS campaign to a segment (one request for
  the whole audience); do not write a loop of `sms_send` calls for it.
- **A different text per recipient:** tell the user the limit, pace the loop under it,
  send every text with an `Idempotency-Key`, and send each `429` again after its
  `Retry-After`: a refused text that is not retried is lost.

One text is at most 1,600 characters with its variables and links filled in. A longer
`sms_send` is a `422` that sent and charged nothing; in a campaign or an automation
only that person's text fails, unbilled. Shorten the text or the value: the same text
again gets the same answer.

## Paid plans only

SMS is included on every paid plan and not on the free plan. There, `sms_send` and
`sms_campaigns_create` / `send` / `resume` / `reschedule` return `403` with
`error.code` `limit_reached` and an `error.details` entry with `code`
`feature_not_in_plan` on `field` `smsChannel` (that entry tells it apart from a
counted limit). The reads and `sms_campaigns_validate` keep working.

- Tell the user in one sentence that SMS needs a paid plan and point them at Settings,
  Billing. Do not retry, look for a workaround, or ask for a different key or scope.
- For 7 days after a paid plan ends, sends draw purchased credit only; without any
  they get `429` `quota_exceeded`.
- A complimentary plan from Unitpost (a staff grant or the Startups program) answers
  the same `403` unless support turned SMS on for that workspace: say so, and that
  support or a paid plan turns it on. A plan bought with a promotion code, 100% off
  included, has SMS like any paid plan.

## Reach: numbers and Sender IDs

Every sender delivers to specific countries. `sms_numbers_list` returns each one's
`reach`.

| Sender | Reaches | Good to know |
|---|---|---|
| US toll-free or 10-digit local (10DLC) number | US only | Needs carrier registration. |
| Canadian local number (`type: "long_code"`, `country: "CA"`) | Canada only | No carrier registration, a small monthly fee, instant once the account's SMS review is approved. |
| Alphanumeric **Sender ID** (the brand name instead of a number) | The countries it is enabled for | Free, enabled per country. Instant after the SMS review in most of Europe, Latin America, Asia-Pacific and Africa. Some countries (United Kingdom, Spain, Singapore and others) need a registration that takes days to weeks. Not available in the United States, Canada or China. |

- Sending to both the US and Canada needs both kinds of number: a US toll-free never
  reaches Canada.
- Sender IDs are one-way: nobody can text STOP to one. A marketing text from a Sender
  ID must carry the opt-out link `{{sms_unsubscribe_url}}` (about 60 characters,
  counted in its segments), or it is refused `marketing_needs_opt_out`. Record
  opt-outs collected elsewhere with `sms_consent_record`.
- A Sender ID with `transactional_only: true` (Belarus, Kazakhstan, Russia, Saudi
  Arabia, the UAE and others whose regulator attests it) never carries marketing:
  `use_case_mismatch`, or another sender is used.
- A recipient outside every sender's reach gets nothing: `sms_send` answers 403
  `unsupported_country` and a campaign skips them as `out_of_reach`, each naming the
  sender to request.

## Templates and topics

They work like the email ones, with the same scopes (`templates:*`, `topics:*`):
`sms_templates_*` (`/sms/templates`, ids `tmpl_`) and `sms_topics_*` (`/sms/topics`,
ids `top_`). `sms_topics_opt_out` opts many contacts out of an SMS topic as a job;
there is no bulk opt-in.

- An SMS template is a plain-text `body` with `{{variables}}`, **no tags or filters**.
  It starts as a `draft`; a campaign sends only a `published` one, and publishing an
  empty `body` is a `422`.
- SMS topics are separate from email topics: an email opt-out never changes an SMS
  preference, and STOP still opts a number out of every SMS. A contact's topic
  subscriptions carry `channel` (`"email"` or `"sms"`).
- An email template or topic id is a `404` on the SMS tools, and the reverse.
- SDKs: `unitpost.sms.templates.*`, `unitpost.sms.topics.*`.

## Campaigns

They send a published SMS template to a segment (`/sms/campaigns`, ids `cmp_`), with
the email campaign scopes: reads and validate need `campaigns:read`; create, update
and delete `campaigns:write`; send, cancel, pause, resume and reschedule
`campaigns:send`.

1. `sms_campaigns_create` makes a `draft`. Omit `sender_id` for automatic routing;
   `snum_…` pins one sender. `scheduled_at` saves a send time. Only a draft can be
   edited (`409` after, and while archived).
2. `sms_campaigns_validate` returns `can_send`, `blockers`, `reachable`,
   `no_marketing_consent`, `quiet_hours_deferred`, `variable_coverage` and
   `warnings`. It sends nothing. The warning `SEGMENT_STILL_FILLING` means an import
   or a bulk add is still adding people to the segment: whoever isn't in it when the
   campaign starts misses it. Wait until the import's `status` is `completed` and
   validate again (the API doesn't list a dashboard bulk add: validate again until the
   warning is gone), or tell the user who would miss it.
3. `sms_campaigns_send` runs the same checks. With no `scheduled_at` it uses the
   draft's saved time if that is still ahead (otherwise sends now), `null` sends now,
   a time schedules it. A blocked send is a `409` with each reason in
   `error.details[]` (`field` = what to fix, `code` = why).
4. `sms_campaigns_list_recipients` shows how each recipient fared (the carrier's
   answer, or `skipped` with a `reason_code`) and `skipped_by_reason` over the whole
   campaign.

A variable some recipients have no value for blocks the send, as in an email campaign:
set `variable_fallbacks` or exclude those contacts
([campaigns.md](campaigns.md)). Delete archives (`409` while a campaign is in flight:
cancel first); `sms_campaigns_update` with `{ archived: false }` restores, and
`sms_campaigns_list` with `archived=true` lists archived ones. SDKs:
`unitpost.sms.campaigns.*`.

## Two-way: texts people send you

People can text a workspace's **US toll-free, US 10DLC and Canadian numbers** back
(`two_way: true` on `sms_numbers_list`). Sender IDs and the simulator are one-way, and
no other country is two-way today, so never promise replies elsewhere.

- **Each text arrives as the `sms.received` webhook** (subscribe one with
  `webhooks_create`): `sms_id`, `from` (their number), `to` (yours), `body` (can be
  empty: picture messages aren't supported), `keyword` (`OPT_OUT`, `OPT_IN`, `HELP` or
  null), `auto_replied`, `in_reply_to` (your `sms_…` they answered, when known),
  `contact_id`, `received_at`. Order a conversation by `received_at`; carriers don't
  guarantee order.
- **Read the conversation** with `sms_list` and `participant` set to their E.164
  number: your texts and theirs, newest first. `direction: "inbound"` lists only texts
  you received; `contact_id` covers every number on a contact.
- **Answer** with `sms_send` to their number. Leave `from` out on a transactional
  answer and it goes out from the number they texted (for 30 days after their last
  text), so the thread stays in one place on their phone.
- **Never answer `OPT_OUT`**, and when `auto_replied` is true the person already got
  the STOP, HELP or START answer: don't send another. START never counts as marketing
  consent.
- **Each received text costs $0.008 a segment in the US and $0.004 in Canada**, from
  the same wallet (STOP and HELP included). A charged inbound text shows its `segments`;
  `usage_get` reports `sms.received` and `sms.received_cents`.
- **Pace answers.** Carriers allow about one text per second to one person: send one
  complete answer, not several fragments.
- An agent that answers texts on its own is sending SMS: the user must have set that up
  and approved it, and [Send safely](#send-safely) applies to every answer.

```ts
import { Unitpost, verifyWebhook, webhookEvents } from "unitpost";

const unitpost = new Unitpost(); // reads UNITPOST_API_KEY

export async function onWebhook(rawBody: string, headers: Record<string, string>) {
  const body = verifyWebhook({
    payload: rawBody, // the RAW body
    secret: process.env.UNITPOST_WEBHOOK_SECRET!,
    headers,
  });
  // One event, or several in a batch.
  for (const event of webhookEvents<{ type: string; data: Text }>(body)) {
    if (event.type === "sms.received") await answerText(event.data);
  }
}

type Text = { from: string; body: string; keyword: string | null; auto_replied: boolean };

async function answerText(text: Text) {
  if (text.keyword === "OPT_OUT" || text.auto_replied) return;

  const { data: history } = await unitpost.sms.list({ participant: text.from, limit: 20 });
  const answer = await yourAgent(history?.data ?? [], text.body);
  await unitpost.sms.send({ to: text.from, body: answer }); // no `from`: same number
}
```

## Skip reasons: one vocabulary

Every surface that says a recipient was skipped uses the same word: campaign
preflight, the message `error.code` on `GET /sms/{id}`, the activity stream,
and the `sms.suppressed` webhook `reason`.

| Code | Meaning | What fixes it |
|---|---|---|
| `out_of_reach` | No sender on the message or campaign covers the recipient's country | Request a sender for that country |
| `unsupported_country` | Inside reach, but Unitpost has no compliance rule for the country yet, or SMS to that country is paused for now (every message, until it resumes) | Without a rule, transactional still sends; marketing rules for that country are on the roadmap. A pause refuses new sends (403) and skips queued ones unbilled; it resumes on its own |
| `no_phone` | The contact has no SMS number | Set the contact's `phone` (`contacts_update`), then record their consent if the text is marketing |
| `opted_out` | STOP, the suppression list, or the number is unreachable | The recipient re-opts in by texting START to one of your numbers, or you record their new consent |
| `no_marketing_consent` | Marketing without express consent on record | Record consent the recipient actually gave |
| `quiet_hours_deferred` | Held for the recipient's local window (delayed, not dropped) | Nothing; it sends when the window opens |
| `sender_not_active` | The sender lost approval or was released | Fix or replace the sender, then resume |

## Results

`sms_stats` counts queued, sent, delivered, failed, suppressed (skipped on
purpose), canceled, clicked and inbound texts and the segments billed over `days`
(default 30), with delivery, failure, suppression and click rates.
`sms_campaigns_stats` reads one campaign and `sms_campaigns_list_stats` compares
several (`ids`, up to 100): sent, delivered, failed, skipped, tapped links,
segments billed, `revenue`. A rate is `null` until there is something to measure:
say so, never report 0%.

## Ids and scopes

Ids: messages `sms_`, brands `sbrand_`, phone numbers and Sender IDs `snum_`, a
campaign's recipient rows `rcpt_`, messaging programs `prog_`, consent setups `cset_`,
test numbers `stdst_`, recurring SMS charges `sbill_`, carrier registrations `sreg_`,
purchase quotes `squote_`, a brand's documents `sdoc_`, text-to-join keywords `sjk_`.
Contacts keep `con_`: a phone number is a handle on the contact, not an object.

| Scope | Allows |
|---|---|
| `sms:read` | Read messages, brands and numbers |
| `sms:send` | Send, and request an opt-in by text |
| `sms:manage` | Write brands, messaging programs and quotes (FULL keys have it, SENDING keys don't) |
| `sms:purchase` | Confirm a paid quote. In no key preset: a member who holds it ticks it on the key or app |
| `contacts:read`, `contacts:write` | Read and record consent: it is contact data |

A contact's `phone` (`contacts_create`, `contacts_update`) is its SMS number, never
consent. `null` is not applied there: the user removes a number in the dashboard.
`contacts_list` matches 3+ digits of a number in `q` and filters `phone=has|none`. The
opt-in request only upgrades consent already recorded (a number with none, or one that
opted out, is a 409 and nothing is sent); pass an `idempotency_key` with it.

## CLI

A sample; `unitpost sms --help` lists them all, and [cli.md](cli.md) has the shared
rules on output, exit codes and confirmation:

```bash
unitpost sms send --to +14155550123 --body "Your code is 123456"
unitpost sms get sms_123
unitpost sms list --limit 20
unitpost sms list --participant +14155550123   # one conversation, both directions
unitpost sms brands                       # brand status + what is still missing
unitpost sms numbers                      # sending identities and their reach
unitpost sms consent get con_456          # a contact's consent record
unitpost sms consent record con_456 --action opt_in --source web_form --purpose marketing
unitpost sms consent request-opt-in con_456   # text "Reply YES" to confirm a recorded opt-in
```
