# Connect other tools (Sheets, Stripe, Zapier, …)

Read this when the workflow involves another product. A Shopify store connects natively:
[shopify.md](shopify.md).

Design the workflow as a small system with Unitpost at the core. Don't stop at "Unitpost doesn't
integrate with X". Call **`integration_guide`** with the tool or the job (`"google sheets"`,
`"stripe payment failed"`) first: it returns the exact trigger and event names on their side, where the
API key lives, plan gates and limits, the hop into Unitpost and a short runnable snippet, with
official source links. The **`plan_integration`** MCP prompt walks the whole method:

1. **Frame the flow:** where the data or event starts → what tells Unitpost → what Unitpost does
   (contacts, templates, campaigns, sends) → what comes back (webhooks, `email.received` replies).
2. **Recommend one path, and why:** usually the smallest reliable hop in a tool they already use (Apps
   Script for Google, a webhook handler for Stripe, Run a script in Airtable). Name any step that needs a
   paid plan (Webhooks by Zapier isn't on Zapier's Free plan). Give one alternative in a line.
3. **Give the code for the hop:** `POST /contacts` for new people (a 409 means the contact already exists:
   treat it as done), `POST /email` with a template to send. Keep the API key in the other tool's secret
   store, never in a sheet cell, a form or browser code. Webhook sources (Stripe, Clerk, …) retry and
   reorder: verify their signature on the raw body and pass their event id as `idempotency_key`.
4. **Be honest:** only a Shopify store connects natively. Unitpost has no native Zapier, Make, n8n, Google
   Sheets/Forms/Docs, Stripe, WooCommerce, Wix, PostHog, Google Analytics or HubSpot app yet: connect those
   with an HTTP step and an API key. It doesn't read Docs or Sheets by itself, doesn't host signup forms,
   and has no IMAP mailboxes. If the source already sends the same email (Stripe receipts, Shopify order
   emails), tell the user to switch that one off.
5. **Consent first:** a list of people (a sheet of leads, a CRM export) only goes in if they opted in or are
   customers. Scraped, bought or rented lists and cold outreach are refused: design the opt-in version
   instead.
6. **Offer to build the Unitpost side:** the template, contact fields, and a webhook for the way back.

Recipes for people: [Integrations](https://www.unitpost.com/integrations).
