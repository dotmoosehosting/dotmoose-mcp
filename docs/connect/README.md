# Connect DotMoose to your AI

Plain-language guides, one per AI. No coding needed for most of them.

**There is nothing to download, install, or start on your computer.** DotMoose hosts these servers. You give your AI a web address, turn it on in a chat, and ask a question. That is the whole job.

MCP, in one sentence: Model Context Protocol is a standard way for an AI to use real tools, so instead of guessing what your DNS or certificate looks like, it can actually check.

## Pick what to connect

Start with **Tools** or **Public**. Both need no account and no sign-in.

| Name to use | URL to paste | What it does | Sign-in |
| --- | --- | --- | --- |
| DotMoose Tools | `https://mcp.dotmoose.com/tools/mcp` | 40 website, DNS, email, TLS, network, and Looking Glass checks and calculators | None |
| DotMoose Public | `https://mcp.dotmoose.com/public/mcp` | 8 tools for DotMoose products, promotions, quotes, and domain checks | None |
| DotMoose Account | `https://mcp.dotmoose.com/mcp` | For existing DotMoose customers: your services, support, and diagnostics | DotMoose sign-in (OAuth) |

Not sure? Connect Tools. It is the most useful one for most people, and it works whether or not you host with DotMoose.

**Safety rule:** never paste a password, token, MFA or two-factor code, payment detail, domain transfer code, or any secret into a chat or a config file. DotMoose will never ask you to. For the Account server, your AI should open a normal DotMoose sign-in page in your browser. That is called OAuth: you sign in on the DotMoose page, approve access, and the AI gets limited permission without ever seeing your password. If an app asks you to type your DotMoose password into the app itself, stop and use Tools or Public instead.

## Pick your AI

### Chat apps and websites

| AI | How hard | Notes |
| --- | --- | --- |
| [Claude (web and Desktop)](claude.md) | Clicks only | Free plan can add one custom connector. Team and Enterprise owners add it for the org. |
| [ChatGPT (web)](chatgpt.md) | Clicks only | Business and Enterprise/Edu on the web, admin or owner to create it. No Developer Mode needed. |
| [Perplexity](perplexity.md) | Clicks only | Pick Streamable HTTP under Advanced. |
| [Grok](grok.md) | Clicks only | Available to all Grok users. Team admins provision it for Business. |
| [Mistral (Le Chat, now Vibe Work)](mistral.md) | Clicks only | Administrator feature. On your own Free or Pro account, you are the admin. |
| [Microsoft 365 Copilot](microsoft-365-copilot.md) | Admin clicks | Microsoft 365 admins only. Tools and Public. |
| [Raycast](raycast.md) | Clicks only | Then mention DotMoose with `@` in AI Chat. |
| [LM Studio](lm-studio.md) | One copy-paste | Local models. Small models may prefer Public, which has fewer tools. |
| [Cherry Studio](cherry-studio.md) | Clicks only | Remember to attach it to an agent. |
| [Open WebUI](open-webui.md) | Admin clicks | Admin adds it, users switch it on per chat. |
| [LibreChat](librechat.md) | Server config | For whoever runs the instance. |

### Coding AIs and editors

| AI | How hard | Notes |
| --- | --- | --- |
| [Codex](codex.md) | Clicks or one command | Or install all three servers as the DotMoose plugin. |
| [Claude Code](claude-code.md) | One command | claude.ai connectors also load here. |
| [Cursor](cursor.md) | One copy-paste | `mcp.json`, then check Customize. |
| [VS Code with GitHub Copilot](vscode.md) | Clicks only | New Copilot config, not the old `.vscode/mcp.json`. |
| [Windsurf (now Devin Desktop)](windsurf.md) | One copy-paste | Cascade is gone. Current config uses `url`. |
| [JetBrains AI Assistant and Junie](jetbrains.md) | Clicks or one copy-paste | Junie is the documented route for the Account server. |
| [Zed](zed.md) | Clicks only | Remote servers by URL. |
| [Gemini CLI](gemini-cli.md) | One command | Check eligibility first. Use `httpUrl`, not `url`. |
| [Cline](cline.md) | Clicks only | Set the transport to Streamable HTTP. |
| [Continue](continue.md) | One copy-paste | Agent mode only. Tools and Public. |
| [Goose](goose.md) | One command to try | One-session try-out, or keep it in config. |
| [Warp](warp.md) | Clicks only | Settings, Agents, MCP servers. |
| [Kiro](kiro.md) | One copy-paste | Where Amazon Q Developer users should go now. |
| [Kilo Code](kilo-code.md) | Clicks only | Remote (HTTP) server. |
| [OpenCode](opencode.md) | One command | `opencode mcp add`. |

