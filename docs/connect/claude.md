# Connect DotMoose to Claude (web and Desktop)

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

- A Claude account. Anthropic's current docs list custom connectors on Free, Pro, Max, Ultra, Team, and Enterprise. Free can add one custom connector, so pick Tools if you are on Free.
- On Team and Enterprise, an Owner adds the connector for the organization first (an Enterprise member whose role includes managing organization libraries can also do it). Members then connect it themselves.
- This works the same on claude.ai and in Claude Desktop. You do not need to edit any config file, and there is no local server to run.

## Easy setup

Connector setup lives in Claude settings, and it is a few clicks. Open https://claude.ai/customize/connectors, choose **Add custom connector**, and paste name `DotMoose Tools` with URL `https://mcp.dotmoose.com/tools/mcp`. Tools needs no authentication. Keep any setting Claude marks **Detected**, then add it and turn it on in a new chat.

## Steps

1. Open your connectors: go to https://claude.ai/customize/connectors, or in the desktop app select **Customize** in the sidebar, then **Connectors**. If the sidebar shows **Plugins** instead, select **Plugins**.
2. Select **Add**, then **Add custom connector**.
3. Paste the URL, for example `https://mcp.dotmoose.com/tools/mcp`, and a name if asked. Click **Continue**.
4. Check the name and sign-in settings. Keep anything marked **Detected** as it is. Tools and Public should show no sign-in. The Account server should show a sign-in (OAuth) option.
5. Click **Add**.
6. If the connector shows **Connect**, click it. For the Account server, sign in on the DotMoose page that opens.
7. Repeat for each DotMoose server you want.

Team and Enterprise owners: use **Organization settings > Connectors**, select **Add**, choose the custom connector option (choose **Web** if asked for a type), paste the URL, keep the **Detected** settings, and click **Add**. Each member then clicks **Connect** on it in their own connectors.

## How to use it in a chat

In a chat, click **+**, find DotMoose under **Connectors** or **Plugins**, and turn it on for that conversation. Then ask your question. If a connector you just added is not in an already-open chat, start a new chat.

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

- **"You already have a connector with this URL":** it is already added. Look in your connectors list instead of adding it again.
- **Team or Enterprise:** an Owner adds it for the organization first, then you connect it.
- **Wrong URL typed:** the URL and sign-in settings cannot be edited after adding. Remove the connector and add it again.
- **Free plan limit:** Free allows one custom connector. Remove the old one, or upgrade.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

Open your connectors, select the DotMoose connector, open its three-dot menu, select **Remove**, and confirm. Team and Enterprise owners use **Remove from your team** or **Remove from your organization**, which removes it for everyone.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [Claude: Add a custom connector](https://claude.com/docs/connectors/custom/add-unlisted)
- [Claude: Connectors getting started](https://claude.com/docs/connectors/getting-started.md)
- [Claude support: Using remote MCP servers](https://support.claude.com/en/articles/11175166-using-remote-mcp-servers-with-claude-ai)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
