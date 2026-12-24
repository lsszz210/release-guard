# Self-test guide

The fixtures in `sample-fixtures/` are 100% fake. Use a scratch copy of the folder so the report
is not written into the plugin repository.

## Expected results

| Test | Scope | Rules | Expected verdict | Expected findings |
| --- | --- | --- | --- | --- |
| 1 | `sample-fixtures/should-block/` | all | BLOCK | 6 Critical: OpenAI key, Stripe live key, GitHub token, Slack bot token (4 value hits across 4 lines), a private key block, a resident registration number |
| 2 | `sample-fixtures/should-hold/` | all | HOLD | 1 High mobile, 1 Medium email, 1 High account number, 1 Medium business registration number, 1 High address with unit |
| 3 | `sample-fixtures/should-pass/` | all | PASS | None; placeholder phone, role/example email, template values, 40-hex commit SHA, and landmark are exempt |

Test 1 counts by line: S-03 × 4 (the key-name rule S-04 also matches those lines and is named in
the same row), S-02 × 1, K-PII-01 × 1.

## How to run

1. Make a scratch directory outside this plugin and copy one fixture folder into it.
2. For a path-mode run, ask Claude Code from the scratch directory with the plugin loaded:

   ```text
   /release-guard:release-check --path .
   ```

   For a staged-mode run, initialise git in the scratch directory, stage the fixture files, and
   run `/release-guard:release-check --staged`.
3. Check the verdict in the reply and in `Release Guard Report.md`.
4. Confirm no raw fixture value appears in the report: every finding must show a mask such as
   `sk-****`, `******-*******`, or `010-****-****`.

## Rule-only checks

- `--rules secrets` on `should-hold/` should return PASS (no secret findings in that folder).
- `--rules korean-pii` on `should-block/fake-api-keys.txt` should return PASS (no Korean personal
  data in that file).
