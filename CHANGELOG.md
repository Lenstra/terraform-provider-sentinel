## Unreleased

BUG FIXES:

- `provider::sentinel::test` and `provider::sentinel::test_report` now run
  `sentinel test` on a temporary copy of the policy directory. Terraform runs
  calls in parallel, and Sentinel processes sharing a directory race on the
  manifests under `.sentinel` when the tests use modules or static imports: a
  run that read one mid-rewrite stopped with a `Fatal:` error, which failed the
  plan with *function returned an inconsistent result*. The policy directory is
  no longer written to; a test referring to a file outside it, through `../`,
  no longer finds it.
- A CLI that exits non zero without a JSON report now returns an error carrying
  its output, instead of a failing result. It did not run the tests, so it is no
  verdict on the policies.
- A `sentinel test` run interrupted by Terraform now returns an error instead of
  a failing result with exit code `-1`.

## 0.0.2

NOTES:

- The provider moves to the Lenstra namespace: use `source = "Lenstra/sentinel"`
  instead of `kevineor/sentinel`. No other change.

## 0.0.1

FEATURES:

- **New Data Source:** `sentinel_policy_set` reads a `sentinel.hcl` policy set and
  exposes its policies, modules and imports.
- **New Function:** `provider::sentinel::test` runs `sentinel test` and reports
  whether it passed.
- **New Function:** `provider::sentinel::test_report` runs `sentinel test` and
  returns the per-case detail, for a useful precondition message.
