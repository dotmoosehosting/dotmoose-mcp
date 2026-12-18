# DotMoose MCP

Official Model Context Protocol endpoints for DotMoose hosting, domains, support, diagnostics, and managed application deployment.

This repository contains public connection metadata and documentation. The production implementation remains operated by DotMoose so customers do not need to install or run a local server.

## Connect DotMoose to your AI

**New here? Start with the [plain-language connection guides](docs/connect/README.md).**

There is nothing to download, install, or start on your computer. DotMoose hosts these servers. Muse and most coding AIs set themselves up from one prompt you paste into chat. Chat websites take a few clicks in settings, with the exact name and URL up front. Then run the test prompt in the guide to prove it worked.

35 guides cover [Muse](docs/connect/muse.md), [Claude](docs/connect/claude.md), [ChatGPT](docs/connect/chatgpt.md), [Codex](docs/connect/codex.md), [Claude Code](docs/connect/claude-code.md), [Cursor](docs/connect/cursor.md), [VS Code with Copilot](docs/connect/vscode.md), [Perplexity](docs/connect/perplexity.md), [Grok](docs/connect/grok.md), [Mistral](docs/connect/mistral.md), [Gemini](docs/connect/gemini.md), [Gemini CLI](docs/connect/gemini-cli.md), [Microsoft Copilot](docs/connect/microsoft-copilot.md), [Manus](docs/connect/manus.md), and [many more](docs/connect/README.md), and a guide for any other MCP client, including apps that only run local commands.

Most people should start with DotMoose Tools (`https://mcp.dotmoose.com/tools/mcp`) or DotMoose Public (`https://mcp.dotmoose.com/public/mcp`). Neither needs an account or a sign-in.

## Endpoints

| Endpoint | Authentication | Intended use |
| --- | --- | --- |
| `https://mcp.dotmoose.com/public/mcp` | None | Product and domain discovery, quotes, publication planning, and a secure first-party signup handoff |
| `https://mcp.dotmoose.com/tools/mcp` | None | Public DNS, domain, mail, TLS, HTTP, and website diagnostics, Looking Glass probes from Canada, and network calculators |
| `https://mcp.dotmoose.com/builder/mcp` | None | Start and shape a website project: coming soon page, content, preview, and export, carried by a project token |
| `https://mcp.dotmoose.com/mcp` | OAuth 2.1 | Existing-customer account, service, support, diagnostics, and confirmation-gated operations |

Health checks:

- `https://mcp.dotmoose.com/public/healthz`
- `https://mcp.dotmoose.com/tools/healthz`
- `https://mcp.dotmoose.com/builder/healthz`
- `https://mcp.dotmoose.com/healthz`

The service uses stateless Streamable HTTP with the MCP `2026-07-28` protocol revision and a `2025-11-25` compatibility path for established clients.

Open any endpoint in a normal web browser to see its tool inventory, setup examples, and safety model. These documentation pages do not require authentication. MCP protocol requests to the account endpoint still require OAuth 2.1; strict content negotiation keeps browser HTML and protocol traffic separate.

## Quick connection

For product and domain discovery, add this remote server to an MCP client:

```json
{
  "mcpServers": {
    "dotmoose-public": {
      "url": "https://mcp.dotmoose.com/public/mcp"
    }
  }
}
```

For the free diagnostic tools, add the Tools endpoint instead:

```json
{
  "mcpServers": {
    "dotmoose-tools": {
      "url": "https://mcp.dotmoose.com/tools/mcp"
    }
  }
}
```

To start a website project with the Builder, add the Builder endpoint. No account is needed; the project token returned by `start_site_project` carries the project through the other builder tools:

```json
{
  "mcpServers": {
    "dotmoose-builder": {
      "url": "https://mcp.dotmoose.com/builder/mcp"
    }
  }
}
```

Existing DotMoose customers can use the authenticated endpoint. Compatible clients open DotMoose authorization in the browser and request the scopes needed for the selected tool:

```json
{
  "mcpServers": {
    "dotmoose": {
      "url": "https://mcp.dotmoose.com/mcp"
    }
  }
}
```

Do not put a DotMoose password, API token, payment detail, MFA code, domain transfer code, or deployment secret in an MCP configuration file or chat prompt.

## Client setup

### ChatGPT and Codex

The repository includes a portable Agent Plugin manifest. In supported local Codex clients, add this repository as a plugin marketplace source:

```text
codex plugin marketplace add dotmoosehosting/dotmoose-mcp
```

