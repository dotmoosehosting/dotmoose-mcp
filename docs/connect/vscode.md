# Connect DotMoose to VS Code with GitHub Copilot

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

- VS Code with Copilot, AI features turned on, and a project folder open.
- Copilot Business and Enterprise: your organization may have MCP servers in Copilot turned off by policy. It is disabled by default for organizations that configure that policy, so you may need an admin. This does not apply to Copilot Free, Pro, Pro+, or Max.

## Easy setup: paste this to your AI

Paste this into Copilot chat with **Copilot** selected as the session target and your project folder open, in a mode that can edit files. Approve the file edit and any server trust prompt if VS Code asks. This adds DotMoose to this workspace. The manual steps below cover the personal, all-workspaces route.

```text
Connect DotMoose to this app for me by editing .mcp.json at the workspace root (not .vscode/mcp.json). Create the file and any folder it needs if they do not exist. Add DotMoose Tools at https://mcp.dotmoose.com/tools/mcp and DotMoose Public at https://mcp.dotmoose.com/public/mcp. Both use Streamable HTTP and need no authentication. Use exactly this configuration:

{
  "mcpServers": {
    "dotmooseTools": {
      "type": "http",
      "url": "https://mcp.dotmoose.com/tools/mcp",
      "tools": [
        "*"
      ]
    },
    "dotmoosePublic": {
      "type": "http",
      "url": "https://mcp.dotmoose.com/public/mcp",
      "tools": [
        "*"
      ]
    }
  }
}

Merge it into the existing config. Preserve all existing MCP servers and settings, and do not overwrite the file or any unrelated entry. If a DotMoose entry with one of these names already exists, update only that entry to match. Add no passwords, tokens, or secrets. Validate the syntax after editing and show me exactly what changed. Do not claim the new servers work in this session. When you are done, tell me to start a new Copilot chat with Copilot selected as the session target, accept any server trust prompt, and check the servers under Chat: Open Customizations, then MCP Servers, and then run this test in the new session: Use DotMoose Tools to check the TLS certificate for dotmoose.com and tell me who issued it and when it expires.
```

Existing DotMoose customers can add this optional line to the prompt above:

```text
Also merge in "dotmooseAccount": {"type": "http", "url": "https://mcp.dotmoose.com/mcp", "tools": ["*"]} under mcpServers. It uses OAuth browser sign-in. Never ask me for a password in chat. Tell me to complete the DotMoose sign-in in my browser when prompted, or use Authenticate in the server actions.
```


## Manual steps

### Easiest: click through it

1. Select **Copilot** in the **Session Target** dropdown.
2. Open the Command Palette and run **Chat: Open Customizations**.
3. Select **MCP Servers**.
4. Select **Add Server** (the `+`) in the **User** group.
5. Choose **HTTP (HTTP or Server-Sent Events)**.
6. Paste the URL, for example `https://mcp.dotmoose.com/tools/mcp`, then give it a unique ID such as `dotmooseTools`.
7. Select **Global**, then **Copilot Global**.
8. Review and accept the trust prompt.
9. Repeat for each DotMoose server. The command **MCP: Add Server** does the same thing.

For the Account server, complete the DotMoose sign-in in your browser when prompted, or use **Authenticate** in the server actions.

### Or: edit the config file

User config is `~/.copilot/mcp-config.json`. A project can use `.mcp.json` at the workspace root. Server names should have no spaces.

```json
{
  "mcpServers": {
    "dotmooseTools": {
      "type": "http",
      "url": "https://mcp.dotmoose.com/tools/mcp",
      "tools": ["*"]
    },
    "dotmoosePublic": {
      "type": "http",
      "url": "https://mcp.dotmoose.com/public/mcp",
      "tools": ["*"]
    }
  }
}
```

Do not put new Copilot servers in the old `.vscode/mcp.json` file. VS Code's current docs say that format is deprecated for Copilot, even though many older guides still show it.

## How to use it in a chat

Open Copilot chat with **Copilot** selected as the session target and ask your question. `"tools": ["*"]` makes all DotMoose tools available, but approvals still apply. Manage servers under **Chat: Open Customizations > MCP Servers**, or run **MCP: List Servers**. To restart one, stop it, then start it.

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

- **Server will not start in a folder you just opened:** workspace MCP files follow Workspace Trust. Restricted Mode stops them starting. Trust the folder if it is yours.
- **Changes not appearing:** check you edited the Copilot file above, not the old `.vscode/mcp.json`, and that Copilot is the session target.
- **Remote or dev container:** user config lives on the machine running the session, not your local computer.
- **See the error:** use **Show Output** in the server actions.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

In **Chat: Open Customizations > MCP Servers**, open the `...` menu for the server and choose **Disable** to pause it or **Uninstall** to remove it. If Uninstall is not offered for a hand-edited file, delete that server's entry from the file.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [VS Code: MCP servers](https://code.visualstudio.com/docs/agent-customization/mcp-servers)
- [VS Code: MCP configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration)
- [VS Code: Manage MCP servers](https://code.visualstudio.com/docs/agents/run/manage-mcp-servers)
- [GitHub: Extend Copilot Chat with MCP](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/customize-copilot/extend-copilot-chat-with-mcp?tool=vscode)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
