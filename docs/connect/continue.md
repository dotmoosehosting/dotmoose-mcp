# Connect DotMoose to Continue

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

- Continue in your editor, with a model that supports tool calling.
- MCP in Continue only works in agent mode.
- This guide connects Tools and Public: each entry is `type: streamable-http` plus the DotMoose URL, with no account, no `apiKey`, and no headers. The Account server needs a browser OAuth sign-in, so use a client in this guide set whose Account section shows that sign-in.

## Easy setup: paste this to your AI

Open your project, switch Continue to agent mode, and paste this in. Continue can create the project file for you. Approve the file or terminal permission if it asks. This connects Tools and Public in this project. The Account server needs a browser OAuth sign-in, so use a client in this guide set whose Account section shows that sign-in for your account.

```text
Connect DotMoose to Continue for this project. Create .continue/mcpServers/dotmoose.yaml (note the plural folder name, mcpServers) with exactly this content:

name: DotMoose
version: 0.0.1
schema: v1
mcpServers:
  - name: dotmoose-tools
    type: streamable-http
    url: https://mcp.dotmoose.com/tools/mcp
  - name: dotmoose-public
    type: streamable-http
    url: https://mcp.dotmoose.com/public/mcp

These are DotMoose Tools at https://mcp.dotmoose.com/tools/mcp and DotMoose Public at https://mcp.dotmoose.com/public/mcp. Both use Streamable HTTP with no authentication, no apiKey, and no headers. Merge this into the existing config if the file already exists. Preserve all existing MCP servers and settings, and do not overwrite the file. Do not add any password, token, header, or secret. Validate the syntax after editing, and show me exactly what changed. Then tell me: Continue refreshes its config when the file is saved, so start a new chat in agent mode, make sure DotMoose is on in the tools menu, and run this test there: Use DotMoose Tools to check the TLS certificate for dotmoose.com and tell me who issued it and when it expires.
```

## Manual steps

Create a file in your project at `.continue/mcpServers/dotmoose.yaml`. Note the plural folder name, `mcpServers`.

```yaml
name: DotMoose
version: 0.0.1
schema: v1
mcpServers:
  - name: dotmoose-tools
    type: streamable-http
    url: https://mcp.dotmoose.com/tools/mcp
  - name: dotmoose-public
    type: streamable-http
    url: https://mcp.dotmoose.com/public/mcp
```

Save the file. Continue refreshes its config when a config file is saved in the editor.

To have DotMoose in every project instead, add the same `mcpServers` list to your user config: `~/.continue/config.yaml` on macOS and Linux, or `%USERPROFILE%\.continue\config.yaml` on Windows. If that file already has `name`, `version`, and `schema`, do not repeat them.

## How to use it in a chat

Switch Continue to **agent mode**. MCP tools are not available in other modes. Click the tools icon in the input toolbar to see tool groups and policies (Ask First is the default), make sure DotMoose is on, then ask your question.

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

- **No tools at all:** you are probably not in agent mode, or your model cannot call tools.
- **File ignored:** the folder must be `.continue/mcpServers`, plural, and a standalone file needs `name`, `version`, and `schema`.
- **Transport spelling:** Continue uses `streamable-http` with a hyphen.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

Toggle the DotMoose tool group off in the tools menu, set its tools to Excluded, or delete the YAML file or config entry.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [Continue: MCP](https://docs.continue.dev/customize/deep-dives/mcp)
- [Continue: Configuration](https://docs.continue.dev/customize/deep-dives/configuration)
- [Continue: Reference](https://docs.continue.dev/reference)

- [Continue: How Agent Mode Works](https://docs.continue.dev/ide-extensions/agent/how-it-works)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