Every guide has the same shape: what you need, exact steps, how to turn it on in a chat, a first test prompt, how to tell it worked, common problems, and how to remove it.

## The 30-second test

Whichever AI you picked, this proves the connection:

```text
Use DotMoose Tools to check the TLS certificate for dotmoose.com and tell me who issued it and when it expires.
```

It worked if your AI shows a real tool call, such as `check_tls_certificate`, and answers from that result. A smooth answer with no tool call does not prove anything.

## Not supported yet, or limited

Honest list, checked against official documentation in December 2026. We would rather tell you this than give you steps that do not exist.

| AI | Situation | Closest working option |
| --- | --- | --- |
| Gemini website and app (gemini.google.com) | Google documents custom apps by MCP server URL, but only for people 18 or over **in the US**, with a personal Google Account, History on, and English only for now. That leaves out Canadian users, and the official page does not spell out no-auth or OAuth details, so we are not publishing click steps we cannot stand behind. Source: https://support.google.com/gemini/answer/17209137 | [Claude](claude.md) or [Perplexity](perplexity.md) in a browser, or [Gemini CLI](gemini-cli.md) if you are eligible. If you are in the US and eligible, Google's page above is the place to start: add the custom app in the web app, then type `@` in a chat and select it. |
| Microsoft Copilot (personal) | We could not find an official procedure to add a custom MCP server by URL to personal Copilot. That is not proof it is impossible, so we are not claiming either way. | [Microsoft 365 Copilot](microsoft-365-copilot.md) if your work admin will add it, [VS Code with Copilot](vscode.md), or [Claude](claude.md). |
| ChatGPT personal plans and mobile | OpenAI's help page lists custom MCP servers for Business and Enterprise/Edu on ChatGPT web only. | [Codex](codex.md), [Claude](claude.md), or [Perplexity](perplexity.md). |
| Amazon Q Developer | Still documents HTTP MCP in its IDE plugins, but AWS is discontinuing support for those plugins and new sign-ups have ended. | [Kiro](kiro.md). |
| Roo Code | Shut down and archived in May 2026. | [Cline](cline.md) or [Kilo Code](kilo-code.md). |
| AnythingLLM | Remote MCP is documented in a config file, but the official pages we checked do not show the full remote entry or an OAuth flow, so we will not guess the exact syntax. Sources: https://docs.anythingllm.com/mcp-compatibility/desktop | [Open WebUI](open-webui.md) or [LM Studio](lm-studio.md), or follow AnythingLLM's own page with the Tools URL. |
| Manus | Custom MCP by URL is documented, but two official pages give different click paths and neither names the transport or no-auth support. Sources: https://manus.im/docs/integrations/custom-mcp | Try the Tools URL under its custom MCP or connectors settings and use the test prompt above to see if it takes. If not, use [Claude](claude.md). |
| Any AI that only runs local (stdio) servers | DotMoose is a hosted remote server. There is no DotMoose program to run on your computer, and we do not recommend unofficial bridge tools that ask for your credentials. | Pick any client in the tables above. |

If your AI is missing, check whether it can add a **remote MCP server by URL** or **Streamable HTTP**. If it can, paste `https://mcp.dotmoose.com/tools/mcp`, choose no authentication, and run the test prompt. Tell us at https://dotmoose.com/support/ and we will add a guide.

## If something goes wrong

- Check the URL ends in `/mcp`, with no spaces.
- Tools and Public need no authentication. If you are asked for a password or token, you picked the wrong option.
- Start a new chat and make sure DotMoose is turned on for that chat. Several apps turn connectors on per conversation, or even per message.
- Name it in the prompt: "Use DotMoose Tools to...".
- Diagnostic tools only check public internet addresses. Private and local addresses are refused on purpose.
- Company accounts often need an admin to allow custom MCP servers first.

Full tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
