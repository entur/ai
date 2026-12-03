# Code Review

- **Target audience**: PR authors, reviewers, and AI agents reviewing code changes.
- **Intent**: reviews catch correctness, security, operational, and maintainability risks before merge.
- **Scope**: review checklists for common Entur service changes. Language-specific standards live in [java.md](java.md), [kotlin.md](kotlin.md), and [go.md](go.md).

## For Authors

### Before Opening a PR

- [ ] Code compiles and all tests pass locally
- [ ] New behaviour has tests for what it changes (Go: [go.md](go.md#lean-go))
- [ ] Ran the [deletion pass](#deletion-pass)
- [ ] PR title follows Conventional Commits format `<type>(<scope>): <description>` (validated by CI)
- [ ] PR description explains **what** and **why**
- [ ] Large changes broken into smaller PRs
- [ ] All changes relate to the PR purpose
- [ ] Verified free of secrets and credentials

### PR Description Template

```markdown
## What
Brief description of the change.

## Why
Motivation and context. Link to issue if applicable.

## How
Approach taken and key decisions.

## Testing
How was this tested? Any manual verification steps?
```

## For Reviewers

### Correctness

- Does the code do what it claims?
- Edge cases handled (null, empty collections, boundaries)?
- Errors handled properly (not swallowed, logged with context)?
- Race conditions possible in concurrent code?

### Design

- Follows existing architecture patterns?
- Right level of abstraction?
- Clear separation of responsibilities (controller / service / repository)?
- New dependencies justified?

### Security

- All secrets managed via Secret Manager, no hardcoded credentials
- Input validated at boundaries
- Error responses return only client-safe information
- IAM roles: on the single resource where the service allows it; application account project-level roles in the `.entur/` manifest; other project-level grants only from `assignable_iam_roles` in `entur/tf-gcp-apps`

### Database

See [sql.md](sql.md) for the full guideline.

- SQL uses parameterized statements (no string concatenation)
- No N+1 query patterns -- lazy loads outside loops; joins / `@EntityGraph` / `@BatchSize` where collections are traversed
- New foreign-key columns are indexed; new indexes are justified by an actual query pattern
- Transactions are short and contain no HTTP / Kafka / Redis calls
- Read-only queries marked `readOnly = true`
- Flyway migrations are forward-compatible; large-table index creation uses `CREATE INDEX CONCURRENTLY`
- Already-applied migrations are not edited -- forward-fix in a new migration
- Integration tests use Testcontainers Postgres, not an in-memory DB

### Entur Platform Compliance

- Uses Entur shared Terraform modules (not raw GCP resources)
- Uses Entur common Helm chart
- Uses Entur reusable GitHub Actions workflows
- Follows golden path conventions (naming, structure, configuration)
- Dependencies pinned
- Dependabot configured (`.github/dependabot.yml`)
- SonarCloud checked (if enabled)

### Testing

- New behaviour has tests for what it changes; no test repeats one at another layer
- Tests verify behavior, not implementation
- Mocks at boundaries only, not for internal classes
- All tests are deterministic and reproducible
- Integration tests use a real dependency where its behaviour matters (Testcontainers for databases and message brokers)

### Observability

- Structured logging with context
- Health checks configured
- Prometheus metrics for key operations
- All log output is free of sensitive data

### Review Etiquette

- ALWAYS suggest improvements alongside identified issues
- Distinguish blocking issues from nitpicks
- Use prefixes: `nit:`, `question:`, `blocker:`
- Approve with minor comments when overall approach is sound
- Review within one business day

### Blocking Findings

- A finding blocks the merge only with a reachable trigger: an entry point and a concrete input, a deployment or plan path, or a demonstrated violation of a documented contract.
- Fix a blocking finding the smallest way, and prove the fix with the cheapest check that fails before it. A regression test goes in the test file for that behaviour, never in a file named after a review round. A lint, policy or plan check goes in its own configuration.
- Everything else is a suggestion (`nit:`, `question:`) or a residual risk listed in the PR description. Do **not** turn hypothetical hardening into code unless the author agrees.

## Deletion Pass

Run it on the whole branch before you hand over or approve a change, especially one written by an AI agent:

1. For every added function, type, option, branch, helper, test and documentation paragraph, ask what breaks without it. Remove it if no caller, contract, security boundary or observed failure needs it.
2. Merge duplicate test cases, and prefer the standard library to hand-written code.
3. Re-run the checks and report the lines removed.
4. Report growth separately for production code, tests, test support and documentation. These signals call for a short note on scope in the PR description, never an automatic rejection: about 400 or more hand-written added lines, more than five packages, test plus test-support lines more than twice the production lines, or more documentation lines than production lines. Keep generated changes out of the count.

Size line for a Go repository. `SUPPORT` matches test-support packages, which by Go convention end in `test` (`httptest`, `mcpkittest`); adjust it to the repository:

```bash
SUPPORT='(^|/)[a-z0-9]+test/'
git diff --numstat origin/main...HEAD -- . ':!**/testdata/**' ':!go.sum' | awk -v s="$SUPPORT" '
  $3~/_test\.go$/{t+=$1;next} $3~/\.go$/&&$3~s{u+=$1;next} $3~/\.go$/{p+=$1;next} $3~/\.(md|adoc)$/{d+=$1}
  END{printf "prod +%d tests +%d support +%d docs +%d (tests+support):prod %.1f\n",p,t,u,d,(p?(t+u)/p:0)}'
```

## CI Checks

Every PR must pass before merge:

| Check | Workflow | Description |
|-------|----------|-------------|
| Lint | Various | Code formatting and style |
| Unit tests | Project-specific | All unit tests pass |
| Code scan | `codeql.yml` | CodeQL security analysis |
| Docker scan | CI pipeline | Grype vulnerability scan |
| Docker lint | CI pipeline | Hadolint Dockerfile lint |
| Helm lint | CI pipeline | Helm chart validation |
| PR title | `verify-pr.yml` | Conventional commit format |
