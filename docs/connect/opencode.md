# Connect DotMoose to OpenCode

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

- OpenCode.

## Easy setup: paste this to your AI

Paste this into OpenCode in your project, in an agent that can edit files. OpenCode can update its own project config for you. Approve the file or terminal permission if your permission rules ask.

```text
Connect DotMoose to OpenCode for this project. Edit the project config this project already uses if there is one (opencode.json, opencode.jsonc, .opencode/opencode.json, or .opencode/opencode.jsonc). If there is none, create opencode.jsonc. Add these servers under mcp.servers, exactly as written. Current OpenCode puts servers under mcp.servers, not directly under mcp:

{
  "mcp": {
    "servers": {
      "dotmoose-tools": {
        "type": "remote",
        "url": "https://mcp.dotmoose.com/tools/mcp"
      },
      "dotmoose-public": {
        "type": "remote",
        "url": "https://mcp.dotmoose.com/public/mcp"
      }
    }
  }
}

These are DotMoose Tools at https://mcp.dotmoose.com/tools/mcp and DotMoose Public at https://mcp.dotmoose.com/public/mcp. Both use Streamable HTTP with no authentication and no headers. Merge this into the existing config if the file already exists. Preserve all existing MCP servers and settings, and do not overwrite the file. Do not add any password, token, header, or secret. Validate the syntax after editing, and show me exactly what changed. Then tell me to quit and start OpenCode again, check /mcps, and run this test in the new session: Use DotMoose Tools to check the TLS certificate for dotmoose.com and tell me who issued it and when it expires.
```

Existing DotMoose customers: add this line to the prompt above before you send it.

```text
Also add a "dotmoose" server under the same mcp.servers, with "type": "remote" and "url": "https://mcp.dotmoose.com/mcp". That is DotMoose Account. OAuth is on by default for remote servers, so if it says it needs authentication I will run /mcps in OpenCode and sign in on the DotMoose page in my browser, or run opencode mcp auth dotmoose. Never ask me for my password in chat.
```

## Manual steps

```bash
opencode mcp add dotmoose-tools --url https://mcp.dotmoose.com/tools/mcp
opencode mcp add dotmoose-public --url https://mcp.dotmoose.com/public/mcp
opencode mcp list
```

Add `--global` if you want DotMoose in every project.

Customers: add the Account URL too. OAuth is on by default for remote servers. If it says it needs authentication, run `/mcps` in OpenCode and sign in, or:

```bash
opencode mcp auth dotmoose
```

By hand, current config puts servers under `mcp.servers`:

```json
{
  "mcp": {
    "servers": {
      "dotmoose-tools": {
        "type": "remote",
        "url": "https://mcp.dotmoose.com/tools/mcp"
      }
    }
  }
}
```

## How to use it in a chat

Start OpenCode, check `/mcps`, then ask your question.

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

- **Needs authentication:** run `/mcps` and sign in, or `opencode mcp auth dotmoose`.
- **Old config shape:** servers now go under `mcp.servers`, not directly under `mcp`.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

Set `"disabled": true` to pause a server, delete its config entry to remove it, and run `opencode mcp logout dotmoose` to clear the stored sign-in.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [OpenCode: MCP servers](https://opencode.ai/docs/mcp-servers)

- [OpenCode: Config](https://opencode.ai/docs/config)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
