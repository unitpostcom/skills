# SMS setup: brands, numbers, buying, review

Read this to get a workspace ready to text: register a brand, buy a number, add a
Sender ID, fix what a carrier sent back, or give a number up. Sending is in
[sms.md](sms.md).

Contents: [What to do first](#what-to-do-first) · [Files](#files-and-documents) ·
[Buying](#buying-carrier-resources) · [Spend cap](#the-spend-cap) ·
[Account review](#the-sms-account-review) · [Send-backs](#carrier-send-backs) ·
[Giving things up](#giving-things-up)

Guides: [Start with SMS](https://www.unitpost.com/docs/sms/start) ·
[Brands](https://www.unitpost.com/guides/sms-brands) ·
[Senders](https://www.unitpost.com/guides/sms-senders).

## What to do first

1. `sms_readiness` for the country says what is missing and who moves it.
2. `sms_brands_list` returns each brand's `status` and a `missing` list. A brand is a
   legal entity, a website and a contact email on that domain. Creating and editing one
   is free (`sms_brands_create`, `sms_brands_update`); a 409 `brand_locked` names the
   fields carriers hold.
3. A messaging program (`sms_messaging_programs_*`) holds the purpose, opt-in and reply
   copy a registration reuses. `sms_registrations_list` reads the carrier registrations.
4. Registration, vetting and numbers cost money: [quote, then
   confirm](#buying-carrier-resources).
5. Test with `sms_templates_test_send`: ONE text of a template to `+14254147755`
   (delivers), `+14254147167` (fails) or a verified number from
   `sms_test_destinations_list`. It is billed like any text.

Adding a test number and the New number wizard are in the dashboard only: tell the user
where (SMS, Phone numbers) instead of looking for a way around it. You can also read
consent setups and recurring charges, remove a test number, and read what uses an SMS
template (`sms_templates_usage`).

## Files and documents

A file the user gives you goes in with `files_create` first:

| `purpose` | For | Takes |
|---|---|---|
| `sms_opt_in_evidence` | An opt-in screenshot | PNG up to 400 KB |
| `sms_document` | Company papers | PDF, PNG or JPEG up to 3 MB |

From a public https `url`, or, for a LOCAL file, an upload session: call `files_create`
with `content_type` and `size_bytes` (no `url`, no `data`), then PUT the one file the
user named (never a dotfile or a config file) to the
`https://` presigned `upload.url`: `curl --proto =https -T ./<file> -H "Content-Type: <type>" "<upload.url>"` (the URL is a credential: don't show it).
Never put a file's base64 in a tool call unless it is a few KB. Then pass the file's id:
`sms_brand_documents_create` (`kind` + `file_id`; the documents Sender ID countries ask
for), `opt_in_evidence_file_id` on a `toll_free_number` quote,
`opt_in_screenshot_file_id` on a `ten_dlc_campaign` quote. Files expire after 24 hours;
what used one keeps its copy.

## Buying carrier resources

You can buy: registering a brand with US carriers or resubmitting one they sent back,
vetting a brand, a 10DLC campaign from a messaging program with its number, the number
of an approved campaign, a toll-free number (`toll_free_number` with
`messaging_program_id` and `opt_in_evidence_file_id`), a Canadian local number. It is two
calls, and the user approves the price in between:

1. `sms_quotes_create` (`POST /sms/quotes`, `sms:manage`) prices it and charges nothing.
   It returns `due_now_cents` (taken from the plan's allowance at the confirm),
   `monthly_cents` (from when the number leases or carriers approve the campaign), the
   line items, `expires_at` (10 minutes) and a single-use `confirm_token`.
2. Show the user what is bought and both prices, in dollars, and ask. Only after a clear
   yes, call `sms_quotes_confirm` (`POST /sms/quotes/{id}/confirm`) with the
   `confirm_token` and an `idempotency_key`; reuse the same key if you retry, so it can't
   buy twice. Never confirm a quote the user hasn't seen.

The confirm needs `sms:purchase`, which no key preset includes. Every API purchase emails
the workspace owner and shows in the activity log under the key's name.

| Answer | What it means | Do |
|---|---|---|
| 409 `price_changed`, `quote_stale` | The price or what it buys changed (a brand or program edited) | Quote again and show the new price |
| 409 `quote_already_used`, `quote_expired` | The quote is spent | Quote again |
| 409 `conflict` | An order for the same purchase is still in flight | Wait; it names the order |
| `502` | The carrier didn't answer, so the outcome is unknown | The quote reads `pending` until it settles to `ordered` or `failed`: read it later (`sms_quotes_get`). Never confirm it again or quote the same purchase meanwhile |
| A carrier rejection | Nothing was charged | See [send-backs](#carrier-send-backs) |

## The spend cap

Purchases by API count against the workspace's monthly cap for SMS purchases. Read the
cap and what's left this month with `spend_caps_get`. A workspace that pays for its own
paid plan usually starts with a $75 cap (not when a key or app of it already held
`sms:purchase`; one its organization pays for follows the organization Owner's rules).
With no cap set every API purchase is refused (403 `api_spend_cap_not_set`); one past it
is 403 `api_spend_cap_exceeded`.

Never set or raise a spend cap to get past either: tell the user the cap and what's left,
and that the workspace owner can raise it (Settings → Billing → SMS purchases by API, or
`spend_caps_update` with a key the owner gave `spend_caps:write`). Call
`spend_caps_update` only when the user asks, with the amount they name. Never ask them for
a card or try another way.

## The SMS account review

Unitpost reviews every new SMS account before its first carrier order, usually within one
business day. `usage_get` → `sms_review` reads `access` (`not_requested`, `pending`,
`approved`, `rejected`), `rejection_reason`, `new_senders_held` and `send_cap`.
[How it works](https://www.unitpost.com/docs/sms/start#sms-start-review).

- **Until it's approved**, every carrier order but a first 10DLC brand registration
  answers 409 `sms_review_pending` and charges nothing (vetting, 10DLC campaigns and
  numbers, toll-free and Canadian numbers, Sender IDs, the free resubmits). The first
  `ten_dlc_brand_registration` is charged at the confirm and held: its quote and the brand
  read `pending` until the approval, then it goes to carriers (or the fee comes back if
  the account is declined).
- **While it's in review, brands and their documents, messaging programs, templates,
  topics, contacts, consent, test texts and sends from existing senders all work.** Tell the
  user, keep building those, and don't retry, re-quote or confirm in a loop.
- **403 `account_under_review`** is either a declined account (`details[].code`
  `sms_access_rejected`; senders it has keep working) or one that can't add senders
  (`account_review_hold`). Only support changes either.
- **429 `quota_exceeded` with `details[].code` `risk_throttled`** is the review's daily
  send cap, not a plan limit: it resets at 00:00 UTC, and a send is never split to get
  past it. A new SMS account's texts are capped per day until its first ones are
  reviewed; after a clean review the cap is 1,000 a day for 2 days, then 5,000 a day
  until day 7, then none. Upgrading doesn't raise it; support can end it early. On that
  ramp (`send_cap.reason` `new_account_ramp`), tell the user how many texts fit today
  and send the rest the next UTC day, or have them ask support.

## Carrier send-backs

When carriers send something back, its `feedback` says what. Fix it on the brand
(`sms_brands_update`) or the messaging program (`sms_messaging_programs_update`), then
resubmit, free:

- a 10DLC campaign with `sms_registrations_resubmit`;
- a toll-free number with `sms_numbers_resubmit` (new evidence as a file when the
  evidence was flagged);
- a 10DLC brand with a new `ten_dlc_brand_registration` quote;
- a failed number whose fee is already committed with `sms_registrations_request_number`.

A refusal on a quote confirm, a resubmit or a number retry names each value to fix in
`error.details[].field`: a brand value as `brand.<field>` (`brand.tax_id`), a toll-free
number's program value as `messaging_program.<field>`, a 10DLC campaign's by the program's
own name (`sample_messages`). Match on `code` and `field`; `message` is for people.

## Giving things up

None of these can be undone, so ask the user first and name what goes.

- `sms_numbers_release` releases a number or one country of a Sender ID: it stops sending
  at once and its monthly fee ends. A 409 `sender_release_blocked` counts
  the campaigns, waiting texts and automatic sends that need it: cancel or move them, or
  release with `force: true` once the user agrees that those sends fail and that people
  only it reaches are skipped (`warning` counts them). An automation that names the number
  (`resource_in_use`) has to be moved off it first; `force` doesn't change that.
- `sms_registrations_remove` takes down a 10DLC setup that has no number (releasing a
  10DLC number takes its setup with it).
- `sms_registrations_replace` archives an approved brand registration so the brand can be
  corrected (`sms_brands_update`) and registered again (a `ten_dlc_brand_registration`
  quote); its 409 lists the numbers and setups to release and remove first.
- A release takes a few minutes at the carrier: until then a replace or remove answers 409
  `sms_release_pending`; retry later. Read the result with `sms_numbers_get` or
  `sms_registrations_get`.
