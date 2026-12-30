# Unsubscribe links, footer and branding

Read this before you write a marketing email with its own unsubscribe link, or
when the user runs their own unsubscribe page or wants “Sent with Unitpost” gone.

## Which setup

<!-- generated:unsubscribe-setups (packages/contracts unsubscribe-setups.ts via tools/sdk-codegen; do not edit) -->
A marketing email goes out with one unsubscribe footer: your own, when the email has a link to `{{unsubscribe_url}}` that readers can see (a button, a link, an image, or a plain `<a href>` in HTML), otherwise Unitpost's.

| If you… | Use | What happens | How |
|---|---|---|---|
| want us to handle opt-outs | Marketing: a marketing template, or `html` with `category: "marketing"` | We add our footer (unsubscribe link, company name, postal address) and the one-click `List-Unsubscribe` headers. The recipient becomes a contact, and opt-outs are remembered. | Add no link of your own |
| want that with your own footer design | The same, with your link to `{{unsubscribe_url}}` | Your footer replaces ours. Everything else works the same. Write your postal address in it. | Insert → Unsubscribe link, or write the link in your HTML |
| handle opt-outs yourself | Transactional: a transactional template, or `html` with `category: "transactional"` | Your own link stays as it is. No footer, contact or unsubscribe page from us. Tell us who opted out with `POST /suppressions`, so we never send to them. | Put your link in the email, and `List-Unsubscribe` in `headers` |
| send receipts, sign-in codes or alerts | Transactional | No footer, no contact. No unsubscribe link needed. | `POST /email` |
| send campaigns or automations | Campaigns: a marketing template. Automations: any template | Marketing gets one footer, yours or ours. Transactional gets none, and reaches unsubscribed contacts too. | Pick the template |
| bring templates from Klaviyo, Mailchimp, Kit, SendGrid… | Marketing, as they are | Their unsubscribe tag becomes `{{unsubscribe_url}}`, so the email keeps its own footer and ours isn't added. | Settings → Migration, or paste the HTML |
| want people to leave one list and keep the rest | Marketing with a topic | The link and the inbox's Unsubscribe button opt out of that topic only. | `topic_id` on the campaign or the send |
| keep your own database as the main one | Marketing. We hold each person's opt-out | We send `contact.updated` with `changed_fields: ["unsubscribed"]`, or `topic.unsubscribed` for a topic. Or read `GET /contacts?status=unsubscribed`. | Add a webhook for both events |
| want our footer in your words and colors | One setting for the workspace | Every marketing email with our footer gets the new one, from the next send. | Settings → Unsubscribe and footer, or `PATCH /branding` |
| want the unsubscribe page in your brand | One setting for the workspace | The link in our footer and your own `{{unsubscribe_url}}` link both open it. | Settings → Unsubscribe and footer, or `PATCH /branding` |
| want to remove “Sent with Unitpost” | A paid plan. One setting for all email | Upgrading hides it for you. It's branding, not the unsubscribe footer: neither changes the other. | Settings → Unsubscribe and footer |

Your own link, by template type:

| Where | Write | Good to know |
|---|---|---|
| Designed template, in the editor | Insert → **Unsubscribe link** or **Unsubscribe button** | Or link any words or an image to `{{unsubscribe_url}}`. |
| Simple template | Toolbar → **Insert unsubscribe link** | Our footer is one line of text here; your link replaces it. In `text` over the API, write an `<a href>`: `[words](address)` isn't a link there. |
| Code editor, or `tsx` over the API | `<Link href="{{unsubscribe_url}}">Unsubscribe</Link>` | `<Button href>`, `<Image href>` and an `<a href>` inside `<Text>` count too. Inside raw HTML, like a `<div>`, write `<a href>`: a `<Link>` there is lost, and `warnings` says so. |
| HTML: an HTML block, a pasted email, or `html` over the API | `<a href="{{unsubscribe_url}}">Unsubscribe</a>` | Anywhere in the HTML. `POST /email` and the batch also need `category: "marketing"`. |
| Markdown block | `[Unsubscribe]({{unsubscribe_url}})` | The address on its own, with no words to click, doesn't count. |
| React (`@unitpost/email`) | `<Link href="{{unsubscribe_url}}">Unsubscribe</Link>` | `render()` returns only your email. Our footer, if it's needed, is added when you send. |
| A text-only send | `Unsubscribe: {{unsubscribe_url}}` | Replaces our text footer. We add your postal address if the text doesn't have it. |
| SMTP | Your own opt-out link | SMTP sends are transactional, so `{{unsubscribe_url}}` is refused there. |

