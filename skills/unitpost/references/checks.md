# Checks before and after a call, and what only the dashboard does

Read this before a call that sends, schedules, publishes or changes a domain,
and when the user asks for something you have no tool for.

## Checks before you act

*Before* is a read you make first. When it fails, stop and tell the user what it
found instead of calling the tool anyway. *After* is the read that proves the
write landed. Say it's done only when it matches.

<!-- generated:agent-checks (packages/contracts agent-checks.ts via tools/sdk-codegen; do not edit) -->
| Tool | Before you call it | After it succeeds |
|---|---|---|
| `email_send` | `email_domains_list`: the `from` domain's `status` is `verified` or `degraded` (`degraded` still sends while the user fixes DNS) | the response: `status` is `scheduled` when you passed `scheduled_at`: a time in the past or under 30 s ahead sends now |
| `email_send_batch` | `email_domains_list`: every `from` domain's `status` is `verified` or `degraded` | the response: `failed[]` is empty; otherwise retry only the items it lists |
| `email_campaigns_send` | `email_campaigns_validate`: `can_send` is `true`; otherwise tell the user each `blockers[].message`, fix them, and validate again | `email_campaigns_get`: `status` is `scheduled` (at the `scheduled_at` you meant), `sending` or `sent` |
| `email_campaigns_pause` |  | `email_campaigns_get`: `status` is `paused` |
| `email_campaigns_resume` | `email_campaigns_get`: read `pause_reason`: after a delivery-quality pause (`code` `hard_bounce_rate`, `complaint_rate` or `quality_review`) confirm with the user that the list is opted-in and cleaned first; `resume` `review_required` means staff must review it first (ask with `email_campaigns_request_review`; `email_campaigns_list_affected` names the flagged addresses); any other `code` has its fix in `message` | `email_campaigns_get`: `status` is `scheduled`, `sending` or `sent` |
| `email_campaigns_cancel` |  | `email_campaigns_get`: `status` is `canceled` |
| `email_campaigns_unschedule` |  | `email_campaigns_get`: `status` is `draft` and `scheduled_at` is `null` (Send then needs an explicit time) |
| `email_campaigns_reschedule` |  | `email_campaigns_get`: `status` is `scheduled` and `scheduled_at` is the time you asked for (read back in UTC) |
| `email_update` |  | `email_get`: `status` is `canceled` after a cancel, or `scheduled` at the new `scheduled_at` after a move |
| `email_domains_verify` | `email_domains_get`: DNS can take minutes to hours and Unitpost keeps re-checking a pending domain in the background, so call verify once, never in a loop | `email_domains_get`: `status` `verified` or `degraded` can send; `pending` or `verifying`: tell the user and read it again later; `failed`: `email_domains_diagnose` lists each fix |
| `email_domains_update` | `email_domains_get`: to turn receiving on (`capabilities.receiving` `enabled`) the domain's `status` is `verified` or `degraded`; before the user publishes `receiving.record`, `receiving.checks.other_mx_found` `true` means the name already gets mail elsewhere and the record takes it over, so confirm with the user or receive on a subdomain | `email_domains_get`: `capabilities.receiving` is `enabled` or `disabled` as you set it; mail arrives once `receiving.status` is `verified` (the record is published and `email_domains_verify` has seen it) |
| `contacts_update` | `contacts_get`: when you send `custom_fields`, start from the contact's current `custom_fields`: the map you send replaces the whole map |  |
| `automations_publish` | `automations_validate`: `ok` and `readiness.ready` are `true`; otherwise tell the user each `readiness.items[]` blocker or needs_input (its `message` and `fix`) and ask for what only they can provide (a template's content, a verified domain, the event their backend sends with `events_emit`) | `automations_get`: `status` is `active` |
| `automations_pause` |  | `automations_get`: `status` is `paused` |
| `automations_resume` |  | `automations_get`: `status` is `active` |
| `automations_unpublish` |  | `automations_get`: `status` is `draft` |
| `automations_archive` |  | `automations_get`: `status` is `archived`; tell the user `delete_after`, when it is deleted for good unless unarchived |
| `automations_unarchive` |  | `automations_get`: `status` is `paused` (resume it to send again) or `draft` (publish it); it never sends by itself |
<!-- /generated:agent-checks -->

On MCP the same table is in the `unitpost://guides/agent-rules` resource.

## Steps that need the dashboard

No API, MCP tool, SDK or CLI command does these. Tell the user where to do it
instead of trying tools.

<!-- generated:dashboard-only (packages/contracts dashboard-only.ts via tools/sdk-codegen; do not edit) -->
| To | Where in the dashboard | Note |
|---|---|---|
| Create, list or revoke API keys (an SMTP password is an API key) | API Keys (Settings → SMTP makes a send-only one) | a workspace key can never create or revoke keys; an organization key mints keys for the workspaces it manages (`organization_workspace_keys_create` on an organization-key connection) |
| Invite teammates, change their permissions, transfer ownership | Settings → Team | team changes need a signed-in owner or admin |
| Change plan, payment method or billing details; see invoices | Settings → Billing | `usage_get` reads the current period's usage |
| Ask for a dedicated IP, or add Commerce to the plan | Settings → Billing → Add-ons | both cost money every month, so a person decides |
| Publish or discard a template's edits that wait in the editor | Email → Templates → the template → Update, or Discard changes | `has_draft_changes` on `email_templates_get` says some wait; a write here changes the live email and leaves them as they are |
| See or revoke the CLI and MCP sign-ins | Settings → Authorized apps | `unitpost logout` ends the CLI's own sign-in |
| Import contacts, templates and settings from another email provider | Settings → Migration | it needs the other provider's API key |
| Request an alphanumeric Sender ID, or retry a Sender ID or a Canadian local number | SMS → Numbers | country forms and their documents (the documents themselves are on the API: `sms_brand_documents_create`); the rest of SMS setup is on the API: ordering (`sms_quotes_create`, show the user the price, then `sms_quotes_confirm` once they agree), resubmitting what carriers sent back (`sms_registrations_resubmit`, `sms_numbers_resubmit`) and giving things up (`sms_numbers_release`, `sms_registrations_remove`, `sms_registrations_replace`: ask the user first, they can't be undone) |
| Add a phone number that test SMS can go to | SMS → Senders → Testing | the number confirms with a code sent to it; `sms_test_destinations_list` lists the verified ones |
| Turn SMS link tracking on or off for the workspace, choose its link domain, or set SMS link tagging (UTM parameters) for all texts or one number | SMS → Senders → Link tracking | `click_tracking` on `sms_send` and on SMS campaigns overrides the tracking default for one text or campaign, and `link_tagging` on an SMS campaign its UTM parameters |
| Let API keys and agents delete a connected store's data | Settings → Integrations → Shopify | the store's "Allow API keys and agents to delete store data" switch, off by default; while it is off `integrations_connections_delete_data` is a 403, and the store's page in the dashboard can still delete |
<!-- /generated:dashboard-only -->
