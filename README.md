# Release Guard

**A local pre-release gate for Claude Code.** Before you commit, push, or publish, Release Guard
reviews the staged changes (or a folder you choose), looks for exposed credentials and Korean
personal data, masks every value it finds, writes `Release Guard Report.md`, and returns one
verdict: **PASS**, **HOLD**, or **BLOCK**.

Release Guard is a Markdown-only plugin bundle. It contains no scripts, hooks, MCP servers,
binaries, or telemetry. Every check runs inside your Claude Code session against local files
only — nothing is uploaded, stored remotely, or sent anywhere by the plugin.

## Install

Add the marketplace and install the plugin:

```text
claude plugin marketplace add lsszz210/release-guard
claude plugin install release-guard@human-api-lab
```

To load a local checkout for one session without installing:

```text
claude --plugin-dir ./release-guard-claude
```

Start a new session after installing, then run:

```text
/release-guard:release-check
```

You can also ask in plain language — "check what I'm about to commit for secrets and Korean
personal data" — and the skill triggers on its description.

## Usage

| Command | What it checks |
| --- | --- |
| `/release-guard:release-check` | Staged changes (`git diff --cached`). Falls back to working-tree changes when nothing is staged, and says so in the report. |
| `/release-guard:release-check --staged` | Staged changes only. |
| `/release-guard:release-check --path docs/` | Every text file under a folder. |
| `/release-guard:release-check --rules secrets` | Credentials and secret patterns only. |
| `/release-guard:release-check --rules korean-pii` | Korean personal data rules only. |

The plugin also ships a read-only subagent, `release-auditor`, for a second-pass review of a
named file or diff. It returns masked findings and a verdict recommendation without editing
anything.

## What it looks for

**Secrets and credentials**

- Private key blocks, provider API keys and tokens (OpenAI, Anthropic, Stripe live, AWS, GitHub,
  GitLab, Slack, Google, SendGrid, npm, PyPI, and others), JWTs, bearer tokens.
- Literal passwords and secrets assigned to credential-like names.
- Credentialed connection strings (database URLs with a user and password).
- Dotenv files, private key files, credential JSON, and registry auth files in the staged list.
- High-entropy strings with a secret-like name on the line.

**Korean personal data**

- 주민등록번호, 휴대폰 번호, 이메일 주소, 계좌번호, 사업자등록번호, 도로명·지번 주소, 카드번호.
- Each rule has a validator or an exemption so ordinary numbers, dates, example addresses, and
  role emails do not become noise: real birth date and century digit for resident numbers, Luhn
  for cards, the 10-digit checksum for business numbers, digit diversity for mobiles, keyword
  and unit checks for accounts and addresses.

## Verdicts

| Verdict | When | What to do |
| --- | --- | --- |
| **BLOCK** | Any Critical finding: private keys, provider keys, literal passwords, credentialed connection strings, a dotenv file with values, a resident registration number, a card number. | Do not commit, push, or publish. Revoke or rotate first, then remove the value, clean history if needed, and scan again. |
| **HOLD** | Any High or Medium finding, or an incomplete scan: account numbers, personal mobiles, personal emails, unknown high-entropy secrets, addresses with a unit, business numbers, unreadable or skipped files. | Confirm each item, remove what is not meant to be public, then re-run. |
| **PASS** | Only Low findings or none, with every target file examined. | Safe to continue. |

Every finding goes into `Release Guard Report.md` at the project root with the file, line, rule,
masked value, why it matters, and a fix. A failed report write or an unmasked value in the report
causes an immediate rewrite and re-check before any verdict is given.

## Masking and privacy

Values are never shown in full. The report and the chat reply use fixed masks — `sk-****`,
`******-*******`, `010-****-****`, `t***@***.***`, `***-****-****`, `****-****-****-****` — and
cite line numbers so you can fix the source. The plugin makes no network requests, has no
telemetry, and does not modify project files; the only file it writes is the report. See
[PRIVACY.md](PRIVACY.md).

## Repository layout

| Path | Purpose |
| --- | --- |
| `.claude-plugin/plugin.json` | Plugin manifest. |
| `.claude-plugin/marketplace.json` | Marketplace entry so the repository can be added directly. |
| `skills/release-guard/SKILL.md` | The gate workflow. |
| `skills/release-guard/references/korean-pii-rules.md` | Korean personal data rules, validators, exceptions, masks. |
| `skills/release-guard/references/secret-patterns.md` | Secret patterns, placeholder rules, rotation checklist. |
| `skills/release-guard/references/report-template.md` | Report layout. |
| `commands/release-check.md` | `/release-guard:release-check` command. |
| `agents/release-auditor.md` | Read-only second-pass auditor. |
| `tests/sample-fixtures/` | 100% fake synthetic fixtures used to test the gate. |
| `LICENSE`, `PRIVACY.md`, `CHANGELOG.md` | License, privacy statement, version notes. |

## Self-test fixtures

The files under `tests/sample-fixtures/` contain invented values only — short, hyphenated fake
key prefixes, a dummy resident number, a dummy mobile number, and a fictional street address.
They exist so the gate can be tested against known input and are labeled FAKE at the top of
each file. None of them can authenticate to any service. Do not treat them as real credentials
or as advice.

## Limitations

Pattern matching catches recognizable formats, not secrets without a shape. A clean report is a
useful pre-commit habit, not a full security audit. Claude Code itself processes file content
through your Anthropic account under Anthropic's terms; the plugin adds no network activity of
its own. If you find a real leak, revoke the credential first — cleaning the file does not undo
the exposure.

## 한국어 요약

**Release Guard**는 Claude Code에서 커밋·배포 전에 로컬 파일만 검사하는 마크다운 전용 플러그인입니다.
스테이징된 변경분이나 지정한 폴더에서 API 키·토큰·개인키·비밀번호·`.env`, 그리고 한국 개인정보
(주민등록번호, 휴대폰, 이메일, 계좌번호, 사업자등록번호, 주소, 카드번호)를 찾아 **모든 값을 마스킹**
(`sk-****`, `010-****-****`)한 `Release Guard Report.md`를 만들고 **PASS / HOLD / BLOCK** 중 하나로
판정합니다. 스크립트·훅·MCP 서버·네트워크 호출·텔레메트리가 전혀 없으며, 프로젝트 파일은 수정하지
않습니다. 사용법: `/release-guard:release-check`, `--path <폴더>`, `--rules secrets`,
`--rules korean-pii`, `--staged`. Critical 항목이 있으면 BLOCK(커밋·배포 중단, 키는 먼저 폐기·회전),
High/Medium이면 HOLD(확인 후 재검사), 문제가 없으면 PASS입니다.

## License

MIT © 2026 Sangseon Lee / Human API Lab. See [LICENSE](LICENSE).
