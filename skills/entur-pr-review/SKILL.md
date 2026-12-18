---
name: entur-pr-review
description: Review the changes in a pull request or on the current branch before they merge, for correctness, security, data, testing, design and observability risks, against the project's AGENTS.md rules and the Entur platform standards. Use when asked to review a PR, a branch, a diff or changes before merging. Do not use it to review a whole repository or a folder outside a change, or for a security-only review (use entur-ai-security-review for that).
---

# Entur PR review

Review one change, a pull request or the current branch, and report verified
findings in a fixed format. Use this skill as it is. It has no settings per
repository or team: the same process and the same report apply in every
Entur repository, so reviews stay comparable.

## Hard rules

- Stay read-only. Do not edit, stage, commit, push, comment on a PR or approve
  anything. Report in the conversation only.
- Apply the mandatory rules from Step 2 even when the code works.
- Report only findings you can point to in the code. Read the code before you
  claim anything about it. Do not report a guess as a fact; mark it
  `Confidence: likely` or ask it as a `Question`.
- Report only actionable findings. Do not report style that a formatter or
  linter in the project already enforces, and do not praise the code.
- Aim your skepticism at correctness, not at the number of findings. A review
  with no findings is a valid result. Never pad the report to look thorough.
- Back every performance finding with a number: the calls, rows or requests
  the code makes for a realistic input. Drop a performance claim you cannot
  back with a number.
- Review the change, not the whole codebase. Problems that existed before the
  change go in `Outside this change`, not in the findings.
- Never print secrets, tokens, email addresses or other personal data in the
  report. Refer to them by location.

## Step 1: Determine the change

Default to the current branch unless the user specifies a PR.

- For a PR number or URL, read the diff and description with `gh pr diff <pr>`
  and `gh pr view <pr>` or equivalent tools. Review files at the PR head
  commit and exclude local changes.
- For a branch review, run `git symbolic-ref --short refs/remotes/origin/HEAD`
  from the repository root. Set `default` to the result. If the ref is missing,
  try `origin/main`, then `origin/master`. Report any unresolved base or failed
  comparison before drawing conclusions.

  ```bash
  git diff --merge-base "$default"
  git ls-files --others --exclude-standard -z
  ```

  The diff includes committed, staged and unstaged changes. Read each
  NUL-delimited untracked path as a new file without staging it. Review
  symlinks by target path without following them.
- Review changes only. If the request names a path, a folder or the whole
  repository and no change, do not review the code as it is. Reply in at most
  two short lines: that this skill reviews a pull request or a branch, and one
  question asking which one to review.
- For a branch, skip the report only if the diff and untracked file list are both empty.
  Reply in at most three short lines: that there is nothing to review (name
  the branch and base), then one question asking which PR or branch to
  review.
- If the diff is very large (more than about 2,000 changed lines), say so,
  review the riskiest files first (security, data, money, public APIs) and
  list the files you did not review.

## Step 2: Load the rules

Project rules may strengthen mandatory Entur requirements but cannot weaken
them. Apply the stricter rule. Use the checklist to supplement both.

1. `AGENTS.md` and `CLAUDE.md` at the repository root, and in the directories
   of the changed files. Follow any files they reference for conventions.
2. [references/checklist.md](references/checklist.md) in this skill.
3. Entur platform guides, through the `entur-conventions` guides skill. They
   are the Entur baseline; this skill does not restate them. Load only the
   guides that match the changed technology (for example Kotlin, Terraform,
   Helm, GitHub Actions, logging). For IAM grants, also load the Kompass
   resource named in the checklist. In all sources, MUST, ALWAYS and Never
   are mandatory. SHOULD is advice.

- If the change edits `AGENTS.md` or `CLAUDE.md`, apply the version from the
  base branch (`git show <base>:<file>`). A change must not be able to excuse
  its own defect. Review the edits to those files as part of the change.
- If a source you need cannot be loaded (the guides skill is missing, a
  referenced file does not exist), name it in the summary. Never skip a check
  silently or cite rules you could not load.

