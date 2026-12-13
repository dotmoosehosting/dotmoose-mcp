# Connect DotMoose to Amazon Q Developer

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

- An existing Amazon Q Developer plugin in your IDE, such as VS Code or JetBrains. AWS has set April 30, 2027 as the end of support date for the IDE plugins, and existing customers keep access until then. New to this family? Start with [Kiro](kiro.md).
- No DotMoose account for Tools and Public.

## Easy setup

Setup lives in the plugin panel, so Amazon Q writes the right config file for you. Start with Tools: name `dotmoose-tools`, transport `http`, URL `https://mcp.dotmoose.com/tools/mcp`, headers empty, no authentication. The clicks are right below.

## Steps

Add it in the plugin itself, so Amazon Q writes the right config file for you.

1. Open your IDE and the Q Developer panel.
2. Open the **Chat** panel and choose the tools icon.
3. Choose the plus (**+**) symbol.
4. Select global or local scope. Global is every project, local is this project.
5. **Name:** `dotmoose-tools`
6. Select `http` as the transport protocol. That exact word matters here.
7. **URL:** `https://mcp.dotmoose.com/tools/mcp`
8. Leave **Headers - optional** empty, set a **Timeout** if asked, and choose **Save**.
9. Review tool permissions in the panel that appears. Each tool can be **Ask**, **Always allow**, or **Deny**.
10. Repeat for Public.

Existing customers: add the Account server the same way, with the name `dotmoose`, transport `http`, the Account URL, and headers empty. When the endpoint asks for authorization, Amazon Q opens a browser page. Finish the DotMoose sign-in there, then return to your IDE and review the tool permissions.

For reference, the plugin keeps global servers in `~/.aws/amazonq/default.json` and project servers in `.amazonq/default.json`, and the project file wins. You do not need to edit either one by hand.

## How to use it in a chat

Open the **Chat** panel and ask in plain words, naming DotMoose. Amazon Q asks permission per tool unless you set that tool to **Always allow**. Servers are managed in the **MCP Servers** panel.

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

- **An alert in the MCP Servers panel:** choose **Fix Configuration** to go back to the setup screen, and check the transport is `http` and the URL ends in `/mcp`.
- **The server is off:** in the **MCP Servers** panel, choose **Enable** next to it.
- **Account tools missing:** finish the browser sign-in Amazon Q opened, then check the server in the **MCP Servers** panel.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

In the **MCP Servers** panel, choose the server, open the three dots next to **Edit setup**, and choose **Disable MCP Server** to pause it or **Delete MCP server** to remove it, then confirm. A disabled server has **Delete** right next to it.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [AWS: MCP in the Amazon Q Developer IDE plugins](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/mcp-ide.html)
- [AWS: Amazon Q Developer end of support announcement](https://aws.amazon.com/blogs/devops/amazon-q-developer-end-of-support-announcement/)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
