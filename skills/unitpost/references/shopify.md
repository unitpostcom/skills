# Connected stores (Shopify)

Read this when the user sells on Shopify, or when a workflow starts from orders,
checkouts or store customers.

Contents: [Connect](#connect-it) · [Check](#check-it) · [Events](#automations-on-the-stores-events) ·
[Consent and contacts](#consent-phones-and-deleted-customers) ·
[Segments](#segments-by-what-people-bought) · [Revenue](#revenue-attribution) ·
[Deliveries](#deliveries-and-replay) · [Import customers](#import-the-stores-customers) ·
[Import orders](#import-the-stores-order-history) · [Holds](#held-mass-changes) ·
[Disconnect](#disconnect-or-delete-the-stores-data) · [Limits](#limits)

A Shopify store connects to Unitpost natively: its webhooks post orders, checkouts,
customers and marketing consent straight to the workspace, and each one becomes an
event an automation can start from. Don't build an HTTP step or a Zapier hop for it.
Data flows one way, from the store to Unitpost.

A store needs the Commerce add-on, which a person adds in Settings → Billing. Without it,
connecting a store, its imports, revenue and the segments and automations that read it
answer `403 limit_reached` with `feature_not_in_plan`: say so, don't retry.

On MCP every store tool (`integrations_connections_*`, `integrations_deliveries_*`,
`integrations_imports_*`) is in the default list, and in the `workspace` toolset. CLI:
`unitpost integrations`. Guide: [Shopify](https://www.unitpost.com/guides/shopify).
Reference: [Integrations](https://www.unitpost.com/docs/platform/integrations).

## Connect it

1. `integrations_connections_list`: reuse the store's connection if it has one. Each
   create makes a new one.
2. `integrations_connections_create` with `{ provider: "shopify" }` and an
   `idempotency_key` (REST `POST /integrations/connections`, scope
   `integrations:manage`) returns the connection (`intc_…`) with its `webhook_url` and
   `setup.topics`.
3. Ask the person for the store's Shopify plan. It decides the way:

| | Grow and higher, and development stores | Basic and Starter |
|---|---|---|
| **Way** | App credentials: the store's own Shopify app, with the read-only scopes `read_customers`, `read_orders`, `read_all_orders` and `read_products`, and protected customer data | The store admin's webhooks |
| **The person does** | Creates the app at dev.shopify.com, in the organization that owns the store | Shopify admin → Settings → Notifications → Webhooks → Create webhook, once per topic in `setup.topics`, format JSON, the newest API version, the connection's `webhook_url`. Give them the URL and the topics |
| **Save the secret** | Client ID and client secret with `integrations_connections_set_credentials` (REST `PUT /integrations/connections/{id}/credentials`) | The key shown under that webhook list with `integrations_connections_set_signing_key` (a `409` for a store connected with app credentials) |
| **Unitpost then** | Checks them (a token, the store, its plan, the app's scopes) before saving anything: a refusal is `422 integration_credentials_refused` and the message says why. Subscribes the webhooks itself, checks the store every 6 hours and re-creates a webhook Shopify deleted | Verifies each delivery with the key |
| **Customer import** | Yes | No: export a CSV and import it as contacts |

Only `read_customers` and `read_orders` are required. `read_all_orders` lets the order import
read 24 months instead of 60 days, and `read_products` lets segments use products and
collections. An app without them can add them later: a new version with the scope at
dev.shopify.com, released, the update approved in the Shopify admin, then
`integrations_connections_sync_webhooks`. If Shopify calls `read_all_orders` invalid, the app
is likely in a Partner organization, which has to request it: leave it out and the import
reads 60 days.

With app credentials, `integrations_connections_list_webhooks` shows each topic
(`active`, `missing`, `failed`, `unchecked`) and `integrations_connections_sync_webhooks`
checks now (safe to repeat; a `422 integration_credentials_refused` there means the saved
credentials stopped working: save them again).

The dashboard's Settings → Integrations → Shopify page has an **Ask your AI** prompt with
the exact Shopify CLI and Unitpost CLI steps for the app way. Webhooks made with
`shopify store auth` / `shopify store execute` or a third-party Shopify MCP server belong
to another app, whose secret Unitpost can't get: they never verify.

**Secrets stay out of the chat.** A client secret or signing key typed into chat, or
passed as a tool argument, stays in the transcript: never ask for it there or repeat it.

- With the Unitpost CLI, pipe it so it never prints: `shopify app env show --json`,
  reshaped to `{ shop_domain, client_id, client_secret }`, into
  `unitpost integrations connections set-credentials <id> --body -`.
- Without the CLI, the person pastes it on Settings → Integrations → Shopify.

The secret is stored sealed and never returned, only its last 4 characters. A replaced
secret or key keeps verifying for 24 hours, so nothing signed during the switch is lost.

## Check it

1. `integrations_connections_test` signs a sample order with the saved key and posts it to
   the connection's receiver: `verified: true` proves Unitpost's side only.
2. A **Send test** on one webhook in Shopify proves the store signs with the same key.
3. `integrations_connections_get`: `health.state` is `awaiting_key`, `awaiting_delivery`,
   `healthy`, `silent`, `failing` (with `health.last_failure`), `paused` or
   `disconnected`. `deliveries_24h` counts the last day and `health.topics` says when each
   topic last arrived.

`health.warnings` says what still loses data while the state reads `healthy`, each with an
`action` to pass on:

- `topic_quiet`: one topic (such as Order payment) stopped while the others still arrive.
  Its webhook was likely deleted or turned off in Shopify.
- `deliveries_refused`: the body was XML or too large.
- `contacts_refused`: buyers didn't become contacts, because the workspace is at its plan's
  contact limit.

`integrations_connections_update` with `sync` switches what syncs (`customers`, `orders`,
`checkouts`, `consent`): a switched-off group's deliveries are logged and ignored. With
`paused: true` it keeps verifying and logging deliveries without turning them into events;
replay them once it is resumed.

## Automations on the store's events

The store sends `commerce.*` events (`commerce.order.placed`,
`commerce.checkout.abandoned`, …). Use one as a custom-event trigger, a Wait for event or
the goal, and name the store: `source: { provider: "shopify" }`, plus
`store: "<shop>.myshopify.com"` to listen to one store of two. Only that store's events
start, resume or meet it; a write that leaves `source` out gets the connected store filled
in.

Never send a `commerce.*` name from code (`events_emit` refuses it). A store without a
connection sends its own event (`order.completed`) with `value` and `currency`.

## Consent, phones and deleted customers

- **Email consent** (with `consent` on). An unsubscribe in the store always turns Email
  marketing off here. A subscribe that carries Shopify's consent date turns it on, but never
  over a suppression, and never over an unsubscribe made here after that date. A subscribe
  without a date changes nothing.
- **SMS consent.** An unsubscribe in the store turns SMS off, and a dated subscribe records
  SMS consent, never over a STOP.
- **Phones.** When an order or a new customer makes or finds a contact, the person's own
  number becomes the contact's SMS handle, if the contact has none and no other contact
  holds it. A phone is not consent: only the store's dated SMS opt-in makes the number
  marketable.
- **A customer deleted in Shopify** (with `customers` on). A `customers/delete` delivery
  finds the contact by the import's Shopify customer id, else by the email the store's
  deliveries gave. A contact the store's import created is deleted as `contacts_delete`
  does (`contact.deleted` in the log). Any other contact is kept and only unlinked
  (`contact.kept`).
- **A customer erased in Shopify.** Shopify deletes only customers with no orders; one with
  orders can only be erased. A store connected with an app sends the erasure
  (`customers/redact`) about 5 days later, and the contact goes the same way, with its
  orders. A store connected with plain webhooks doesn't send it: delete that contact here
  too.
- A deleted customer who comes back is a new contact.

## Segments by what people bought

Unitpost keeps each store's products and collections
(`integrations_connections_get_catalog`; `integrations_connections_sync_catalog` reads them
again). `products_search` and `collections_search` find them by title. Put a row's `id` in
a segment's purchase condition:
`{ "purchased": { "products": ["<id>"] }, "match": "any", "in_last_days": 90 }` (`all` and
`none` too; `store` with a connection id reads one store). Never guess an id. An automation
can't use such a segment.

## Revenue attribution

A store's orders count as revenue earned by your messages while its `revenue_tracking` is
on (the default; `integrations_connections_update` switches it). An order is credited to
the buyer's last qualifying message, a click before an open, inside a window counted from
the send.

| Tool | Use it for |
|---|---|
| `attribution_report_get` | Revenue for a period (the last 30 days by default, `days` or `from` and `to`) beside the period before: `total` (every store order placed), `attributed` (the orders a message earned) and `share`, by campaigns and automations and by channel, and the top ones, each with `change`. `date_basis=send` counts the orders earned by messages sent in the period; `conversion` keeps one store or custom conversion from the report's `conversions`. `grain` (`day`, `week`, `month`, with `tz`) adds `series`, the same two figures per bucket; `top_limit` (1–100) lists more than the top 10 |
| `attributions_list`, `attributions_get` | The orders behind those figures, newest first, each with its amounts and `credit` (the message that earned it, or null). Filter by `campaign_id`, `automation_id`, `contact_id`, `connection_id`, `channel`, `credited`, order or send dates. Use it to explain one campaign's revenue or one customer's orders |
| `attribution_settings_get` | The windows, whether opens and transactional messages count, the reporting currency, and the custom conversions (a custom event sent with `value` and `currency`, with an optional refund event linked by an order key) |
| `attribution_settings_get` with `expand: choices` | Adds `choices`: the currencies `reporting_currency` takes, and the custom events once sent with a `value` (`conversion_events`, each with `counted`). Read it before proposing a custom conversion |
| `attribution_settings_update` | Changes them and recomputes the last 90 days of orders as a job (`recompute`, follow it with `jobs_get`). A change while it runs is a 409 and changes nothing |

## Deliveries and replay

`integrations_deliveries_list` is the log, newest first (`status`: `received`,
`processed`, `retrying`, `failed`, `ignored`). Narrow it with `status`, `topic`
(`orders/create`), `contact_id`, `order_id` (the store's id or its number, never the
order name `#1001`: every step, edit and refund of one order), `received_after` and
`received_before`. `integrations_deliveries_get` (`intd_…`)
adds the payload and the events it recorded. `payload: null` comes with
`payload_withheld_reason`: `missing_scope` (it holds customer data, so the key also
needs `contacts:read`), `expired` (the body is deleted after 7 days) or `needs_commerce`
(it is about an order and the workspace has no Commerce).

When deliveries fail, read one, fix the cause (most often the key), then
`integrations_deliveries_replay`. Events are keyed on the store's own facts, so a replay
never records one twice. It is quiet: it starts no automation and sends no
`contact.created` or `contact.updated`.

- **What can be replayed** (`replayable` on each delivery): a `failed` one, or one
  `ignored` with `ignored_reason` `paused`, `sync_off`, `deleting` (once the deletion is
  undone) or `needs_commerce` (once Commerce is on), within 72 hours of the event.
- **What can't** is a `409` and nothing runs: a test, another store's delivery or one that
  named no store, one already processed or still processing, a customer deletion
  (`customers/delete`, `customers/redact`: a replay could delete a contact made since), and
  any delivery of a paused connection.
- **More than a few:** `integrations_deliveries_replay_all` (REST
  `POST /integrations/connections/{id}/deliveries/replay`) replays every replayable one,
  oldest first, as one background job: `{ count, job }` (follow it with `jobs_get`;
  `count: 0` and no job when nothing is replayable). One at a time per connection
  (`409 job_in_progress`). `replayable_deliveries` on the connection says how many it
  would take.

## Import the store's customers

App connections only. On Basic and Starter, export the customers from Shopify as CSV
and import the file as contacts.

1. `integrations_imports_create` with `{ kind: "customers" }` (REST
   `POST /integrations/connections/{id}/imports`, scopes `integrations:manage` and
   `contacts:write`) answers `202` with the import (`inti_…`) `preparing`. It reads the
   store into a preview and writes no contact.
2. `integrations_imports_get` until `status` is `ready`. Show the person the `preview` (how
   many import and are skipped, the consent counts, a few masked samples).
3. `integrations_imports_start` only once they agree. `only_subscribed: true` imports just
   the customers subscribed to email marketing.

It then runs as a contacts import (the plan's contact limit applies) and `contact_import`
shows its progress. `integrations_imports_cancel` stops it; the contacts already written
stay. `integrations_imports_list` shows the store's recent imports (`kind` lists one kind).

What the counts mean, to say before they agree:

- Only customers `SUBSCRIBED` to email marketing in Shopify import with email marketing on.
- A contact already in Unitpost keeps its name and fields, and takes the store's consent
  when that is dated and newer than a choice made here (an opt-in never over a suppression
  or a newer unsubscribe; an opt-out unless they subscribed here after it). So running
  the import again resyncs consent. `consent_updates` on the import says what changed; these
  changes send no `contact.updated`.
- Customers the store deleted, and consent changes it sent, after the preview are applied at
  start: the preview is never older than the store.
- SMS consent imports with the date Shopify recorded. Customers subscribed to SMS
  without a date (`preview.sms.opted_in_undated`) import the phone without consent, unless a
  workspace Owner or Admin ticks "These customers agreed to marketing" when starting
  the import in the dashboard. You can't do that for them (`attest_undated_sms` from a key, the
  CLI or an agent is a `403` and nothing starts), so tell the person before they start. An
  opt-out always imports, and the tick never lifts one.
- The import starts no automation; the store's live webhooks after connecting do.

## Import the store's order history

`integrations_imports_create` with `{ kind: "orders" }` (app connections) reads the store's
orders: 60 days, or 24 months when the app holds `read_all_orders`. It starts at once (`202`,
`status: started`), month by month; `orders` on the import shows the progress and the report
(added, updated, unchanged, skipped and why). It fills revenue reporting and shopping stats;
it starts no automation, sends no webhook and earns no revenue credit.

Tell the person this before you start it: buyers who aren't contacts yet become contacts at
the end, through a customers import it starts (`orders.contacts`). Subscribed in Shopify
comes in subscribed, everyone else Not subscribed, counted against the plan's contacts; their
orders attach when it ends.

`since` resyncs from a date: orders already here are re-read, never added twice.
`integrations_connections_reconcile` shows the store's order coverage and, per month,
Shopify's order count and total against Unitpost's, naming the orders that differ.

## Held mass changes

More than 500 new customers or consent changes from one store in 10 minutes (a customer CSV
imported into the store, a bulk consent edit, an app syncing) are held: recorded, sent to
webhooks and applied to consent, but no automation starts. The connection's `holds` lists them
and the owners get one email.

Tell the person how many are held, then `integrations_connections_release_hold` with
`decision: "start"` (every held fact goes to its automations now) or `"keep_quiet"`; either
needs `automations:publish` too. A hold can be started for 72 hours after its last fact.

A store fact that came from history, an import, a replay or a newer copy never starts an
automation either; the delivery's `events[].quiet_reason` says why.

## Disconnect, or delete the store's data

| | `integrations_connections_delete` | `integrations_connections_delete_data` |
|---|---|---|
| **Goes** | The URL answers `410`; the log is deleted | The contacts the store created (their suppressions and opt-outs stay), its imports, deliveries and webhooks; then the store is disconnected |
| **Stays** | Every contact and event it brought in. Connecting the same store again picks up where it left off | Contacts that were here before; they only lose the link |

Either one, or the app uninstalled in Shopify, pauses the live automations that need the store:
its events are their trigger, a Wait for event or their goal, and no other active store feeds
them. People in them are held. Name those automations when you ask for the go-ahead. Connecting
the store again resumes none of them: `automations_resume` each one the person wants back. Until
the store is connected, `warning` names it and nobody enters by its events.

Once a store is disconnected, its data can only be deleted after the same store is connected
again. A store connected with app credentials has its webhooks removed from Shopify; webhooks
the merchant made have to be removed there.

Before `integrations_connections_delete_data`, get the person's go-ahead, naming the store and
what goes; the call takes no body. An API key, the CLI or an agent may call it only while the
store's "Allow API keys and agents to delete store data" switch is on, and
only the dashboard changes that switch: on that `403`, tell the person where the switch is, or
that the store's page deletes it too.

Nothing is deleted for 72 hours (`deletion.runs_at`), and the store's deliveries are ignored
meanwhile; `integrations_connections_restore_data` undoes it until then. While it is scheduled
or running, disconnecting, saving app credentials, preparing or starting an import and a webhook
sync are a `409` and change nothing: undo the deletion first, or let it finish.

## Limits

- A workspace connects one store. One more is `409 limit_reached` and nothing is created: reuse
  the store's connection. Another store needs a workspace of its own, which a person creates.
  Disconnect the store that is here only when the person wants it replaced.
- Tests, replays, saving app credentials, webhook syncs and import prepares
  share 20 a minute per workspace. Over it is a `429` that ran nothing: wait
  `retry_after_seconds`, then run it once more.
- One import takes at most 50,000 customers, the first by Shopify customer id. When the import
  says `capped: true`, prepare the next one after it completes, with `after_external_id` set to
  its `next_after_external_id`.
- A preview not started within 24 hours expires: prepare a new one.
- One import per store at a time: another one preparing, ready or running is a `409`.
- The store's own deliveries: a body over 2 MB is refused with `413` and not kept;
  more than 6,000 a minute to one connection get a `429` that Shopify retries later, as it does
  any failed delivery.
- The log keeps a delivery 30 days and its payload 7 (a single read then answers
  `payload: null`); the events it recorded stay.
