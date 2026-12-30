# Use the CLI

Read this before you write a `unitpost` command you haven't checked with `--help`, or a
script that runs one. Install and sign-in: [setup.md](setup.md#cli). Every command:
[cli-commands.md](cli-commands.md). Docs: [CLI](https://www.unitpost.com/docs/cli).

Contents: [Name a command](#name-a-command) · [Files and flags](#files-and-convenience-flags) ·
[Scripts and CI](#scripts-and-ci) · [Exit codes](#exit-codes) ·
[Credentials](#credentials-and-profiles) · [Safety](#cli-safety)

## Name a command

Every command is one `/api/v1` operation, named like the MCP tool and the SDK method:

| Surface | Form |
|---|---|
| MCP tool | `email_templates_create` |
| SDK method | `unitpost.email.templates.create(...)` |
| CLI command | `unitpost email templates create` |

Some differ (`contact_imports_create` is `unitpost contacts imports create`):
[cli-commands.md](cli-commands.md) lists every one that does.

**When you don't know a flag, ask the binary.** `unitpost --help` lists the resources,
`unitpost <resource>` its commands, and `unitpost <command> --help` the flags, enum values
and what is required. Path parameters are positional; flags carry the body and the query:

```bash
unitpost email campaigns validate cmp_123
unitpost segments members add seg_vip --contact con_456
unitpost contacts list --limit 50
```

The CLI's own utilities are `unitpost login`, `logout`, `whoami`, `doctor` (diagnoses the
version, credential, storage and API reachability), `open` (the dashboard),
`completion bash|zsh|fish`, and `unitpost auth list|switch|rename|remove`.

**`Unknown command`, or an SDK without a method:** the installed version can be behind the
API.
Compare `unitpost --version` with `npm view unitpost-cli version` (the SDK: its registry's latest) and upgrade.
What the API can do is what the [API reference](https://www.unitpost.com/docs/api) and the
MCP tool list say. Until the upgrade, call the endpoint over HTTP with an API key.

## Files and convenience flags

These flags fill fields the operation already has. `--help` lists them under "Convenience
flags".

| Flag | Available on | Becomes |
|---|---|---|
| `--tsx-file <path>` | email templates create/update | the Design body (component TSX; `-` reads stdin) |
| `--html-file <path>` | email send, email templates create/update | the HTML body (`-` reads stdin) |
| `--text-file <path>` | email send, email templates create/update | the plain-text body (`-` reads stdin) |
| `--attach <path>` | email send | an attachments entry (filename + base64); repeatable |
| `--template-id <id>` | email send | the template object's id |
| `--var name=value` | email send | a template variable (always a string); repeatable |
| `--data <json>` | email send | template data as one JSON object (inline, `@file.json`, or `-`): lists and objects for a template with logic; a `--var` key wins over it |
| `--file <path>` | email batch, contacts imports create | the array/payload the operation expects; for an import, a `.csv` works too (header mapped like the dashboard: email, first name, last name, unsubscribed, subscribed / opt in) |
| `--custom-column <header>` | contacts imports create (CSV) | also import that column as a custom field; repeatable, `*` = every other column |
| `--column "<header>=<target>"` | contacts imports create (CSV) | map one column: `email`, `first_name`, `last_name`, `tags`, `subscribed`, `unsubscribed`, `opted_out` (a date or a reason: filled = opted out), `field`, `field:<name>[:type]`, `skip`; unmapped columns follow the dashboard's guess |
| `--split` / `--no-wait` | contacts imports create (CSV) | run a file past the rows per import as several imports; return once queued instead of waiting for the result |

```bash
unitpost email send --from you@yourdomain.com --to customer@example.com \
  --subject "Your invoice" --html-file ./invoice.html --attach ./invoice.pdf

unitpost email send --from you@yourdomain.com --to eve@example.com \
  --template-id tmpl_123 --var plan=Pro

unitpost email send --from orders@yourdomain.com --to eve@example.com \
  --template-id tmpl_order --data @order.json   # {"order":{…},"items":[…]}

unitpost email batch --file ./emails.json
cat ./contacts.json | unitpost contacts imports create --file -
```

`--body <json>` (inline JSON, `@file.json`, or `-`) sets a whole request body instead of
flags.

## Scripts and CI

- **Set `UNITPOST_API_KEY`** in CI: no `login`, no prompts, and it beats any saved profile.
- **Piped output is always JSON on stdout.** Progress and diagnostics go to stderr, so
  `unitpost email send … | jq -r .id` is safe. `--json` forces JSON in a terminal, `--quiet`
  suppresses progress (and implies `--json`), `--no-color` / `NO_COLOR` strip escapes.
- `-q` is `--quiet`, not a search. Search a list with `--search`, and look a contact up with
  `contacts list --email <address>`.
- **Sends carry an automatic `Idempotency-Key`** (`email send`, `email batch`, `sms send`;
  override with `--idempotency-key`), so a retried command replays instead of sending twice.
- **Retries:** a read or one of those sends retries `429` and `5xx` after `Retry-After`. Any
  other write retries only a `429`. `--dry-run` shows `retry_safe`.
- The API checks permissions, not the CLI: a key without `emails:send` gets a `403`.

```bash
ID=$(unitpost email send --from you@yourdomain.com --to customer@example.com \
       --subject "Receipt" --html "<p>Thanks</p>" | jq -r .id)
unitpost email get "$ID" | jq -r .status
```

## Exit codes

| Code | Meaning | Do |
|---|---|---|
| `0` | Success | |
| `1` | The API or sign-in refused it | Read the error. A `403`, `409` or `422` won't fix itself |
| `2` | The command was wrong: unknown command, missing required flag, or a destructive command with no way to confirm | Fix the command. Retrying is pointless |

## Credentials and profiles

The first one found wins: `--api-key <key>` (one invocation), then `UNITPOST_API_KEY`, then
the saved sign-in of the active (or `--profile <name>`) profile.

- `unitpost login` signs in with OAuth. It asks for every permission the commands use except
  six off by default (`branding:write`, `integrations:manage`, `apikeys:read`,
  `activity:read`, and the money ones `sms:purchase`, `spend_caps:write`). The user can untick
  any of them.
- Don't pass `--scope` unless the user asks for a narrower sign-in: it replaces the sign-in with
  just what it names, and one that would drop permissions needs `--replace`.
- `403 insufficient_scope` names the missing permission and the command that adds it:
  `unitpost login --add-scope <permission>` (CLI 0.9 or later). It keeps what the sign-in has.
  The two money ones still need the user's tick.
- `--no-browser` prints the URL for an SSH session. After approving, the user pastes the
  `http://127.0.0.1:…/callback` address their browser lands on back into that terminal.
- The token goes to the OS secret store (macOS Keychain, Secret Service on Linux, DPAPI on
  Windows; a `0600` file where there is none) and refreshes by itself.
- `unitpost whoami` reports the source, workspace, scopes, expiry and what the sign-in lacks,
  never the secret. The user sees and revokes sign-ins in Settings → Authorized apps.
- Each workspace is a profile (`unitpost auth list|switch|rename|remove`). Check which one is
  active before a write.

## CLI safety

- **A real send is a real send.** `unitpost email send`, `unitpost email batch`,
  `unitpost email campaigns send` and `unitpost sms send` reach real people with no undo.
  The [rules in SKILL.md](../SKILL.md#rules-that-prevent-real-mistakes) apply here too.
- **Destructive commands prompt.** Every delete asks for confirmation. `--yes` skips the
  prompt; in CI or a pipe, a destructive command without `--yes` fails instead of going ahead.
  Pass `--yes` only when the user agreed to that delete.
- **Never put a key in a command you show the user.** Leave `--api-key` out: the CLI finds its
  own credential. If it has none, tell them to run `unitpost login`. Don't paste a resolved key
  into a snippet, a log or a commit.
