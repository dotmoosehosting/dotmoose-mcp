# Connect DotMoose to Cursor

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

- Cursor. No DotMoose account for Tools and Public.
- If your company manages Cursor, an admin may limit which MCP servers are allowed (**Team Settings > MCP Configuration**). If DotMoose is blocked, ask your admin.

## Easy setup: paste this to your AI

Paste this into Cursor chat with your project open, in a mode that can edit files. Approve the file edit if Cursor asks. This adds DotMoose to this project. Cursor cloud agents use servers configured on the web or by your team, so use this in the local app.

```text
Connect DotMoose to this app for me by editing .cursor/mcp.json in the project folder. Create the file and any folder it needs if they do not exist. Add DotMoose Tools at https://mcp.dotmoose.com/tools/mcp and DotMoose Public at https://mcp.dotmoose.com/public/mcp. Both use Streamable HTTP and need no authentication. Use exactly this configuration:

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

Merge it into the existing config. Preserve all existing MCP servers and settings, and do not overwrite the file or any unrelated entry. If a DotMoose entry with one of these names already exists, update only that entry to match. Add no passwords, tokens, or secrets. Validate the syntax after editing and show me exactly what changed. Do not claim the new servers work in this session. When you are done, tell me to restart Cursor, check that both servers are turned on in Customize, and start a new chat, and then run this test in the new session: Use DotMoose Tools to check the TLS certificate for dotmoose.com and tell me who issued it and when it expires.
```

Existing DotMoose customers can add this optional line to the prompt above:

```text
Also merge in "dotmoose": {"url": "https://mcp.dotmoose.com/mcp"} under mcpServers. It uses OAuth browser sign-in. Never ask me for a password in chat. Tell me to complete the DotMoose sign-in in my browser when Cursor asks.
```

### Or: one-click install links

Cursor also has official MCP install links. GitHub will not make a `cursor:` link clickable, so copy one into your browser address bar and press Enter. Cursor opens and asks you to confirm before installing that one server.

DotMoose Tools:

```text
cursor://anysphere.cursor-deeplink/mcp/install?name=dotmoose-tools&config=eyJ1cmwiOiJodHRwczovL21jcC5kb3Rtb29zZS5jb20vdG9vbHMvbWNwIn0%3D
```

DotMoose Public:

```text
cursor://anysphere.cursor-deeplink/mcp/install?name=dotmoose-public&config=eyJ1cmwiOiJodHRwczovL21jcC5kb3Rtb29zZS5jb20vcHVibGljL21jcCJ9
```

If your browser does not open a `cursor:` link, use the prompt above or the manual steps below.


## Manual steps

Custom servers go in a small file called `mcp.json`:

- Just for you, all projects: `~/.cursor/mcp.json`
- One project, shared with the repo: `.cursor/mcp.json` in the project folder

Create the file if it does not exist, and put this in it. If the file already has `mcpServers`, add the DotMoose entries inside it instead of replacing the file.

```json
{
  "mcpServers": {
    "dotmoose-tools": {
      "url": "https://mcp.dotmoose.com/tools/mcp"
    },
    "dotmoose-public": {
      "url": "https://mcp.dotmoose.com/public/mcp"
    },
    "dotmoose": {
      "url": "https://mcp.dotmoose.com/mcp"
    }
  }
}
```

Leave out the `dotmoose` Account entry if you are not a DotMoose customer. Cursor supports OAuth sign-in for servers that need it, so the Account server should send you to a DotMoose sign-in page in your browser. Then open **Customize** in the sidebar to see, enable, or disable your servers. If a server you just added does not appear, restart Cursor.

Note: Cursor cloud agents do not read `~/.cursor/mcp.json` on your computer. They use servers configured on the web or by your team.

## How to use it in a chat

Make sure the server is turned on in **Customize**, then ask in chat. Tools listed under Available Tools are used automatically when relevant, including in Plan Mode. Cursor asks for approval before an MCP tool runs by default. Click the arrow beside the tool name to see exactly what it will send.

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

- **Server not loading:** open the Output panel (`Cmd+Shift+U` on Mac, `Ctrl+Shift+U` on Windows or Linux) and choose **MCP Logs**.
- **Disabled server:** disabled servers do not load and do not appear in chat. Turn it on in **Customize**.
- **Company allowlist:** an Enterprise URL allowlist can block remote servers. Ask your admin to allow `mcp.dotmoose.com`.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

Turn it off in **Customize**, or remove its entry from `mcp.json` and restart Cursor.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [Cursor: Model Context Protocol](https://cursor.com/docs/context/mcp)
- [Cursor: MCP install links](https://cursor.com/docs/mcp/install-links)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