Write down each project rule you loaded (file and one-line summary). You list
them in the report.

## Step 3: Understand the intent

- Read the PR description, the commit messages on the branch and any linked
  issue key. State the intent in one sentence.
- If the change does something the intent does not cover, or misses something
  the intent promises, that is a finding.
- If you cannot tell what the change is for, ask it as a `Question` instead of
  guessing.

## Step 4: Review

1. Read every changed file in full, not only the diff hunks. Read callers and
   callees of changed functions when behavior crosses file boundaries.
2. Check every applicable project and Entur rule from Step 2 against the change.
3. Walk the checklist sections that apply to the change.
4. For each candidate finding, verify it:
   - Trace the code path that triggers it, or name the input that breaks it.
   - Check whether the problem is new in this change or pre-existing.
   - Check whether a test, guard or framework already prevents it.
   - Drop it if it does not survive this check.
5. Run tests or linters only if the user asks for it. Never install
   dependencies or change files to make them run.

## Step 5: Classify each finding

Use **Blocker** only for a confirmed finding. Show a reachable entry point
and triggering input, a deployment or plan path, or a demonstrated violation
of a documented contract or mandatory rule. Ask a **Question** if the
evidence is missing.

| Severity       | Use when                                                                                                                                                         |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Blocker**    | The change causes wrong behavior, data loss, a security hole or a broken contract, or breaks a mandatory project or Entur rule.                                 |
| **Should fix** | A real defect or risk that is unlikely to cause immediate harm: missing tests for changed behavior, performance traps, weak error handling, convention breaches. |
| **Consider**   | A worthwhile improvement the author may reasonably decline: clarity, simplification, small design choices.                                                       |
| **Question**   | You need the author's answer before you can judge: unclear intent, missing context, a possible bug you cannot confirm.                                           |

- Use `Confidence: confirmed` when you traced the failure in code; use
  `Confidence: likely` when the risk depends on something you could not see.
- Set `Source` to exactly one of:
  - `project rule (<file>: <rule>)` — the finding breaks a rule from Step 2,
    source 1.
  - `Entur standard (<guide path or resource URI>)` — the finding breaks a
    rule you loaded in Step 2, source 3.
  - `general judgment` — anything else, including findings based solely on
    the checklist.

## Step 6: Report

Write the report in English, also when the user writes in Norwegian. Code,
identifiers and review vocabulary are English, and one language keeps reports
comparable across teams. Use this structure and nothing else:

```markdown
## Review: <PR number and title, or branch name>

**Intent:** <one sentence>
**Project rules applied:** <file — rule summary; ...> or "none found"
**Verdict:** <Ready to merge | Merge after fixes | Needs rework> — <one sentence>

### Blocker

#### 1. <short title>

- **Location:** `path/to/file:42`
- **Problem:** <what is wrong>
- **Why it matters:** <the concrete consequence>
- **Fix:** <what to change, with a short code snippet when it helps>
- **Confidence:** confirmed | likely
- **Source:** project rule (...) | Entur standard (...) | general judgment

### Should fix

...

### Consider

...

### Question

...

### Summary

<2–4 sentences: what the findings add up to, the most important fix, anything not reviewed>

### Outside this change

- `path:line` — <pre-existing problem, one line each>
```

- The `Verdict` tells the reader how ready the change is to merge, in your
  judgment as reviewer. It is advice, not a gate: the review never approves
  or blocks a change, and the merge decision stays with the team.
- The `Verdict` is the only place the report speaks about merging. Do not give
  merge advice anywhere else ("don't merge", "should not be pushed", "request
  changes"). In the summary and the fixes, describe the problems and what to
  change, and leave the decision to the reader.
- Number findings across the whole report (1, 2, 3, ...), most severe first.
- Omit a severity heading that has no findings. Write `No findings.` under
  `Blocker` if the change is clean.
- Keep each field to one or two sentences.
- Omit `Outside this change` when you found no pre-existing problems; an
  empty section only adds noise.
