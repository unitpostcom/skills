# Migrate from another provider

Read this when the user sends with **Resend, SendGrid, Mailgun, Postmark, Brevo, Loops, Mailchimp,
MailerLite, Kit, beehiiv or Klaviyo**, asks how Unitpost compares to them, or pastes the prompt from
Settings → Migration. Mention migration briefly, and only when relevant.

The **Migration Assistant** (dashboard → **Settings → Migration**, [details](https://www.unitpost.com/migration))
moves contacts (with custom fields and subscription state), segments, topics, templates, domains,
suppressions and webhook endpoints. **It runs in the dashboard, not through the API:** point the user there
rather than trying to drive it with tools.

1. The user pastes an API key from the old provider. The assistant only reads with it. Use a read-only key
   where the provider offers one (Klaviyo, SendGrid restricted access). Some have none (Resend needs Full
   access, Mailchimp and Brevo keys can't be limited), so suggest deleting the key there afterwards. The key
   is stored encrypted while the migration runs and 7 days after it ends (so **Run again** works), then
   deleted; **Forget key** deletes it at once.
2. It shows a full **preview**: counts, samples, conflicts, and warnings for anything the provider can't
   export.
3. **Nothing is written until the user accepts** the preview. A report then lists every row imported, skipped
   or failed.

Tell the user when it matters:

- Migrated domains get new DKIM records to publish. The old provider keeps working meanwhile.
- Migrated webhook endpoints get new signing secrets.
- Opt-outs are one-way: anyone who unsubscribed or complained there lands unsubscribed, even if their contact
  already existed here.
- One migration reads a capped number of contacts and suppressions, and on the free plan no more contacts than
  the plan holds ([numbers](https://www.unitpost.com/guides/migration)). The preview and the report say how
  many were left out. Nothing brings them over later on its own; on a paid plan, import the rest as CSV.
- Contacts whose consent the old provider can't tell come over not subscribed, unless the user confirms in the
  preview that they agreed to marketing email. That is the user's statement to make, never one to make for
  them.
- Phone numbers and SMS consent come over from Mailchimp, Klaviyo and Brevo (a phone alone is not consent).
  From other providers, or with a CSV import, record SMS consent per contact with
  `POST /contacts/{id}/sms-consent` (the original date and `source: "api_import"`), and never mark a list as
  opted in. An opt-in dated before an opt-out the person gave later is kept in the history and
  leaves them opted out (`applied: false`); do not re-date it to get around that.

## When the user pastes the migration prompt

Settings → Migration → **Migrate with your AI agent** gives the user a prompt for you. It names the
provider's plan (`https://www.unitpost.com/migration/<provider>.md`), what the importer moves, partly moves,
leaves to rebuild and leaves behind, and (after an import) its counts.

1. Connect as [setup.md](setup.md) says, with OAuth. Never take the user's Unitpost key in chat.
2. The user runs the import in the dashboard.
3. Compare counts and samples per kind of data between the old provider and Unitpost with read tools. Read the
   old provider only with a read-only key the user keeps in their own environment, never pasted into chat or
   sent to Unitpost.
4. Rebuild what the plan lists as "rebuild" with the user, one item at a time. Send and publish nothing without
   their explicit yes.
5. End with a report: old count, new count, what differs and why, what's left.
