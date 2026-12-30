# CLI command map

Read this to turn an MCP tool or an endpoint into a CLI command without a shell to
run `--help` in. With a shell, `unitpost <resource> --help` lists the same tree for the
installed release.

Contents: commands by resource, then every MCP tool whose command has another name.

Verbs are listed bare: prefix each with its resource. "campaigns send" under email is
`unitpost email campaigns send`.

<!-- generated:cli-command-map (tools/sdk-codegen skill-cli-map.ts; do not edit) -->
Commands by resource, n is how many:

| Resource | n | Commands |
|---|---|---|
| email | 82 | batch, get, list, list-events, received-raw, retry, send, stats, update; campaigns (cancel, change-pace, change-template, create, create-follow-up, delete, duplicate, get, get-follow-up, list, list-affected, list-parts, list-recipients, list-stats, list-templates, pause, remove-affected, request-review, reschedule, resume, send, stats, unschedule, update, validate); batches (cancel, get, list); deliverability (get, gmail update, leave-out get, leave-out update, providers get, todos update, warmup update); domains (create, delete, diagnose, get, list, update, verify); senders (create, delete, get, list, update); received (attachment-url, get, list); templates (create, delete, duplicate, from-library, get, get-version, list, list-versions, render, restore-version, test-send, update, usage); threads (delete, get, list, reply); topics (create, delete, get, list, opt-out, update) |
| sms | 74 | add-brand-document, add-contact, add-join-keyword, brand-document-url, brands, create-brand, get, get-brand, get-brand-document, get-number, list, list-brand-documents, list-join-keywords, numbers, readiness, release-number, remove-brand-document, remove-join-keyword, resubmit-number, send, stats, update, update-brand; billing (list-resources); campaigns (cancel, create, delete, duplicate, get, list, list-recipients, list-stats, pause, reschedule, resume, send, stats, unschedule, update, validate); consent-setups (list); messaging-programs (create, delete, duplicate, get, list, update); quotes (confirm, create, get); consent (record, request-opt-in, get); registrations (get, list, remove, replace, request-number, resubmit); templates (create, delete, get, list, test-send, update, usage); test-destinations (delete, list); topics (create, delete, get, list, opt-out, update) |
| contacts | 34 | activity, addresses, bulk-delete, cancel-email-check, cancel-import, check-email, create, delete, export, get, keep-address, list, list-orders, set-field, set-tags, update; checks (cancel, create, get, list, start); imports (create-upload, get, create, list, refresh-upload, retry, start); segments (list); tags (list, update); topics (list, set, update) |
| automations | 28 | archive, blueprints, cancel-run, cancel-runs, cancel-runs-for-contact, catalog, create, delete, enroll, get, get-run, list, list-runs, list-runs-for-contact, pause, preview-enrollment, publish, publish-preview, resume, retry-failed-runs, retry-run, simulate, skip-wait, stats, unarchive, unpublish, update, validate |
| org | 26 | plan-quotes (confirm, create, get); shared-plan (add-workspace, get, list-workspaces, remove-workspace, update-workspace); usage (list); webhooks (create, delete, flush, get, list, list-deliveries, replay-delivery, rotate-secret, test, update); workspace-keys (create); workspaces (close, create, get, list, restore, update) |
| integrations | 25 | connections (create, delete, delete-data, get, get-catalog, list, list-webhooks, reconcile, release-hold, restore-data, set-credentials, set-signing-key, sync-catalog, sync-webhooks, test, update); deliveries (get, list, replay, replay-all); imports (cancel, create, get, list, start) |
| segments | 13 | all-contacts, create, delete, get, list, preview, preview-filter, update; members (add, list, remove, update); starters (list) |
| brand-kits | 12 | accept-import, add-graphic, cancel-import, create, delete, get, get-import, import, list, reset, set-default, update |
| webhooks | 10 | create, delete, flush, get, list, list-deliveries, replay-delivery, rotate-secret, test, update |
| contact-fields | 6 | create, delete, get, list, rename, update |
| attribution | 5 | get, list; report (get); settings (get, update) |
| contact-tags | 5 | create, delete, get, list, update |
| jobs | 5 | cancel, download, get, list, retry |
| library-images | 5 | create, delete, get, list, update |
| suppressions | 5 | bulk-delete, create, delete, get, list |
| workspace | 5 | list-activity, remove-image, set-image, update, whoami |
| branding | 4 | get, remove-logo, set-logo, update |
| files | 4 | create, delete, get, list |
| events | 3 | emit, emit-batch, list-definitions |
| api-keys | 2 | list, usage |
| spend-caps | 2 | get, update |
| collections | 1 | search |
| logs | 1 | list |
| products | 1 | search |
| usage | 1 | get |

