# Connect DotMoose to Mistral (Le Chat, now Vibe Work)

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

- A Mistral account. Le Chat is now Vibe, and chat.mistral.ai is still the way in.
- Custom connectors are an administrator feature. On Free and Pro, the account owner is the administrator by default, so if it is your own account you can do this.

## Easy setup

Connector setup lives on the **Connectors** page, and it is a few clicks. Add a custom MCP connector named `dotmoosetools` (Mistral names have no spaces) with URL `https://mcp.dotmoose.com/tools/mcp`. Mistral detects that Tools needs no authentication.

## Steps

1. Open the **Connectors** page.
2. Click **+ Add Connector**.
3. Switch to the **Custom MCP Connector** tab.
4. **Connector name:** a simple unique name with no spaces, for example `dotmoosetools`.
5. **Server URL:** `https://mcp.dotmoose.com/tools/mcp`
6. **Description** is optional. Something like "Website, DNS, and email checks" helps the AI choose it.
7. Click **Connect**, and complete sign-in if prompted.
8. Repeat for Public, and for the Account server if you are a customer.

Mistral detects authentication itself: none, bearer or basic, or OAuth 2.1 with dynamic client registration. Tools and Public need none. The Account server uses OAuth, so you sign in on a DotMoose page.

## How to use it in a chat

Check **Connectors > My Connectors**, open the DotMoose card, and look at the **Functions** tab to see the tools and set **Always allow** per function if you want. Then start a chat and name DotMoose in your prompt.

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

- **No custom connector option:** you are not an administrator of the workspace.
- **Name rejected:** use letters and numbers only, no spaces.
- **Known limits:** Mistral says custom connectors do not yet support dynamic tool discovery, resources, or automatic prompt templates. DotMoose tools are still listed when you connect.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

Manage or remove the connector from **Connectors > My Connectors**. Mistral's page does not name the exact remove button, so look in the connector card's options.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [Mistral: MCP connectors](https://docs.mistral.ai/vibe/work/web/connectors/mcp-connectors)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
