# Send email: pick the path, then send

Read this before you write any code that sends, and before `email_send` or
`email_send_batch`. Campaigns are in [campaigns.md](campaigns.md).

Contents: [Pick the path](#pick-the-path) · [Send one email](#send-one-email) ·
[Schedule](#schedule-move-or-cancel) · [Batch](#batch) ·
[Marketing to one person](#marketing-to-one-person) · [Result](#read-the-result)

## Pick the path

A list sent as a loop of single sends runs into the request limit, and every
request refused there is a message nobody got.

<!-- generated:send-paths (packages/contracts send-paths.ts via tools/sdk-codegen; do not edit) -->
The API takes 10 requests a second per workspace by default, shared by all of its API keys, the MCP server and the CLI. A request over the limit is answered `429` with `Retry-After`: nothing was sent, and the same request is safe to send again after that wait.

A request body may be up to 30 MB. A larger one that declares its length is answered `413` before it is read; one sent without a length (chunked) is cut off at the limit with no answer. Either way nothing in it was sent or stored.

| Job | REST | MCP tool | What it costs |
| --- | --- | --- | --- |
| One message to one person (a receipt, a sign-in code, a notification) | `POST /email` | `email_send` | One request per message. |
| Up to 100 different messages at once | `POST /email/batch` | `email_send_batch` | Up to 100 messages in one request, counted as one request. |
| The same content to a list (a newsletter, an announcement, any broadcast) | `POST /email/campaigns`, then `POST /email/campaigns/{id}/send` | `email_campaigns_create`, `email_campaigns_validate`, `email_campaigns_send` | One request for the whole audience. Unitpost paces the sends, retries temporary failures, handles unsubscribes and reports opens, clicks and bounces for the campaign. |

A campaign sends to a segment. To send to a list, import it as contacts in the dashboard ([Contacts → Import](https://www.unitpost.com/guides/contacts#ct-import)) or with [`POST /contacts/imports`](https://www.unitpost.com/docs/platform/contacts#post-contacts-imports) (MCP `contact_imports_create`). An import takes up to 50,000 contacts by default, so a 20,000-address list is one import. `new_segment_name` with `add_existing_to_segment: true` puts the whole list in a new segment, people who are contacts already included; once the import's `status` is `completed`, create the campaign with its `segment_id`. A segment can also pick people by rules ([`POST /segments`](https://www.unitpost.com/docs/platform/segments#post-segments), MCP `segments_create`; [Segments](https://www.unitpost.com/guides/segments)). It has no size limit and stays there for the next campaign.

A list kept outside Unitpost can skip the import. A campaign takes at most 5,000 addresses inline as `recipients` (they become contacts, so an unsubscribe is remembered; a longer list goes in through `POST /contacts/imports`, up to 50,000 contacts at once by default, and a segment), and a batch takes up to 100 messages a request, each with its own recipient and content.

`pace` on the send makes it go out over several days, one part a day, the most active readers first: `{ "mode": "safe" }`, `{ "mode": "fixed", "per_day": 500 }` or `{ "mode": "custom", "parts": [{ "recipients": 500 }, { "starts_at": "2026-10-30T09:00:00Z" }] }`. `safe` sizes each day by what the sending domain can safely send. `fixed` sends `per_day` people a day. `custom` takes the days one by one in `parts`: each has `recipients` and `starts_at`, at least 12 hours apart. The first may leave out `starts_at` (it goes when the campaign starts), the last may leave out `recipients` (it takes everybody left). `all` sends everybody in one part. A campaign goes out in at most 60 parts, one a day; at `fixed` and `custom`, over at most 30 days. A plan that doesn't fit is a `422` that sent nothing and says what would. The people are fixed when it starts: someone who unsubscribes is skipped, someone who leaves the segment still gets it, someone who joins it later doesn't (a follow-up can send to them). Between parts the days, the numbers and the template can change. Sending in parts can be off for a workspace: then a `pace`, a change of pace and a change of template are a `422`, and nothing was sent or changed.

- When the user wants the same content sent to a list, propose a campaign to a segment: import the list into a new segment (`contact_imports_create` with `new_segment_name` and `add_existing_to_segment: true`; split a longer list into several imports, the later ones with the first one's `segment_id`), wait until every import's `status` is `completed`, then create, validate and send the campaign: it goes to who is in the segment when it starts, so one sent earlier misses the rest of the list. Do not write a loop of single sends for it.
- When the user keeps the list in their own system and does not want to import contacts, a list of at most 5,000 addresses can go in a campaign as inline `recipients`. A longer one is imported first (`contact_imports_create`, up to 50,000 contacts at once by default): do not split it across several inline campaigns. For different content per recipient, send batches of up to 100: one request and one `Idempotency-Key` each, and read `failed[]` in each answer.
- Messages in `failed[]` were not sent (the sending engine did not take them, or the batch stopped 5 minutes after its request began). Send them again in a new batch with a new `Idempotency-Key`: the original key only replays the first answer.
- A newsletter sent as batches still needs a way to unsubscribe: a marketing-category template adds the footer and the unsubscribe header (the recipient becomes a contact); with raw `html`, `category: "marketing"` does the same; or the user handles opt-outs on a transactional send with their own `List-Unsubscribe` headers and link (see "Unsubscribe links, footer and branding").
- Before you write or run a loop of single sends, tell the user the limit (10 requests a second by default) and pace the loop under it.
- A 429 means that message was NOT sent. Retry it after `Retry-After`: nothing queues it for you.
- A 5xx or a timeout may or may not have sent the message. Send every message with an `Idempotency-Key` from the first attempt, and retry with the same key and the same body. Without a key, a retry after a 5xx can send twice.
- A `503 server_busy` means Unitpost is overloaded right now. Retry after its `Retry-After` (a few seconds) with the same `Idempotency-Key`; do not retry faster or split the work into more requests.
- The SDKs and the CLI already retry a 429 and a 5xx for sends with an idempotency key. A raw HTTP client does not: write the retry and send the key.
- If the user needs a higher limit, say that support can raise it for their workspace. More keys don't help: the limit is per workspace.
- To be sure an address gets nothing from a campaign, suppress or unsubscribe it before the campaign starts: one that is already sending can take up to 30 seconds to stop for that address.
- A `413` means the request was over 30 MB and nothing in it was processed: do not retry it as it is. Make it smaller: hand a file or an image over by `url` or an upload session instead of base64, and split many messages into several batches.
<!-- /generated:send-paths -->

## Send one email

```json
{
  "from": "Acme <hello@mail.acme.com>",
  "to": "user@example.com",
  "subject": "Welcome to Acme",
  "html": "<h1>Welcome!</h1>",
  "text": "Welcome!",
  "reply_to": "support@acme.com"
}
```

With a published template:

```json
{
  "from": "Acme <hello@mail.acme.com>",
  "to": "user@example.com",
  "template": {
    "id": "tmpl_123",
    "variables": { "coupon": "SAVE10", "cta_url": "https://example.com" }
  }
}
```

- `from` is on a verified domain. The name before the address is what inboxes
  show.
- Content is EITHER `template: { id, variables }` OR raw `html` / `text`. Never
  both, and never top-level `template_id` or `variables`.
- **Raw content fills no variables.** Put the final values in first; a `{{…}}` in
  a raw send's `from` name is refused. `text` keeps its line breaks and shows
  Markdown as typed. For bold, links or lists send small email-safe `html` and a
  matching `text`.
- **Never put `first_name`, `last_name`, `email` or `unsubscribe_url` in
  `template.variables`.** They are reserved (`422`). The template can still use
  `{{first_name}}`: it comes from the contact. A template send can also use
  variables in the `from` name (`"{{company_name}} Team <hi@mail.acme.com>"`).
- Don't create a template for one direct note, unless the user wants to keep it.
- Use a template, a campaign or an automation for anything reusable: they check
  the variables, the consent and the footer.
- Send an `idempotency_key` with every send.

## Schedule, move or cancel

Add `"scheduled_at": "2030-01-15T09:00:00Z"` (ISO 8601 with `Z` or an offset, up
to 90 days ahead). A time in the past, or under 30 seconds ahead, is not an
error: the email goes out now, and one more than a minute old is named in the
result's `warning`. Check that `status` is `scheduled`, not `queued`.
`email_update` moves or cancels it until it is sent.

## Batch

`email_send_batch` takes up to 100 messages. One invalid message refuses the
whole batch.

- To schedule a batch, use `{ emails, scheduled_at }`. An item with its own
  `scheduled_at` is a `422`, and so is an item with attachments.
- A `200` can still have messages in `failed[]`: those were not sent.
- `502 engine_unavailable` means none was sent. It is temporary and the key is
  released: retry the same batch.

## Marketing to one person

A **marketing** template goes to exactly one recipient (no cc or bcc), and that
person becomes a **contact** if they aren't one, because the unsubscribe link
belongs to a contact. Tell the user when a send will add someone. On the Free plan
the new contact counts toward the limit (at the limit the send is refused). An
address that already unsubscribed is added as unsubscribed and the email is
suppressed. Transactional templates never create contacts.

Lifecycle mail the user renders themselves (onboarding, digests, alerts sent
as raw `html`/`text`) gets no footer or unsubscribe header from Unitpost. If
they run their own unsubscribe, put it in `headers`: `List-Unsubscribe` with
one or more `<…>` entries that are `https://` or `mailto:`, and for Gmail's
one-click button `List-Unsubscribe-Post: List-Unsubscribe=One-Click` (which
needs an `https://` entry). The same works over SMTP. A marketing template
refuses these two headers because Unitpost adds its own.

Which setup fits the user: [unsubscribe.md](unsubscribe.md).

## Read the result

`email_get` reads the status and what happened to the email. `failed` with
`email.suppressed` means nothing was sent: see
[api-basics.md](api-basics.md#a-message-that-was-accepted-but-not-delivered).
Its reason `LEFT_OUT` is a rule of the workspace that keeps marketing from the address; transactional
email never asks it: [deliverability.md](deliverability.md#whom-marketing-leaves-out).
Endpoint reference: [POST /email](https://www.unitpost.com/docs/email/post-email).

How much a domain can safely send today, and what to fix first, is
`email_deliverability_get` (in beta). The amount is advice, nothing is refused
above it: [deliverability.md](deliverability.md).
