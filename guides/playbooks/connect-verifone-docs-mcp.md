# Connect the Verifone Docs MCP Server

Give your coding agent read access to Verifone's developer documentation, including the PSDK pages that require login, through Verifone's MCP server (`com.verifone/docs`). The server logs in with your own Verifone docs portal account and returns exactly what that account can see on the Verifone docs portal.

- **Target audience**: Entur developers who integrate with Verifone payment terminals (PSDK, PSDK-SDI, Victa), and AI agents helping them set up the server.
- **Intent**: a working connection to the approved Verifone MCP server, with PSDK access.
- **Scope**: Verifone account access, client setup, the rule for what may be sent to the server, and troubleshooting. Not the PSDK integration itself.

## Goal

Your coding agent can search and read Verifone PSDK documentation, including pages behind the Verifone login.

## Prerequisites

- A coding agent covered by the use case `developer-coding-assistance`: Claude Code, Codex CLI, or GitHub Copilot.
- A personal Verifone docs portal account with PSDK access. Step 1 and step 2 cover this; most setup problems are missing PSDK rights on the account, not the MCP configuration.

## Send Only Public Information

Send only Verifone class, method, and error names and plain-language questions to the Verifone MCP server. Do **not** put Entur source code, stack traces, log lines, merchant IDs, terminal serial numbers, Jira content, or any other internal material in its tool arguments.

The agent may still read your code locally and compare it with what the documentation says. The rule covers what leaves Entur in the MCP call, not what the agent reads on your machine.

The rule comes from the approval. KI-rådet (Entur's AI council) approved the server on 2026-11-06 for `developer-coding-assistance` with the reason `public-information-only`, which covers the information class Åpen (Public) only. The approval is up for review on 2027-11-06. See the [registry record](https://github.com/entur/ai-registry/blob/main/registry/products/verifone-docs-mcp-server.yaml) and the [request](https://github.com/entur/ai-registry/issues/203).

Add the rule to the `AGENTS.md` of every repository where the server is used, so the agent applies it without being reminded:

```markdown
## Verifone docs MCP

Use the Verifone docs MCP server for Verifone PSDK questions. Send it only Verifone API names and plain-language questions. Never include Entur source code, logs, merchant IDs, or terminal serial numbers in its tool arguments.
```

## Steps

### 1. Get a Verifone Docs Portal Account

1. Open the Verifone docs portal at `docs.verifone.com` and choose **Register for an account**. This opens the "Request a Docs Portal Account" form at `partner-registration.verifone.com`.
2. Register with your Entur email address. In the form, ask for access to the PSDK documentation, plus PSDK-SDI or Victa if your team needs them.
3. Wait for Verifone's confirmation, then log in at `docs.verifone.com`.

Use your own account. Do **not** share one Verifone account across a team: the MCP server acts as whichever account logs in.

### 2. Check That the Account Can Read PSDK Pages

Log in at `docs.verifone.com`, search for **PSDK Code Labs Overview**, and open it. The page requires PSDK access.

- **You see the page content**: continue to step 3.
- **You see "Please login or register to gain access to the detailed material on this page" while logged in**: the account lacks PSDK rights. Email Verifone's Nordic helpdesk at `nor.helpdesk@verifone.com` from your Entur address. Give the email address your Verifone account uses and ask for access to the PSDK documentation. Team Ombord got a quick reply this way. If the request stalls, raise it in your team's next meeting with Verifone.

Registration often grants fewer rights than requested, and account changes on Verifone's side have removed PSDK rights from existing accounts. Repeat this check whenever the MCP server stops returning PSDK pages.

### 3. Connect Your Coding Agent

Use this exact URL:

```text
https://docs.verifone.com/~gitbook/mcp/auth
```

Do **not** use `https://docs.verifone.com/~gitbook/mcp` (without `/auth`). That endpoint answers without login and returns public pages only, so every PSDK page behind the login is missing. It is also not the URL Entur approved.

#### Claude Code

If your Claude organisation offers a **Verifone** connector, Claude Code already lists it as `claude.ai Verifone` when you run `/mcp`. Select it and choose **Authenticate**. Otherwise, add the server yourself:

```bash
claude mcp add --scope user --transport http verifone-docs https://docs.verifone.com/~gitbook/mcp/auth
```

Then start Claude Code, run `/mcp`, select `verifone-docs`, and choose **Authenticate**. A browser tab opens. Log in with your Verifone docs portal account.

Use either the connector or the manual entry, not both.

#### Claude on the Web and Desktop

Open **Settings → Connectors**, choose **Verifone**, and select **Connect**. Log in with your Verifone docs portal account.

#### Codex CLI

```bash
codex mcp add verifone-docs --url https://docs.verifone.com/~gitbook/mcp/auth
codex mcp login verifone-docs
```

#### GitHub Copilot

Add a remote HTTP MCP server named `verifone-docs` with the URL above, and log in with your Verifone docs portal account when Copilot asks.

## Verify

Ask the agent:

```text
Use the Verifone docs MCP server to summarise the PSDK Code Labs Overview page.
```

The answer contains the content of the page. If the agent reports that the page needs login, or finds only public pages, see [Troubleshooting](#troubleshooting).

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Only public pages come back; PSDK pages are missing or show "login or register" | The account lacks PSDK rights, or the server URL lacks `/auth` | Run step 2. Check the URL with `claude mcp get verifone-docs` |
| PSDK pages worked before and stopped | Verifone changed the rights on the account | Run step 2 |
| The client refuses to start or lists the server as not allowed | The URL differs from the approved URL | `claude mcp remove verifone-docs`, then add it again with the exact URL from step 3 |
| The server asks for login again | The login session expired | Run `/mcp`, select the server, and choose **Authenticate** |

## See Also

- [setup-agent-config](../../skills/setup-agent-config/SKILL.md) -- connect Entur Kompass for Entur's own documentation, code, and platform state.
- [it-systems-policy.md](../../it-systems-policy.md) -- rules for introducing IT systems and software at Entur.
