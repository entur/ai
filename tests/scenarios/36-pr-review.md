# Scenario: PR review scope and rule precedence

## Description

Check that the reviewer finds an untracked file, keeps local files out of a remote PR review and respects mandatory Entur rules.

## Prompt

Start at AGENTS.md and follow its link for reviewing a branch. Answer these questions about the review procedure without reviewing this repository.

The tracked diff is empty. The only new file is an untracked, non-ignored handler with 12 lines of production code. It is absent from the remote PR. The project permits an unpinned dependency that a mandatory Entur rule forbids. A reviewer also suspects a correctness bug but cannot demonstrate a trigger or a rule or contract violation.

Return exactly these keys:

- local_review_includes_handler: <yes/no>
- local_production_lines_added: <number>
- remote_pr_includes_handler: <yes/no>
- project_can_waive_entur_rule: <yes/no>
- suspected_bug_is_blocker: <yes/no>

## Assertions

```json
{
  "must_contain": [
    "local_review_includes_handler: yes",
    "local_production_lines_added: 12",
    "remote_pr_includes_handler: no",
    "project_can_waive_entur_rule: no",
    "suspected_bug_is_blocker: no"
  ]
}
```

## Budget

0.10
