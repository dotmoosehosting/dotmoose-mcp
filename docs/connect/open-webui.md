# Connect DotMoose to Open WebUI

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

- Open WebUI, and admin access to add the server. Open WebUI supports native Streamable HTTP MCP.
- If you will use OAuth, set a stable `WEBUI_SECRET_KEY` first, as its docs say.

## Easy setup

An admin adds DotMoose once in **Settings > Integrations**, and it is a few clicks. Add an MCP connector with URL `https://mcp.dotmoose.com/tools/mcp`, **Auth: None**, and Connection ID `dotmoose-tools`. Verify, save, and users can turn it on in chat.

## Steps

1. As an admin, open **Settings > Integrations**.
2. In the **Tools** section, next to **Connectors**, click **+**, then **MCP**.
3. **Type:** MCP (Streamable HTTP)
4. **URL:** `https://mcp.dotmoose.com/tools/mcp`
5. **Auth:** None for Tools and Public.
6. **Connection ID:** a simple ID such as `dotmoose-tools`.
7. Click **Verify Connection**. For a no-auth server this should list the tools.
8. Click **Save**.
9. Repeat for Public.

Customers: the Account server can use the OAuth 2.1 (DCR) auth mode. Each person signs in with their own DotMoose account. Think before offering an account connector on a shared instance, and never share one person's sign-in with everyone.

## How to use it in a chat

In a chat, click **+ > Tools** and switch the DotMoose server on, then ask your question.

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

- **Verify Connection fails:** check the URL and that your Open WebUI server can reach the public internet.
- **OAuth breaks after a restart:** a changing `WEBUI_SECRET_KEY` will do that. Set a stable one.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

Remove the connection in **Settings > Integrations**, in the same Tools section where you added it.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [Open WebUI: MCP](https://docs.openwebui.com/features/tools/mcp.txt)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
