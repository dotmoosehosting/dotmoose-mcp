# Connect DotMoose to Microsoft Copilot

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

- Custom MCP in Copilot is set up one of three ways, and this guide covers all three: a Microsoft 365 admin adds it for your organization, you add it to a Copilot Studio agent, or you use Copilot in VS Code on your own computer.
- For the organization route: Microsoft 365 Copilot licences for the people who will use it, and a Global Administrator or AI Administrator to create the connector.
- For Copilot Studio: access to a Copilot Studio agent, in an environment whose policies allow the MCP server.
- No DotMoose account for Tools and Public.

## Easy setup

For your own computer, the VS Code route in Route 3 is the simplest. For a Copilot Studio agent or an organization, setup lives in that admin or agent screen: paste name `DotMoose Tools`, URL `https://mcp.dotmoose.com/tools/mcp`, and no authentication. Pick your route below.

## Steps

### Route 1: your organization, added by an admin

The full admin walk-through is in [Microsoft 365 Copilot](microsoft-365-copilot.md). In short: Microsoft 365 admin center, **Copilot > Connectors**, **Gallery** tab, **Create a new connector**, **Connect to MCP server**, then a display name, a description, the DotMoose URL as the **Base URL**, and **No Auth** for Tools and Public. The admin then uses **Staged rollout** to give it to test users or everyone. Microsoft says changes can take up to 10 minutes.

### Route 2: a Copilot Studio agent

1. Open your agent's **Tools** page.
2. Select **Add a tool**, then **New tool**.
3. In **Create new**, select **Model Context Protocol**.
4. Fill in **Server name**, **Server description**, and **Server URL**, for example `https://mcp.dotmoose.com/tools/mcp`
5. Authentication: **None** for Tools and Public, then select **Create**. Existing customers adding the Account server choose **OAuth 2.0** with **Dynamic discovery**, so Copilot Studio finds the DotMoose sign-in and registers itself. Never type a DotMoose password or secret into the form.
6. On **Add tool**, select **Create a new connection** or use an existing one.
7. Select **Add to agent**.

### Route 3: Copilot on your own computer

VS Code with Copilot adds DotMoose by URL in a few clicks, with the Account sign-in in your browser: [VS Code with GitHub Copilot](vscode.md).

## How to use it in a chat

Organization route: once the connector is enabled and rolled out to you, ask Copilot in plain words and name DotMoose. Refresh Copilot or start a new conversation if it was just added. Copilot Studio: chat with the agent you added DotMoose to, and name DotMoose in your prompt. Write actions show a confirmation card.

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

- **You do not see the connector:** an admin has to enable it, roll it out to you, and include you in user access. Give it 10 minutes, then refresh.
- **Copilot Studio refuses the server:** ask your Power Platform admin whether connector and data policies in that environment allow it.
- **Account sign-in asks for a secret:** pick **Dynamic discovery** under **OAuth 2.0**. DotMoose never needs a secret typed into a form.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

Organization route: an admin opens **Copilot > Connectors > Your connections** and chooses **Disable** to pause the connector, or **Delete** to remove it and its configuration. Copilot Studio: remove the tool from the agent's **Tools** page, and edit or delete the connector itself under **Custom connectors** in Power Apps or Power Automate.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [Microsoft: Set up custom federated connectors](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/set-up-custom-federated-connectors)
- [Microsoft: Federated connectors overview](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/federated-connectors-overview)
- [Microsoft: Add an existing MCP server to a Copilot Studio agent](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
