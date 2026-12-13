# Connect DotMoose to JetBrains AI Assistant and Junie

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

- A JetBrains IDE with AI Assistant (a JetBrains AI subscription or trial is usually required), or Junie.
- In AI Assistant, a remote server is a `url` entry over Streamable HTTP, which is Tools and Public with no extra fields. The Account browser sign-in lives in Junie, in the Junie section below.

## Easy setup: paste this to your AI

This prompt is for **Junie**, which reads a project MCP file. Paste it into Junie in Code mode, with your project open, and approve the file edit if Junie asks. AI Assistant keeps its MCP servers in the IDE settings screen, so for AI Assistant use the manual steps below.

```text
Connect DotMoose to this app for me by editing .junie/mcp/mcp.json in the project root. Create the file and any folder it needs if they do not exist. Add DotMoose Tools at https://mcp.dotmoose.com/tools/mcp and DotMoose Public at https://mcp.dotmoose.com/public/mcp. Both use Streamable HTTP and need no authentication. Use exactly this configuration:

{
  "mcpServers": {
    "dotmoose-tools": {
      "url": "https://mcp.dotmoose.com/tools/mcp"
    },
    "dotmoose-public": {
      "url": "https://mcp.dotmoose.com/public/mcp"
    }
  }
}

Merge it into the existing config. Preserve all existing MCP servers and settings, and do not overwrite the file or any unrelated entry. If a DotMoose entry with one of these names already exists, update only that entry to match. Add no passwords, tokens, or secrets. Validate the syntax after editing and show me exactly what changed. Do not claim the new servers work in this session. When you are done, tell me to start a new Junie task and check /mcp (restart the IDE or Junie CLI first if the servers do not appear), and then run this test in the new session: Use DotMoose Tools to check the TLS certificate for dotmoose.com and tell me who issued it and when it expires.
```

Existing DotMoose customers can add this optional line to the prompt above:

```text
Also merge in "dotmoose": {"url": "https://mcp.dotmoose.com/mcp"} under mcpServers, with no type field. It uses OAuth browser sign-in. Never ask me for a password in chat. Tell me to type /mcp, select dotmoose where it shows Authorization required, choose Authorize, and sign in on the DotMoose page in my browser.
```


## Manual steps

### AI Assistant

1. Open **Settings | Tools | AI Assistant | Model Context Protocol (MCP)**. You can also type `/` in the AI chat and select **Add Command**.
2. Click **Add**.
3. In **New MCP Server**, select the HTTP connection.
4. Paste this JSON configuration:

```json
{
  "mcpServers": {
    "dotmoose-tools": {
      "url": "https://mcp.dotmoose.com/tools/mcp"
    },
    "dotmoose-public": {
      "url": "https://mcp.dotmoose.com/public/mcp"
    }
  }
}
```

5. Choose the **Server level**: global, or the current project.
6. Click **OK**, then **Apply**. Apply is what connects it.
7. Check the **Status** column. Click the status icon to see the tools.

Do not confuse this with the IDE's own MCP Server feature, which is the opposite direction: it lets other AIs control your IDE.

### Junie

Junie reads `~/.junie/mcp/mcp.json` for you, or `.junie/mcp/mcp.json` in a project. Use the same JSON as above, and customers can add the Account server too:

```json
{
  "mcpServers": {
    "dotmoose-tools": {
      "url": "https://mcp.dotmoose.com/tools/mcp"
    },
    "dotmoose": {
      "url": "https://mcp.dotmoose.com/mcp"
    }
  }
}
```

Do not add `"type": "remote"`. In Junie, type `/mcp` to see servers. The Account server will show **Authorization required**: select it, choose **Authorize**, sign in on the DotMoose page in your browser, and check it shows **Active**.

## How to use it in a chat

AI Assistant: ask in the AI chat. Tools run automatically when relevant, or type `/` to pick a command yourself. Junie: ask in plain words, and use `/mcp` any time to check status and tools.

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

- **AI Assistant server not connecting:** make sure you clicked **Apply**, then try **Reconnect**. Logs are under **Help > Show Log in Explorer/Finder**, in the `mcp` folder.
- **Junie project server needs approval:** project servers may need **Approve**, for example after a `git pull`.
- **Junie statuses:** Starting, Active, Inactive, Disabled, Failed, Authorization required, Approval required. Only Active means ready.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

AI Assistant: deselect the server checkbox and click **Apply** to stop it. Junie: use `/mcp` to disable or delete it, or remove its entry from `mcp.json`.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [JetBrains AI Assistant: MCP](https://www.jetbrains.com/help/ai-assistant/mcp.html)
- [Junie CLI: MCP configuration](https://junie.jetbrains.com/docs/junie-cli-mcp-configuration.html)
- [Junie plugin: MCP settings](https://junie.jetbrains.com/docs/junie-plugin-mcp-settings.html)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
