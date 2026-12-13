# Connect DotMoose to Perplexity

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

- A Perplexity account. Perplexity's help page does not state a plan requirement for custom remote connectors.
- In an organization, an admin adds connectors, or turns on **Allow members to add custom connectors** (off by default).

## Easy setup

Connector setup lives in **Plugins**, and it is a few clicks. Add a remote MCP connector named `DotMoose Tools` with URL `https://mcp.dotmoose.com/tools/mcp`. Set authentication to **None**, transport to **Streamable HTTP**, and network access to **Public**.

## Steps

1. Click **Plugins** in the sidebar.
2. Choose **Add custom > Add MCP connector**, then **Remote**.
3. **Name:** `DotMoose Tools`
4. **MCP server URL:** `https://mcp.dotmoose.com/tools/mcp`
5. Description is optional.
6. Open **Advanced** and set:
   - **Authentication:** None for Tools and Public. OAuth for the Account server.
   - **Transport:** **Streamable HTTP**
   - **Network access:** Public
7. Tick the acknowledgement checkbox, then click **Add as plugin** (or **Add**).
8. If the plugin page shows **Connect**, click it.
9. Repeat for each DotMoose server.

Organization admins use **Organization settings > Connectors > Custom connector**. A new organization connector starts turned off, so turn it on there after adding it.

Account server note: Perplexity documents OAuth and can discover endpoints automatically when a server supports dynamic client registration. If it asks you to type a client secret or a DotMoose password, stop and use Tools and Public here, and another client for your account.

## How to use it in a chat

Start a chat and name the connector in your prompt, for example "Use DotMoose Tools to...". In Computer, type `/` and select the DotMoose plugin under **Plugins**.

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

- **Error tag on the Installed tab:** validation failed. Check the URL, and that Transport is Streamable HTTP, not SSE.
- **Organization connector missing for members:** it starts turned off. An admin turns it on in **Organization settings > Connectors**.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

Plugin: **Installed**, open the plugin, **More actions**, **Delete plugin**. Standalone connector: use the ellipsis menu on its card and choose delete.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [Perplexity: Adding custom remote connectors](https://www.perplexity.ai/help-center/en/articles/13915507-adding-custom-remote-connectors)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
