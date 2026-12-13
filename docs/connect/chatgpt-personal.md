# Connect DotMoose to ChatGPT (personal plans and mobile)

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

- Your own ChatGPT account. You connect DotMoose once on a computer, then use it in chat.
- The desktop app route below works on your own computer with no workspace admin. The web route needs **Add custom MCP server** to appear in your account's **Plugins**.
- No DotMoose account for Tools and Public. Workspaces have their own guide: [ChatGPT (web)](chatgpt.md).

## Easy setup

The simplest personal route is the desktop app: **Settings > MCP servers > Add server**. Paste name `dotmoose-tools`, choose **Streamable HTTP**, and use URL `https://mcp.dotmoose.com/tools/mcp` with no authentication. Save, restart, then type `/mcp` in a new chat to check it.

## Steps

### On your own computer: the ChatGPT desktop app

1. Open **Settings**, then **MCP servers**.
2. Select **Add server**.
3. Enter a name, such as `dotmoose-tools`, choose **Streamable HTTP**, and paste `https://mcp.dotmoose.com/tools/mcp`
4. Save, then select **Restart**.
5. Repeat for Public. Existing customers can add the Account URL the same way, then select **Authenticate** and sign in on the DotMoose page that opens in your browser.
6. Type `/mcp` in the composer to see your connected servers.

The desktop app, Codex CLI, and the IDE extension share these settings on the same computer, so DotMoose is ready in all three. Full detail: [Codex](codex.md).

### On the web, when your account shows the option

1. In ChatGPT on the web, go to **Plugins**.
2. Select the plus button, then **Add custom MCP server**. You do not need to turn on Developer Mode first.
3. Enter a name, such as `DotMoose Tools`. A description is optional.
4. Under **Connection**, paste the URL in **Server URL**.
5. Authentication: **No authentication** for Tools and Public, **OAuth** for the Account server.
6. Read the risk warning and select **I understand and want to continue**.
7. Select **Create as a plugin**, check the tools ChatGPT found, and install the plugin.

## How to use it in a chat

On the desktop, start a chat and ask in plain words, naming DotMoose. On the web, type `@` in the message box and select the DotMoose plugin for that message. On mobile, open a chat and pick a plugin that is available to your account the same way, with `@` or `+`. Connection setup itself happens on a computer, and plugins marked **Desktop only** stay on the desktop. Write actions ask you to confirm first.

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

- **No Add custom MCP server on the web:** use the desktop app route above. It needs no workspace and no admin.
- **A plugin is missing on mobile:** check it is installed for your account on the web, and that it is not marked **Desktop only**.
- **Tools look out of date:** open the connection in **Plugins**, select **Refresh**, then start a new conversation.
- **Account access expired:** sign in again when ChatGPT asks.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

Desktop: remove the server in **Settings > MCP servers**, or set `enabled = false` under it in `~/.codex/config.toml` to pause it. Web: go to **Settings > Plugins**, select the DotMoose plugin, open its more-options menu (or **Connected accounts** or **Connection** if shown), and select **Disconnect**. **Uninstall plugin** removes the plugin itself.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [OpenAI: Connecting custom MCP servers in ChatGPT](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)
- [OpenAI: Connected apps in ChatGPT](https://help.openai.com/en/articles/11487775-connected-apps-in-chatgpt)
- [ChatGPT desktop and Codex: Model Context Protocol](https://learn.chatgpt.com/docs/extend/mcp)
- [OpenAI: Custom MCP servers for developers](https://developers.openai.com/api/docs/guides/custom-mcp-server.md)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
