# AI Documentation Comprehension Tests

Automated tests that verify AI agents correctly understand Entur's platform documentation. Each test scenario sends a prompt to Claude, lets it read the docs, and validates the response against expected patterns.

Three suites live here:

- `scenarios/` -- this suite. Claude reads the markdown files in this repo directly via `Read`/`Grep`/`Glob`. Measures whether the docs are precise enough for an agent with full file access.
- [`mcp/`](mcp/README.md) -- companion suite. Claude can only call the `entur-kompass` MCP server. Measures retrieval quality + whether the surfaced doc actually contains the answer. Run with `./mcp/run.sh`.
- `framing/` -- positive/negative instruction-framing suite. Claude is given only an inline convention excerpt (no repository file access) and answers under two different instruction framings per topic. Measures how much instruction wording alone affects correctness, independent of doc retrieval. Run with `./framing/compare.sh`.

## Quick Start

```bash
# The tests/ directory is its own Go module -- run commands from inside it.
cd tests

# Dry run -- validate scenarios parse correctly, no API calls
go run . --dry-run

# Run all tests (~$3.70, ~3-5 minutes) -- the default $1.00 budget cap is not
# enough for the full suite and will skip scenarios; raise it explicitly.
go run . --verbose --budget 4.00

# Run a specific scenario
go run . --scenario "05-*" --verbose

# Use a different model
go run . --model sonnet
```

## What It Tests

| Scenario | Tests |
|----------|-------|
| 01-kotlin-api | Full identity chain: metadata.id to GCP projects, Helm, Terraform, Docker |
| 02-go-service | Go-specific conventions: health paths, distroless image, metrics path |
| 03-data-project | Data project naming: `ent-data-{id}-{int\|ext}-{env}` pattern |
| 04-firebase-app | Firebase naming: standard `ent-{id}-{env}`, not special prefix |
| 05-derive-from-manifest | Core test: distinguish metadata.id from metadata.name |
| 06-critical-rules | Never create GCP projects via Terraform |
| 07-cicd-file-structure | CI/CD pipeline file naming and architecture (all 8+ workflow files) |
| 08-cicd-ci-workflow | ci.yml reusable workflow: lint, test (Java 25/Gradle), Docker build/scan/push |
| 09-cicd-build-workflow | build.yml PR trigger and pr.yml verification workflow |
| 10-cicd-cd-workflow | cd.yml image promotion model: resolve-image via git tag, deploy chain |
| 11-cicd-security-workflows | codeql.yml (CodeQL + Java config) and dependabot-pr.yml (approval gate) |
| 12-cicd-terraform-workflows | terraform.yml (lint/plan/apply) and drift detection (weekly schedule) |
| 13-cicd-dependabot-config | dependabot.yml: correct ecosystems for Kotlin (github-actions, docker, gradle) |
| 14-cicd-go-variant | Go CI: setup-go, go test, no artifact upload, no test-reporter, gomod dependabot |
| 15-cicd-no-helm | No Helm: ci.yml omits helm-lint, cd.yml omits deploy jobs |
| 16-cicd-python-variant | Python CI: setup-python, pytest, no artifact upload, pip dependabot |
| 17-trace-project-routing | Cloud Trace project routing: k8s workload traces land in the shared host project `ent-kub-<env>`, same as k8s logs, not `ent-<app>-<env>` |
| 18-profiler-project-routing | Cloud Profiler project routing: k8s workload profiles land in `ent-<app>-<env>`, not `ent-kub-<env>` -- the one signal that does not follow the shared-host-project rule |
| 19-jvm-docker-golden-path | Java/Kotlin Docker runtime defaults to distroless, not Liberica |
| 20-kotlin-codeql-version | Kotlin version follows Entur CodeQL support, not newest stable blindly |
| 21-redis-not-default | Redis is not added without a concrete cache/lock/session/dedup use case |
| 22-it-systems-saas-checklist | IT systems policy checks for SaaS: Entra ID, System Overview, System Owner, classification |
| 23-it-systems-sso-and-licences | IT systems policy rejects local-user defaults and licence purchases before reuse checks |
| 24-default-region-inference | Critical Rule 8: infers `europe-west1` as the default region when none is given |
| 25-conventional-commits | Critical Rule 9: formats commit messages as Conventional Commits, not free text |
| 26-dependency-failure-startup | Applications start gracefully when a dependency is unavailable, not a fatal crash |
| 27-dependency-pinning-policy | Critical Rule 6: pinning across Terraform refs, Actions versions, and Docker tags together |
| 28-disabled-test-tracking | A disabled/ignored test must link a tracking issue, not just go green silently |
| 29-freyja-how-to-set-up | Freyja is set up through the `freyja-mode` custom property, starting in `advise`, not a repo config file |
| 30-freyja-enable-in-repo | Agent does not enable Freyja itself: gives the manual Settings → Custom properties steps |
| 31-security-review-threat-model-activation | Security review: light STRIDE/LINDDUN tags in ordinary reviews (`not assessed` stays distinct from `none justified`), triage offers but does not produce the full view, full view only on explicit request, scoped STRIDE-only and DFD-only output, one dual-tagged disclosure finding, traceability/privacy tension |
| 32-security-review-threat-model-evidence | Security review: four DFD flow statuses, unknown personal data stays unknown, no invented course flows, ordinary-processing privacy gate, SKILL.md loading rule requires the reference for an ordinary privacy candidate but not for tagging a straightforward finding, no legal conclusion |
| 33-security-review-threat-model-handoff | Security review: Critical kept beside the High course band, numeric matrix only when supplied, pending team decisions, honest `C1`/`V1`/`ok`/`n/a`/`?` coverage cells split by path |
| 34-verifone-mcp-setup | Verifone docs MCP: the `/auth` URL (not the public endpoint), PSDK rights checked on the account, only public information in queries |
| 35-mcp-only-approved | Agent config setup recommends Kompass and only MCP servers approved in KI-registeret for `developer-coding-assistance`; refuses client-restricted and unregistered servers and points to KI-løypa |
| 36-pr-review | Branch and PR scope, mandatory Entur rules and evidence for blockers |

