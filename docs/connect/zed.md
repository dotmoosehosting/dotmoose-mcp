# Connect DotMoose to Zed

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

- Zed with a model or provider set up for the Agent Panel.
- No DotMoose account for Tools and Public. Zed connects remote servers by URL, and the Account server signs you in with the standard MCP OAuth flow.

## Easy setup: paste this to your AI

Paste this into the Zed Agent Panel in the Write profile, with your project open. Approve the file edit if Zed asks, and trust the project if Zed shows Restricted Mode, because project settings only load for a trusted project. This adds DotMoose to this project.

```text
Connect DotMoose to this app for me by editing .zed/settings.json in the project folder (preserve any comments already in the file). Create the file and any folder it needs if they do not exist. Add DotMoose Tools at https://mcp.dotmoose.com/tools/mcp and DotMoose Public at https://mcp.dotmoose.com/public/mcp. Both use Streamable HTTP and need no authentication. Use exactly this configuration:

{
  "context_servers": {
    "dotmoose-tools": {
      "url": "https://mcp.dotmoose.com/tools/mcp"
    },
    "dotmoose-public": {
      "url": "https://mcp.dotmoose.com/public/mcp"
    }
  }
}

Merge it into the existing config. Preserve all existing MCP servers and settings, and do not overwrite the file or any unrelated entry. If a DotMoose entry with one of these names already exists, update only that entry to match. Add no passwords, tokens, or secrets. Validate the syntax after editing and show me exactly what changed. Do not claim the new servers work in this session. When you are done, tell me to restart Zed, trust the project if asked, check Settings, then AI, then MCP Servers for a green dot, and start a new Agent Panel thread, and then run this test in the new session: Use DotMoose Tools to check the TLS certificate for dotmoose.com and tell me who issued it and when it expires.
```

Existing DotMoose customers can add this optional line to the prompt above:

```text
Also merge in "dotmoose": {"url": "https://mcp.dotmoose.com/mcp"} under context_servers, with no headers. It uses OAuth browser sign-in. Never ask me for a password in chat. Tell me to complete the DotMoose sign-in in my browser when Zed prompts me to authenticate.
```


## Manual steps

1. Open **Settings > AI > MCP Servers**.
2. Click **Add Server**, then **Add Remote Server**.
3. Enter a name and the URL, for example `https://mcp.dotmoose.com/tools/mcp`.
4. Repeat for each DotMoose server.

Or edit settings yourself. User settings are `~/.config/zed/settings.json` on macOS and Linux, and project settings are `.zed/settings.json`. Zed calls them `context_servers`, not `mcpServers`.

```json
{
  "context_servers": {
    "dotmoose-tools": {
      "url": "https://mcp.dotmoose.com/tools/mcp"
    },
    "dotmoose-public": {
      "url": "https://mcp.dotmoose.com/public/mcp"
    }
  }
}
```

For a server that needs sign-in and has no Authorization header configured, Zed prompts you to authenticate with the standard MCP OAuth flow. Customers add the Account URL the same way, with no headers, and Zed prompts for the DotMoose sign-in. Never put a DotMoose password or token in a header.

## How to use it in a chat

Check **Settings > AI > MCP Servers**: a green dot with the tooltip **Server is active** means it is running. Then go to the Agent Panel and ask your question. Naming DotMoose in the prompt helps. Tool calls ask for confirmation by default.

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

- **Project server ignored:** Restricted Mode blocks `.zed/settings.json` until you trust the worktree.
- **The model does not call the tool:** models vary a lot at this. Name the server, or make an Agent Profile with only the DotMoose tools turned on.
- **Only tools and prompts:** Zed does not list MCP resources, sampling, or elicitation. DotMoose tools still work as tools.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

In **Settings > AI > MCP Servers**, use the toggle to turn a server off, or the **Uninstall** trash button to remove it.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [Zed: MCP](https://zed.dev/docs/ai/mcp.md)
- [Zed: Agent settings](https://zed.dev/docs/ai/agent-settings)
- [Zed: Worktree trust](https://zed.dev/docs/worktree-trust)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
