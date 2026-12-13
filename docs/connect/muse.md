# Connect DotMoose to Muse

[All connection guides](README.md)

## First, pick what you want to connect

There is nothing to download, install, or start on your computer. DotMoose hosts these servers. With Muse, you do not hunt through settings either: you just ask Muse in chat, and Muse sets it up.

Start with **Tools** or **Public**. Both are free to connect and need no account and no sign-in.

| Name to use | URL to paste | What it does | Sign-in |
| --- | --- | --- | --- |
| DotMoose Tools | `https://mcp.dotmoose.com/tools/mcp` | 40 website, DNS, email, TLS, network, and Looking Glass checks and calculators | None |
| DotMoose Public | `https://mcp.dotmoose.com/public/mcp` | 8 tools for DotMoose products, promotions, quotes, and domain checks | None |
| DotMoose Account | `https://mcp.dotmoose.com/mcp` | For existing DotMoose customers: your services, support, and diagnostics | DotMoose sign-in (OAuth) |

You can add one, two, or all three. Each one is a separate server.

**Safety rule:** never paste a password, token, MFA or two-factor code, payment detail, domain transfer code, or any secret into a chat or a config file. DotMoose will never ask you to, and neither will Muse. For the Account server, Muse gives you a secure connect link and you sign in on a normal DotMoose page in your browser (this is called OAuth). You approve access there, and Muse gets limited permission without ever seeing your password.

## What you need

- Muse, in any chat. No DotMoose account for Tools and Public.
- For the Account server, an existing DotMoose account, and a minute to sign in on the DotMoose page Muse sends you to.
- There is no server URL field or transport picker to fill in. The prompts below carry everything Muse needs.

## Easy setup: paste this to your AI

This is the whole setup. Copy a prompt into a Muse chat and send it.

Tools and Public, no sign-in:

```text
Please connect DotMoose for me and keep the setup so you can use it in later tasks. DotMoose Tools is a remote MCP server at https://mcp.dotmoose.com/tools/mcp and DotMoose Public is a remote MCP server at https://mcp.dotmoose.com/public/mcp. Both use Streamable HTTP and need no authentication, no API key, and no sign-in. Check both servers, set them up as a custom connector, and show me what you set up. Then prove it works: use DotMoose Tools to check the TLS certificate for dotmoose.com and tell me who issued it and when it expires.
```

Account, for existing DotMoose customers:

```text
Please connect my DotMoose account for me and keep the setup so you can use it in later tasks. DotMoose Account is a remote MCP server at https://mcp.dotmoose.com/mcp. It uses Streamable HTTP and is protected by OAuth, with dynamic client registration, so I do not need to register an app. Its canonical resource URI is https://mcp.dotmoose.com/mcp, its protected-resource metadata is at https://mcp.dotmoose.com/.well-known/oauth-protected-resource/mcp, and its authorization server is https://auth.dotmoose.com. Set it up as a custom connector with the least access needed, starting with mcp:connect, and give me the secure connect link so I can sign in on the DotMoose page myself. Do not ask me for a password, token, or code in chat. After I sign in, prove it works by showing my active DotMoose services and their current status, without changing anything.
```

## What Muse does next

- For Tools and Public, Muse checks the servers, sets them up, and can use them right away. Nothing for you to approve beyond what Muse normally asks in chat.
- For Account, Muse checks DotMoose first, then gives you a hosted connect link. You open it, sign in with DotMoose on the DotMoose page, and approve the access. The chat picks up on its own when you finish.
- Muse keeps the setup as a custom connector, so later tasks can use DotMoose without setting it up again.
- If Muse ever needs more access for an account task, it should send you through the same secure DotMoose sign-in again, not ask for a secret in chat.

## How to use it in a chat

Just ask, in plain words, and name DotMoose so Muse picks the right tools. For example: "Use DotMoose Tools to check the SPF, DKIM, and DMARC records for my domain." There is no switch to turn on per chat.

## Try it: your first test

The setup prompts above already end with a test. You can run these any time.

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

Muse should show that it used a DotMoose tool, with a name like `check_tls_certificate` or `list_public_products`, and then answer with real details from that result, such as the certificate issuer and expiry date. A smooth answer with no tool call at all does not prove the connection worked, so ask Muse to use the DotMoose tool by name.

More things to ask once it works:

- "Use DotMoose Tools to check the SPF, DKIM, and DMARC records for my domain."
- "Use DotMoose Tools to run a traceroute from DotMoose in Canada to my server."
- "Use DotMoose Public to check whether a domain name is available and quote one year."
- "Check my site with DotMoose Tools every morning and tell me if the certificate is getting close to expiring."

## Common problems

- **Muse asks where to paste the URL:** there is no URL field to find. Send the setup prompt above again and let Muse do the setup from chat.
- **The connect link expired or the sign-in did not finish:** ask Muse for a fresh connect link and complete the DotMoose sign-in in your browser.
- **Muse says the account connection needs permission again:** use the reconnect link Muse gives you and sign in with the same DotMoose account. Then ask again for what you wanted.
- **It says the URL is wrong or will not connect:** check the URL ends in `/mcp` and has no spaces or trailing punctuation. Copy it again from the table at the top of this page.
- **The AI answers without using a tool:** name DotMoose in your prompt, for example "Use DotMoose Tools to...", and ask it to show the tool result.
- **You are asked for a password or token for Tools or Public:** they need no authentication at all. Only the Account server signs you in, and that happens on a DotMoose page in your browser.
- **A check on your own site is refused:** the diagnostic tools only check public addresses on the internet. Private, local, and reserved addresses are refused on purpose.

## How to disconnect or remove it

Ask Muse in chat: "Remove the DotMoose custom connector and disconnect my DotMoose account." You can also do it yourself in the Muse web app: open **Settings**, then **Connectors**, search for DotMoose by name, open it, and choose disconnect on its detail page.

## Official documentation

DotMoose endpoints and sign-in details above were checked live in December 2026. Muse setup works the way this page describes: ask in chat, and Muse sets up a custom connector, with a secure connect link when a sign-in is needed.

- [DotMoose Tools server](https://mcp.dotmoose.com/tools/mcp)
- [DotMoose Public server](https://mcp.dotmoose.com/public/mcp)
- [DotMoose Account server](https://mcp.dotmoose.com/mcp)

DotMoose tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
