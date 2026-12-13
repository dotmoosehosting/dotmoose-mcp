# Connect DotMoose to Manus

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

- A Manus account. Custom servers must be reachable over HTTPS, and DotMoose URLs already are.
- No DotMoose account for Tools and Public.

## Easy setup

Connector setup lives in **Connectors**, and it is a few clicks. Choose **Create > Add MCP by URL**, paste name `DotMoose Tools` with URL `https://mcp.dotmoose.com/tools/mcp`, and leave key, token, and header fields empty. Save it, then turn it on for your task.

## Steps

1. In Manus, open **Connectors**.
2. Choose **Create**, then **Add MCP by URL**.
3. **Server name:** `DotMoose Tools`
4. **Server URL:** `https://mcp.dotmoose.com/tools/mcp`
5. Leave any key, token, and header fields empty. Tools needs no sign-in.
6. Choose **Save**. Manus checks that it can talk to the server and retrieves the tools.
7. Repeat for Public, as its own connector. Existing customers can add the Account URL the same way: if Manus asks for sign-in, complete it yourself on the DotMoose page. Never enter a DotMoose password, API key, or token in the form.

If your Manus layout shows **Settings > Integrations > Custom MCP Servers** instead, choose **Add Server** there and fill in the same name, URL, and authentication fields.

## How to use it in a chat

Start a task and name the connector, for example "Use DotMoose Tools to check this domain." Manus uses the enabled connector for the task. If Manus recommends the connector in the conversation, approve it. Enable only what the task needs. A custom MCP connector can also be published to a Project.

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

- **Save fails or no tools appear:** check the URL is the full `https://mcp.dotmoose.com/tools/mcp`, with no spaces, and that authentication fields are empty for Tools and Public.
- **The connector option is missing:** connector availability can depend on account, plan, or region. Check both places above, **Connectors** and **Settings > Integrations**.
- **Manus does not use it:** name the connector in the task prompt, and approve it if Manus recommends it.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

Disconnect the connector in Manus **Connectors**. Removing a connector clears its saved login information and credentials in Manus, so you connect and sign in again if you want it back.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [Manus: Connectors](https://manus.im/docs/integrations/connectors)
- [Manus: Custom MCP Servers](https://manus.im/docs/integrations/custom-mcp)
- [Manus: MCP Connectors](https://manus.im/docs/integrations/mcp-connectors)
- [Manus Help Center: Connectors](https://help.manus.im/en/articles/12231777-how-can-i-use-manus-connectors)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
