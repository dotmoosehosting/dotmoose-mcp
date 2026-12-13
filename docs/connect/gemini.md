# Connect DotMoose to Gemini (website and app)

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

- A personal Google Account, 18 or over, in the US, with Gemini **History** on. Google lists these as the requirements for custom apps, and custom apps are in English for now.
- A computer for setup. Google connects custom apps in the Gemini web app, and after setup the app is there in the Gemini mobile app and web app.
- No DotMoose account for Tools and Public.

## Easy setup

Connector setup lives in Gemini Connected Apps settings, and it is a few clicks on a computer. Add a custom app with name `DotMoose Tools` and URL `https://mcp.dotmoose.com/tools/mcp`. Tools needs no authentication. Finish connecting it, then start a new chat.

## Steps

1. On a computer, go to https://gemini.google.com
2. In the sidebar, click **Customize**. If you do not see it, click **More** first.
3. At the top, click **Connectors**. This is your Connected Apps settings.
4. Connect a custom app by its MCP server URL, and paste `https://mcp.dotmoose.com/tools/mcp`
5. Give it a name you will recognize, such as `DotMoose Tools`, and finish connecting it. Gemini checks the server and shows the actions it found.
6. Repeat for Public. Existing customers can add the Account URL the same way and sign in on the DotMoose page when Gemini asks.

### The same thing in Developer Mode

Google also documents this route in full, handy if you are testing:

1. Open **Settings > Gemini Apps Developer Mode**, or go to `gemini.google.com/devmode`.
2. In **Choose an app**, click **+ Create new**.
3. In **Connect to an MCP server**, paste the DotMoose URL in **MCP Server URL**, then click **Next**. Leave the extra client fields empty: DotMoose registers the connection automatically.
4. Select **I understand and accept the security and privacy risks of connecting this custom app**, then click **Connect**.
5. In **Save your custom app**, enter a display name, check the tools under **Available actions**, and click **Connect**.

## How to use it in a chat

In a chat, type `@` and select the DotMoose app, then ask your question. Custom apps work in quick actions in chat and in task threads, on the web and in the mobile app after setup. Gemini asks you to confirm write actions yourself. That is normal.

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

- **No custom app option in Connectors:** check the requirements above: personal Google Account, 18 or over, in the US, History on, and setup on the web.
- **The app is missing on your phone:** finish connecting it on the web first, then reopen the mobile app.
- **Gemini does not use it:** type `@` and pick the DotMoose app for that prompt.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

In Connected Apps settings on the web, unlink the DotMoose app to disconnect it, or remove the custom app to delete it and unlink its server from your Google Account. You can also unlink it from your Google Account's **Linked apps** page.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [Google: Connect custom apps in Gemini](https://support.google.com/gemini/answer/17209137)
- [Google: Connected Apps in Gemini](https://support.google.com/gemini/answer/13695044)
- [Google: Gemini Apps Developer Mode](https://developers.google.com/connected-apps/mcp/dev-mode/usage)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
