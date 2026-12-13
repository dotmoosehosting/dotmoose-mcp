# Connect DotMoose to Raycast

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

- Raycast with AI. HTTP servers also work on iOS.

## Easy setup

Run **Install MCP Server** in Raycast. Paste name `DotMoose Tools`, choose **HTTP**, and use URL `https://mcp.dotmoose.com/tools/mcp` with headers empty. Tools needs no authentication. Press install, then mention it with `@` in AI Chat.

## Steps

1. Run the **Install MCP Server** command, or open **Manage MCP Servers** and choose **Install New Server**.
2. **Name & Icon:** `DotMoose Tools`
3. **Transport:** HTTP
4. **URL:** `https://mcp.dotmoose.com/tools/mcp`
5. Leave HTTP Headers empty. For Tools and Public there is no sign-in.
6. Press **Install MCP Server**.
7. Repeat for Public.

Customers: add the Account URL with **OAuth Type** set to Dynamic. Raycast registers itself and opens your browser to sign in.

## How to use it in a chat

In AI Chat or Quick AI, type `@` and mention DotMoose, then ask your question. **Manage MCP Servers** shows status (Running, Stopped, or Error) and the tool list.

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

- **Error status:** check the URL and that Transport is HTTP.
- **Sign-in stuck:** use **Logout Server** to clear stored tokens, then connect again.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

In **Manage MCP Servers**, open the Action Panel and choose **Uninstall**. **Logout Server** clears the sign-in.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [Raycast: Model Context Protocol](https://manual.raycast.com/ai/model-context-protocol)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
