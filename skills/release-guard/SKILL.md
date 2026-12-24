---
name: release-guard
description: Local pre-release exposure gate. Scans staged git changes or a chosen folder for API keys, tokens, private keys, .env values, high-entropy secrets, and Korean personal data (resident registration number, mobile number, email, bank account, business registration number, address, card number). Writes a masked Release Guard Report.md with a PASS, HOLD, or BLOCK verdict. Use before commits, pushes, publishing, or sharing files. Reads local files only and never sends data anywhere.
argument-hint: "[--path <dir>] [--rules all|secrets|korean-pii] [--staged]"
allowed-tools: Read, Grep, Glob, LS, Bash(git diff:*), Bash(git status:*), Bash(git ls-files:*), Bash(git show:*), Bash(git rev-parse:*), Write
---

# Release Guard

A local pre-release gate for Claude Code. Find exposed credentials and Korean personal data
before they leave the machine, mask every value, write a report, and return one verdict:
**PASS**, **HOLD**, or **BLOCK**.

## Hard rules

- **Local only.** Read local files only. Do not use network tools, fetch or open URLs, or send
  a finding anywhere. Never install anything.
- **Never reveal a value.** Do not print, quote, or write a full matched value in the chat reply,
  the report, a file name, or a command you paste. Mask it as described in §6.
- **Do not change the project.** Do not edit, stage, commit, stash, delete, or rewrite any
  project file. The only file you write is the report. Git commands that change state are off
  limits; `status`, `diff`, `ls-files`, `show`, and `rev-parse` are read-only and allowed.
- **Evidence only.** A regex hit is a candidate until its validator passes. Say which check
  passed or failed for each finding.
- **Honest coverage.** If a file cannot be read, is binary, is too large, or a rule set is
  missing, record it under Scan coverage. Never claim PASS over files you did not examine.
- **Re-check on failure.** If the report cannot be written or contains an unmasked value, or if
  the user changes files after a finding, run the scan again before giving a verdict.

## 1. Parse arguments

| Flag | Meaning | Default |
| --- | --- | --- |
| `--staged` | Scan staged git changes (`git diff --cached`). | Scope when no other flag is given |
| `--path <dir>` | Scan every text file under `<dir>` (staged ignores this). | Off |
| `--rules all` | Both rule sets. | Default |
| `--rules secrets` | Secrets and credentials only. | Off |
| `--rules korean-pii` | Korean personal data only. | Off |

If a flag is malformed or an unknown flag appears, stop, show the usage line, and do not write a
report. If `--path` points outside the current project or does not exist, stop and say so.

## 2. Determine scope and file list

**Staged mode** (default or `--staged`):

1. Confirm a git repository with `git rev-parse --show-toplevel`. If this fails, stop and ask
   for `--path <dir>`; do not write a report.
2. List targets with `git diff --cached --name-only --diff-filter=ACMR`.
3. If that list is empty, check `git status --porcelain`. When unstaged or untracked changes
   exist, scan those files and state in the report: "Nothing staged; scanned working-tree
   changes instead." If the tree is clean, write the report with an empty scope and verdict
   **PASS — nothing in scope**.
4. If `git diff --name-only` reports files whose working copy differs from the staged copy,
   scan both: the file on disk and the staged blob via `git show :<path>`.

**Path mode** (`--path <dir>`):

- Inside a git repository, list files with `git ls-files --cached --others --exclude-standard -- <dir>`
  so `.gitignore` is respected. Outside git, walk the folder with Glob and LS.
- Never follow symlinks out of the folder.

**Exclusions** (record every skipped file and the reason): the report itself (`Release Guard
Report.md`), `.git/`, `node_modules/`, `vendor/`, `dist/`, `build/`, minified bundles (`*.min.js`,
`*.map`), lockfiles, images, fonts, audio, video, archives, and files over 256 KiB. Cap a single
run at 500 files; above that, scan the first 500, list the rest as not scanned, and hold the
verdict (§5).

## 3. Load the rule references

Read the files next to this skill:

- Korean personal data: `references/korean-pii-rules.md`
- Secrets and credentials: `references/secret-patterns.md`
- Report layout: `references/report-template.md`

Load only the rule sets selected in §1, plus the report template. If a required reference is
missing or unreadable, say which one, stop the affected checks, and treat the verdict as HOLD
(never PASS). Do not reconstruct the missing rules from memory.

## 4. Scan

1. **File names first.** Check every target path against the file-name rules in
   `secret-patterns.md` (dotenv files, private keys, credential JSON, cloud config). A matching
   file name is a finding even when no value matched inside.