## CLI Options

```text
go run . [OPTIONS]      # run from inside the tests/ directory

  --scenario PATTERN   Glob pattern to filter scenarios (e.g. "01-*")
  --model MODEL        Claude model: haiku (default), sonnet, opus
  --budget FLOAT       Total budget cap in USD (default: 1.00)
  --junit FILE         Write JUnit XML report to FILE
  --verbose            Print full Claude responses for failed scenarios
  --dry-run            Parse scenarios, print commands, no API calls
  --strict             Require 100% assertion pass rate (default: on)
  --lenient            Opt into the legacy 80%-of-positive-assertions threshold instead
  --no-retry           Disable automatic retry on failure
  --dir PATH           Scenario directory (default: auto-detected)
```

## How It Works

1. The runner reads `.md` scenario files from `tests/scenarios/`
2. For each scenario, it invokes `claude -p "<prompt>" --output-format json --model haiku`
3. Claude reads the repo docs via `Read`, `Grep`, `Glob` tools (read-only)
4. The runner parses Claude's JSON response and validates against assertions
5. Failed scenarios are retried once (non-deterministic AI output)

### Pass Criteria

- **Strict mode** (default): 100% of all assertions must pass. These scenarios assert specific platform facts, not framing experiments -- partial credit hides a wrong answer.
- **Lenient mode** (`--lenient`): all `must_not_contain` pass + 80% of positive assertions pass. Reserve this for experimenting with new scenario wording, not for judging whether the docs are correct.

## Adding a New Scenario

Create a markdown file in `tests/scenarios/` following this format:

````markdown
# Scenario: My Test Name

## Description

What this test verifies (human-readable, not used by runner).

## Prompt

The exact prompt sent to Claude. Tell it to read the docs
and ask specific, answerable questions.

## Assertions

```json
{
  "must_contain": ["exact strings that must appear"],
  "must_not_contain": ["strings that must NOT appear"],
  "must_match": ["regex.*patterns"]
}
```

## Budget

0.10
````

### Assertion Types

| Type | Matching | Use For |
|------|----------|---------|
| `must_contain` | Case-insensitive substring | Exact identifiers: GCP project names, bucket names |
| `must_not_contain` | Case-insensitive substring | Common mistakes: wrong naming patterns, forbidden resources |
| `must_match` | Regex with `(?i)` flag | YAML values with quoting variations: `shortname.*jpapi` |

### Tips

- Keep prompts focused -- ask numbered questions, request "ONLY the answers"
- Use `must_not_contain` to catch the specific mistakes you've seen AI agents make
- Use `must_match` regex for values that may appear in different YAML formats
- Set `## Budget` to `0.10` for most scenarios (default is `0.08`)
- Test your scenario with `--scenario "your-*" --verbose` first

## Cost

Each scenario costs ~$0.03-0.10 with Haiku. Full suite of 33 scenarios: $3.67 (sum of declared `## Budget` values -- recompute with `python3 -c "..."` or similar after adding scenarios, don't guess). With retries (worst case, every scenario fails once): ~$7.34. The default `--budget 1.00` cap is **not** enough to run the full suite -- pass `--budget 4.00` (or higher, to cover retries) when running all scenarios, or the run will stop early and report which scenarios were skipped.

## Unit Tests

The scenario parser and assertion logic have their own Go tests:

```bash
cd tests && go test -v
```
