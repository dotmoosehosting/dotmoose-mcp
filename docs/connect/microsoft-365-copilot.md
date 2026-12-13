# Connect DotMoose to Microsoft 365 Copilot (admins only)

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

- This is for Microsoft 365 admins, not individual users. You need Global Administrator or AI Administrator, plus a developer name, website URL, privacy policy URL, and terms of use URL.
- Setting up Copilot for yourself, or adding DotMoose to a Copilot Studio agent? See [Microsoft Copilot](microsoft-copilot.md).
- This guide adds Tools and Public: a display name, a description, the Base URL, and **No Auth**. An authenticated connector here needs an OAuth app registered ahead of time in the Teams Developer Portal, so customers who want their DotMoose account in Copilot use the Copilot Studio route in the guide above.

## Easy setup

This is one short admin form. In **Copilot > Connectors**, create an MCP connector with display name `DotMoose Tools`, Base URL `https://mcp.dotmoose.com/tools/mcp`, and **No Auth**. Save it, then roll it out to your test users or everyone.

## Steps

1. In the Microsoft 365 admin center, go to **Copilot > Connectors**.
2. On the **Gallery** tab, under **Created by your org**, open the **Create a new connector** tile and click **Add**.
3. On the **Custom connector** page, under **Connect to MCP server**, click **Add**.
4. **Display name:** `DotMoose Tools`
5. **Description:** what it is for, in plain words.
6. **Base URL:** `https://mcp.dotmoose.com/tools/mcp`
7. Choose **No Auth**, then **Save**.
8. Repeat for Public if you want it.
9. In **Your Connections**, use **Staged rollout** or **Deploy to all users**, and make sure it is enabled. Microsoft says changes can take up to 10 minutes.

Useful DotMoose links if the form asks: website https://dotmoose.com/, privacy https://dotmoose.com/privacy/, terms https://dotmoose.com/terms/.

## How to use it in a chat

Once it is deployed and enabled for them, users ask Copilot in plain words and name DotMoose. Test it yourself first with the prompt below before rolling it out to everyone.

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

- **Users cannot see it:** check **Your Connections** is enabled and deployed, and the org settings for agents and plugins built by your organization and user access. Wait 10 minutes.
- **OAuth dead end:** expected for the Account server here. Use Tools and Public.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

In **Copilot > Connectors > Your Connections**, **Disable** it to pause it or **Delete** it to remove it.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [Microsoft: Set up custom federated connectors](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/set-up-custom-federated-connectors)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
