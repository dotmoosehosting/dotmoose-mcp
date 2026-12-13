# Connect DotMoose to Roo Code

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

- An existing Roo Code install in your editor. Roo Code is no longer developed, so this guide is for an install that still works for you. Starting fresh? [Cline](cline.md) and [Kilo Code](kilo-code.md) read the same kind of config.
- This guide connects Tools and Public, which need no account. The Account server needs a browser OAuth sign-in, so use a client in this guide set whose Account section shows that sign-in.

## Easy setup: paste this to your AI

Paste this into Roo Code with your project open, in a mode that can edit files. Approve the file or terminal permission if it asks. This connects Tools and Public in this project. The Account server needs a browser OAuth sign-in, so use a client in this guide set whose Account section shows that sign-in for your account.

```text
Connect DotMoose to Roo Code for this project. Create or edit .roo/mcp.json so its mcpServers object includes exactly these entries. The type line is required:

{
  "mcpServers": {
    "dotmoose-tools": {
      "type": "streamable-http",
      "url": "https://mcp.dotmoose.com/tools/mcp",
      "disabled": false
    },
    "dotmoose-public": {
      "type": "streamable-http",
      "url": "https://mcp.dotmoose.com/public/mcp",
      "disabled": false
    }
  }
}

These are DotMoose Tools at https://mcp.dotmoose.com/tools/mcp and DotMoose Public at https://mcp.dotmoose.com/public/mcp. Both use Streamable HTTP with no authentication, no headers, and no local command. Merge this into the existing config if the file already exists. Preserve all existing MCP servers and settings, and do not overwrite the file. Do not add any password, token, header, or secret. Validate the syntax after editing, and show me exactly what changed. Then tell me to check the MCP settings view, make sure Enable MCP Servers is checked and the toggle next to each DotMoose server is on, start a new task, and run this test there: Use DotMoose Tools to check the TLS certificate for dotmoose.com and tell me who issued it and when it expires.
```

## Manual steps

1. Open the MCP settings view from the top navigation of the Roo Code pane.
2. Scroll to the bottom and click **Edit Global MCP** for every project, or **Edit Project MCP** for this project. The project file is `.roo/mcp.json`, and Roo Code creates it if it does not exist.
3. Put this in the file. If `mcpServers` is already there, add the DotMoose entries inside it.

```json
{
  "mcpServers": {
    "dotmoose-tools": {
      "type": "streamable-http",
      "url": "https://mcp.dotmoose.com/tools/mcp",
      "disabled": false
    },
    "dotmoose-public": {
      "type": "streamable-http",
      "url": "https://mcp.dotmoose.com/public/mcp",
      "disabled": false
    }
  }
}
```

4. Save the file.
5. In the MCP settings view, make sure **Enable MCP Servers** is checked, and the toggle next to each DotMoose server is on.

The `type` line is required. Roo Code gives an error for a URL entry with no `type`, because the transport has to be named. No headers, no token, no local command.

## How to use it in a chat

Start a task in Roo Code and ask in plain words, naming DotMoose. Tool approval is per tool: Roo Code asks first unless you turn on the global MCP auto-approval option and the **Always allow** checkbox next to a tool.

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

## How to tell it worked

You should see your AI ask permission to use a DotMoose tool, or show a tool call with a name like `check_tls_certificate` or `list_public_products`, and then answer with real details from that result. Approve the tool call if your AI asks. A smooth answer with no tool call at all does not prove the connection worked, so ask it to use the DotMoose tool by name.

More things to ask once it works:

- "Use DotMoose Tools to check the SPF, DKIM, and DMARC records for my domain."
- "Use DotMoose Tools to run a traceroute from DotMoose in Canada to my server."
- "Use DotMoose Public to check whether a domain name is available and quote one year."

## Common problems

- **Immediate error on the server:** check `"type": "streamable-http"` is in the entry, spelled exactly like that.
- **Nothing connects at all:** **Enable MCP Servers** in the MCP settings view has to be checked.
- **A server is stuck:** use the restart button next to it in the MCP settings view.
- **Slow checks time out:** raise the **Network Timeout** for that server. The default is 60 seconds.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

Use the toggle next to the server to turn it off, or the delete control next to it and then **Delete** on the confirmation. You can also remove the DotMoose entries from the JSON file.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [Roo Code: Using MCP in Roo Code](https://roocodeinc.github.io/Roo-Code/features/mcp/using-mcp-in-roo/)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
