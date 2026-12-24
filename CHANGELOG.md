# Changelog

## 1.0.0 — 2026-12-24

- First release.
- `release-guard` skill: local pre-release gate for staged changes or a folder, with masked
  reporting and PASS / HOLD / BLOCK verdicts.
- `/release-guard:release-check` command with `--path`, `--rules`, and `--staged`.
- `release-auditor` read-only subagent.
- Korean personal data rules (resident number, mobile, email, account, business registration
  number, address, card) with validators and exceptions.
- Secret rules (private keys, provider keys, passwords, connection strings, dotenv files,
  high-entropy tokens) and a rotation checklist.
- Fake synthetic self-test fixtures and expected results.
