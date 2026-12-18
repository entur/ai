# Review checklist

Walk the sections that apply to the change. Each item is a question to answer
from the code, not a box to tick. Skip items that do not apply.

Use `Source: general judgment` for findings based solely on this checklist.
For project or Entur rules, cite the source loaded in Step 2.

## Correctness

- Does the code do what the PR title, description, commits and linked ticket
  say? A gap in either direction is a finding.
- Are requirements from the ticket missing in the code?
- Do comments, docstrings, tests and security claims match what the code
  does? Treat them as claims to verify, not as facts.
- Are edge cases and error paths handled: uncaught exceptions, missing null
  checks, failed calls to other services or brokers?
- Is there unfinished work: a `TODO` or "fix later" without a ticket,
  hardcoded values, commented-out blocks, leftover debug output?

## Design

- Will the next developer misread this code?
- Does the change add abstractions, options or features nobody asked for?
- Does the change use an internal Entur library differently from other Entur
  repositories? Compare when you can search Entur code.

## Security

- Does untrusted input reach a query, command, file path, URL or outbound
  request without validation or parameterization? This covers injection,
  SSRF, file handling and command execution.
- Who can reach a new or changed endpoint, and are authentication and
  authorization enforced on that path?
- For changed IAM grants, check the scope, placement and allowed roles
  against the Entur Kompass resource `kompass://guide/iam-roles`.
- Is the code you flag reachable? A pattern in unwired code is not a live
  vulnerability: report it as `Confidence: likely` or as a `Question`.
- Are secrets, tokens or credentials committed anywhere? Cite the location;
  never repeat the value.

## Data

- Does the change store, send, delete or show personal data in a new way?
- Does the change add or modify a database migration?
- Does the change break an API contract that consumers already use?
- For a performance concern, state the number of calls, rows or requests for
  a realistic input. Without a number, do not report it.

## Database

Check these when the change touches SQL, repositories or migrations. The full
rules are in the Entur SQL guide (`guides/reference/sql.md`, loaded through
the `entur-conventions` guides skill).

- SQL uses parameterized statements, never input concatenated into the query
- No N+1 query patterns -- no per-row queries or lazy loads inside loops; fetch related data with a join or one batch query
- New foreign-key columns are indexed; new indexes are justified by an actual query pattern
- Transactions are short and contain no calls to other services or brokers (HTTP, Kafka, Redis)
- Read-only queries run as read-only where the data-access layer supports it
- Migrations are forward-compatible: the previous release still works against the new schema. Index creation on a large table does not block writes (in Postgres, `CREATE INDEX CONCURRENTLY`)
- Already-applied migrations are not edited -- forward-fix in a new migration
- Integration tests run against the real database engine, not an in-memory substitute

## Testing

- Is there a test for the new or changed behavior?
- Does the change delete or weaken existing tests?

## Observability

- Do new log messages carry the context needed to trace a case (ids, not
  personal data), at the right level?

## Deletion pass

Run it on the whole branch before you hand over or approve a change, especially one written by an AI agent:

1. For every added function, type, option, branch, helper, test and documentation paragraph, ask what breaks without it. Remove it if no caller, contract, security boundary or observed failure needs it.
2. Merge duplicate test cases, and prefer the standard library to hand-written code.
3. Re-run the checks and report the lines removed.
4. Report growth separately for production code, tests, test support and documentation. Exclude generated changes. Explain the scope in the PR description when the change adds about 400 or more hand-written lines, touches more than five packages, adds more than twice as many test and test-support lines as production lines, or adds more documentation than production lines. Size alone never blocks a change.

Count the same files you reviewed. For a PR, use its per-file additions or
`git diff --numstat <base>...<head>` with the PR's commits. For a local
branch, use `git diff --numstat --merge-base "$default"` and add the lines
in each non-ignored untracked file from Step 1.

When reviewing, report what the deletion pass would remove as `Consider`
findings, and stay read-only as the hard rules require.

## Do not report

- Anything a linter, formatter, type check, test or CI scanner already
  enforces.
- Style or naming that no repository convention backs.
- A guard for a value that validation, a constraint or the type system
  already guarantees.
- An edge case that needs a very unlikely sequence of events and costs little
  when it happens.
- A point someone already raised on the PR. Name who raised it instead.
