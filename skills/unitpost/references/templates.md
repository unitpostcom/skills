# Email templates

Read this before you create, edit, convert, publish or test an email template.
SMS templates are plain text: see [sms.md](sms.md).

Contents: [Pick the editor](#pick-the-editor) · [Edit](#edit-a-template) ·
[Design](#design-emails-tsx) · [Logic](#template-logic-loops-conditions-filters) ·
[Test](#check-and-test) · [Copies and category](#copies-and-category) ·
[Code](#code-emails-html) · [Simple](#simple-emails-text)

## Pick the editor

Every template read says which editor a template is in (`editor`).

| Editor | Body field | Use it for |
|---|---|---|
| **`design`** (default) | `tsx` | Anything branded: newsletters, announcements, promos, welcome, product and receipt emails. The dashboard's Design tab edits it visually. |
| **`simple`** | `text` | A plain, personal note that reads like it was typed in Gmail. |
| **`code`** | `html` | Only when the user asks for HTML or brings their own. The Design tab can't edit it piece by piece. |

A newsletter is Design; "a quick note from me" is Simple. When the ask doesn't
settle it, ask once, with that trade-off, and recommend Design.

**Keep a template's editor when you update it.** Another body field switches it
(a `tsx` write says so in `warnings`), and `editor` alone converts the current
body: design to code renders it to HTML, code to design rebuilds components where
the HTML maps, anything to simple flattens it to plain lines (loops and conditions
stay). Switch only when the user asks.

## Edit a template

1. `email_templates_get` returns the current body.
2. `email_templates_update` with `edits`: `[{ find, replace }]`, each `find`
   copied exactly from the `tsx`, `html` or `text` you read. The rest stays as it
   is, in any editor. Change only what the user asked for. Send a whole body only
   for a new or redesigned email.
3. Read `warnings` (something changed that you didn't write: tell the user) and
   `design_hints` (fix every `fix` hint with one more update).
4. **Undo**: pass the answer's `previous_version` to
   `email_templates_restore_version`. It puts back exactly what was there, on a
   draft too. Keep that number: `email_templates_list_versions` lists only
   what was published.

A content edit, a restore and an unpublish are a `409` while a live campaign
renders the template. `email_templates_usage` tells you first (`can_edit_content`).

A template is a draft until you publish it (`status: "published"`), and a draft
can't be sent. One whose logic doesn't parse can't be published: the `422` names
each problem and where it is.

## Design emails: `tsx`

Write the email as `@unitpost/email` components inside **one `<Email>` element**
whose attributes set the page:

```tsx
<Email background-color="#f4f4f5" body-color="#ffffff" content-width={600}
       body-padding={0} body-radius={16}
       text-color="#18181b" link-color="#4338ca"
       category="marketing" preview-text="A new inbox, campaign guardrails and a CLI">
  <Section padding-x={32} padding-y={32}>
    <Text color="#4338ca" font-size={12} font-weight="600" letter-spacing={0.72}>NEW</Text>
    <Heading level={1} font-size={28}>What we shipped in October</Heading>
    <Text font-size={16} color="#3f3f46">Hi {{first_name}}, here's what's new.</Text>
    <Button href="https://acme.com/changelog" background-color="#4f46e5" text-color="#ffffff">See everything</Button>
  </Section>
</Email>
```

**Work in this order:**

1. **Brand.** `brand_kits_list`, then `brand_kits_get`
   ([brand-kit.md](brand-kit.md)). Take its accent, logo, voice and links from
   there; never invent colors or image URLs.
2. **Recipe.** `design_library` with topic `guide` and `key` set to the email
   type: `welcome`, `receipt`, `sign-in-code`, `password-reset`,
   `product-launch`, `newsletter`, `promo`, `re-engagement` or `event-invite`. Pass
   the kit's `accent`, `logo` (`/img/{id}` from `graphics`), `brand`, `website`,
   `body_font` (as `font`) and `heading_font`. It returns the section order, copy
   rules and a **complete starter email** in those colors and fonts. Rewrite its copy, keep the structure.
3. **No recipe fits?** Compose from ready-made bands: topic `layouts` for the
   catalog, `layouts` with a `key` and the same kit values for one band's TSX. Topic `components` has every
   prop (key `Email` for the page attributes). Previews:
   [unitpost.com/components](https://unitpost.com/components#layouts). Finished
   designs to copy: [template gallery](https://unitpost.com/templates/gallery).

**Rules that prevent refused or broken emails:**

- `<Email>` attributes: `background-color` (the backdrop), `body-color` (the
  card), `content-width` (560–640 reads best), `body-padding` (0 lets
  full-width sections reach the edges), `body-radius`, `body-border-width` /
  `-style` / `-color`, `font-family`, `heading-font-family`, `text-color`, `link-color`,
  `preview-text`, `category`. Or pass a `theme` object with the same settings
  in snake_case (`{ background_color, body_radius, body_border: { width, color }, … }`);
  it wins over `<Email>`. Leave one out and the template keeps its current
  value (a new template starts from the Unitpost brand theme).
- Structure: `<Section>` holds leaf blocks and nested `<Section>`s, never a
  `<Row>`; `<Row>` holds only `<Column>`s. Bold and links inside `<Text>` are
  inline `<strong>` / `<em>` / `<a href>`, and `<br />` for a line break inside
  one `<Text>` (a new line in the TSX is only a space); no Markdown, no
  `<html>` / `<body>`.
- A picture behind words goes on the `<Section>`:
  `background-image={{ src: "/img/img_…", size: "cover", position: "center" }}`,
  always with a `background-color` the words read on: it shows where pictures are
  off. Never a CSS `background-image` in `custom-css` (Outlook drops it).
- It isn't run as React. Write words without braces: `{"Hi"}`, `{" "}` and
  `{/* note */}` reach the reader as typed. Padding is `padding-y={16}` and
  `padding-x={32}`, or `padding={{ top: 16, bottom: 16 }}`; `padding="16"` and
  `padding-top={16}` are ignored.
  A pill label is a `<Text>` with
  `custom-css="display:inline-block; padding:4px 10px; border-radius:999px; background-color:#f5f5f4"`.
- Fonts: an email-safe font, or a Google Font over one:
  `font-family="'Inter', Arial, Helvetica, sans-serif"`. [These Google
  Fonts](https://www.unitpost.com/docs/email#tpl-fonts) load. Apple Mail, Samsung
  Email and Thunderbird show the font; Gmail, Outlook and Yahoo show the fallback,
  so the email has to look right in it. Any other font isn't loaded, and `warnings`
  says so. Never add a `<link>` or `@import`: it is removed. In a Code email, put an
  `@font-face` rule in a `<style>` block.
- Images: `/img/{library_image_id}` from Brand Kit `graphics`, an `https://` URL
  the user gave, or our hosted icons and placeholders (`design_library` topic
  `assets`). With no real picture, design without photos. Use a placeholder only
  where the user must supply one, and say so.
- Don't write an unsubscribe link unless the user wants their own footer:
  marketing templates get the managed footer at send. For their own footer,
  use a `<Link>` or `<Button>` to exactly `{{unsubscribe_url}}`, with words,
  not hidden (and add their postal address); in `html`,
  `<a href="{{unsubscribe_url}}">`. Ours is then left out. Never invent an
  unsubscribe URL.

**Pictures you draw.** When an email needs a picture nobody supplied (no
Brand Kit graphic, no image from the user) and you can run code, draw it:
HTML/CSS or SVG, rendered to a static PNG at 2× the width it shows at
(1120 × 640 for a 560 px email) in a headless browser. Upload it with
`files_create` (an upload session for a local file), then
`library_images_create` with `alt`, and put the returned `path` in
`<Image src>` with the same alt. The user's own style or art wins;
otherwise keep it simple: one idea per picture, a few flat shapes on the
email's background, words in the Brand Kit's fonts, its accent on the one
element that matters and neutrals elsewhere (white cards with a soft shadow for a product moment,
outline shapes and pill bars for a general idea), no photos, glow, hue
gradients or 3D. Words in it only at 16 px or more, and never the only place
the message is, since many inboxes hide images. No invented numbers or
screens the product doesn't have.

## Template logic: loops, conditions, filters

Use it when the email depends on per-send data (an order's lines, a cart, a line
only when there's a discount code). It is Liquid-compatible and works in every
editor. Give `sample_data` on create: example JSON for the preview and tests.

```liquid
Order #{{ order.number }}
{% for item in items %}
{{ item.quantity }} × {{ item.title }}: {{ item.price | times: item.quantity | money: order.currency }}
{% endfor %}
{% if order.discount_code %}Code {{ order.discount_code }} applied.{% endif %}
Total: {{ order.total | money: order.currency }}
```

**Read the field's type before you write a condition.** `contact_fields_list`
returns it for contact fields; `data_schema` on the template (or its
`sample_data`) for data you pass. A write's `warnings` name a condition that
doesn't fit its contact field's type, with the one to write.

| Type | Is it a yes / this value | Has any value |
|---|---|---|
| Yes/No | `vip == true` | `vip != nil` |
| Text | `plan == "pro"` | `plan != blank` |
| Number | `score > 90` | `score != blank` |
| Date | `renews_on <= "2026-12-31"` | `renews_on != blank` |
| List | | `items != blank` |

`vip == "yes"` is never true. `blank` counts a No as empty, so `vip != blank` is false for everyone who said No.
A Yes/No default needs `allow_false`: `{{ vip | default: true, allow_false: true }}`,
or `default` replaces a No.

- **A contact's custom field** is `{{ plan }}` or `{{ contact.plan }}`.
  `contact.custom_fields.plan` is refused.
- **Where a tag can stand.** `{{ … }}` and `{% … %}` go in text or inside an
  attribute's quotes. A tag between a component's or element's attributes is a
  `422`: put the condition around the whole element.
- **In `tsx`** use `<Loop each="items" as="item" max={4}>…{{ item.title }}…</Loop>`
  and `<Condition if="order.discount_code != blank">…</Condition>`. A Loop shows 20
  items unless you set `max` (up to 100): set it for a receipt. For else-if and
  otherwise, give the Condition `<Branch if="…">` children; a last `<Branch>` with no
  `if` is otherwise. Neither adds anything of its own to the email, and each holds
  what its parent may hold (rows only at the top level). Neither can wrap a
  `<Column>`: put it inside the column, or around the whole `<Row>`. To repeat
  bold or linked words, put the `<Loop>` around the `<Text>`.
- **It is not JSX or Handlebars.** What doesn't parse is a `422` that says what to
  write. These save, with a line in `warnings`, and then do the wrong thing:

  | Instead of | Write | What happens to it |
  |---|---|---|
  | `<Branch if="Otherwise">`, `{% if else %}` | A last `<Branch>` with no `if`. In text and HTML, `{% else %}` | Nobody sees that part |
  | `<If condition="…">`, `<Else>`, `<For each="…">`, `<Condition test="…">` | `<Condition if="…">`, `<Loop each="…" as="item">`. With an else: `<Condition><Branch if="…">…</Branch><Branch>…</Branch></Condition>` | Ignored: its blocks show as if it weren't there |
  | `{plan}`, `{vip && …}`, `{items.map(…)}` | `{{ plan }}`, `<Condition if="vip">…</Condition>`, `<Loop each="items" as="item">…</Loop>` | Printed as written |
  | Another tool's tags: `*\|FNAME\|*`, `%FIRST_NAME%`, `[[first_name]]` | `{{ first_name }}`, and `{{unsubscribe_url}}` for its unsubscribe tag | Printed as written |
  | `{{ day \| date: "MMMM D" }}`, `{{ day \| date: "YYYY-MM-DD" }}` | `{{ day \| date: "%B %-d" }}`, `{{ day \| date: "%Y-%m-%d" }}` | The letters print, not the date |
  | `plan == pro`, `{% when pro %}` | `plan == "pro"`, `{% when "pro" %}` | Compared with a variable called `pro` |
  | `plan == "pro" or "max"` | `plan == "pro" or plan == "max"` | Always true: everyone sees it |
  | `{{ first_name or "there" }}`, `{{ first_name \|\| "there" }}` | `{{ first_name \| default: "there" }}` | `or` prints "true". `\|\|` is refused |
  | `items.length > 0`, `items.count > 0` | `items.size > 0`, `items != blank` | Never true |

  [All of them](https://www.unitpost.com/docs/email#tpl-logic-mistakes).
- **Line items.** A Loop repeats each item's padding and margins
  too, so put the Loop at the top level and make a line item one `<Row>` with
  padding-y of about 10 and padding-x 8 less than the bands' (its `<Column>` adds
  8 on each side), with `margin-bottom={0}` on the last block in it (about 20px
  between lines); never a padded `<Section>` per item.
- **See all.** To show part of a list and link to the rest, put a `<Condition>` on
  the list's size right after the `<Loop>`, with the same number as its `max`:
  `<Loop each="products" as="item" max={4}>…</Loop><Condition if="products.size > 4"><Link href="{{ collection_url }}">See all {{ products.size }} products</Link></Condition>`.
  The same Condition can say `and {{ products.size | minus: 4 }} more`. A filtered
  list is counted after its filter: `products | where: "in_stock" | size > 4`. A
  grid counts its items, not its rows: with `products | batch: 2` and `max={2}`,
  `products.size > 4`.
- **A value is data.** It never runs, and markup in it is escaped unless the
  template says `| raw`. Text inside `{% raw %}…{% endraw %}` prints as written;
  when `warnings` says a write kept some that way, remove the wrapper in a later
  update to run it.
- **Money and dates.** `money` takes units (19.90), `money_from_cents` cents
  (1990). Send a price as `129.5` or `"129.50"`: with a currency sign or a comma
  `money` fails that email, and `>=` is false. `date` prints in UTC unless `timezone:` names a zone.
  A Date field with no filter prints as `2024-03-01T00:00:00.000Z`: write
  `{{ contact.renewal_date | date: "medium" }}`.

**Where the data comes from:**

| Sent by | What the template can read |
|---|---|
| One send, a batch item, a test send | The JSON in `template.variables` (up to 100 KB with lists or objects), plus the recipient's contact |
| A campaign | Contact fields only: conditions work, there is no list to loop over |
| An automation's email step | What its mappings pass, plus the contact; never `event.*` directly. `{ "items": "event.data.line_items" }` passes a list, `{ "event": "event.data" }` the whole payload (then `{{ event.line_items }}`). A mapping with a `fallback` passes text, so give a looped list no fallback |
| SMTP, or a send without a template | No logic |

The contact fills `first_name`, `last_name`, `email`, its fields, `contact.tags` (a
list) and `contact.commerce.*`. `unsubscribe_url` exists only in marketing to one
contact.

Every operator and filter: the MCP resource `unitpost://templates/logic`,
`design_library` topic `logic`, or
[Operators](https://www.unitpost.com/docs/email#tpl-operators). Walkthrough:
[Dynamic templates](https://www.unitpost.com/docs/dynamic-templates).

## Check and test

1. `email_templates_get` returns `data_schema` (each path, its type, whether it's
   optional) and `example_data`. Build `template.variables` from them.
2. `email_templates_render` with `variables` answers `outcome`: `rendered`,
   `missing_data` (with `missing_variables`), `skipped` (the template's
   `{% skip %}`), `render_error` or `render_timeout`. A send with a missing required
   path is a `422` naming it, and nothing sends.
   A template's finished HTML is at most 1 MB with Unitpost's footer, and it renders in at most 2 seconds of processing time. Past either, the call is a `422` `template_render_error` and nothing is sent; show fewer items.
3. `email_templates_test_send` sends a real email: confirm the recipient, and send
   an `idempotency_key`. It goes to anyone once a sending domain is verified, else
   only to a teammate (another address is a `403`). A test with missing data still
   goes out, with the tags as written; the real send would be refused.

CLI: `unitpost email send … --template-id tmpl_123 --data @order.json`.

## Copies and category

- `email_templates_duplicate` copies one into a draft;
  `email_templates_from_library` adds a gallery email by `slug`, in the default
  Brand Kit's fonts, color, logo and name. Send an `idempotency_key` on both.
- A campaign sends only a template whose `category` is `marketing`. Change it with
  `category` on `email_templates_update`.

## Code emails: `html`

Write simple, email-safe HTML (tables for layout, inline styles, hosted
`https://` images) and send it as `html`; it's kept as is. In a codebase,
`render()` from `@unitpost/email/react` makes that HTML from the same components:

```tsx
import { Email, Section, Heading, Text, Button, render } from "@unitpost/email/react";

const html = render(
  <Email backgroundColor="#f5f5f4" bodyRadius={16}>
    <Section paddingY={32}>
      <Heading level={1}>Welcome, {"{{first_name}}"}</Heading>
      <Text>Thanks for joining {"{{product_name}}"}.</Text>
      <Button href="{{cta_url}}">Get started</Button>
    </Section>
  </Email>,
);
// `{"{{token}}"}` is the valid JSX form of a send-time merge field.
// No React: parseTsx(`<Email …>…</Email>`) then renderToHtml.
```

The package is MIT-licensed and works **standalone**: you can render email
HTML with it even when the user doesn't send through Unitpost
(`npm i @unitpost/email zod`, source: https://github.com/unitpostcom/email).

## Simple emails: `text`

A **`simple`** template (its `kind` says `simple`; the other two say `designed`)
has no layout and no brand band. Pass **`text`** instead of `html` or `tsx`
(exactly one body field), and **keep its kind** when you update one.
`email_templates_get` returns its current `text`; it is null when the email holds
something the format can't carry (an indented line). Then write a whole new `text`
only if the user agrees, or leave that edit to the dashboard.

`text` is what a person types into a compose box, and it can carry everything
the Simple editor can:

- one line per line; a **blank line** between paragraphs; blank lines are the
  only spacing;
- `- ` (or `* `) bullets and `1. ` numbers for lists, one item per line;
- inline `<b>`, `<i>`, `<u>`, `<s>`, `<a href="…">`, and `<br>` for a line
  break inside a line;
- colour, highlight, size and font with one span:
  `<span style="color:#cc0000; background-color:#fff3a0; font-size:18px; font-family:Georgia">…</span>`
  Sizes snap to Gmail's Small 13px / Normal / Large 18px / Huge 24px; fonts
  are Arial, Helvetica, Verdana, Tahoma, Trebuchet MS, Georgia, Times New
  Roman, Courier New, or a Google Font we load. A title is `<b><span style="font-size:24px">…</span></b>`
  on its own line;
- alignment: wrap one whole line in `<div style="text-align:center">…</div>`
  (or `right`);
- an image alone on its own line: `<img src="/img/{id}" alt="…" width="400">`
  (optionally inside `<a href>`); `src` is a library `/img/{id}` or an
  `https://` URL. Never invent one;
- `{{first_name}}`-style variables anywhere.

**Not supported** (removed when the template is saved, so don't send them):
headings (`<h1>`…), layout (sections, columns, spacers, buttons, dividers),
`@unitpost/email` components, `<p>` / `<div>` / `<table>` / `<ul>`, any other
CSS, and Markdown: `**bold**` and `[link](url)` stay literal, exactly as they
would in Gmail, Outlook or Spark.

It sends as a bare mail-client fragment (`<div dir="ltr"><div>…</div></div>`):
no doctype, tables, widths or background. Marketing templates end with one
plain footer line (sender · Unsubscribe · Sent with Unitpost) added at send
time — never write it yourself. Max 20,000 characters. Use `tsx` (Design) for
anything designed.
