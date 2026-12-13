# Connect DotMoose to LibreChat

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

- A LibreChat account whose role can create MCP servers, or an operator who can edit the server config file for you.
- For the Account server, the instance needs `DOMAIN_SERVER` set to its real public address, because the DotMoose sign-in returns there. Each user signs in with their own DotMoose account.

## Easy setup

If your role can create servers, setup is a few clicks in the app, with no file edit and no restart:

1. Open **MCP Settings** in the side panel and click **Add MCP** (the **+** button).
2. **Name:** `DotMoose Tools`. **MCP Server URL:** `https://mcp.dotmoose.com/tools/mcp`. **Transport:** **Streamable HTTPS**.
3. **Authentication:** **None (Auto-detect)**. Check **I trust this application**, then click **Create**.
4. Repeat for Public if you want it. Customers can add the Account URL the same way and leave authentication on **None (Auto-detect)** so LibreChat switches to the DotMoose browser sign-in, or pick **OAuth** and leave the client fields empty. Never type a DotMoose password into LibreChat.

If the **+** button is not there, your operator can use the file setup below.

## Steps for operators: librechat.yaml

Use this when in-app creation is turned off, or to make DotMoose available to everyone with MCP permission. Add this to `librechat.yaml`:

```yaml
mcpServers:
  dotmoose-tools:
    type: streamable-http
    url: https://mcp.dotmoose.com/tools/mcp
  dotmoose-public:
    type: streamable-http
    url: https://mcp.dotmoose.com/public/mcp
  dotmoose:
    type: streamable-http
    url: https://mcp.dotmoose.com/mcp
    requiresOAuth: true
```

Leave the `dotmoose` Account block out if nobody on the instance is a DotMoose customer. `requiresOAuth: true` with no `oauth` block is the whole setup: LibreChat discovers the DotMoose sign-in and registers itself the first time a user connects, and the sign-in returns to `${DOMAIN_SERVER}/api/mcp/dotmoose/oauth/callback`. Keep the `type` lines, because an entry with no type defaults to the older SSE.

Apply the config the way you normally apply `librechat.yaml` changes for your version, which may mean restarting LibreChat.

## How to use it in a chat

Select the DotMoose tools in a chat that supports tools, then ask your question. Exact menu labels vary by LibreChat version, so check your version's docs if you cannot find the tool picker.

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

- **Server missing after editing:** the instance may need a restart to read `librechat.yaml` again.
- **Instance cannot reach DotMoose:** check outbound internet access from the LibreChat server, not your browser.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

Remove the DotMoose blocks from `librechat.yaml` and apply the config again.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [LibreChat: MCP](https://www.librechat.ai/docs/features/mcp)
- [LibreChat: MCP servers](https://www.librechat.ai/docs/configuration/librechat_yaml/object_structure/mcp_servers)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
