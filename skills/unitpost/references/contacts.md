# Contacts, custom fields, imports, segments

Read this before you import a list, change many contacts, add or rename a
custom field, or build a segment.

Contents: [Find](#find-people) · [Change one](#change-one-contact) ·
[What a contact needs](#what-a-contact-needs) ·
[Custom fields](#custom-fields) · [Import](#import-a-list) ·
[Segments](#segments) · [Edit many](#edit-many-contacts) ·
[Check addresses](#check-addresses) ·
[Delete](#delete)

## Find people

`contacts_list` takes `q` (part of an email, a name or a phone
number, or a whole `external_id`), `status` and `segment_id`;
don't page the whole list. To look one person up, pass `email` (the exact
address) or call `contacts_get` with the address. An empty answer means no such
contact: never fall back to the first row of an unfiltered list.

## Change one contact

`contacts_update` with `custom_fields` replaces the contact's whole map. Read the
contact first and send every key to keep.

Subscribe someone again (`unsubscribed: false`) only when they asked for it. When
they unsubscribed themselves or reported spam it is a `409` and nothing is written.
Tell the user, don't work around it. After an unsubscribe the person can subscribe
again from the page behind their unsubscribe link; that doesn't lift a spam report.
An opt-out set through the API or the dashboard is undone by `unsubscribed: false`.

## What a contact needs

One list serves every channel. A contact has at least one address to send to: an `email` or a
`phone` (with its country code).

- Never add somebody by an id alone: it is refused, because nothing could be sent to them.
- A contact without an email can get one with `contacts_update`. An email it has is never changed.
- Removing the only address is refused (without `Unitpost-Strict: true` the number just stays, with a
  warning). Ask whether to add another one or delete the contact.
- A phone number is not consent to text it: ask how they agreed before you record consent.
- Any contact can be in any segment. Before a campaign, read its check: it says how many people
  have no address for that channel. `segments_get_preview` counts each channel
  (`reachable_counts`). `reachable: "sms"` on `contacts_list` and `segments_list_members` lists
  one channel's people, `no_address` the ones nothing can be sent to; in a segment's rules it is
  `{ "reachable": "sms" }`.

## Their own id for a person (`external_id`)

`external_id` is the user's own id for a contact, such as the user id in their app: one per
contact, unique in the workspace. It finds a person as an email does, so it is not a custom field.

- Save it with `contacts_create` or `contacts_update` (`null` removes it). One another contact
  has is a `409` naming who. Find a contact with `contacts_list` and `external_id`.
- Their backend can then send only `external_id` on `POST /api/v1/events`. Until it is saved, send
  `email` too: the first event with both saves it. Read `warnings` in the answer.
- Use it in templates as `{{ external_id }}`, in segment rules and in conditions as the
  field `external_id`. Contact webhooks carry it as `external_id`.
- Never make one up, and never copy another system's id into it without asking.

## Custom fields

**Read the type first.** `contact_fields_list` returns each field's `type`:
`text`, `number`, `boolean` or `date`. The type decides how a segment filter and
a template condition must be written.

| Type | Segment filter | Template condition |
|---|---|---|
| Yes/No (`boolean`) | `eq` / `neq` with `true` / `false` | `vip == true`; "has any value": `vip != nil` |
| `number` | `eq`, `neq`, `gt`, `gte`, `lt`, `lte` with a number (`90`, not `"90"`) | `score > 90`; "has a value": `score != blank` |
| `date` | the same with a full date (`2026-01-31`) or a UTC time (`2026-01-31T10:00:00Z`); `within_last_days`, `within_next_days`, `before_now`, `after_now`; `starts_with "2026-01"` matches a month | `renews_on != blank` |
| `text` | the same as text, plus `contains`, `starts_with` | `plan == "pro"`; "has a value": `plan != blank` |

A segment that uses `within_last_days` or another relative date works for a campaign.
An automation refuses it: put the date condition in the automation instead.

A list in template data is checked with `items != blank`. `!= blank` on a Yes/No
field is false for a No, so it hides the block from everyone who answered No.

- **A value is stored as its field's type**: `"yes"` becomes `true`, `"42"`
  becomes `42`. In an email a Yes/No prints as `true` or `false`; use a
  condition to print words.
- **Default.** A field's `default_value` is used for any contact that has none,
  in emails and in segments. It is never written onto contacts, so changing it
  takes effect everywhere at once. `is_set` / `is_not_set` look at the contact's
  own value.
- **A filter that can't match is a `422`** (`score gt 90` on a Text field).
  Changing the type with `contact_fields_update` converts no stored value, so
  bring those values in again.
- **Where a field is used.** `contact_fields_get` with `expand: "used_in"` lists
  the email and SMS templates, unsent campaigns and automations that read it.
- **Rename** (`contact_fields_rename`) moves every contact's value and updates
  dynamic segments. Email templates that read `{{ contact.key }}` change only with
  `rewrite_references: true`. A bare `{{ key }}`, SMS templates, campaigns and
  automation drafts are left: the answer lists them in `rewritten.not_updated`,
  so fix those by hand. It is a `409 resource_in_use` while a live automation uses
  the key.
- **Delete** (`contact_fields_delete`) removes the value from every contact. It is
  a `409` while a dynamic segment or a live automation uses the field, or while a
  scheduled, sending or paused campaign or a waiting email can't send without it.
  The error names them: change or cancel those first. A template that still reads
  the field then has no value, and its sends are refused.
- On many contacts, a rename or a delete runs as a job: `202`, then `jobs_get`.

## Import a list

`contact_imports_create` takes up to 50,000 rows by default. A larger file fails
with `import_too_many_rows` and imports nothing: split it.

1. **Ask about consent before you send it.** Ask the person in plain words
   whether these people agreed to get email. Only if they confirm, send
   `no_status: "subscribed"` with `consent_statement` (the statement word for
   word, as the field's description gives it). Otherwise send
   `no_status: "not_subscribed"`. Never decide it for them. The statement is
   kept on each new contact as an audit record. Without `no_status`, a row with
   no status imports subscribed.
2. **Check a big list first** with `validate_only: true`. It counts new,
   existing, repeated, failing (the first 100 with reasons) and no-status rows,
   and writes nothing. Of a person's repeated rows the last one counts, but an
   opt-out in any of them does too.
3. **Say how existing contacts are treated** with `mode`:

| `mode` | New address | Address already here |
|---|---|---|
| none | created | left unchanged, counted in `skipped` |
| `"upsert"` (same as `update_existing: true`) | created | updated |
| `"update_only"` | not created | updated |

- An update takes the names the row carries and merges `custom_fields` key by
  key; keys the row leaves out keep their values. A blank keeps the stored value
  unless the body sets `empty_values: "clear"` (only with `upsert` or
  `update_only`, else `422`): ask the user before clearing.
- `subscribed` or `unsubscribed` on a row takes yes/no words (`true`/`false`,
  `yes`/`no`, `y`/`n`, `1`/`0`, `subscribed`/`unsubscribed`,
  `opted in`/`opted out`, `on`/`off`). The two disagreeing on one row is a `422`.
- An import never undoes an opt-out. It subscribes somebody already here only
  when it gives them their first email and the row (`subscribed`) or `no_status`
  says so. A row's opt-out unsubscribes an existing contact in every `mode`.
- `tags` (up to 10), `segment_id` (a static segment) and `topic_ids` apply to
  every contact it creates or updates; a contact's own topic opt-out is kept.
- **The whole list in one segment:** `new_segment_name` (or `segment_id`) with
  `add_existing_to_segment: true`. People already here join it too, and nothing
  else about them changes; without it only the new ones join. The segment is
  created with its first member, so a refused import leaves none. A name in use
  is a `409`, and so is one another import is about to create: wait for that
  import, don't send it again. Wait until the import's `status` is `completed`, read its
  `segment_id`, `segment_added` and `segment_already_in`, then send a campaign
  to that segment: one sent earlier misses the rest of the list. A list split over
  several imports: pass the first one's `segment_id` in the next ones. A dynamic
  segment can't be filled (`422`): its rules decide who is in it.
- An import starts no automation. `trigger_automations: true` sends
  `segment.joined` for each contact that joins the segment, so automations that
  start on it may message all of them: ask the user first. A file that would
  start more than 10,000 people by default (`backfill_too_large`), or more than
  the automation has room for (`backfill_over_live_runs`) or the period has runs
  left (`backfill_over_runs`), fails and imports nothing.
- A row needs an `email` or a `phone`. It is matched by its email, or by its phone when it has no email. A phone never replaces a number the contact has, and is not consent to text it.
- `external_id` finds only a contact that has no email yet, in an import that updates: it gets the row's. A row's `external_id` is saved on the contact the import creates or updates, and an update replaces the one it had. One that another contact has, or an earlier row brought, stays there: the row is imported without it, and `notes` says so. A blank one removes nothing. A row with only a phone and an `external_id` fails when that number's contact has another id, or an email and no id: people share numbers, so it may be somebody else. Add their email to the row if it is them.
- `custom_field_types` (`{ "score": "number" }`; up to 100 keys) creates a new
  field with that type before any row is written. Without it a new key is stored
  untyped. A key that is already a field of another type is a `422`.
- `contact_imports_retry` re-runs a `failed` import from its saved rows (a
  segment import's retry also needs `segments:write`; once that segment was
  deleted or archived nobody joins one, and `warning` says so: tell the user).
  `contact_imports_list` with `status: "pending,processing"` lists the running
  ones.

A CSV file on disk is uploaded, not read into rows:
`contact_imports_upload_create` with `columns` (each header → `email`,
`phone`, `external_id`, `first_name`, `last_name`, `unsubscribed`, `subscribed`, `custom_field`, `tags` or
`ignore`; the same `no_status`, `consent_statement` and `topic_ids`), then
POST the file to the returned `upload.url` as `multipart/form-data` (every
`upload.fields` entry first, the file last as `file`; up to 256 MB, gzip it
and send `compression: "gzip"` for more rows), then `contact_imports_start`
and read progress with `contact_imports_get`. From a shell,
`unitpost contacts imports create --file x.csv` does all three
(`--custom-field-types score=number` types a column and imports it;
`--validate-only` checks the rows instead, sending them in the body). The upload
target is a 15-minute write credential: use it, don't paste it into the chat.

The dashboard offers the same as a prompt: Contacts → Import → "Import with your
AI agent". Guide: [Importing contacts](https://www.unitpost.com/guides/contacts#ct-import).

## Segments

`segments_create` makes a `static` segment (you add members) or a `dynamic` one
(a `filter` picks them, and it stays current). A segment has no size limit.

A filter is `{ "match": "all" | "any", "conditions": [ … ] }`, at most 25
conditions and 3 levels. A condition is one of:

- a field: `{ "field": "plan", "operator": "eq", "value": "pro" }`. `field` is
  `email`, `first_name`, `last_name` or a custom field key;
- another segment: `{ "segment": "seg_…", "member": true }`. `false` (not in it)
  works for static segments only;
- the email address: `{ "address": "provider", "values": ["outlook_consumer", "microsoft_365"], "match": "none" }`
  is everyone who reads their mail anywhere else. `check` and `problem` take `values` too, and
  `{ "address": "left_out" }` is whoever the workspace's leave-out rules hold back. `none` also
  keeps contacts nothing is known about. For "stop mailing Outlook for a while", use a leave-out
  rule with an end instead of a segment:
  [deliverability.md](deliverability.md#whom-marketing-leaves-out);
- opens and clicks, purchases, shopping stats. `segments_create` has each form.

Look up segment ids with `segments_list` first. Guide:
[Segments](https://www.unitpost.com/guides/segments).

## Edit many contacts

<!-- generated:bulk-edits (packages/contracts contact-bulk-edit.ts via tools/sdk-codegen; do not edit) -->
- To give many contacts the same custom-field value (a backfill after adding a field), call `contacts_set_field` (`POST /api/v1/contacts/set-field`) once with the list (`contact_ids` or `emails`, up to 1,000) or the segment (`segment_id`, any size). Do not loop `contacts_update` over the contacts: it replaces each contact's whole `custom_fields` map and spends one request per contact.
- Pass `only_empty: true` when the user wants values contacts already have kept; a contact that only shows the field's default counts as empty and is filled. `value: null` clears the field on every listed contact: confirm that with the user first.
- To put many contacts in a static segment, call `segments_add_member` (`POST /api/v1/segments/{id}/contacts`) with `contact_ids` or `emails`, up to 1,000 a call, not one call per contact.
- To delete many contacts, call `contacts_bulk_delete` (`POST /api/v1/contacts/bulk-delete`) with `contact_ids` or `emails`, up to 1,000 a call, not `contacts_delete` once per contact. A delete can't be undone: confirm the list with the user first, and when they only want to stop mailing people, add suppressions instead. The answer lists `deleted`, `not_found` and `failed`; a contact in `not_found` is already gone, so a retry is safe, and one in `failed` is still there: send it again.
- Set field, a list added to a segment, a contacts bulk delete and a suppressions bulk delete share a limit of 30 calls a minute per workspace by default. A 429 changed nothing: wait `Retry-After` and send the same call again.
- To lift many suppressions, call `suppressions_bulk_delete` (`POST /api/v1/suppressions/bulk-delete`) with `suppression_ids` or `emails`, up to 100 a call, not `suppressions_delete` once per address. Mail to every address it removes resumes: confirm the list with the user first, and never lift a bounce or an opt-out to mail that person again (the Acceptable Use Policy forbids it). Addresses in `failed` stay suppressed (a spam complaint or a Unitpost-wide block) whatever you send.
- When an import fills a new custom field the user will filter on as a number, a date or yes/no, pass `custom_field_types` on the import (`{ "score": "number" }`) so the field is created with that type and its values are stored typed. Without it the values stay text, and a segment condition like `score gt 90` on a Text field is refused with a 422.
- Set field runs as a job: read it with `jobs_get` until it is `COMPLETED` before telling the user every contact has the value. Each contact it changes fires `contact.updated`, and each contact a segment add puts in fires `segment.joined`; a live automation on either trigger can enroll them and send, so tell the user before a large edit if they run automations.
<!-- /generated:bulk-edits -->

## Check addresses

Is an address real? `contacts_check_email` reads one address, contact or not:
the free checks, and with `deep_check: true` their mail server is asked too.
`email_check.recommendation` is the word to act on: `send`, `caution` or `skip`.
It says nothing about consent.

**A deep check costs money. Get a yes from the person first**, for one address and
for a list. Only a clear answer is charged; no clear answer is free. The answer's
`charged` says what it cost.

A list is two calls, so the price comes before the money:

1. `contact_checks_create` with who (`contact_ids`, `emails`, a filter such as
   `segment_id`, or `all: true`). It counts and prices them for free.
2. Tell the person `estimate.to_check`, `estimate.max_amount` with its currency, and
   who can't be checked: `estimate.not_supported` counts people at providers that
   don't say whether a mailbox exists (some don't, for example Yahoo and
   Outlook.com), by name. They are never asked or charged. Then ask.
3. Only after a yes, `contact_checks_start`. It never costs more than the estimate.
   `contact_checks_get` reads progress and results; `contact_checks_cancel` stops it.

- **Never write "invalid" for a check that couldn't tell.** `unknown` is no clear
  answer: keep the person. `accepted` means their server takes the address but doesn't
  say whether the mailbox exists. `basic` with `coverage: "none"` means the provider
  can't be asked at all; its `recommendation` is still `send`.
- **Nothing is waited for on a contact write.** `contacts_create`, `contacts_update`
  and `contact_imports_create` take `deep_check` too. The contact is saved either
  way; `email_check.not_run` says why a check didn't run.
- A `202`, or `pending`, means the answer isn't in yet: read the contact later, or use
  the `contact.email_checked` webhook. Asking again meanwhile costs nothing more.
- An answer is held for 7 days: asking again until `fresh_until` is free.
- Refused with `insufficient_balance`, `spending_limit_reached` or `plan_required`? Say
  so and stop. Never raise a limit to get past it.

Guide: [Deliverability Deep Check](https://www.unitpost.com/guides/deliverability-deep-check).

## Delete

`contacts_delete` is permanent: the contact leaves every segment and the audience
of any unfinished campaign. Tell the user before you call it. To only stop
mailing someone, use `suppressions_create`. Opt-outs stay with the address: a
person added again is still unsubscribed and out of the topics they left, even
with `unsubscribed: false`.