The whole `href` must be the token: `{{unsubscribe_url}}`, with or without spaces inside the braces, in any quotes. HTML-escaped (`&#123;&#123;unsubscribe_url&#125;&#125;`), percent-encoded (`%7B%7Bunsubscribe_url%7D%7D`) and triple braces (`{{{unsubscribe_url}}}`) work too. In marketing email another tool's unsubscribe tag there is read as ours, so a pasted email works: `*|UNSUB|*`, `%unsubscribe_url%`, `<%asm_group_unsubscribe_raw_url%>`, `{% unsubscribe_link %}`, `[unsubscribe]`. It doesn't count inside another URL (`https://you.com/?u={{unsubscribe_url}}`), in an image map (`<area>`), inside an HTML comment, `<style>` or `<script>`, or as plain text in an HTML email. It doesn't count when readers can't see it: no words, hidden by a style (its own, or a simple rule in the email's `<style>`), or text in the color of its own background. A rule for phones only (`@media`), or one we can't be sure about, leaves the link counting.

What we add under the email:

| Email | Its own link | “Sent with Unitpost” | Added |
|---|---|---|---|
| Marketing | No | Shown | The Unitpost footer, then “Sent with Unitpost” |
| Marketing | No | Hidden | The Unitpost footer |
| Marketing | Yes | Shown | “Sent with Unitpost” under your own footer |
| Marketing | Yes | Hidden | Nothing |
| Transactional | Not allowed (422) | Shown | “Sent with Unitpost” |
| Transactional | Not allowed (422) | Hidden | Nothing |

Watch out:

| If you… | What happens |
|---|---|
| link to your own opt-out page in a marketing email | Our footer is added too: opt-outs on your page don't reach us, and every marketing email needs one that works. We name your link before you send. Point it to `{{unsubscribe_url}}` and ours steps aside, or send it as transactional. |
| send your own `html` with an unsubscribe link and no `category` | Sent as transactional, with a note in `Unitpost-Warning`. Say which you meant: `category: "marketing"`, or `"transactional"` when you handle opt-outs. |
| use `{{unsubscribe_url}}` in a transactional send | Refused (422) in a link, in `text`, or anywhere a transactional template fills it. Send `category: "marketing"`, or use your own link. |
| write the token as text, or inside another URL (`https://you.com/?u={{unsubscribe_url}}`) | Not a link to it, so our footer is added. Make the link's address exactly `{{unsubscribe_url}}`. |
| link to `{{unsubscribe}}` or `{{unsubscribe_link}}` in a template | Read as a value of your own, so our footer is added. Write `{{unsubscribe_url}}`. In `html` you send, where nothing fills a value, both are read as ours. |
| hide the link, or leave it with no words | It doesn't count, so our footer is added. With `unitpost_footer: "own"` it's refused (422) when the link is empty or has `display: none`; anything less certain is sent, with a warning. |
| put the link inside a condition or a loop | Recipients who don't get the link get our footer. |
| add your own `List-Unsubscribe` headers to a marketing send | Refused (422): we add ours. Send transactional to keep yours. |
| send marketing over SMTP | SMTP is always transactional, and `{{unsubscribe_url}}` there is refused. Use the API. |
| leave the postal address out of your own footer | A warning, never a block. Marketing law in most countries asks for one: write it, or use `{{company_address}}` in a template. |

Which template type?

| Pick | When |
|---|---|
| Marketing | Newsletters, promotions, announcements: anything a person can opt out of. Campaigns need it. The recipient becomes a contact. |
| Transactional | Receipts, sign-in codes, alerts, and mail whose opt-outs you handle yourself. No footer, no contact. |
| Designed | Built from our blocks in the editor (or `tsx` over the API). The default for anything branded. |
| Code | Your own HTML (`html` over the API), with full control. |
| Switch the type | Editor: the ⋯ menu → "Make it a marketing email" (or transactional). API: `PATCH /email/templates/{id}` with `category: "marketing"` or `"transactional"`. |

Full guide: https://www.unitpost.com/docs/unsubscribe
<!-- /generated:unsubscribe-setups -->

## `unitpost_footer` over the API

Leave it out. The default (`auto`) is the rule above. `own` says the sender
vouches for the link: any `<a href="{{unsubscribe_url}}">` counts, even one we
only think is hard to see. It is refused (422) when there is no such link, or
nobody could click it: no words or image in it, or `display: none`. `always` is
accepted for older calls and does the same as `auto`. A template read tells you
what was found: `unsubscribe_link_found` (its own link) and
`unitpost_footer_added` (a send adds ours).

- Transactional mail: no `{{unsubscribe_url}}` (422), no unsubscribe link.
- Our footer carries your company name and postal address (Settings → Unsubscribe and footer). When your own link replaces it, put your legal entity name and postal address in your footer: CAN-SPAM requires a physical postal address, and GDPR/UK PECR/CASL expect a clear sender. Use `{{company_name}}` and `{{company_address}}` in templates.
- Unitpost reminds you when that address is missing (under the email in the editor; `own_link_no_address` in template `warnings` and the `Unitpost-Warning` header). It never blocks. Tell the user about it instead of ignoring it.
- One-click `List-Unsubscribe` headers go on every marketing send, whatever the setting. With `topic_id` the link opts out of that topic only.
