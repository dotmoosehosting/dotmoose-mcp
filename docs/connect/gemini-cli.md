# Connect DotMoose to Gemini CLI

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

- Gemini CLI access. Important: Google says that on June 18, 2026, Gemini CLI stopped serving Google AI Pro and Ultra users and free Gemini Code Assist for individuals. It remains available through Gemini Code Assist Standard or Enterprise, and through paid Gemini API keys. If Gemini CLI will not sign you in, that is likely why, and it is not a DotMoose problem.
- This is the developer command-line tool, not the Gemini website. For the website, see the [not supported yet](README.md#not-supported-yet-or-limited) section.

## Steps

```bash
gemini mcp add --transport http -s user dotmoose-tools https://mcp.dotmoose.com/tools/mcp
gemini mcp add --transport http -s user dotmoose-public https://mcp.dotmoose.com/public/mcp
gemini mcp list
```

`-s user` means all your projects. Without it, the server is added to the current project only.

Existing customers can add the Account server the same way, then sign in from inside Gemini CLI with `/mcp auth dotmoose`. Gemini CLI documents browser OAuth for remote servers, including automatic discovery. Sign-in needs a real browser, so it will not work in a headless container or a plain SSH session.

By hand, user config is `~/.gemini/settings.json` and project config is `.gemini/settings.json`. Careful: in Gemini CLI, `httpUrl` means Streamable HTTP and `url` means the older SSE. Use `httpUrl`.

```json
{
  "mcpServers": {
    "dotmoose-tools": {
      "httpUrl": "https://mcp.dotmoose.com/tools/mcp"
    },
    "dotmoose-public": {
      "httpUrl": "https://mcp.dotmoose.com/public/mcp"
    }
  }
}
```

## How to use it in a chat

Start a new Gemini CLI session after adding a server. Type `/mcp` or `/mcp list` to see servers, connection status, and tools, then ask your question. Tool calls show a confirmation dialog unless you trusted the server.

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

- **Silent failure:** background MCP errors are quiet by default. Run `/mcp list` and look for `DISCONNECTED`.
- **Connected but no tools, or tools fail:** check you used `httpUrl`, not `url`.
- **Sandbox:** a sandbox can block network access.
- **Do not set `trust: true` casually:** it skips all tool confirmations.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

```bash
gemini mcp disable dotmoose-tools
gemini mcp remove -s user dotmoose-tools
```

Remove also defaults to project scope, so keep `-s user` if that is where you added it.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [Gemini CLI: MCP servers](https://geminicli.com/docs/tools/mcp-server/)
- [Gemini CLI: Configuration](https://geminicli.com/docs/reference/configuration/)
- [Google: Gemini CLI transition update](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
