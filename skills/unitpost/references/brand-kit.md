# Brand Kit

Read this before you design an email, or when the user wants to save or import their brand.

A Brand Kit holds the brand's tone, about, voice notes, labeled colors, pinned logos, graphics and
backgrounds (Library images, up to 12), and core pages (up to 40). A workspace has one; another brand has a
workspace of its own. An older workspace can have several, with one as the Default. The user edits it in
Settings → Brand. Reference:
[Brand kits](https://www.unitpost.com/docs/email/brand-kits).

**Read it before you author anything:** `brand_kits_list`, then `brand_kits_get` (`templates:read`). Take its
colors, fonts (`heading_font`, `body_font`), logo, voice and links into the email ([templates.md](templates.md#design-emails-tsx)). Never invent
them.

**Nothing in it yet?** With no colors, logo or fonts, a designed email or a picture comes out neutral. Ask once
for the brand's website before the first one, import it (below), and read it when it's in. Go on without when the
user says so, gave a color or a style, or only changes an email that exists.

**Change it:** `brand_kits_update`, `brand_kits_add_graphic` (a public https image; an SVG is stored as a PNG),
`brand_kits_reset` to start over. `brand_kits_create` names the kit while it is empty, and is a 403
`limit_reached` after. `brand_kits_set_default` and `brand_kits_delete` are for a workspace with several.

**Set its fonts:** `heading_font` and `body_font` on `brand_kits_update`, by name (`Inter`): an email-safe font,
or a [Google Font an email can load](https://www.unitpost.com/docs/email#tpl-fonts). Another font is refused.
Gmail and Outlook show the fallback each font comes with. Changing them changes no existing template.
`extracted.fonts` lists the brand's own fonts by name, loadable or not (up to 8), and `extracted.site_fonts` says
which of them its site sets headings and text in. An import fills all four, and keeps a font someone picked.

**What starts in it:** a new blank template, a gallery copy (`email_templates_from_library`), a layout and
`design_library` samples take the Default profile's fonts, first color, logo and name. A `tsx`, `html` or `text`
body you send is kept as sent: put the brand in it yourself. Saved templates never change with the profile.

**Put a logo on the right background.** Each graphic's `canvas` says what it needs to be seen: `light` (dark
ink), `dark` (white ink: it vanishes on white), `any` (reads on both), `own` (it has its own background), or
null when that can't be told. Its `aspect` is its width over its height: pass both to `design_library`, as
`logo_canvas` and `logo_aspect`, and a wide logo isn't squeezed or followed by the name it already holds.

**Import it from a website:** `brand_kit_imports_create` with `url` (or pasted `text`) fills the Brand Kit. One
that is set up already is a 409 and nothing starts: send its id as `brand_kit_id` to replace it, only when the
user wants that: it overwrites the kit and no copy is kept. For another brand, make another workspace. With `review: true` it starts, and `brand_kit_id` can wait for the accept. It returns `{ id: "bki_…", status: "pending" }` at once; the crawl usually takes under a minute.
Follow it with `brand_kit_imports_get`, and say the import started, not that the kit is saved. An import never
adds a sending domain: that's `email_domains_create`.

A workspace can start 20 imports an hour and 30 a day by default; accepting one doesn't count. A 429 started
nothing and nothing queues it: wait as long as `retry_after_seconds` says, and don't import the same site again
to change a detail, use `brand_kits_update`.

Writes need `branding:write`, which no key preset grants (the older `brand_kits_import` tool also takes
`templates:write`).

**In the dashboard**, Ask Unit reads the Default profile when it writes an email, can import and edit profiles
after the user confirms, and keeps per-user preferences in Unit Memory (Settings → AI Memory).
