# Email campaigns

Read this before you create, check, send, pause or report on an email campaign.
SMS campaigns are in [sms.md](sms.md).

Contents: [Audience](#1-audience) · [Draft](#2-draft) · [Check](#3-check) ·
[Send](#4-send) · [Manage](#5-manage-a-campaign) · [Results](#6-results) ·
[Risky sends](#warn-before-a-risky-send)

## 1. Audience

Send to a segment. Import a list the user has straight into a new one
([contacts.md](contacts.md#import-a-list)): `new_segment_name` with
`add_existing_to_segment: true`, so people already here are in it too. Once the
import's `status` is `completed`, its `segment_id` is the campaign's: one sent
earlier misses the rest of the list. An import takes up to 50,000 contacts and a segment has no size
limit, so a 20,000-address newsletter is one import and one campaign. Never send it
as several inline campaigns or a loop of sends.

A one-off list of at most 5,000 addresses can go inline as `recipients` instead.
More is a `422`. New addresses become subscribed contacts.

## 2. Draft

`email_campaigns_create` with `name`, `subject`, `from`, a published
`template_id` and the `segment_id`. A draft sends nothing. Campaigns have no `html`
field.

Pick the sender yourself whenever the workspace has a verified domain, in this order: (1) the address the person named; (2) else the saved sender on a verified domain that the workspace already uses for this kind of email (the From of its recent campaigns for marketing, of its recent sends for transactional); (3) else `Workspace or brand name <hello@the-verified-domain>`. Never an address on a domain that isn't verified: when the person named one there, leave the sender out and say that domain still needs verifying, rather than swapping in another address; with no verified domain at all, leave it out and say what to set up. When you picked it, say so in your hand-off as its own line: "Heads up: this sends from {sender}. Change it if that's wrong." When you draft a campaign, give every field a value or your best visible guess, never a blank for the person to find: the sender (as above); the subject the person gave, else the template's own, else one written from its content; preview text only when the person gave one or the template has none (otherwise the template's shows); the segment they named, found by its name; for a marketing campaign, the one topic that clearly fits what it is about (with several or none, leave it out and say so). Tracking and link tagging follow the sending domain's settings: leave them out unless asked. Say each value you picked in its own "Heads up:" line, and ask what you can't pick (what the campaign is for, which template when none fits) in one question. A draft sends nothing: sending stays the person's call.

The reads for it: `email_domains_list` (which domains are verified), the `from` of
recent campaigns (`email_campaigns_list`) and `email_senders_list` (saved senders;
it needs the `domains` toolset).

| Optional field | What it does |
|---|---|
| `topic_id` | From `email_topics_list`. Without one, an unsubscribe opts the contact out of all marketing email. |
| `scheduled_at` | Saves a send time, up to 90 days ahead. ISO 8601 with `Z` or an offset; a time without a zone is a `422`. Convert the user's local time yourself and say the exact time and zone back to them. |
| `open_tracking`, `click_tracking` | Leave out or `null` to follow the sending domain. |
| `link_tagging` | UTM parameters on tracked links to the workspace's own sites. Leave out or `null` to follow the sending domain. |

A refusal names the field in `error.details[].field` (`template_id`,
`segment_id`, `topic_id`, `from`, `scheduled_at`, `recipients`).

## 3. Check

`email_campaigns_validate`, always. It changes nothing and returns `sendable`
(who gets it), `blockers`, `warnings[]`, `can_send` and `variable_coverage[]`. Fix
what it reports with `email_campaigns_update` (draft only; it takes every field
above, and a value equal to the draft's is no edit), then validate again until
`can_send` is true.

| It says | Do this |
|---|---|
| `variable_coverage[]` names a variable | Send is refused until every recipient has a value. Set a default in `variable_fallbacks` (it fills only the `missing_count` blanks, never a contact's own value; it counts in conditions too, so with a default `{% if contact.plan != blank %}` is true for everyone), or leave those contacts out with `excluded_contact_ids` (up to 10,000; more is a `422` that saved nothing, so narrow the segment instead). With `missing_for_all: true` only a default helps. |
| `TEMPLATE_RENDER_FAILS` ("Some recipients won't get this email") | Their value is there but of the wrong kind (`{{ contact.ltv \| money }}` where `ltv` holds text). The send goes ahead without them. Fix the value on the contact, or the template. [Guide](https://www.unitpost.com/docs/deliverability#deliverability-template-errors) |
| `SEGMENT_STILL_FILLING` | An import, or a bulk add made in the dashboard, is still adding people to the segment. Whoever isn't in it when the campaign starts misses it. Wait until the import's `status` is `completed` and validate again (the API doesn't list a dashboard bulk add: validate again until the warning is gone), or tell the user who would miss it. |
| `LIST_QUALITY` | Part of the audience has an address with a likely typo or a temporary inbox (`message` says how many), and bounces from them hurt the sender's reputation. Give the user `fix_url`: there they fix, remove or keep each address, or leave such addresses out of marketing. |
| `TEMPLATE_HAS_CHANGES` | Someone edited the template in the dashboard and hasn't pressed **Update** there. The campaign sends the version before those edits. Ask the user which one they mean; the API can't make them live. |
| `NO_TOPIC` | Suggest a `topic_id`. |
| `SCHEDULE_PASSED` | The saved time has passed, so Send would send now. |

**Show the user `sendable`, every blocker and warning, and the send time, and get
their OK.**

## 4. Send

`email_campaigns_send` with an **explicit** `body.scheduled_at`: a future time
schedules it, `null` sends now. Over MCP it is required; to keep the draft's saved
time, pass that time. A time in the past, or over 90 days ahead, is a `422`.

- Over REST, the SDKs and the CLI, `{}` uses the saved time if it is still ahead,
  and otherwise sends immediately. Right after an Unschedule it is a `409`
  `send_time_required`.
- A misnamed time key (`scheduledAt`, `send_at`) is a `422`. Over MCP, a
  `scheduled_at` beside `body` instead of inside it is refused. Nothing is sent.
- A blocked send is a `409` with each reason in `error.details[]` (`code` says
  why).
- On a large audience, a `409` with code `preflight_pending` and
  `Retry-After: 15` means the check is still running and nothing was sent. Send
  the same call again after the wait.

**Over several days.** For a list too big for one day, or when the user asks to
spread it, `pace` in the same `body` sends it in parts, at most 60, the most active
readers first ([how](sending.md)):

```json
{ "scheduled_at": null, "pace": { "mode": "fixed", "per_day": 5000, "time_zone": "Europe/Berlin" } }
```

- `{ "mode": "safe" }` sizes each part by what the domain can safely send that day.
- `{ "mode": "custom", "parts": [{ "recipients": 500 }, { "starts_at": "2027-01-11T09:00:00Z" }] }`
  is for days the user picks. Take the days and numbers from the user, never invent
  them. A first part without `starts_at` goes with the campaign, and one that has it is
  the send's time (`scheduled_at` is then that time or `null`); a last one without
  `recipients` takes everybody left.
- A template that reads the date is checked for the first part's day only.

First call `email_campaigns_validate` with the same `pace`, and tell the user the
days it takes: `plan` in its answer. A `422` names what would fit; nothing was sent.
"Sending in parts isn't available for this workspace" is a `422` that sent nothing
too (parts are off there): tell the user, and offer the most active readers as a segment of their own first.

Then read the answer: `status` is `scheduled` with the `scheduled_at` you meant,
or `sending`. `projected_recipients` is the audience counted; `total_recipients`
stays 0 until it starts.

## 5. Manage a campaign

- **Edit or move a scheduled campaign.** `email_campaigns_reschedule` moves its
  time. To edit it, `email_campaigns_unschedule` makes it a draft again (same id),
  then send it again with the time. Don't cancel it for that: a canceled campaign
  can't be sent or edited again.
- **Pause and resume.** One paused before it started keeps its `scheduled_at`:
  resumed before that time it waits for it, resumed after it, it sends at once. For
  a new time, unschedule it and send it with that time instead of resuming.
  `email_campaigns_resume` sends to the remaining
  recipients: confirm with the user. After an automatic quality pause, first check
  the list is opted-in and cleaned. A repeat pause answers `409 review_required`:
  ask for that review with `email_campaigns_request_review`.
  A pause never ends by itself, also not when its cause is gone (paid, domain
  verified again): `pause_reason` and `error` say what to fix, then resume.
  `segment_unavailable`: the segment names something deleted (a tag, a store's
  data) and nobody was picked yet. Fix it with `segments_update` first, or resume
  answers `409 SEGMENT_UNAVAILABLE`. A
  campaign that waits on a slow provider or on us stays `sending` and goes on alone.
- **"Why is it slow?"** `delays` on `email_campaigns_get` and `email_campaigns_stats`
  lists the mail providers that asked us to slow down: `slower` or `waiting`, how many
  `recipients` wait there, and `next_try_at`. Everyone else gets it at full speed. Tell
  the user it goes on by itself. Don't cancel, duplicate or send again for it. After 24
  hours without an answer we stop trying there: those people are in `failed_count`, and
  a follow-up campaign reaches them.
- **Follow or change the parts.** Between parts `status` stays `sending` and `hold`
  says when the next one starts. `email_campaigns_list_parts` lists them, each with
  its own opens, clicks, unsubscribes and bounces (`stats`).
  `email_campaigns_change_pace` changes the ones that still wait, while the
  campaign waits for its next part or is paused. If a part goes out too fast, pause
  first: the rest of that part then follows the new pace too. With `"mode": "all"` it sends to
  everybody who still waits, now: confirm the number of people with the user first.
  Nobody who got the campaign gets it again. Where parts are off for the workspace, a
  change of pace or template is a `422` and nothing changed: tell the user, don't retry.
- **Change the template on the way** (campaigns in parts only).
  `email_campaigns_change_template` gives everybody who still waits another template,
  subject or preview text, while the campaign waits for its next part or is paused;
  pause one that is sending first. Tell the user that
  people who already got it keep the old email, and how many get the new template. The
  template of a started campaign can't be edited: copy it
  (`email_templates_duplicate`), fix and publish the copy, and pass its id.
  `email_campaigns_list_templates` says which part used which, with the
  results of each.
- **Send to people who joined since.** The list is fixed when the campaign starts.
  `email_campaigns_get_follow_up` says how many joined since (`joined_since`), and
  once the campaign is sent or canceled `email_campaigns_create_follow_up` makes a
  draft that skips everyone it reached. Then validate and send it like any other. Do
  not duplicate the campaign for this: a copy mails everybody again.
- `email_campaigns_list_templates` and the two follow-up tools need the `campaigns`
  toolset.
- **Move the time.** `email_campaigns_reschedule`, on a `scheduled` campaign only. The
  new time is kept even when something is wrong: tell the user every `blockers` and
  `warnings` message it returns.
- **Change a scheduled campaign.** `email_campaigns_unschedule` makes it a draft
  again (same id, saved time cleared). Edit it, then send it with an explicit time.
- **Run it again.** `email_campaigns_duplicate` makes a new draft; an
  `idempotency_key` makes a retry return the same copy. A copy goes to the whole
  segment, people the first run reached included: make a follow-up instead, or
  confirm with the user. A campaign that already
  started can't be unscheduled.
- **Stop it.** `email_campaigns_cancel` ends it for everybody who still waits, all
  parts included, and can't be undone. One part alone can't be canceled: pause, or
  give the waiting parts new days with `email_campaigns_change_pace`.

## 6. Results

- `email_campaigns_stats` reads one campaign; `email_campaigns_list_stats`
  compares several (`ids`, up to 100; more is a `422`).
- A rate is `null` until there is something to measure, and open and click rates
  are `null` when that tracking was off. Say so; never report 0%.
- Opens and clicks count people. Suspected mail security scanners (Microsoft Defender Safe
  Links and the like) open an email and follow its links on arrival; they are in `scanners`,
  with their own rates. It is a judgment by behavior: at most a few percent of people's opens
  and clicks land there. When someone who moved here asks why their open rate fell, give them
  that share: a tool that counts scanners shows up to the two rates added together
  ([how it works](https://www.unitpost.com/docs/tracking#tracking-scanners)).
- `email_campaigns_list_recipients` shows who it reaches, member by member. It
  names contacts, so the key needs `contacts:read`.
- After an automatic quality pause, `email_campaigns_list_affected` lists the
  addresses that bounced or complained (already suppressed), and
  `email_campaigns_remove_affected` takes them out of a static segment for good:
  confirm with the user first.

## Warn before a risky send

Relay every `warnings[]` entry with its `guide_url` (`OVER_SAFE_AMOUNT`,
`DOMAIN_YOUNG` and `VOLUME_JUMP` are one point about size: say it once, with the
number from `OVER_SAFE_AMOUNT`). Also tell the
user, one line each, when your reads show any of these, and link the guide;
then let them decide:

- a From domain verified in the last few weeks or with no sending history, or a
  send far larger than any before it:
  https://www.unitpost.com/guides/deliverability-warmup
- the same segment mailed in the last day or two:
  https://www.unitpost.com/guides/deliverability-content#how-often
- a list imported recently or not mailed in months:
  https://www.unitpost.com/guides/deliverability-list
- no DMARC record on the From domain:
  https://www.unitpost.com/guides/deliverability-domain#dmarc

When you write a subject or body: no fake `Re:`/`Fwd:`, no ALL-CAPS words or
`!!!`, at most one emoji, always a `preview_text`, full links on the sender's
own domain (no URL shorteners), and real text rather than one image
(https://unitpost.com/blog/deliverability/email-copy-deliverability). After an
automatic quality pause, explain the bounce codes
(https://unitpost.com/blog/deliverability/email-bounce-codes-explained) and the
way back (https://unitpost.com/blog/deliverability/recover-sender-reputation).