Where the command isn't the MCP tool name with spaces for underscores:

| MCP tool | CLI command |
|---|---|
| `email_send_batch` | `unitpost email batch` |
| `email_deliverability_leave_out_get` | `unitpost email deliverability leave-out get` |
| `email_deliverability_leave_out_update` | `unitpost email deliverability leave-out update` |
| `email_list_events` | `unitpost email list-events` |
| `sms_add_contact` | `unitpost sms add-contact` |
| `sms_brands_list` | `unitpost sms brands` |
| `sms_numbers_list` | `unitpost sms numbers` |
| `sms_brands_create` | `unitpost sms create-brand` |
| `sms_brands_get` | `unitpost sms get-brand` |
| `sms_brands_update` | `unitpost sms update-brand` |
| `sms_brand_documents_list` | `unitpost sms list-brand-documents` |
| `sms_brand_documents_create` | `unitpost sms add-brand-document` |
| `sms_brand_documents_get` | `unitpost sms get-brand-document` |
| `sms_brand_documents_delete` | `unitpost sms remove-brand-document` |
| `sms_brand_documents_url` | `unitpost sms brand-document-url` |
| `sms_registrations_request_number` | `unitpost sms registrations request-number` |
| `sms_numbers_resubmit` | `unitpost sms resubmit-number` |
| `sms_numbers_get` | `unitpost sms get-number` |
| `sms_numbers_release` | `unitpost sms release-number` |
| `sms_join_keywords_list` | `unitpost sms list-join-keywords` |
| `sms_join_keywords_create` | `unitpost sms add-join-keyword` |
| `sms_join_keywords_delete` | `unitpost sms remove-join-keyword` |
| `sms_templates_test_send` | `unitpost sms templates test-send` |
| `sms_test_destinations_list` | `unitpost sms test-destinations list` |
| `sms_test_destinations_delete` | `unitpost sms test-destinations delete` |
| `sms_consent_setups_list` | `unitpost sms consent-setups list` |
| `sms_billable_resources_list` | `unitpost sms billing list-resources` |
| `sms_messaging_programs_list` | `unitpost sms messaging-programs list` |
| `sms_messaging_programs_create` | `unitpost sms messaging-programs create` |
| `sms_messaging_programs_get` | `unitpost sms messaging-programs get` |
| `sms_messaging_programs_update` | `unitpost sms messaging-programs update` |
| `sms_messaging_programs_delete` | `unitpost sms messaging-programs delete` |
| `sms_messaging_programs_duplicate` | `unitpost sms messaging-programs duplicate` |
| `sms_campaigns_list_recipients` | `unitpost sms campaigns list-recipients` |
| `sms_campaigns_list_stats` | `unitpost sms campaigns list-stats` |
| `sms_topics_opt_out` | `unitpost sms topics opt-out` |
| `email_received_attachment_url` | `unitpost email received attachment-url` |
| `email_received_raw_url` | `unitpost email received-raw` |
| `contacts_bulk_delete` | `unitpost contacts bulk-delete` |
| `contacts_set_field` | `unitpost contacts set-field` |
| `contacts_set_tags` | `unitpost contacts set-tags` |
| `contacts_get_tags` | `unitpost contacts tags list` |
| `contacts_update_tags` | `unitpost contacts tags update` |
| `contact_tags_list` | `unitpost contact-tags list` |
| `contact_tags_create` | `unitpost contact-tags create` |
| `contact_tags_get` | `unitpost contact-tags get` |
| `contact_tags_update` | `unitpost contact-tags update` |
| `contact_tags_delete` | `unitpost contact-tags delete` |
| `contact_imports_list` | `unitpost contacts imports list` |
| `contact_imports_create` | `unitpost contacts imports create` |
| `contact_imports_get` | `unitpost contacts imports get` |
| `contact_imports_cancel` | `unitpost contacts cancel-import` |
| `contact_imports_retry` | `unitpost contacts imports retry` |
| `contact_imports_upload_create` | `unitpost contacts imports create-upload` |
| `contact_imports_start` | `unitpost contacts imports start` |
| `contact_imports_upload_refresh` | `unitpost contacts imports refresh-upload` |
| `contacts_check_email` | `unitpost contacts check-email` |
| `contacts_cancel_email_check` | `unitpost contacts cancel-email-check` |
| `contacts_keep_address` | `unitpost contacts keep-address` |
| `contact_checks_list` | `unitpost contacts checks list` |
| `contact_checks_create` | `unitpost contacts checks create` |
| `contact_checks_get` | `unitpost contacts checks get` |
| `contact_checks_start` | `unitpost contacts checks start` |
| `contact_checks_cancel` | `unitpost contacts checks cancel` |
| `contact_segments_list` | `unitpost contacts segments list` |
| `contact_orders_list` | `unitpost contacts list-orders` |
| `contact_fields_list` | `unitpost contact-fields list` |
| `contact_fields_create` | `unitpost contact-fields create` |
| `contact_fields_get` | `unitpost contact-fields get` |
| `contact_fields_update` | `unitpost contact-fields update` |
| `contact_fields_delete` | `unitpost contact-fields delete` |
| `contact_fields_rename` | `unitpost contact-fields rename` |
| `segments_list_members` | `unitpost segments members list` |
| `segments_add_member` | `unitpost segments members add` |
| `segments_remove_member` | `unitpost segments members remove` |
| `segments_update_member` | `unitpost segments members update` |
| `segments_preview` | `unitpost segments preview-filter` |
| `segments_get_preview` | `unitpost segments preview` |
| `segments_all_contacts` | `unitpost segments all-contacts` |
| `email_topics_opt_out` | `unitpost email topics opt-out` |
| `contact_topics_list` | `unitpost contacts topics list` |
| `contact_topics_set` | `unitpost contacts topics set` |
| `contact_topics_update` | `unitpost contacts topics update` |
| `sms_consent_request_opt_in` | `unitpost sms consent request-opt-in` |
| `email_campaigns_list_parts` | `unitpost email campaigns list-parts` |
| `email_campaigns_change_pace` | `unitpost email campaigns change-pace` |
| `email_campaigns_list_templates` | `unitpost email campaigns list-templates` |
| `email_campaigns_change_template` | `unitpost email campaigns change-template` |
| `email_campaigns_get_follow_up` | `unitpost email campaigns get-follow-up` |
| `email_campaigns_create_follow_up` | `unitpost email campaigns create-follow-up` |
| `email_campaigns_list_stats` | `unitpost email campaigns list-stats` |
| `email_campaigns_list_recipients` | `unitpost email campaigns list-recipients` |
| `email_campaigns_list_affected` | `unitpost email campaigns list-affected` |
| `email_campaigns_remove_affected` | `unitpost email campaigns remove-affected` |
| `email_campaigns_request_review` | `unitpost email campaigns request-review` |
| `email_templates_test_send` | `unitpost email templates test-send` |
| `email_templates_from_library` | `unitpost email templates from-library` |
| `email_templates_list_versions` | `unitpost email templates list-versions` |
| `email_templates_get_version` | `unitpost email templates get-version` |
| `email_templates_restore_version` | `unitpost email templates restore-version` |
| `library_images_list` | `unitpost library-images list` |
| `library_images_create` | `unitpost library-images create` |
| `library_images_get` | `unitpost library-images get` |
| `library_images_update` | `unitpost library-images update` |
| `library_images_delete` | `unitpost library-images delete` |
| `branding_set_logo` | `unitpost branding set-logo` |
| `branding_remove_logo` | `unitpost branding remove-logo` |
| `activity_list` | `unitpost workspace list-activity` |
| `api_keys_list` | `unitpost api-keys list` |
| `api_keys_usage` | `unitpost api-keys usage` |
| `workspace_set_image` | `unitpost workspace set-image` |
| `workspace_remove_image` | `unitpost workspace remove-image` |
| `brand_kits_list` | `unitpost brand-kits list` |
| `brand_kits_get` | `unitpost brand-kits get` |
| `brand_kits_create` | `unitpost brand-kits create` |
| `brand_kits_update` | `unitpost brand-kits update` |
| `brand_kits_delete` | `unitpost brand-kits delete` |
| `brand_kits_reset` | `unitpost brand-kits reset` |
| `brand_kits_set_default` | `unitpost brand-kits set-default` |
| `brand_kits_add_graphic` | `unitpost brand-kits add-graphic` |
| `brand_kit_imports_create` | `unitpost brand-kits import` |
| `brand_kit_imports_get` | `unitpost brand-kits get-import` |
| `brand_kit_imports_accept` | `unitpost brand-kits accept-import` |
| `brand_kit_imports_cancel` | `unitpost brand-kits cancel-import` |
| `webhooks_rotate_secret` | `unitpost webhooks rotate-secret` |
| `webhooks_list_deliveries` | `unitpost webhooks list-deliveries` |
| `webhooks_replay_delivery` | `unitpost webhooks replay-delivery` |
| `integrations_connections_set_signing_key` | `unitpost integrations connections set-signing-key` |
| `integrations_deliveries_replay_all` | `unitpost integrations deliveries replay-all` |
| `integrations_connections_set_credentials` | `unitpost integrations connections set-credentials` |
| `integrations_connections_list_webhooks` | `unitpost integrations connections list-webhooks` |
| `integrations_connections_sync_webhooks` | `unitpost integrations connections sync-webhooks` |
| `integrations_connections_get_catalog` | `unitpost integrations connections get-catalog` |
| `integrations_connections_sync_catalog` | `unitpost integrations connections sync-catalog` |
| `integrations_connections_delete_data` | `unitpost integrations connections delete-data` |
| `integrations_connections_restore_data` | `unitpost integrations connections restore-data` |
| `integrations_connections_release_hold` | `unitpost integrations connections release-hold` |
| `attributions_list` | `unitpost attribution list` |
| `attributions_get` | `unitpost attribution get` |
| `suppressions_bulk_delete` | `unitpost suppressions bulk-delete` |
| `events_emit_batch` | `unitpost events emit-batch` |
| `event_definitions_list` | `unitpost events list-definitions` |
| `segment_starters_list` | `unitpost segments starters list` |
| `automations_publish_preview` | `unitpost automations publish-preview` |
| `automation_runs_list` | `unitpost automations list-runs` |
| `automation_runs_enroll` | `unitpost automations enroll` |
| `automation_runs_get` | `unitpost automations get-run` |
| `automation_runs_cancel` | `unitpost automations cancel-run` |
| `automation_runs_skip_wait` | `unitpost automations skip-wait` |
| `automation_runs_retry` | `unitpost automations retry-run` |
| `automation_runs_retry_failed` | `unitpost automations retry-failed-runs` |
| `automation_runs_cancel_live` | `unitpost automations cancel-runs` |
| `automation_runs_for_contact` | `unitpost automations list-runs-for-contact` |
| `automation_runs_cancel_for_contact` | `unitpost automations cancel-runs-for-contact` |
| `automation_runs_enroll_preview` | `unitpost automations preview-enrollment` |
| `spend_caps_get` | `unitpost spend-caps get` |
| `spend_caps_update` | `unitpost spend-caps update` |
| `organization_workspaces_list` | `unitpost org workspaces list` |
| `organization_workspaces_create` | `unitpost org workspaces create` |
| `organization_workspaces_get` | `unitpost org workspaces get` |
| `organization_workspaces_update` | `unitpost org workspaces update` |
| `organization_workspaces_close` | `unitpost org workspaces close` |
| `organization_workspaces_restore` | `unitpost org workspaces restore` |
| `organization_workspace_keys_create` | `unitpost org workspace-keys create` |
| `organization_webhooks_list` | `unitpost org webhooks list` |
| `organization_webhooks_create` | `unitpost org webhooks create` |
| `organization_webhooks_get` | `unitpost org webhooks get` |
| `organization_webhooks_update` | `unitpost org webhooks update` |
| `organization_webhooks_delete` | `unitpost org webhooks delete` |
| `organization_webhooks_rotate_secret` | `unitpost org webhooks rotate-secret` |
| `organization_webhooks_test` | `unitpost org webhooks test` |
| `organization_webhooks_list_deliveries` | `unitpost org webhooks list-deliveries` |
| `organization_webhooks_replay_delivery` | `unitpost org webhooks replay-delivery` |
| `organization_webhooks_flush` | `unitpost org webhooks flush` |
| `organization_usage_list` | `unitpost org usage list` |
| `organization_plan_quotes_create` | `unitpost org plan-quotes create` |
| `organization_plan_quotes_get` | `unitpost org plan-quotes get` |
| `organization_plan_quotes_confirm` | `unitpost org plan-quotes confirm` |
| `organization_shared_plan_get` | `unitpost org shared-plan get` |
| `organization_shared_plan_list_workspaces` | `unitpost org shared-plan list-workspaces` |
| `organization_shared_plan_add_workspace` | `unitpost org shared-plan add-workspace` |
| `organization_shared_plan_update_workspace` | `unitpost org shared-plan update-workspace` |
| `organization_shared_plan_remove_workspace` | `unitpost org shared-plan remove-workspace` |
<!-- /generated:cli-command-map -->
