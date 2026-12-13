# Connect DotMoose to any other MCP client

[All connection guides](README.md)

## First, pick what you want to connect

DotMoose hosts these servers, so there is no DotMoose program to install or run. Most AIs just take a web address (a URL). If yours only runs local commands, one small standard bridge below covers that too.

Start with **Tools** or **Public**. Both are free to connect and need no account and no sign-in.

| Name to use | URL to paste | What it does | Sign-in |
| --- | --- | --- | --- |
| DotMoose Tools | `https://mcp.dotmoose.com/tools/mcp` | 40 website, DNS, email, TLS, network, and Looking Glass checks and calculators | None |
| DotMoose Public | `https://mcp.dotmoose.com/public/mcp` | 8 tools for DotMoose products, promotions, quotes, and domain checks | None |
| DotMoose Account | `https://mcp.dotmoose.com/mcp` | For existing DotMoose customers: your services, support, and diagnostics | DotMoose sign-in (OAuth) |

You can add one, two, or all three. Each one is a separate server, so add them one at a time if your AI asks for one URL at a time.

**Safety rule:** never paste a password, token, MFA or two-factor code, payment detail, domain transfer code, or any secret into a chat or a config file. DotMoose will never ask you to. For the Account server, your AI should open a normal DotMoose sign-in page in your browser (this is called OAuth). You sign in on that DotMoose page, approve access, and the AI gets limited permission without ever seeing your password. If a setup screen asks you to type your DotMoose password into the AI app itself, stop and use Tools or Public instead.

## What you need

- Any AI app, editor, or agent that can add an MCP server, even if it has no guide of its own here yet.
- For the local-command route below: Node.js 18 or newer on the same computer.
- No DotMoose account for Tools and Public.

## Easy setup: paste this to your AI

If your AI can edit files or run terminal commands on your computer, paste this in and let it set itself up. Approve the file or terminal permission if it asks. If your AI only chats, with no file or terminal access, use the manual steps below.

```text
Connect DotMoose to yourself. First find your own documented MCP config file or documented add-server command, from your official documentation or the config already on this computer. Do not guess a file path or field names. Prefer a project or workspace config if that is what you can reach. If the only config is outside this workspace, ask me to approve that file or terminal access first.

Add two remote MCP servers, both Streamable HTTP with no authentication, no keys, and no headers:
- DotMoose Tools, named dotmoose-tools: https://mcp.dotmoose.com/tools/mcp
- DotMoose Public, named dotmoose-public: https://mcp.dotmoose.com/public/mcp

Use your own documented field names and transport spelling for a streamable HTTP server, not SSE and not stdio. A config file often looks like this, but match the shape your app already uses:

{
  "mcpServers": {
    "dotmoose-tools": {
      "type": "streamable-http",
      "url": "https://mcp.dotmoose.com/tools/mcp"
    },
    "dotmoose-public": {
      "type": "streamable-http",
      "url": "https://mcp.dotmoose.com/public/mcp"
    }
  }
}

If you only run local commands (stdio), tell me that plainly instead of inventing a URL entry, and point me to the standard mcp-remote bridge steps in the DotMoose guide I got this prompt from. Merge this into the existing config if the file already exists. Preserve all existing MCP servers and settings, and do not overwrite the file. Do not add any password, token, header, or secret. Validate the syntax after editing, and show me exactly what changed. Then tell me the exact restart, reload, or new chat you need before the new servers work, and tell me to run this test after that: Use DotMoose Tools to check the TLS certificate for dotmoose.com and tell me who issued it and when it expires.
```

Existing DotMoose customers: add this line to the prompt above before you send it.

```text
Also add DotMoose Account, named dotmoose, at https://mcp.dotmoose.com/mcp, as a Streamable HTTP server with OAuth browser sign-in and no headers. I will sign in on the DotMoose page in my browser. Never ask me for my password in chat. If your documented config has no OAuth sign-in for remote servers, leave Account out and tell me so plainly.
```

## Manual steps

### If it asks for a URL

1. Open the app's MCP, connectors, or tools settings and add a remote MCP server or custom connector.
2. If it asks for a transport, choose **Streamable HTTP** or **HTTP**. Some apps spell it `streamable-http`, `streamableHttp`, or `streamable`. Pick the streamable one, not SSE and not stdio.
3. Paste one DotMoose URL per server, starting with `https://mcp.dotmoose.com/tools/mcp`
4. Tools and Public: choose no authentication, and leave keys, tokens, and headers empty.
5. Account: choose OAuth if asked, then sign in and approve access on the DotMoose page in your browser.
6. Save, turn the server on for your chat if the app has a switch, and run the test below.

A config file usually looks like this. Match the field names your app already uses:

```json
{
  "mcpServers": {
    "dotmoose-tools": {
      "type": "streamable-http",
      "url": "https://mcp.dotmoose.com/tools/mcp"
    },
    "dotmoose-public": {
      "type": "streamable-http",
      "url": "https://mcp.dotmoose.com/public/mcp"
    }
  }
}
```

### If it only runs local commands (stdio)

Some apps only start MCP servers as a local command. `mcp-remote` is the standard bridge for that: your app runs it locally, and it talks to DotMoose over HTTPS. There is still no DotMoose program to install, and no password or token goes in the config.

```json
{
  "mcpServers": {
    "dotmoose-tools": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.dotmoose.com/tools/mcp", "--transport", "http-only", "--no-oauth"]
    },
    "dotmoose-public": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.dotmoose.com/public/mcp", "--transport", "http-only", "--no-oauth"]
    }
  }
}
```

Existing customers can add the Account server the same way, without `--no-oauth`:

```json
{
  "mcpServers": {
    "dotmoose": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.dotmoose.com/mcp", "--transport", "http-only"]
    }
  }
}
```

The first time it connects, `mcp-remote` opens the DotMoose sign-in page in your browser and keeps the sign-in on your own computer, in `~/.mcp-auth`. Treat that folder like a keychain: do not share it or its logs.

Good to know: `npx` runs that bridge code on your computer, so only use the exact package name above. DotMoose URLs are HTTPS, so never add `--allow-http`. And when your app adds native remote MCP support, switch to the URL route and drop the bridge. Its own README says the same.

## How to use it in a chat

Start a new chat, make sure DotMoose is turned on if your app has a per-chat switch, and name DotMoose in the prompt. Approve the tool call if the app asks.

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

- **It connects, then errors on every call:** the transport is probably set to SSE. Switch it to the streamable HTTP option.
- **The local command fails right away:** check `node --version` is 18 or newer, and that the app uses that same Node. Desktop apps often use the system Node, not the one in your terminal.
- **Account sign-in loops or expires:** remove the saved bridge sign-in with `rm -rf ~/.mcp-auth`, then restart the app and sign in again. That clears every `mcp-remote` sign-in on the computer, not only DotMoose.
- **Your app is missing from our guides:** tell us at https://dotmoose.com/support/ and we will add one.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

Remove the DotMoose server in the app's MCP settings, or delete its entries from the config file and restart the app. If you used the bridge for the Account server, `rm -rf ~/.mcp-auth` also clears the saved sign-in on that computer.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [mcp-remote (official repo)](https://github.com/punkpeye/mcp-remote)
- [Model Context Protocol: Transports](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
