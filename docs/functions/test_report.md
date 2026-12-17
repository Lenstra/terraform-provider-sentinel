---
page_title: "test_report function - sentinel"
subcategory: ""
description: |-
  Run the Sentinel tests of a policy set and return the detailed results
---

# function: test_report

Runs `sentinel test` in the given directory and returns an object describing the
run.

Use this instead of [`test`](test.md) when the precondition should say *what*
failed. `passed` carries the same value `test` returns.

## Example Usage

```terraform
# Same gate as provider::sentinel::test, but the error message says what broke.
# Calling the function from a local keeps it to a single Sentinel run per plan,
# even when several resources check the same result.
locals {
  tests = provider::sentinel::test_report("${path.module}/policies")
}

resource "tfe_policy_set" "this" {
  name         = "example"
  organization = var.organization
  kind         = "sentinel"

  lifecycle {
    precondition {
      condition = local.tests.passed
      error_message = join("\n", concat(
        ["${local.tests.failed_count} of ${local.tests.total} Sentinel tests fail:"],
        local.tests.failures,
      ))
    }
  }
}
```

## Signature

```text
test_report(dir string) object
```

## Arguments

1. `dir` (String) Directory holding the `sentinel.hcl` file and the tests to run.

## Return Type

The returned object has these attributes:

- `passed` (Bool) Whether every test passed. The same value
  [`test`](test.md) returns.
- `exit_code` (Number) Exit code of the CLI.
- `total` (Number) Number of test cases run. A policy with no cases counts as one
  entry, so a policy that failed to parse is still visible in the totals.
- `passed_count` (Number) Number of cases that passed.
- `failed_count` (Number) Number of cases that failed.
- `failures` (List of String) One line per failure. A failing case reads
  `<policy>: <case>: <status>: <messages>; failed rules: <rules>`; a policy that
  could not be processed at all reads `<policy>: <status>: <messages>`. Empty when
  nothing failed.
- `policies` (List of Object) Per policy results, sorted by path. Each entry has:
  - `path` (String) Path of the policy file.
  - `status` (String) One of `PASS`, `FAIL`, `ERROR` or `?`, the last meaning the
    policy had no test cases, which Sentinel treats as passing.
  - `errors` (List of String) Messages from processing the policy itself,
    typically parser errors, as opposed to a case failing.
  - `cases` (List of Object) The policy's test cases, sorted by path, each with:
    - `path` (String) Path of the test case file.
    - `status` (String) One of `PASS`, `FAIL` or `ERROR`.
    - `errors` (List of String) Messages from running this case.
    - `rule_failures` (Map of String) Maps the name of a rule whose assertion
      failed to why it failed, for instance `main` to
      `expected "main" to be true, got: false`. Sentinel only reports failures
      here, so a rule absent from the map either passed or was not asserted.
      This is where a failing case explains itself: `errors` stays empty for an
      assertion failure.
- `decoded` (Boolean) Whether the JSON report could be read. It can only be
  `false` on a passing run, since a run that exits non zero without a report
  returns an error; `passed` and `exit_code` then carry the information.

## Notes

### The result has to be reproducible

Terraform calls a provider defined function again during apply and fails the run
if it returns anything different from what it returned at plan time. That is why
the returned object carries neither the run time the CLI reports nor its raw
output: both embed timings, and an apply would fail with *function returned an
inconsistent result*.

The raw output goes to the provider log instead:

```shell
TF_LOG=debug terraform plan
```

Terraform also requires every call with the same arguments to return the same
result within a run, and evaluates calls in parallel. Each call therefore runs
Sentinel on its own temporary copy of the directory: runs sharing a directory
break each other through the state Sentinel keeps under `.sentinel`, and one of
them would stop with a `Fatal:` error while the others succeed. A test that
refers to a file outside the directory, through `../`, will not find it in the
copy.

The same constraint applies to the policies themselves. Editing them between a
saved plan and its apply changes the result and fails the apply, which is the
intended outcome: the plan was approved against different policies.

### How the result is determined

`passed` and `exit_code` come from the CLI exit status. Everything else comes from
`sentinel test -json`.

Sentinel documents that JSON format as subject to change. When a run exits zero
but its report cannot be decoded, `decoded` comes back `false`, `policies` is
empty and the counts are zero; the gate still passes, off the exit code.

A run that exits non zero without a JSON report did not run the tests: the CLI
stopped first, typically on a `Fatal:` line. The function returns an error
carrying the CLI output rather than a failing result, since that is no verdict on
the policies, and since another run over the same policies may well succeed
while Terraform requires every call with the same arguments to return the same
result.

`passed` requires both a zero exit code and a report with no failure in it. That
fails closed: since this gates an apply, a disagreement between the two must never
let a failing policy through.

### Errors versus failures

A run that completes with failing tests returns a report with `passed` set to
`false`. Failing to run the tests at all, a missing binary, a directory with no
`sentinel.hcl` or a CLI that stops without a JSON report, returns an error
instead, so a broken setup is never mistaken for a failing policy.

Note the third case: a policy the CLI could not parse comes back inside the
report, as a policy with status `ERROR`, no cases and a message in `errors`. It
counts as a failure.
