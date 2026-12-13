# Connect DotMoose to LM Studio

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

- LM Studio 0.3.17 or newer, with a local model that can call tools.
- A remote server is a `url` entry in `mcp.json`, exactly as shown below, with no extra fields.

## Easy setup: one click

LM Studio has an official one-click install link. Click one, review what LM Studio shows, and confirm:

- [Add DotMoose Tools to LM Studio](https://lmstudio.ai/install-mcp?name=dotmoose-tools&config=eyJ1cmwiOiJodHRwczovL21jcC5kb3Rtb29zZS5jb20vdG9vbHMvbWNwIn0%3D) (40 checks, no authentication)
- [Add DotMoose Public to LM Studio](https://lmstudio.ai/install-mcp?name=dotmoose-public&config=eyJ1cmwiOiJodHRwczovL21jcC5kb3Rtb29zZS5jb20vcHVibGljL21jcCJ9) (8 tools, no authentication)
- Customers: [Add DotMoose Account to LM Studio](https://lmstudio.ai/install-mcp?name=dotmoose-account&config=eyJ1cmwiOiJodHRwczovL21jcC5kb3Rtb29zZS5jb20vbWNwIn0%3D), then sign in only on the DotMoose page LM Studio opens.

Prefer to see the file yourself? The manual steps below add exactly the same URLs.

## Steps

1. In LM Studio, open the right-hand sidebar and the **Program** tab.
2. Choose **Install > Edit mcp.json**. This opens the built-in editor, which is the safest way to edit it.
3. Add the DotMoose entries inside `mcpServers`:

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

4. Save. LM Studio loads the servers in `mcp.json` when the file is saved.

If the file already has other servers, add DotMoose inside the existing `mcpServers` instead of pasting a second copy of it. The file itself is `~/.lmstudio/mcp.json` on macOS and Linux, or `%USERPROFILE%/.lmstudio/mcp.json` on Windows.

Customers: add the Account URL the same way, and leave `headers` and `auth` out. LM Studio opens the DotMoose sign-in page in your browser, and the tools appear in chat after you approve.

## How to use it in a chat

Start a chat with a tool-capable model and ask your question. When the model calls a tool, LM Studio shows a confirmation dialog with the arguments, so you can see exactly what will be sent. You can allow a tool once or always.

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

- **Small local model struggles:** LM Studio warns that some MCP servers use a lot of tokens and can overflow a small model's context. Tools has 40 tools. If your model gets slow or confused, connect only Public (8 tools), or use a larger model with a bigger context.
- **Nothing loads:** check you did not duplicate the `mcpServers` wrapper, and that the JSON has no trailing comma.
- **Model never calls tools:** pick a model that supports tool calling, and name DotMoose in the prompt.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** start a new chat, make sure the DotMoose server is turned on for that chat, and name it in your prompt, for example "Use DotMoose Tools to...".
- **You are asked for a password or token for Tools or Public:** you picked the wrong option. Choose no authentication. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

Open **Install > Edit mcp.json** again, delete the DotMoose entries, and save. Always-allow choices are managed in **App Settings > Tools & Integrations**.

## Official documentation

Steps and labels above were checked against these official pages in December 2026. Apps change, so if a button has moved, these pages are the source of truth.

- [LM Studio: MCP](https://lmstudio.ai/docs/app/mcp)
- [LM Studio: Add to LM Studio button](https://lmstudio.ai/docs/app/mcp/deeplink)
- [LM Studio: Remote MCP integrations](https://lmstudio.ai/docs/integrations/mcp-remote)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
