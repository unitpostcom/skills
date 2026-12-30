# Connect to Unitpost

Read this when nothing is connected yet, when a tool you need isn't in your
list, or when the user asks how to set up MCP, REST, an SDK, the CLI or SMTP.

Contents: [MCP](#mcp-preferred) · [REST](#rest-api) · [SDKs](#sdks) ·
[CLI](#cli) · [SMTP](#smtp-relay)

## MCP (preferred)

Workspace tools are named `resource_action` (`email_send`,
`email_campaigns_send`, `email_domains_verify`) and each one is one API
operation.

| | |
|---|---|
| **Endpoint** | `https://mcp.unitpost.com/mcp` (streamable HTTP) |
| **Auth (recommended)** | OAuth 2.1: add the URL, approve in the browser, no key to copy |
| **Auth (legacy)** | `Authorization: Bearer pk_live_…`, an API key from **https://www.unitpost.com → Settings → API keys** |
| **Auth (organization key)** | `Authorization: Bearer ok_live_…`, a platform's organization key; that connection lists only the `organization_*` tools and `docs_search` (see [organizations.md](organizations.md)) |
| **Toolsets (optional)** | `?toolsets=default,campaigns` on the URL, or an `X-MCP-Toolsets` header; `all` for every tool; `?readonly=1` for read-only tools |

With no parameters the server lists its default tools, not all of them. The
rest come in groups: `audience`, `templates`, `campaigns`, `sending`, `inbox`,
`domains`, `workspace`, `sms`, `automations`. When a tool named in this skill
isn't in your list, reconnect with its group in `?toolsets=`, or with `all`.

**Where to connect** (full steps: `https://www.unitpost.com/docs/ai/<client>`, for example [Cursor](https://www.unitpost.com/docs/ai/cursor)):

- **Claude Code**: `claude mcp add --transport http unitpost https://mcp.unitpost.com/mcp`, approve in the browser
- **Claude Desktop**: **Settings → Connectors → Add custom connector**, paste the URL, approve in the browser
- **ChatGPT**: add the URL as a custom connector, approve in the browser
- **Codex** (CLI, IDE extension and app share `~/.codex/config.toml`): `codex mcp add unitpost --url https://mcp.unitpost.com/mcp` opens the browser to approve; `codex mcp login unitpost` signs in again. In the app: **Settings → MCP servers → Add server → Streamable HTTP**, then **Authenticate**
- **Copilot / VS Code**: `.vscode/mcp.json` with the URL, approve in the browser
- **Cursor**: add the server URL, approve in the browser (OAuth, incl. reconnect). Legacy: `~/.cursor/mcp.json` (or `.cursor/mcp.json`) `url` + `headers.Authorization` with a key
- **Gemini / Windsurf**: server URL with OAuth where supported, else `headers.Authorization` with a key
- **Legacy key configs**: `~/.codex/config.toml` (`bearer_token_env_var = "UNITPOST_API_KEY"`), `~/.gemini/settings.json` (`httpUrl` + headers), `~/.codeium/windsurf/mcp_config.json` (`serverUrl` + headers), Claude Desktop `mcp-remote` bridge in `claude_desktop_config.json` (top-level `mcpServers`, not nested under `preferences`)

Always keep the `Bearer ` prefix unless the client prompt says otherwise (Copilot). Scope the key (or approve only the scopes) the agent needs.

## REST API

```
Authorization: Bearer pk_live_…
User-Agent: <your app>/<version>     # required
Content-Type: application/json
```

Base URL: `https://www.unitpost.com/api/v1`. An OAuth token and an API key meet
the same scopes, rate limits and errors, on MCP and on REST. Every endpoint:
[API reference](https://www.unitpost.com/docs/api).

## SDKs

The SDKs call the same REST API with the same key, scopes and errors. Every
method mirrors an operation: `unitpost.contacts.create`,
`unitpost.email.campaigns.send`, `unitpost.email.domains.verify`.

| SDK | Install | Client (reads `UNITPOST_API_KEY`) | Send |
|---|---|---|---|
| Node.js | `npm install unitpost` | `new Unitpost()` from `"unitpost"` | `const { data, error } = await unitpost.email.send({ … })` |
| Python | `pip install unitpost` | `Unitpost()` from `unitpost` | `unitpost.email.send({ … }).data["id"]` |
| Ruby | `gem install unitpost` | `Unitpost::Client.new` | `unitpost.email.send({ … }).data["id"]` |
| PHP | `composer require unitpost/unitpost` | `new Unitpost\Client()` | `$unitpost->email->send([ … ])->data["id"]` |
| Laravel | `composer require unitpost/laravel` | the `Unitpost\Laravel\Facades\Unitpost` facade | `Unitpost::email()->send([ … ])` |
| Go | `go get github.com/unitpostcom/unitpost-go` | `client := unitpost.New()` | `data, err := client.Email.Send(ctx, map[string]any{ … })` |
| Java | Maven `com.unitpost:unitpost` | `new com.unitpost.Unitpost()` | `unitpost.email.send(java.util.Map.of(…))` |
| Rust | `cargo add unitpost` | `unitpost::Unitpost::new()` | `unitpost.email().send(serde_json::json!({ … })).await` |
| .NET | `dotnet add package Unitpost` | `new UnitpostClient()` (`using Unitpost;`) | `await unitpost.Email.Send(new { … })` |

The body is the same in every language (Node.js shown):

```ts
const { data, error } = await unitpost.email.send({
  from: "you@yourdomain.com",
  to: "customer@example.com",
  subject: "Welcome to Acme",
  html: "<h1>Hello</h1>",
});
if (error) throw error;
console.log(data.id);
```

Full code in every language: [Install an SDK](https://www.unitpost.com/docs/install),
or `docs_search` on MCP with `language`.

## CLI

`unitpost-cli` is the same API in a shell. Use it when the user works in a
terminal, writes a script or a CI step, or wants a command to run again
themselves.

```bash
brew install unitpostcom/tap/unitpost               # standalone binary, no Node.js
npm install -g unitpost-cli                          # or npm, with Node 20+ (npx unitpost-cli@latest for a one-off)
```
Without Homebrew or Node.js, the checksum-verified install script is on https://www.unitpost.com/docs/cli.

```bash
unitpost login                   # browser OAuth (same AS as MCP), the CLI's default permissions
unitpost login --key pk_live_…   # or store an API key instead
unitpost whoami                  # which credential is in use, what it can do, what it lacks
```

In CI, skip `login` and set `UNITPOST_API_KEY` in the environment.
Commands, flags, exit codes and profiles: [cli.md](cli.md).

## SMTP relay

For an app, plugin or device that can only send over SMTP (WordPress, Supabase
Auth, Auth0, Gmail's "Send mail as", a printer). When you control the code, use
the API or an SDK.

| Setting | Value |
|---|---|
| Host | `smtp.unitpost.com` |
| Port | `587` (STARTTLS) or `465` (implicit TLS / SSL). `2587` / `2465` if the host blocks those; `25` (STARTTLS) for devices that only offer it |
| Username | `unitpost`: this exact word, never the email address |
| Password | an API key with `emails:send` (Settings → SMTP creates a send-only one) |
| Security | TLS 1.2 or newer, required before AUTH |

The `From` address must be on a verified domain (else `550 5.7.1`). A `535
5.7.8` means the username isn't `unitpost` or the key is wrong, revoked or
read-only. Messages go through the same pipeline as the API: same limits,
suppressions, tracking and webhooks. `Unitpost-Idempotency-Key` and
`In-Reply-To` / `References` headers work like their API equivalents.
