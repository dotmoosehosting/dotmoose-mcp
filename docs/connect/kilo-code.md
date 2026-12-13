# Connect DotMoose to Kilo Code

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

- Kilo Code. It tries Streamable HTTP first, then falls back to SSE.

## Easy setup: paste this to your AI

Paste this into Kilo Code with your project open. Kilo has a built-in skill for reading and updating its own config, so it can do this for you. Approve the file or terminal permission if it asks.

```text
Connect DotMoose to Kilo Code for this project. Use the project config this project already has if there is one (kilo.json, kilo.jsonc, .kilo/kilo.json, or .kilo/kilo.jsonc). If there is none, create .kilo/kilo.jsonc. Add these entries under the top-level mcp key, exactly as written. Kilo uses mcp, not mcpServers:

{
  "mcp": {
    "dotmoose-tools": {
      "type": "remote",
      "url": "https://mcp.dotmoose.com/tools/mcp",
      "enabled": true
    },
    "dotmoose-public": {
      "type": "remote",
      "url": "https://mcp.dotmoose.com/public/mcp",
      "enabled": true
    }
  }
}

These are DotMoose Tools at https://mcp.dotmoose.com/tools/mcp and DotMoose Public at https://mcp.dotmoose.com/public/mcp. Both use Streamable HTTP with no authentication and no headers. Merge this into the existing config if the file already exists. Preserve all existing MCP servers and settings, and do not overwrite the file. Do not add any password, token, header, or secret. Validate the syntax after editing, and show me exactly what changed. Then tell me to start a new chat and run this test there: Use DotMoose Tools to check the TLS certificate for dotmoose.com and tell me who issued it and when it expires.
```

Existing DotMoose customers: add this line to the prompt above before you send it.

```text
Also add a "dotmoose" entry under the same mcp key, with "type": "remote", "url": "https://mcp.dotmoose.com/mcp", and "enabled": true. That is DotMoose Account. It uses OAuth browser sign-in, which Kilo starts automatically, so I will sign in on the DotMoose page in my browser. Never ask me for my password in chat.
```

## Manual steps

1. In VS Code, open **Settings > MCP**.
2. Choose **Add Server > Remote (HTTP)**.
3. Enter `https://mcp.dotmoose.com/tools/mcp`. Leave headers empty.
4. Repeat for Public.

Or edit config: global `~/.config/kilo/kilo.jsonc`, project `kilo.jsonc` or `.kilo/kilo.jsonc`.

```json
{
  "mcp": {
    "dotmoose-tools": {
      "type": "remote",
      "url": "https://mcp.dotmoose.com/tools/mcp",
      "enabled": true
    },
    "dotmoose-public": {
      "type": "remote",
      "url": "https://mcp.dotmoose.com/public/mcp",
      "enabled": true
    }
  }
}
```

Customers: add the Account URL the same way. Kilo starts remote OAuth automatically when the server supports it.

## How to use it in a chat

Tools are detected automatically. Ask your question and approve the tool call when prompted.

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

- **Wrong top-level key:** Kilo uses `mcp`, not `mcpServers`.
- **Sign-in never starts:** check `"oauth": false` is not set on the server.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

In **Settings > MCP**, use the toggle to turn it off, or Delete to remove it.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [Kilo Code: Using MCP](https://kilo.ai/docs/automate/mcp/using-in-kilo-code)

- [Kilo Code: Settings, including configuring with the agent](https://kilo.ai/docs/getting-started/settings)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