2. **Content.** For small scopes (under 40 files) read each file. For larger scopes, Grep every
   pattern from the loaded references across the target files with 1–2 lines of context, then
   read the surrounding block for each hit. Search the full file even if only a diff was staged.
3. **Validate every candidate.** Apply the validator and the exception list from the references:
   - Resident number: real birth date and valid century digit.
   - Card number: Luhn check and at least four distinct digits.
   - Business registration number: the 10-digit checksum.
   - Mobile number: digit diversity and dummy values.
   - Email: role, reserved-domain, and file-extension exemptions.
   - Account number: needs a bank or account keyword on the same or an adjacent line.
   - Address: needs a road-name or lot-number shape plus an address keyword or unit (동/호/층).
   - Secrets: assignment context, provider prefix, charset and length, and entropy for unknown
     token-like strings.
4. **Classify placeholders.** A value that is only a placeholder is Low, not a finding that
   drives the verdict. Placeholder shapes: `<...>`, `{{...}}`, `${...}`, `YOUR_`, `xxxx`,
   `changeme`, `replace`, `placeholder`, `dummy`, `example`, `sample`, or an obvious test-mode
   key (`sk_test_`). A value marked FAKE or TEST inside the value itself keeps its pattern
   severity and gets the note "synthetic marker; confirm it is not a live-format credential" —
   never drop it silently because a file name says test.
5. **Deduplicate.** When two rules hit the same value or assignment (for example a provider
   prefix and a credential key name on one line), report one finding at the higher severity and
   name both rules in the same row. Keep one row per distinct value.

## 5. Severity and verdict

Classify with the tables in the two rule references. The summary:

| Severity | Rule types | Effect |
| --- | --- | --- |
| **Critical** | Private keys, provider API keys and tokens, literal passwords or secrets, credentialed connection strings, committed dotenv files with values, resident registration numbers, card numbers | BLOCK |
| **High** | Bank account numbers, personal mobile numbers, unknown high-entropy secrets, JWTs, addresses with a unit | HOLD |
| **Medium** | Personal email addresses, business registration numbers, street-level addresses with an address keyword, suspicious credential file names without values | HOLD |
| **Low** | Placeholders, test-mode keys, role emails, hygiene notes | None |

**Verdict**

- **BLOCK** — one or more Critical findings. State: do not commit, push, or publish until they are
  resolved.
- **HOLD** — no Critical, but one or more High or Medium findings, or the scan is incomplete (a
  required reference missing, files skipped over the cap, unreadable targets).
- **PASS** — only Low findings or none, and every targeted file was examined or skipped for a
  benign reason (binary, oversized, excluded folder).

A verdict is never upgraded without a fresh scan. After fixes, re-run the whole workflow.

## 6. Masking (strict)

Mask every matched value in the chat reply and in the report. Show only the minimum that
identifies the kind of value:

| Kind | Masked form |
| --- | --- |
| API key, token, secret | Recognized prefix + `****` (for example `sk-****`, `ghp_****`, `AKIA****`) |
| Private key block | `-----BEGIN **** PRIVATE KEY-----` (no body) |
| Password | `****` |
| Resident registration number | `******-*******` |
| Mobile number | `010-****-****` |
| Email address | `t***@***.***` (first character only) |
| Bank account | `***-****-****` |
| Card number | `****-****-****-****` |
| Business registration number | `***-**-*****` |
| Address | City and district only, then `***` |

If a tool result contains an unmasked value, do not repeat it. When reporting a finding, cite the
file and line number and the masked form only.

## 7. Write and verify the report

Write `Release Guard Report.md` at the project root (`git rev-parse --show-toplevel`, or the
working directory outside git) using `references/report-template.md`. Overwrite a previous
report and note that it was replaced. Then verify:

1. Read the written report back.
2. Confirm no line contains a raw matched value. For each finding, compare its masked form with
   the report; if any raw value appears, rewrite the report immediately and do not give a
   verdict until the rewritten file passes this check.
3. Confirm the verdict matches the severity counts (BLOCK with zero Critical, PASS with a High or
   with unscanned files, and so on are errors). Fix and rewrite on mismatch.

If the report still cannot be written cleanly, tell the user the path failed and give the
verdict and findings in the chat reply instead, with the failure recorded.

## 8. Chat reply

Keep it short and never include a raw value:

1. Verdict and counts (Critical / High / Medium / Low).
2. Report path.
3. Top actions, three at most. For any Critical: rotate or revoke first, then remove the value
   and clean history, then re-check.
4. For HOLD: list the exact files and lines the user should confirm.
5. Offer to prepare fixes (for example, replacing a literal with an environment lookup) and wait
   for the user's approval before editing any project file.
