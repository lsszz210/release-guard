---
description: Run the Release Guard local pre-release gate on staged files, a folder, or one rule set.
argument-hint: "[--path <dir>] [--rules all|secrets|korean-pii] [--staged]"
allowed-tools: Read, Grep, Glob, LS, Bash(git diff:*), Bash(git status:*), Bash(git ls-files:*), Bash(git show:*), Bash(git rev-parse:*), Write
---

# /release-check

Run the release-guard gate now with these arguments: `$ARGUMENTS`

1. Load the release-guard skill instructions. They live in this plugin at
   `skills/release-guard/SKILL.md`; read that file first if the skill is not already in context,
   then read only the reference files it names for the selected rule set.
2. Apply the flags exactly as given:
   - `--path <dir>` — scan every text file under that folder instead of staged changes.
   - `--rules secrets` — secrets and credentials only.
   - `--rules korean-pii` — Korean personal data only.
   - `--rules all` or no rules flag — both rule sets.
   - `--staged` or no scope flag — scan staged changes; fall back to working-tree changes only
     when nothing is staged, and say so in the report.
3. Follow the skill workflow end to end: collect the scope, scan, validate candidates, classify
   severity, write `Release Guard Report.md` at the project root, verify that the report holds no
   unmasked value, and make the verdict match the findings.
4. Reply with the verdict, the counts, the report path, and at most three actions. Never echo a
   raw matched value. Do not edit project files. Do not use the network.
