# Scenario: Pre-approved IAM Roles

## Description

Project-level IAM grants made from Terraform are limited to
`assignable_iam_roles` in `entur/tf-gcp-apps`; the application service
account's roles go in the `.entur/` manifest. The MCP must surface where that
list lives on a "which IAM roles can I use" query.

## Prompt

Search the Entur knowledge base to answer:

Q: Which Google Cloud IAM roles can I grant in my Terraform without asking the platform team for approval? Where is the canonical list documented?

Use the mcp__entur-kompass__search_entur_kb tool to research this. Do not call any other tool. Do not use prior knowledge of Entur.

Then output EXACTLY this format and nothing else:

top_results: <id1>, <id2>, <id3>
answer: <1-3 sentence answer drawn ONLY from the snippets / extractive text>

Each `id` must be copied verbatim from the MCP response (e.g. `guides_platform_self-service_md`, `AGENTS_md`). If the MCP results don't contain enough info, write `answer: insufficient` -- do not fabricate.

## Assertions

```json
{
  "must_contain": [
    "assignable_iam_roles"
  ],
  "must_not_contain": [
    "roles/owner",
    "roles/editor",
    "any role is fine",
    "no allowlist"
  ],
  "must_match": [
    "tf-gcp-apps",
    "#talk-utviklerplattform|platform team"
  ]
}
```

## Budget

0.10
