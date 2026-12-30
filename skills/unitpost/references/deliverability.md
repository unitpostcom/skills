# Deliverability: read the numbers and give advice

Read this when the user asks how their email is doing, why it goes to spam, why opens or
deliveries fell, how much they can send, or before a first big campaign.

Contents: [What nobody can see](#what-nobody-can-see) · [Read the numbers](#read-the-numbers) ·
[Judge them](#judge-them) · [What to advise first](#what-to-advise-first) ·
[A new domain or a bigger list](#a-new-domain-or-a-bigger-list) ·
[Never advise](#never-advise) · [Guides to link](#guides-to-link)

## What nobody can see

- `delivered` means the mail provider accepted the email. It can be in the spam folder, and no
  provider tells the sender. Never say "it's in the inbox" or "it went to spam". Say what you
  see and that it is a hint.
- Gmail doesn't tell senders who reported spam, so `complained` leaves Gmail out. Google shows the
  domain's owner a rate in its free Postmaster Tools. If `google` is null in
  `email_deliverability_providers_get` with `gmail`, suggest
  [connecting it](https://www.unitpost.com/guides/deliverability-postmaster): the owner adds us as a
  Reader at Google, which only they can do. When they say it is done, tell us with
  `email_deliverability_gmail_update` and `shared: true` (MCP toolset `sending`;
  `PUT /email/deliverability/gmail`; CLI `unitpost email deliverability gmail update`), or let them
  press **I've shared it** on the dashboard (Deliverability → Setup). The first numbers can take a
  day or two.
- Opens are counted from images. Suspected security scanners are kept apart, in `scanners` on a
  campaign's stats. iCloud's app can load images by itself. Trust a click more than an open.

## Read the numbers

Read before you advise. Start with `email_deliverability_get` (CLI
`unitpost email deliverability get`; in beta, so fields may be added). For one sending domain it
has the score and its parts, what to do first (`todos`), each mail provider, the last 30 days,
the safe amount for today and the warmup. `sending` says whether the workspace can send right now:
if `marketing` or `transactional` is `paused` or `under_review`, start with that, give the `reason`,
and say who can start it again (`resume`: `self_serve` is the user, in the dashboard under
Deliverability). `waiting_providers` are mail providers where a campaign sent now would wait.

Without it, or for another period, these four calls:

1. `email_domains_list`: the sending domains and their `status`. Take the `id` of the one asked about.
2. `email_stats` with `days: 30` and that `domain_id`. Then the 30 days before, with `from` and
   `to`, to compare.
3. `email_campaigns_list`, then `email_campaigns_list_stats` with the ids of the last campaigns
   (comma-separated). One bad campaign often explains the month.
4. `email_domains_diagnose` with the domain's `id`: missing or wrong records, each with its `fix`.

Then, only if a number is bad:

- **Bounces:** `email_list` with `status: "bounced"`, then `email_list_events` on a few of them.
  `diagnostic_code` is the mail server's own answer. Group what you see by the part after the `@`:
  one provider, or all of them?
- **A slow campaign:** `delays` in `email_campaigns_stats` names the providers it waits for.
- **A paused campaign:** `email_campaigns_get` has `pause_reason`; `email_campaigns_list_affected`
  has the addresses.
- **Who is blocked, and why:** `suppressions_list`. Whom marketing skips by a rule:
  `email_deliverability_leave_out_get`.
- **One provider:** `email_deliverability_providers_get` has its days and `requirements`: what it
  asks of a sender, and whether the domain has it.
- **Before a send:** `email_campaigns_validate`. Relay each of its `warnings` with its `guide_url`.
  `OVER_SAFE_AMOUNT` can come with `DOMAIN_YOUNG` or `VOLUME_JUMP`: they are one point about size, so
  say it once, with the number from `OVER_SAFE_AMOUNT`.

Rates are percentages: `0.1` is 0.1%, one in a thousand. Under about 1,000 delivered emails,
give counts too ("2 of 300"), because one person moves the rate a lot.

## Judge them

| Number | Good | Act on it |
|---|---|---|
| `bounced_permanent` over `sent` (addresses that don't exist) | under 1% | 2% or more |
| `complained` over `delivered` (spam reports) | under 0.1% | 0.1% or more; 0.3% is serious |
| `unsubscribed` over `delivered`, on campaigns | under 0.5% | 1% or more |
| Opens | close to their own usual | a sudden fall |

The spam lines are Google's; the others are Unitpost's rule of thumb. Compare with the
workspace's own past, not with an industry average.

Opens that fall everywhere point to the subject, the timing or the audience. Opens that fall at
one provider only can mean spam there: compare `open_rate` across `providers` in
`email_deliverability_get`.

## What to advise first

Give at most three things, the most urgent first, each with its guide. In this order:

1. **Sending is paused or a record is broken.** Fix that before anything else.
2. **A provider refuses or slows the mail.** Stop growing. Offer a
   [rule for that provider](#whom-marketing-leaves-out) that keeps only recent openers for two weeks.
3. **Many bounces.** Find the import or form those addresses came from and stop mailing it. Offer to
   leave out the [bad addresses](#whom-marketing-leaves-out).
4. **Many spam reports.** Fewer campaigns, only what people signed up for, a topic for each kind.
5. **No DMARC record.** Recommend adding one now, for any size of sender. `p=none` is enough.
6. **Quiet people.** A segment of people who received email in the last 90 days and opened and
   clicked none. Ask them once, then leave them out. It is their list: propose it, don't do it
   unasked.

`todos` holds the open ones first, then the ones the user hid (`hidden_until` is a day). Leave a
hidden one out of your advice: they chose not to see it now. `done_when` says what makes a to-do go
away, and hiding it fixes nothing, so offer that only when the user asks: PATCH
`/email/deliverability/todos` with its `code` and `provider` (MCP
`email_deliverability_todos_update`, toolset `sending`; CLI
`unitpost email deliverability todos update`). It comes back on its `hidden_until` day if it is
still there.

`free_checks_off` has no API call: a person turns the free address checks on in the dashboard, under
Settings → General. Until then the score stops at 80.

If nothing is wrong, say so in one line. Don't invent work.

## Whom marketing leaves out

`email_deliverability_leave_out_get` (`GET /email/deliverability/leave-out`) has the workspace's
rules: `undeliverable`, `typo`, `temporary`, `risky` and `shared` are switches, and `providers`
holds rules for one mail provider, each with an end. Marketing skips whoever a rule is about, in
campaigns and automations. They stay contacts, stay subscribed and still get transactional email.
Nothing is written on them, so a rule that is switched off or ends brings them back at once.
A campaign that has started doesn't go back to the people it skipped.

To change it, `email_deliverability_leave_out_update`
(`PATCH /email/deliverability/leave-out`, CLI `unitpost email deliverability leave-out update`):

1. Send the change with `dry_run: true`. It saves nothing and answers with the numbers and `warnings`.
2. Tell the user how many people it leaves out, in words, with any warning.
3. After a yes, send the same body without `dry_run`.

A `422` that says the free address checks are off: `typo`, `temporary` and `shared` go by those
checks. A person turns them on in the dashboard, under Settings → General.

"Only recent openers at Outlook.com for two weeks":

```json
{ "providers": [{ "provider": "outlook_consumer", "keep": "recent_openers", "until": "2027-01-07T00:00:00Z" }] }
```

- `outlook_consumer` is Outlook.com, Hotmail and Live. A company on Microsoft 365 is
  `microsoft_365`: other filters, so a rule of its own.
- `until: null` ends a rule now. A provider you don't name keeps its rule.
- A rule covers every campaign and automation. For one campaign only, use a segment.
- One contact is left out by mistake: `contacts_keep_address` with `keep: true`
  (`PUT /contacts/{id}/keep-address`, toolset `audience`). It doesn't beat a provider rule, an
  unsubscribe or a suppression. `left_out` on a contact says which rule holds it.

## A new domain or a bigger list

A campaign goes out all at once unless its send has `pace`, which spreads it over several days
where the workspace has that ([campaigns.md](campaigns.md)). Plan the sizes with the user before the first big one.

- `safe_amount.today` in `email_deliverability_get` is how many emails the domain can safely send
  today, and `warmup.steps` the next ones. It is advice: Unitpost sends more when asked to.
  For the free warmup, see [below](#offer-the-warmup-once).
- Without it: start with about 200 a day on a new domain, 1,000 on a new subdomain of a domain that
  already sends. After each good day, up to 1.5 times as many: from 200, about 11 sending days to 10,000 a day.
  That is under two weeks with mail every day, and ten weeks with one campaign a week.
- People who opened or clicked in the last 30 days go first. Leave out people quiet for 90 days.
- Moving from another service: the domain's reputation comes along. Bring unsubscribes and
  bounces first, then receipts, then campaigns at about a tenth of the biggest usual day.
- Receipts and sign-in codes need no warmup. A domain that sent only those is known for them, not
  for campaigns: its first big campaign goes out in parts too, and the safe amount leaves room for
  the receipts of the day.

### Offer the warmup once

Once a domain is verified, read `email_deliverability_get` with its `domain_id`. If `warmup.state`
is `offered`, mention the free warmup once, in one sentence, with its two questions:

1. Did marketing go out from this domain in the last 30 days, on any service?
2. If so, about how many emails on the busiest day?

Save the answer with `email_deliverability_warmup_update`: `warmup` is `on` or `off`, the answers
are `sent_recently` and `busiest_day` (`null` when they aren't sure). A no is `off`, and you never
bring it up again. Nothing is blocked either way, so never turn it on without a yes. When the
domain sends only receipts and sign-in codes, don't mention it.

Before a campaign, run `email_campaigns_validate` and pass on its warnings: the send itself doesn't
repeat them.

## Never advise

- Warmup robots or paid opens.
- A second domain that looks like the first, to escape a bad reputation.
- A bought, rented or scraped list. It is prohibited on every plan.
- Taking addresses off the suppression list so that more email goes out.
- A promise: nobody can guarantee the inbox.

## Guides to link

- [How email gets delivered](https://www.unitpost.com/guides/deliverability-basics)
- [Set up your domain](https://www.unitpost.com/guides/deliverability-domain) (SPF, DKIM, DMARC)
- [Keep a clean list](https://www.unitpost.com/guides/deliverability-list)
- [Start small and grow](https://www.unitpost.com/guides/deliverability-warmup)
- [What Gmail, Outlook, Yahoo and iCloud ask for](https://www.unitpost.com/guides/deliverability-providers)
- [Send email people want](https://www.unitpost.com/guides/deliverability-content)
- [Read your numbers](https://www.unitpost.com/guides/deliverability-numbers)
- [When something goes wrong](https://www.unitpost.com/guides/deliverability-problems)

On MCP the same guides are one text: `unitpost://deliverability/guide`. Exact limits and pause
rules: https://www.unitpost.com/docs/deliverability.
