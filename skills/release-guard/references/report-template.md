# Release Guard Report

Fill this template and save it as `Release Guard Report.md` at the project root. Replace every
`<...>` placeholder. Never write a raw matched value: use the masked forms from `SKILL.md` §6.

```markdown
# Release Guard Report

- **Verdict:** <PASS | HOLD | BLOCK>
- **Checked at:** <YYYY-MM-DD HH:MM (timezone)>
- **Scope:** <staged changes | working-tree changes | path: <dir>>
- **Rules:** <all | secrets | korean-pii>
- **Project root:** <path>
- **Previous report:** <none | replaced>

## Summary

| Severity | Count |
| --- | --- |
| Critical | <n> |
| High | <n> |
| Medium | <n> |
| Low | <n> |
| Files scanned | <n> |
| Files not scanned | <n> |

**Verdict reason:** <one sentence tied to the counts and the rule in SKILL.md §5>

## Findings

| ID | Severity | File:Line | Rule | Masked value | Why it matters | Fix |
| --- | --- | --- | --- | --- | --- | --- |
| RG-001 | Critical | <path>:<line> | <rule id and name> | `<masked>` | <one line> | <one line> |
| RG-002 | High | <path>:<line> | <rule id and name> | `<masked>` | <one line> | <one line> |

<If there are no findings: "No findings.">

## Do this first

1. <For each Critical: revoke or rotate the credential, then remove the value.>
2. <Clean history if a Critical was committed or pushed, following the rotation checklist.>
3. <Confirm or remove High and Medium items, or mark them intended.>
4. <Re-run the check and attach the new report.>

## Re-check

Run the same command again after the fixes. The verdict changes only when a fresh scan shows the
Critical items are gone. A re-run without file changes is not evidence.

## Exemptions and notes

- <Count and rule names only, for example: 3 placeholder matches exempted (K-PII-03 role email,
  K-PII-02 dummy mobile). No values.>
- <Any synthetic marker notes.>

## Scan coverage

- **Files scanned:** <n>
- **Not scanned:** <path and reason: binary, oversized, excluded folder, unreadable, over the
  500-file cap>
- **Rules loaded:** <reference files read>
- **Limits:** Pattern heuristics can miss secrets that have no recognizable shape. This report is
  a local pre-commit gate, not a full security audit.

## Attestation

This scan ran locally on files readable from the project. No finding or file content was sent
to a network service by the plugin, and no project file was modified.
```
