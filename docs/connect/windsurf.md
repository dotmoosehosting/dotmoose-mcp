# Connect DotMoose to Windsurf (now Devin Desktop)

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

- Windsurf is now Devin Desktop, and its current agent is Devin Local. Cascade has been removed, so older Cascade guides that use `serverUrl` are out of date. This page follows the current Devin docs.
- Team and Enterprise admins can turn MCP off or allowlist servers. Once one server is allowlisted, all others are blocked.

## Easy setup: paste this to your AI

Paste this into Devin Local in Code mode, with your project open. Approve the file edit if Devin asks. This adds DotMoose to this project.

```text
Connect DotMoose to this app for me by editing .devin/mcp_config.json in the project folder. Create the file and any folder it needs if they do not exist. Add DotMoose Tools at https://mcp.dotmoose.com/tools/mcp and DotMoose Public at https://mcp.dotmoose.com/public/mcp. Both use Streamable HTTP and need no authentication. Use exactly this configuration:

{
  "mcpServers": {
    "dotmoose-tools": {
      "url": "https://mcp.dotmoose.com/tools/mcp"
    },
    "dotmoose-public": {
      "url": "https://mcp.dotmoose.com/public/mcp"
    }
  }
}

Merge it into the existing config. Preserve all existing MCP servers and settings, and do not overwrite the file or any unrelated entry. If a DotMoose entry with one of these names already exists, update only that entry to match. Add no passwords, tokens, or secrets. Validate the syntax after editing and show me exactly what changed. Do not claim the new servers work in this session. When you are done, tell me to restart the app or start a new Devin Local session, and then run this test in the new session: Use DotMoose Tools to check the TLS certificate for dotmoose.com and tell me who issued it and when it expires.
```

Existing DotMoose customers can add this optional line to the prompt above:

```text
Also merge in "dotmoose": {"url": "https://mcp.dotmoose.com/mcp"} under mcpServers. It uses OAuth browser sign-in. Never ask me for a password in chat. Tell me to run devin mcp login dotmoose in a terminal, or complete the DotMoose sign-in in my browser if prompted on first use.
```


## Manual steps

Add the servers to the Devin MCP config file:

- Just for you: `~/.config/devin/mcp_config.json` (Windows: `%APPDATA%\devin\mcp_config.json`)
- One project, shared: `.devin/mcp_config.json`
- One project, just you: `.devin/mcp_config.local.json`

```json
{
  "mcpServers": {
    "dotmoose-tools": {
      "url": "https://mcp.dotmoose.com/tools/mcp"
    },
    "dotmoose-public": {
      "url": "https://mcp.dotmoose.com/public/mcp"
    },
    "dotmoose": {
      "url": "https://mcp.dotmoose.com/mcp"
    }
  }
}
```

Leave out the Account entry if you are not a customer. A URL server uses Streamable HTTP by default. For the Account server, sign in with:

```bash
devin mcp login dotmoose
```

That opens a DotMoose sign-in page in your browser. You may also be prompted automatically on first use. If a server you just added does not appear, restart the app or start a new session.

## How to use it in a chat

Ask Devin Local your question in plain words. MCP tools ask for approval by default. To check what loaded, ask the agent to list its MCP servers and tools. A server may need a moment to start.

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

- **auth-required:** sign in again with `devin mcp login dotmoose`. Each AI app has its own sign-in, so signing in somewhere else does not count here.
- **Tools not appearing:** give it a moment, then ask the agent to list MCP servers and tools.
- **Blocked by your organization:** an admin MCP setting, allowlist, or registry can block a server.
- **Old Cascade config:** current config uses `url`, not `serverUrl`.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

Set `"disabled": true` on the server to pause it, or delete its entry from the config file.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [Devin: MCP configuration](https://docs.devin.ai/cli/extensibility/mcp/configuration)
- [Devin Desktop changelog](https://docs.devin.ai/desktop/changelog)
- [Devin Local overview](https://docs.devin.ai/desktop/devin-local/overview)
- [Devin Local modes](https://docs.devin.ai/desktop/devin-local/modes)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
