# Connect DotMoose to ChatGPT (web)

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

- A ChatGPT Business or Enterprise/Edu workspace, on the web. On a personal plan, or on your phone? See [ChatGPT personal plans and mobile](chatgpt-personal.md).
- Permission: in Business, only admins and owners can create and publish custom MCP plugins. In Enterprise/Edu, admins and owners can, and an admin can grant selected members **Create plugins with MCPs**.
- You do not need to turn on Developer Mode first. Older guides that say so are out of date.

## Easy setup

Connector setup lives in **Plugins**, and it is a few clicks for someone with permission. Choose **Add custom MCP server**, paste name `DotMoose Tools` with URL `https://mcp.dotmoose.com/tools/mcp`, and set **No authentication**. Create and install the plugin, then pick it in a new chat.

## Steps

Do this once for each DotMoose server you want.

1. In ChatGPT on the web, go to **Plugins**.
2. Select the plus button, then **Add custom MCP server**.
3. Enter a name, for example `DotMoose Tools`. A description is optional.
4. Under **Connection**, paste the URL from the table above, for example `https://mcp.dotmoose.com/tools/mcp`.
5. Set authentication: **No authentication** for Tools and Public. **OAuth** for the Account server.
6. Read the risk warning and select **I understand and want to continue**.
7. Select **Create as a plugin**. ChatGPT checks the server and shows the tools it found. For Tools you should see diagnostic tools such as `check_tls_certificate`.
8. Install the plugin it created. An admin may need to publish it for the workspace first.

For the Account server, ChatGPT will send you to a DotMoose sign-in page in your browser when sign-in is needed. Sign in there, never in the chat.

## How to use it in a chat

1. Start a new conversation.
2. Type `@` in the message box and select the DotMoose plugin.
3. Type your question and send it.

Important: picking a plugin applies to that message, not the whole conversation. If a follow-up needs DotMoose again, type `@` and pick it again. Write actions may ask you to confirm first. That is normal.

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

- **No Add custom MCP server option:** ask your workspace admin for the role or permission above.
- **Tools look out of date or calls start failing after working:** open the connection in **Plugins**, select **Refresh**, confirm the details, then start a new conversation. An admin may need to do the refresh.
- **Account access expired:** sign in again when ChatGPT asks.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

Go to **Settings > Plugins**, select the DotMoose plugin, open its more-options menu (or **Connected accounts** or **Connection** if shown), and select **Disconnect**. Uninstalling the plugin also disconnects accounts connected through it.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [OpenAI: Connecting custom MCP servers in ChatGPT](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)
- [OpenAI: Testing your MCP server](https://developers.openai.com/apps-sdk/deploy/testing)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