Restart the desktop app, open the Plugins Directory, select the DotMoose source, and install DotMoose. The install includes the public discovery, public diagnostic, website builder, and OAuth-protected account endpoints. Authentication opens only when an account-scoped tool needs it.

To add a DotMoose server to ChatGPT on the web, see the [ChatGPT guide](docs/connect/chatgpt.md). OpenAI's current flow adds custom MCP servers from Plugins and does not need Developer Mode, and its help page lists Business and Enterprise/Edu on the web.

The root plugin is the all-in-one local install. OpenAI's public review flow accepts one MCP server per plugin, so [docs/openai-submission.md](docs/openai-submission.md) documents the separately validated account, discovery, and diagnostics submission bundles.

### Cursor

Add either endpoint to your user or project `mcp.json`. Cursor can also install portable Agent Plugins from a public Git repository, so this repository can be submitted directly to the Cursor Marketplace.

### Claude, VS Code, and other MCP clients

Use the remote Streamable HTTP URL in the client's MCP server settings. Choose the public endpoint for anonymous discovery or the account endpoint for OAuth-protected customer operations.

Step-by-step guides, 35 in all, with prompt-first setup where the AI can set itself up, exact clicks or config files where it cannot, test prompts, and removal steps, are in [docs/connect](docs/connect/README.md).

## What the tools do

The anonymous endpoint exposes eight intentionally narrow tools:

- `list_public_products`
- `quote_public_product`
- `recommend_product`
- `list_current_promotions`
- `check_domain_availability`
- `quote_domain`
- `plan_app_publication`
- `start_signup`

The Tools endpoint exposes 40 read-only tools that need no account:

- 33 diagnostics that run the same public checks as the free tools at dotmoose.com/tools: DNS propagation, delegation, DNSSEC, CNAME chains, RDAP, IP and reverse DNS lookups, TLS certificate and configuration, HTTP chains and status, web timing, website security, security.txt, compression, IPv6, favicon, link audits, page metadata, robots.txt, sitemaps, SPF, DMARC, DKIM, MX, SMTP STARTTLS, MTA-STS, TLS-RPT, BIMI, blacklist checks, and Looking Glass ping, traceroute, and path probes from the DotMoose network in Canada.
- 7 local calculators and builders: subnet calculation, IP range to CIDR conversion, bandwidth calculation, storage growth and backup retention estimates, and SPF and DMARC record builders.

Targets must resolve only to public addresses. The diagnostic service rejects private, loopback, link-local, and reserved destinations. Results are point-in-time observations and each one links to the matching tool page on dotmoose.com.

The Builder endpoint exposes six tools that need no account:

- `start_site_project`
- `get_project_status`
- `create_coming_soon`
- `update_site_content`
- `preview_site`
- `export_site`

A project starts anonymously and is carried by its project token. Publishing a finished site to a hosting service happens through the account endpoint.

The account endpoint exposes tools for session and service discovery, support, diagnostics, security assessment, deployment planning, source and image deployment preparation, launch-readiness verification, site publishing and version restore, GitHub connection, and other account operations. See [docs/tools.md](docs/tools.md) for the supported workflows and safeguards.

## Safe action model

DotMoose separates planning from execution:

1. Read tools inspect the authenticated account and service state.
2. Prepare tools validate the requested change and store a short-lived action intent.
3. The client shows the action, consequences, and required confirmation.
4. Execute tools accept only the prepared action ID. They cannot replace its target or payload.
5. The service rechecks OAuth scopes, service version, capacity, billing state, and provider preconditions before mutation.

Managed App deployment accepts either an immutable OCI image digest or an exact GitHub HTTPS repository and safe build settings. Secrets remain saved references in DotMoose and are never accepted as tool input.

## Commercial boundary

The public MCP can create a short-lived selection intent and send the user to `clients.dotmoose.com` for first-party signup and checkout. It does not collect personal, password, MFA, payment, or credential data.

Managed App purchasing and general availability are controlled separately from the MCP software release. A working MCP deployment path does not by itself promise that a product is available for new purchase.

## Support and policies

- Website: https://dotmoose.com/
- Support: https://dotmoose.com/support/
- Privacy: https://dotmoose.com/privacy/
- Terms: https://dotmoose.com/terms/
- Security reporting: [SECURITY.md](SECURITY.md)

## License

The distribution metadata and documentation in this repository are licensed under the MIT License. DotMoose service use remains governed by the linked service terms.
