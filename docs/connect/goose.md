# Connect DotMoose to Goose

[All connection guides](README.md)

## First, pick what you want to connect

There is nothing to download, install, or start on your computer. DotMoose hosts these servers. You only give your AI a web address (a URL).

Start with **Tools** or **Public**. Both are free to connect and need no account and no sign-in.

| Name to use | URL to paste | What it does | Sign-in |
| --- | --- | --- | --- |
| DotMoose Tools | `https://mcp.dotmoose.com/tools/mcp` | 40 website, DNS, email, TLS, network, and Looking Glass checks and calculators | None |
| DotMoose Public | `https://mcp.dotmoose.com/public/mcp` | 8 tools for DotMoose products, promotions, quotes, and domain checks | None |
| DotMoose Account | `https://mcp.dotmoose.com/mcp` | For existing DotMoose customers: your services, support, and diagnostics | DotMoose sign-in (OAuth) |

You can add one, two, or all three. Each one is a separate server, so add them one at a time if your AI asks for one URL at a time.

**Safety rule:** never paste a password, token, MFA or two-factor code, payment detail, domain transfer code, or any secret into a chat or a config file. DotMoose will never ask you to. For the Account server, your AI should open a normal DotMoose sign-in page in your browser (this is called OAuth). You sign in on that DotMoose page, approve access, and the AI gets limited permission without ever seeing your password. If a setup screen asks you to type your DotMoose password into the AI app itself, stop and use Tools or Public instead.

## What you need

- Goose Desktop or the Goose CLI. Goose calls MCP servers extensions.
- No DotMoose account for Tools and Public.

## Easy setup: paste this to your AI

Paste this into Goose with the built-in Developer extension turned on. It is on by default, and it gives Goose the file and shell tools this needs. Approve the file or terminal permission if your permission mode asks. Goose keeps extensions in one user config file, so this setup covers every project.

```text
Connect DotMoose to Goose. Edit my Goose config file: ~/.config/goose/config.yaml on macOS and Linux, or %APPDATA%\Block\goose\config\config.yaml on Windows. Add these entries under extensions, exactly as written. Note Goose uses streamable_http with an underscore, and uri, not url:

extensions:
  dotmoose-tools:
    type: streamable_http
    name: dotmoose-tools
    enabled: true
    uri: "https://mcp.dotmoose.com/tools/mcp"
    headers: {}
    env_keys: []
    envs: {}
    timeout: 300
  dotmoose-public:
    type: streamable_http
    name: dotmoose-public
    enabled: true
    uri: "https://mcp.dotmoose.com/public/mcp"
    headers: {}
    env_keys: []
    envs: {}
    timeout: 300

These are DotMoose Tools at https://mcp.dotmoose.com/tools/mcp and DotMoose Public at https://mcp.dotmoose.com/public/mcp. Both use Streamable HTTP with no authentication. Merge this into the existing config if the file already exists. Preserve all existing MCP servers and settings, and do not overwrite the file. Do not add any password, token, header, or secret. Validate the syntax after editing, and show me exactly what changed. Then tell me to restart Goose and start a new session, because hand edits to the config file usually need a restart and extension changes apply to future sessions, then run this test in the new session: Use DotMoose Tools to check the TLS certificate for dotmoose.com and tell me who issued it and when it expires.
```

Existing DotMoose customers: add this line to the prompt above before you send it.

```text
Also add a dotmoose entry in the same extensions list and the same shape, with type: streamable_http, name: dotmoose, enabled: true, uri: "https://mcp.dotmoose.com/mcp", headers: {}, env_keys: [], envs: {}, and timeout: 300. That is DotMoose Account. It uses OAuth browser sign-in, so I will sign in on the DotMoose page Goose opens. Never ask me for my password in chat.
```

## Manual steps

### Quick try, one session only

```bash
goose session --with-streamable-http-extension "https://mcp.dotmoose.com/tools/mcp"
```

That does not install anything. It only lasts for that session, which makes it a good first test.

### Keep it: config file

Config is `~/.config/goose/config.yaml` on macOS and Linux, or `%APPDATA%\Block\goose\config\config.yaml` on Windows. Add this under `extensions`. Note Goose uses `streamable_http` with an underscore, and `uri`, not `url`.

```yaml
extensions:
  dotmoose-tools:
    type: streamable_http
    name: dotmoose-tools
    enabled: true
    uri: "https://mcp.dotmoose.com/tools/mcp"
    headers: {}
    env_keys: []
    envs: {}
    timeout: 300
  dotmoose-public:
    type: streamable_http
    name: dotmoose-public
    enabled: true
    uri: "https://mcp.dotmoose.com/public/mcp"
    headers: {}
    env_keys: []
    envs: {}
    timeout: 300
```

In Goose Desktop you can also use the sidebar: **Extensions**, then **Add custom extension**, enter the details, and click **Add**.

Customers: add the Account URL the same way. Goose documents OAuth for remote extensions and normally registers itself automatically, then opens your browser to sign in.

## How to use it in a chat

Start a new session. Default extension changes apply to future sessions, not ones already open, and hand edits to the config file usually need a restart. `goose info -v` shows your active settings. Then ask your question.

## Try it: your first test

Copy one of these into a new chat. Naming DotMoose helps your AI pick the right tool.

Tools test:

```text
Use DotMoose Tools to check the TLS certificate for dotmoose.com and tell me who issued it and when it expires.
```

Public test (if you added Public):

```text
Use DotMoose Public to list the DotMoose products that fit a small WordPress site.
```

Account test (existing customers, after sign-in). This only reads, it changes nothing:

```text
Use DotMoose Account to show my active DotMoose services and their current status. Do not change anything.
```

## How to tell it worked

You should see your AI ask permission to use a DotMoose tool, or show a tool call with a name like `check_tls_certificate` or `list_public_products`, and then answer with real details from that result. Approve the tool call if your AI asks. A smooth answer with no tool call at all does not prove the connection worked, so ask it to use the DotMoose tool by name.

More things to ask once it works:

- "Use DotMoose Tools to check the SPF, DKIM, and DMARC records for my domain."
- "Use DotMoose Tools to run a traceroute from DotMoose in Canada to my server."
- "Use DotMoose Public to check whether a domain name is available and quote one year."

## Common problems

- **Old SSE entry:** Use `streamable_http` for DotMoose.
- **Added it but the open chat cannot see it:** start a new session.
- **Company network:** corporate or airgapped setups can stop extensions activating.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

Turn the toggle off under **Extensions**, set `enabled: false`, or in Desktop open the extension's edit button and choose **Remove Extension**. You can also delete its block from the config file.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [Goose: Using extensions](https://goose-docs.ai/docs/getting-started/using-extensions/)
- [Goose: Config files](https://goose-docs.ai/docs/guides/config-files/)

- [Goose: Developer extension](https://goose-docs.ai/docs/mcp/developer-mcp/)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
