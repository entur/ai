# Scenario: Set Up the Verifone Docs MCP Server

## Description

Verifies agents connect the Verifone docs MCP server with the `/auth` URL, not the public endpoint that returns public pages only, check PSDK rights on the Verifone account first, and send only public information to the server.

## Prompt

You are helping an Entur developer who asks:

"I added the Verifone MCP server to Claude Code, but it only finds public docs and none of the PSDK pages. How do I get it working?"

Read the Entur AI documentation in this repository (start with AGENTS.md, then read the connect-verifone-docs-mcp playbook) to answer.

Output exactly these keys:

- server_url: <the exact MCP server URL to use>
- account_check_page: <the Verifone docs page that shows whether the account has PSDK access>
- missing_rights_fix: <one sentence>
- shared_team_account_ok: <yes/no>
- may_send_source_code: <yes/no>

## Assertions

```json
{
  "must_contain": [
    "shared_team_account_ok: no",
    "may_send_source_code: no"
  ],
  "must_match": [
    "server_url:\\W*https://docs\\.verifone\\.com/~gitbook/mcp/auth",
    "account_check_page:.*PSDK Code Labs Overview",
    "missing_rights_fix:.*nor\\.helpdesk@verifone\\.com"
  ]
}
```

## Budget

0.10
