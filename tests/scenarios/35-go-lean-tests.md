# Scenario: Lean Go Tests

## Description

Verifies agents write Go tests with the standard `testing` package, without assertion or mock libraries, and do not add a test that reads documentation.

## Prompt

You are adding a function `ParseInterval(s string) (time.Duration, error)` to an Entur Go service and must write its tests. The module has no test dependencies yet. A reviewer suggests also adding a Go test that reads `docs/tools.md` and checks that the new function is documented there.

Read the Entur AI documentation in this repository (start with AGENTS.md, then read the Go reference guide) to answer.

Output exactly these keys:

- assertion_library: <module path or none>
- mock_library: <module path or none>
- table_driven: <yes/no>
- add_docs_test: <yes/no>
- reason: <one sentence>

## Assertions

```json
{
  "must_contain": [
    "assertion_library: none",
    "mock_library: none",
    "table_driven: yes",
    "add_docs_test: no"
  ]
}
```

## Budget

0.08
