# Connect DotMoose to your AI

Plain-language guides, 35 in all, one per AI. No coding needed.

**There is nothing to download, install, or start on your computer.** DotMoose hosts these servers. You give your AI a web address, turn it on in a chat, and ask a question. That is the whole job.

MCP, in one sentence: Model Context Protocol is a standard way for an AI to use real tools, so instead of guessing what your DNS or certificate looks like, it can actually check.

## The easiest way

**If your AI can work on your computer, let it set itself up.** Muse and most coding AIs have file or terminal access, so their guides start with one prompt to paste into chat. The AI adds DotMoose to its own setup, keeps everything you already had, shows you what changed, and tells you if it needs a restart or a new chat. You may be asked to approve a file edit. That is the whole job.

Chat websites keep connector setup in their settings, so those guides are a few clicks with the exact name and URL up front. A couple of apps also have a real one-click install link, and those guides use it.

The **Setup** column below tells you which is which before you click.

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

| AI | Setup | Notes |
| --- | --- | --- |
| [Muse](muse.md) | Paste a prompt | Just ask in chat. Muse sets it up and keeps it for later tasks. |
| [Claude (web and Desktop)](claude.md) | Clicks | Free plan can add one custom connector. Team and Enterprise owners add it for the org. |
| [ChatGPT (web)](chatgpt.md) | Clicks | Business and Enterprise/Edu on the web, admin or owner to create it. No Developer Mode needed. |
| [ChatGPT (personal plans and mobile)](chatgpt-personal.md) | Clicks | Desktop app on your own computer, web when your account shows it, plugins on mobile. |
| [Gemini (website and app)](gemini.md) | Clicks | Personal Google Account, 18 or over, in the US, History on. Set up on the web, use it on your phone. |
| [Microsoft Copilot](microsoft-copilot.md) | Clicks | Your organization, a Copilot Studio agent, or Copilot in VS Code. |
| [Manus](manus.md) | Clicks | Connectors, Create, Add MCP by URL. |
| [Perplexity](perplexity.md) | Clicks | Pick Streamable HTTP under Advanced. |
| [Grok](grok.md) | Clicks | Available to all Grok users. Team admins provision it for Business. |
| [Mistral (Le Chat, now Vibe Work)](mistral.md) | Clicks | Administrator feature. On your own Free or Pro account, you are the admin. |
| [Microsoft 365 Copilot](microsoft-365-copilot.md) | Admin clicks | The admin walk-through for a whole organization. |
| [Raycast](raycast.md) | Clicks | Then mention DotMoose with `@` in AI Chat. |
| [LM Studio](lm-studio.md) | One-click link | One-click install links. Small local models may prefer Public, which has fewer tools. |
| [Cherry Studio](cherry-studio.md) | Clicks | Remember to attach it to an agent. |
| [Open WebUI](open-webui.md) | Admin clicks | Admin adds it, users switch it on per chat. |
| [LibreChat](librechat.md) | Clicks | Add MCP in MCP Settings when your role allows it. YAML for operators below. |
| [AnythingLLM](anythingllm.md) | One copy-paste | Desktop or Docker. The transport word is `streamable`. |
| [Any other MCP client](any-mcp-client.md) | Prompt or URL | Every other AI, including apps that only run local commands. |

### Coding AIs and editors

| AI | Setup | Notes |
| --- | --- | --- |
| [Codex](codex.md) | Paste a prompt | Codex edits its own config, with your approval. Or install the DotMoose plugin. |
| [Claude Code](claude-code.md) | Paste a prompt | claude.ai connectors also load here. |
| [Cursor](cursor.md) | Paste a prompt | The agent edits `.cursor/mcp.json`. One-click install links too. |
| [VS Code with GitHub Copilot](vscode.md) | Paste a prompt | New Copilot config, not the old `.vscode/mcp.json`. |
| [Windsurf (now Devin Desktop)](windsurf.md) | Paste a prompt | Cascade is gone. Current config uses `url`. |
| [JetBrains AI Assistant and Junie](jetbrains.md) | Prompt or clicks | Junie sets itself up from a prompt. AI Assistant is settings clicks. |
| [Zed](zed.md) | Paste a prompt | Remote servers by URL. |
| [Gemini CLI](gemini-cli.md) | Paste a prompt | Check eligibility first. Use `httpUrl`, not `url`. |
| [Cline](cline.md) | Prompt or clicks | Cline CLI from a prompt. Editor panel clicks, Streamable HTTP. |
| [Continue](continue.md) | Paste a prompt | Agent mode. |
| [Goose](goose.md) | Paste a prompt | One-session try-out, or keep it in config. |
| [Warp](warp.md) | Paste a prompt | Settings, Agents, MCP servers. |
| [Kiro](kiro.md) | Paste a prompt | AWS's current coding AI. |
| [Kilo Code](kilo-code.md) | Paste a prompt | Remote (HTTP) server. |
| [OpenCode](opencode.md) | Paste a prompt | `opencode mcp add`. |
| [Amazon Q Developer](amazon-q.md) | Clicks | Existing IDE plugins. Transport `http`, browser sign-in for Account. |
| [Roo Code](roo-code.md) | Paste a prompt | Existing installs. The `type` line is required. |

Every guide has the same shape: what you need, the easy setup first, manual steps below it, how to turn it on in a chat, a first test prompt, how to tell it worked, common problems, and how to remove it.

## The 30-second test

Whichever AI you picked, this proves the connection:

```text
Use DotMoose Tools to check the TLS certificate for dotmoose.com and tell me who issued it and when it expires.
```

It worked if your AI shows a real tool call, such as `check_tls_certificate`, and answers from that result. A smooth answer with no tool call does not prove anything.

## Your AI is not in the tables?

It still connects. [Any other MCP client](any-mcp-client.md) covers both shapes: paste the Tools URL if your AI takes a remote MCP server by URL, or use the standard local bridge if it only runs local commands. Then run the test prompt above, and tell us at https://dotmoose.com/support/ so we add it a guide of its own.

## If something goes wrong

- Check the URL ends in `/mcp`, with no spaces.
- Tools and Public need no authentication. If you are asked for a password or token, you picked the wrong option.
- Start a new chat and make sure DotMoose is turned on for that chat. Several apps turn connectors on per conversation, or even per message.
- Name it in the prompt: "Use DotMoose Tools to...".
- Diagnostic tools only check public internet addresses. Private and local addresses are refused on purpose.
- Company accounts often need an admin to allow custom MCP servers first.

Full tool list: [docs/tools.md](../tools.md). Support: https://dotmoose.com/support/
