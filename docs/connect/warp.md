# Connect DotMoose to Warp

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

- Warp, with agents turned on.

## Easy setup: paste this to your AI

Paste this to the Warp Agent. Warp has a built-in `/agent-add-mcp` skill for exactly this, and it always asks you to approve an MCP config edit, so approve the change when it asks. This uses your global Warp file, which Warp starts by default, instead of a project file you would have to turn on again each session.

```text
/agent-add-mcp Connect DotMoose to Warp globally. Create or edit ~/.warp/.mcp.json so its mcpServers object includes exactly these entries:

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

These are DotMoose Tools at https://mcp.dotmoose.com/tools/mcp and DotMoose Public at https://mcp.dotmoose.com/public/mcp. Both are Streamable HTTP servers with no authentication and no headers. Merge this into the existing config if the file already exists. Preserve all existing MCP servers and settings, and do not overwrite the file. Do not add any password, token, header, or secret. Validate the syntax after editing, and show me exactly what changed. Then tell me to check Settings > Agents > MCP servers and make sure both DotMoose servers are started, start a new agent conversation, and run this test there: Use DotMoose Tools to check the TLS certificate for dotmoose.com and tell me who issued it and when it expires.
```

Existing DotMoose customers: add this line to the prompt above before you send it.

```text
Also add a "dotmoose" entry in the same mcpServers object, with only "url": "https://mcp.dotmoose.com/mcp". That is DotMoose Account. It uses OAuth browser sign-in, so I will sign in on the DotMoose page Warp opens when the server first starts. Never ask me for my password in chat.
```

## Manual steps

1. Open **Settings > Agents > MCP servers**.
2. Click **+ Add**.
3. Choose **Streamable HTTP or SSE Server (URL)**.
4. Enter a name and `https://mcp.dotmoose.com/tools/mcp`.
5. Repeat for Public, and for the Account server if you are a customer.

Or use a file: `~/.warp/.mcp.json` for you, or `.warp/.mcp.json` in a project.

```json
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
```

Warp documents OAuth login: starting a server that needs sign-in opens browser authorization.

## How to use it in a chat

On the MCP servers page, make sure the server is started. A running server lists its tools. Project servers need your explicit approval and a session toggle. Then ask the agent your question.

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

- **Project server not running:** approve it and turn it on for the session.
- **Sign-in prompt on first start:** normal for the Account server.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

Stop or delete the server on the MCP servers page, or remove its entry from the JSON file.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [Warp: MCP](https://docs.warp.dev/agents/capabilities/mcp/)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
