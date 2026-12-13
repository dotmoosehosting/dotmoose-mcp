# Connect DotMoose to AnythingLLM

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

- AnythingLLM Desktop, or your own AnythingLLM Docker instance.
- This guide connects Tools and Public, which need no account. The Account server needs a browser OAuth sign-in, so use a client in this guide set whose Account section shows that sign-in.

## Easy setup

AnythingLLM keeps MCP servers in one small file in its storage folder. You paste the ready-made block in the steps below once, click **Refresh** on **Agent Skills**, and you are done. It starts with DotMoose Tools at `https://mcp.dotmoose.com/tools/mcp`, no authentication, plus Public. No Node, Python, or local server is needed.

## Steps

DotMoose goes in one file: `plugins/anythingllm_mcp_servers.json`, inside your AnythingLLM storage folder.

1. Open the **Agent Skills** page once. AnythingLLM creates the file if it does not exist, and starts MCP servers when that page opens or when you use `@agent`.
2. Find your storage folder. On Desktop, click the version number in the top right and press **Open storage**, or check **Settings > Admin > General Settings** under **Storage Location**. Defaults: Mac `~/Library/Application Support/anythingllm-desktop/storage`, Linux `~/.config/anythingllm-desktop/storage`, Windows `%APPDATA%\anythingllm-desktop\storage`. On Docker, it is the folder your `STORAGE_LOCATION` points at.
3. Open `plugins/anythingllm_mcp_servers.json` in that folder and put this in it. If `mcpServers` already has entries, add DotMoose inside it.

```json
{
  "mcpServers": {
    "dotmoose-tools": {
      "type": "streamable",
      "url": "https://mcp.dotmoose.com/tools/mcp"
    },
    "dotmoose-public": {
      "type": "streamable",
      "url": "https://mcp.dotmoose.com/public/mcp"
    }
  }
}
```

4. Save the file.
5. On the **Agent Skills** page, click **Refresh**. That reloads the config and restarts the servers, with no app or container restart.
6. Click a DotMoose server in the list to see its status and tools. An error shows right on the card.

AnythingLLM's word for the transport is `streamable`, and the line is required: with no `type`, AnythingLLM assumes the older `sse`. No headers, no token, and no `command`, because DotMoose is hosted. You do not need Node or Python for this.

## How to use it in a chat

In a chat, use `@agent` and name DotMoose in your prompt. MCP servers are shared across your workspaces, so DotMoose is there in each one. Servers start when the **Agent Skills** page opens or `@agent` runs, not when the app boots, so the first agent message can take a moment.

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

- **Error on the server card:** check `"type": "streamable"` first. That one word is the usual mistake.
- **The file is not there:** open the **Agent Skills** page once, then look again.
- **The model never calls the tools:** confirm the server is running in **Agent Skills**, then try a stronger model. Small local models with short context windows often skip tools. Public has 8 tools instead of 40, which is easier on a small model.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

On the **Agent Skills** page, select the server, open the gear icon, and use **Stop** to pause it or **Delete** to remove it from the file. Or delete the DotMoose entries from the JSON yourself and click **Refresh**.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [AnythingLLM: MCP overview](https://docs.useanything.com/mcp-compatibility/overview)
- [AnythingLLM: MCP on Desktop](https://docs.useanything.com/mcp-compatibility/desktop)
- [AnythingLLM: MCP on Docker](https://docs.useanything.com/mcp-compatibility/docker)
- [AnythingLLM: Desktop storage](https://docs.useanything.com/installation-desktop/storage)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
