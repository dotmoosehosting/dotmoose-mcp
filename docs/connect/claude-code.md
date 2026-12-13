# Connect DotMoose to Claude Code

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

- Claude Code installed and signed in.
- A terminal. No DotMoose account for Tools and Public.

## Easy setup: paste this to your AI

Paste this into Claude Code in the project where you want DotMoose. Approve the file edit if Claude Code asks. This uses the project file, so DotMoose is added for this project and the file can be shared with the repo. For all projects, use the manual `--scope user` route below.

```text
Connect DotMoose to this app for me by editing .mcp.json in the project root. Create the file and any folder it needs if they do not exist. Add DotMoose Tools at https://mcp.dotmoose.com/tools/mcp and DotMoose Public at https://mcp.dotmoose.com/public/mcp. Both use Streamable HTTP and need no authentication. Use exactly this configuration:

{
  "mcpServers": {
    "dotmoose-tools": {
      "type": "http",
      "url": "https://mcp.dotmoose.com/tools/mcp"
    },
    "dotmoose-public": {
      "type": "http",
      "url": "https://mcp.dotmoose.com/public/mcp"
    }
  }
}

Merge it into the existing config. Preserve all existing MCP servers and settings, and do not overwrite the file or any unrelated entry. If a DotMoose entry with one of these names already exists, update only that entry to match. Add no passwords, tokens, or secrets. Validate the syntax after editing and show me exactly what changed. Do not claim the new servers work in this session. When you are done, tell me to exit and start Claude Code again, approve the project servers when asked, and check /mcp, and then run this test in the new session: Use DotMoose Tools to check the TLS certificate for dotmoose.com and tell me who issued it and when it expires.
```

Existing DotMoose customers can add this optional line to the prompt above:

```text
Also merge in "dotmoose": {"type": "http", "url": "https://mcp.dotmoose.com/mcp"} under mcpServers. It uses OAuth browser sign-in. Never ask me for a password in chat. Tell me that after restarting Claude Code I should type /mcp, select dotmoose, choose Authenticate, and sign in on the DotMoose page in my browser.
```


## Manual steps

Run these in a terminal, not inside a Claude Code session:

```bash
claude mcp add --transport http dotmoose-tools https://mcp.dotmoose.com/tools/mcp
claude mcp add --transport http dotmoose-public https://mcp.dotmoose.com/public/mcp
claude mcp list
```

By default a server is added for you, in the current project only. Add `--scope user` if you want it in all your projects, or `--scope project` to share it with your team through the repo.

Existing customers, add the Account server and sign in:

```bash
claude mcp add --transport http dotmoose https://mcp.dotmoose.com/mcp
claude mcp login dotmoose
```

Your browser opens a DotMoose sign-in page. You can also sign in inside Claude Code: type `/mcp`, select the server, and choose **Authenticate**.

If you would rather edit a file, project servers live in `.mcp.json` in the project root. Note that `type` is required. A URL entry with no `type` is skipped.

```json
{
  "mcpServers": {
    "dotmoose-tools": {
      "type": "http",
      "url": "https://mcp.dotmoose.com/tools/mcp"
    },
    "dotmoose-public": {
      "type": "http",
      "url": "https://mcp.dotmoose.com/public/mcp"
    }
  }
}
```

Connectors you already added on claude.ai also load in Claude Code when you are signed in with that account, so you may not need to add DotMoose twice.

## How to use it in a chat

Start `claude`, type `/mcp` to see servers, their status, and their tools, then ask your question in plain words. The first tool call may ask permission. `.mcp.json` is read when a session starts, so after editing that file, exit and start Claude Code again, and approve the project server when asked.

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

- **`/mcp` shows no servers:** the server may have been added in a different project, or the JSON may be malformed. `claude mcp list` shows status, including Connected, Needs authentication, Failed to connect, and Pending approval.
- **Needs authentication:** run `claude mcp login dotmoose`, or use `/mcp` and **Authenticate**.
- **Check the exact URL saved:** `claude mcp get dotmoose-tools`. If it is wrong, remove it and add it again.
- **Browser did not open:** copy the sign-in URL Claude Code prints and open it yourself.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

```bash
claude mcp logout dotmoose
claude mcp remove dotmoose-tools
```

If the same name exists in more than one scope, add `--scope`, for example `--scope local`. Connectors added on claude.ai are removed on claude.ai, not with this command.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [Claude Code: MCP quickstart](https://code.claude.com/docs/en/mcp-quickstart)
- [Claude Code: MCP reference](https://code.claude.com/docs/en/mcp)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
