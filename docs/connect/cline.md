# Connect DotMoose to Cline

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

- Cline in your editor, or the Cline CLI.
- Tools and Public need no account. For the Account server, the Cline CLI has an **Authorize OAuth** step that opens the DotMoose sign-in in your browser.

## Easy setup: paste this to your AI

This prompt is for the **Cline CLI**, whose MCP file has a known path. Approve file or terminal access outside the workspace if Cline asks, after checking the path. In the editor, Cline opens its own MCP settings JSON from the panel, so use the manual editor steps below there.

```text
Connect DotMoose to this app for me by editing ~/.cline/data/settings/cline_mcp_settings.json (ask me to approve file or terminal access outside the workspace if you need it; if CLINE_MCP_SETTINGS_PATH is set, edit that file instead). Create the file and any folder it needs if they do not exist. Add DotMoose Tools at https://mcp.dotmoose.com/tools/mcp and DotMoose Public at https://mcp.dotmoose.com/public/mcp. Both use Streamable HTTP and need no authentication. Use exactly this configuration:

{
  "mcpServers": {
    "dotmoose-tools": {
      "type": "streamableHttp",
      "url": "https://mcp.dotmoose.com/tools/mcp"
    },
    "dotmoose-public": {
      "type": "streamableHttp",
      "url": "https://mcp.dotmoose.com/public/mcp"
    }
  }
}

Merge it into the existing config. Preserve all existing MCP servers and settings, and do not overwrite the file or any unrelated entry. If a DotMoose entry with one of these names already exists, update only that entry to match. Add no passwords, tokens, or secrets. Validate the syntax after editing and show me exactly what changed. Do not claim the new servers work in this session. When you are done, tell me to exit and start a new Cline CLI session and check that the DotMoose tools appear, and then run this test in the new session: Use DotMoose Tools to check the TLS certificate for dotmoose.com and tell me who issued it and when it expires.
```

Existing DotMoose customers can add this optional line to the prompt above:

```text
Also merge in "dotmoose": {"type": "streamableHttp", "url": "https://mcp.dotmoose.com/mcp"} under mcpServers. It uses OAuth browser sign-in. Never ask me for a password in chat. Tell me to use Authorize OAuth in the cline mcp menu and sign in on the DotMoose page in my browser.
```


## Manual steps

### In the editor

1. In the Cline panel, click the **MCP Servers** icon.
2. Open the **Remote Servers** tab.
3. Enter a **Server Name**, for example `dotmoose-tools`.
4. Enter the **Server URL**: `https://mcp.dotmoose.com/tools/mcp`
5. Set **Transport Type** to **Streamable HTTP**.
6. Click **Add Server**.
7. Repeat for Public.

### Or: config file or CLI

In the editor, **MCP Servers > Configure > Configure MCP Servers** opens the JSON. The CLI file is `~/.cline/data/settings/cline_mcp_settings.json`. The `type` matters: leaving it out means the older SSE, which is the most common Cline mistake.

```json
{
  "mcpServers": {
    "dotmoose-tools": {
      "type": "streamableHttp",
      "url": "https://mcp.dotmoose.com/tools/mcp"
    },
    "dotmoose-public": {
      "type": "streamableHttp",
      "url": "https://mcp.dotmoose.com/public/mcp"
    }
  }
}
```

```bash
cline mcp add dotmoose-tools https://mcp.dotmoose.com/tools/mcp --transport http --yes
```

Customers: add the Account URL the same way, then use **Authorize OAuth** in the `cline mcp` menu to sign in in your browser.

## How to use it in a chat

Check the tools appear in MCP Servers, then ask Cline your question and approve the tool call. Review tool calls before approving them, and only auto-approve tools you understand.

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

- **Will not connect:** check `type` is `streamableHttp`, and the URL ends in `/mcp`.
- **Missing tools:** confirm the server shows as started in MCP settings. Restart it there if needed.
- **Timeouts:** raise the MCP timeout in settings.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

Disable or delete the server in MCP settings or the `cline mcp` menu, or run `cline mcp remove dotmoose-tools`.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [Cline: MCP overview](https://docs.cline.bot/mcp/mcp-overview)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
