# Organization keys: one workspace per customer

Read this when the user's platform gives each of its customers a Unitpost workspace, or when
the key starts with `ok_live_`.

Contents: [Connect](#connect) · [Create workspaces](#create-a-workspace-per-customer) ·
[Plan changes](#plan-changes-quote-then-confirm) · [Webhooks](#one-webhook-endpoint-for-every-workspace) ·
[Usage](#usage-per-workspace) · [Shared plan](#the-shared-plan) ·
[Limited keys](#limited-keys-and-refusals) · [Spend caps](#spend-caps)

An organization key (`ok_live_…`, made by an Owner or Admin under Organization → API, once
staff approved the organization; a read-only key can be made and read before that) manages
the organization's workspaces. **It never sends:** sending, contacts and templates take a
workspace key. Reference: [Organizations](https://www.unitpost.com/docs/platform/organizations).

## Connect

- **MCP:** `Authorization: Bearer ok_live_…`. That connection lists
  `organization_workspaces_*` (list, create, get, update, close, restore),
  `organization_workspace_keys_create`, `organization_webhooks_*`, `organization_usage_list`,
  `organization_plan_quotes_*`, `organization_shared_plan_*` and `docs_search`, nothing else.
  Every tool's `id` (`org_…`) defaults to the key's organization. A workspace connection never
  lists them, and OAuth sign-in is workspace-only.
- **SDKs:** a second client, reading `UNITPOST_ORG_KEY` and `UNITPOST_ORGANIZATION_ID`, with
  accessors `workspaces`, `workspaceKeys`, `webhooks`, `usage`, `planQuotes` and `sharedPlan`
  (spelled the language's way):

| Node, Java | Python | Ruby | PHP | Laravel | Go | Rust | .NET |
|---|---|---|---|---|---|---|---|
| `new UnitpostOrganization()` | `UnitpostOrganization()` | `Unitpost::OrganizationClient.new` | `new OrganizationClient()` | `UnitpostOrganization::` facade | `unitpost.NewOrganization()` | `UnitpostOrganization::new()` | `new UnitpostOrganizationClient()` |

- **CLI:** `unitpost org …` (`unitpost org workspaces list`,
  `unitpost org workspace-keys create <workspace_id> --name Production`), with the same two
  variables or `--org-key` and `--org`.

## Create a workspace per customer

1. **Create it** with `external_id` set to your own id for that customer and an idempotency key
   you keep for retries (required; the same key never makes two). Find it again with the
   `external_id` filter, not by name. A create with a paid `plan` charges the organization's card
   at once: tell the person the plan and its price and create it only on their yes.
2. **Send as the customer with their workspace key.** Mint it with
   `organization_workspace_keys_create` (`scope: sending` unless they need more), store `key` at
   once (it's in that answer only), and use it in a workspace connection or `new Unitpost(key)`.
3. **Closing stops sending.** `organization_workspaces_close` stops the workspace at once. It can
   be restored for 30 days; unless restored, it is deleted at the later of those 30 days and 7
   days after the end of the billing period it closed in (`deletes_at`). Ask first.

## Plan changes: quote, then confirm

`organization_plan_quotes_create` prices a change and changes nothing. Show the person `kind`,
`due_now_cents` and `effective_at`. Only on their yes call `organization_plan_quotes_confirm` with
the quote's `confirm_token` and an idempotency key: it charges the organization's card. Plan
changes need the opt-in `organizations:billing`, on a key whose creator is still an Owner.

Say before confirming: a quote with `moves_to_organization: true` moves a free workspace onto the
organization's card. A quote's `pending_change` is a downgrade already scheduled for the period
end: to undo it, quote the current plan and tier and, on the person's yes, confirm that `noop` (it
keeps the plan).

| Answer | Do |
|---|---|
| `402 payment_failed` | Nothing changed. Once the card is fixed, confirm the same quote again with the same key |
| `quote_stale`, `quote_expired` | Ask for a new quote, show its price (it can differ) and confirm only on their yes again |
| 422 with `details[0].code: "plan_not_allowed"` | The plan is above the Owner's API rules. Tell the person (only an Owner raises it, on Organization → API); never pick a cheaper tier on your own |
| `organization_billing_off` | An Owner turns organization billing on first (Organization → Billing) |
| `plan_change_in_progress` | Wait a minute, ask for a new quote and check what the message names (the blocking quote's `current`, `pending_change`, or a quote for free answering `noop`). Never confirm another quote before one is answered |
| 500 `plan_change_outcome_unknown` | Don't retry and don't confirm another quote: new quotes answer `plan_change_in_progress` for at most 24 hours, until the change is written back |

## One webhook endpoint for every workspace

Register one organization endpoint, not one per workspace: it gets every workspace's events, each
delivery naming its `workspace_id` and `external_id`, so route on `external_id`. Subscribe only to
the event types you handle (`email.*` is a delivery per email event in every workspace) and verify
signatures as for workspace endpoints ([webhooks.md](webhooks.md)).

- An organization has at most 5 endpoints: with 5, change an existing endpoint's `events` instead of
  creating one.
- While Unitpost has withdrawn the organization's API access, its endpoints receive nothing (queued
  deliveries fail); new events flow again once it is approved.
- The delivery log's `workspace_id` and `external_id` filters never widen: a value it can't read
  answers an empty page with a `Unitpost-Warning` (`422` under `Unitpost-Strict: true`).

## Usage per workspace

`organization_usage_list`, at most 25 rows a page. To total the organization, page with `after` until
`has_more` is false (the SDKs' `usage.listAll` pages for you) and add the rows' `spend.total_cents`:
there is no total field. For a past month pass `period` as an instant in it; a null `period_start`
means no usage then.

## The shared plan

One plan whose allowance the organization's workspaces share.

- `organization_shared_plan_get` says whether there is one (`status` is `none` until it is bought) and
  how much of the allowance is used. The room before overage is `allowance_cents` plus
  `carryover_cents` (allowance left unused at an upgrade, for the period the upgrade started only)
  minus `used_cents`. `organization_shared_plan_list_workspaces` lists the workspaces on
  it with their caps and draw.
- Asking Unitpost to turn it on (`approved` false), buying, upgrading and ending it are dashboard-only.
- `organization_shared_plan_add_workspace` moves a workspace onto the organization's card and the shared
  allowance. `organization_shared_plan_remove_workspace` drops it to Free or leaves it needing a plan
  (`drops_to`). Tell the person which and act only on their yes. Both need `organizations:billing`.
- A refusal's `details[0].code` names the reason (`own_plan`: its own plan must end first;
  `limit_reached`: the plan covers no more workspaces): say it, don't work around it.
- Set a cap (`organization_shared_plan_update_workspace`, or `cap_cents` when adding) only to the amount
  the person names. A member workspace reads its own cap on `spend_caps_get` (`shared_plan`) and can't
  change it there.

## Limited keys and refusals

An Owner or Admin can make a key for only some workspaces (at most 100 workspaces, picked when it is made). It lists
and sums only those; any other workspace answers 404 as if it didn't exist. Creating a workspace, changing
organization webhooks, reading their delivery log or the shared plan's totals is a 403
`insufficient_scope`.

A key whose only capability is `organizations:read` reads (usage, workspaces, webhook settings) even before
Unitpost approves the organization; every other call waits for the approval (403 `forbidden`). If Unitpost
withdraws the approval, every organization key is refused, read-only ones included. On any of these, tell
the person; don't retry or work around it.

## Spend caps

A workspace's own spend caps are a workspace operation (`spend_caps_get`, `spend_caps_update`;
`unitpost spend-caps get|update`; SDK `spendCaps`). The SMS purchases cap is set there with `spend_caps:write`, which only the workspace owner holds. A workspace an organization pays for answers `403 billed_by_organization`; its organization sets the cap with `sms_purchases_cap_cents` on `organization_workspaces_update`.
