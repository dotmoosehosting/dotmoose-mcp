# Connect DotMoose to Codex (CLI and ChatGPT desktop app)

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

- Codex CLI, the ChatGPT desktop app, or the IDE extension. They share the same MCP settings on the same computer.
- No DotMoose account for Tools and Public.

## Easy setup: paste this to your AI

Paste this into a local Codex chat in the CLI, desktop app, or IDE extension. Codex will likely ask approval to edit its config outside your workspace. Approve that one file edit if the path and change look right. This adds DotMoose for you on this computer, across the local Codex surfaces that share the config.

```text
Connect DotMoose to this app for me by editing ~/.codex/config.toml (ask me for approval to edit outside the workspace if your sandbox requires it). Create the file and any folder it needs if they do not exist. Add DotMoose Tools at https://mcp.dotmoose.com/tools/mcp and DotMoose Public at https://mcp.dotmoose.com/public/mcp. Both use Streamable HTTP and need no authentication. Use exactly this configuration:

[mcp_servers.dotmoose-tools]
url = "https://mcp.dotmoose.com/tools/mcp"

[mcp_servers.dotmoose-public]
url = "https://mcp.dotmoose.com/public/mcp"

Merge it into the existing config. Preserve all existing MCP servers and settings, and do not overwrite the file or any unrelated entry. If a DotMoose entry with one of these names already exists, update only that entry to match. Add no passwords, tokens, or secrets. Validate the syntax after editing and show me exactly what changed. Do not claim the new servers work in this session. When you are done, tell me to start a new Codex session (in the desktop app, restart the app if the servers do not appear), check /mcp, and then run this test in the new session: Use DotMoose Tools to check the TLS certificate for dotmoose.com and tell me who issued it and when it expires.
```

Existing DotMoose customers can add this optional line to the prompt above:

```text
Also merge in the DotMoose Account server as [mcp_servers.dotmoose] with url = "https://mcp.dotmoose.com/mcp". It uses OAuth browser sign-in. Never ask me for a password in chat. Tell me to run codex mcp login dotmoose in a terminal, or select Authenticate in the desktop app, and sign in on the DotMoose page in my browser.
```


## Manual steps

### Easiest: in the desktop app

1. Open **Settings**, then **MCP servers**.
2. Select **Add server**.
3. Enter a name, choose **Streamable HTTP**, and paste the URL.
4. Save, then select **Restart**.
5. For the Account server only, select **Authenticate** and sign in on the DotMoose page that opens in your browser.
6. Repeat for each DotMoose server you want.

### Or: one command in a terminal

```bash
codex mcp add dotmoose-tools --url https://mcp.dotmoose.com/tools/mcp
codex mcp add dotmoose-public --url https://mcp.dotmoose.com/public/mcp
```

Existing customers can also add the Account server, then sign in. Adding the URL alone does not sign you in:

```bash
codex mcp add dotmoose --url https://mcp.dotmoose.com/mcp
codex mcp login dotmoose
```

### Or: install all three as the DotMoose plugin

```text
codex plugin marketplace add dotmoosehosting/dotmoose-mcp
```

Then open the Plugins Directory in the desktop app, select the DotMoose source, and install DotMoose. If it does not appear, restart the desktop app and look again.

### What the config file looks like

Codex saves servers in `~/.codex/config.toml` (project servers go in `.codex/config.toml` and only load for trusted projects). You do not need to edit it by hand if you used the steps above.

```toml
[mcp_servers.dotmoose-tools]
url = "https://mcp.dotmoose.com/tools/mcp"

[mcp_servers.dotmoose-public]
url = "https://mcp.dotmoose.com/public/mcp"
```

## How to use it in a chat

Start Codex and type `/mcp` to see connected servers and the tools Codex can call. Then just ask your question in plain words. Codex may ask permission before a tool call, especially for anything that changes something. If you added a server while Codex was already open and it does not show up, start a new session.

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

- **Project server ignored:** project config only loads for trusted projects. Add it at user level instead.
- **Account server connects but has no tools, or asks for sign-in:** run `codex mcp login dotmoose`.
- **Check what is saved:** `codex mcp list`, or `codex mcp get dotmoose-tools`. In a session, `/mcp verbose` shows diagnostics.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

```bash
codex mcp logout dotmoose
codex mcp remove dotmoose-tools
```

`logout` removes the stored sign-in. `remove` deletes the server. To pause a server without deleting it, set `enabled = false` under it in the config file.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [Codex: Model Context Protocol](https://learn.chatgpt.com/docs/extend/mcp)
- [Codex CLI reference](https://learn.chatgpt.com/docs/cli/reference)
- [Codex: Agent approvals and security](https://learn.chatgpt.com/docs/agent-approvals-security)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
