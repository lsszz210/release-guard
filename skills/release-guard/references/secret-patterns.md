# Secret and credential patterns

Rules for credentials that leak through staged files, config, fixtures, logs, and docs. Match,
then validate: a provider prefix or a key-like name is the start of a finding, not the end.
Report file and line only, with a masked value (`sk-****`).

Severity drives the verdict (see `SKILL.md` §5). Critical blocks; High and Medium hold.

---

## S-01 Sensitive file names — Critical (with values), Medium (name only)

Check every path in scope. Matching file names:

- Dotenv files: `.env`, `.env.local`, `.env.production`, `.env.staging`, `.env.development`,
  `*.env` — any `.env*` **except** `.env.example`, `.env.sample`, `.env.template`, and
  `.env.dist`.
- Private keys and certificates with key material: `*.pem`, `*.key`, `*.p12`, `*.pfx`, `*.jks`,
  `*.keystore`, `id_rsa`, `id_dsa`, `id_ecdsa`, `id_ed25519` (the `.pub` partner is fine).
- Credential files: `credentials.json`, `service-account*.json`, `client_secret*.json`,
  `secrets.json`, `secrets.yaml`, `secrets.yml`, `*.secret`, `.netrc`, `.pgpass`, `.aws/credentials`.
- Registry auth: `.npmrc`, `.pypirc`, `.yarnrc` when they hold an auth token.
- Cloud keys: `application_default_credentials.json`, `*-service-account*.json`.

Severity: **Critical** when the file contains at least one value that is not a placeholder;
**Medium** when it exists in scope with placeholder values only (it still should not ship);
**Low** for an example or template file whose values are all placeholders.

For dotenv files, scan the content with S-02 through S-08 as well.

---

## S-02 Private key blocks — Critical

```
-----BEGIN [A-Z ]*PRIVATE KEY-----
```

Covers `RSA`, `EC`, `DSA`, `OPENSSH`, `PGP`, `ENCRYPTED`, and `PRIVATE KEY`. The body between
the BEGIN and END lines is the secret; never quote any of it.

A public certificate block (`-----BEGIN CERTIFICATE-----`) is not a key. Report it Low only.

**Mask** `-----BEGIN **** PRIVATE KEY-----`

---

## S-03 Provider API keys and tokens — Critical

Match these prefixes, then confirm the value is not a placeholder (see Cross-rule placeholders).
A short or altered value that still carries a live-format prefix is kept at its listed severity
with the note "short or altered; confirm it is not a live-format credential".

| Provider | Pattern | Notes |
| --- | --- | --- |
| OpenAI | `sk-(?:proj-\|svcacct-\|admin-)?[A-Za-z0-9_-]{16,}` | generic `sk-` also matches Anthropic |
| Anthropic | `sk-ant-(?:api\d+-)?[A-Za-z0-9_-]{16,}` | |
| Stripe live | `(?:sk\|rk)_live_[A-Za-z0-9_-]{8,}` | test keys `sk_test_…` are Low |
| AWS access key ID | `(?:AKIA\|ASIA\|AGPA\|AIDA\|AROA\|AIPA\|ANPA\|ANVA)[0-9A-Z]{16}` | pair with S-05 check for secret access key |
| GitHub | `gh[pousr]_[A-Za-z0-9]{20,}`, `github_pat_[A-Za-z0-9_]{20,}` | short `ghp_` with 8+ chars: High |
| GitLab | `glpat-[A-Za-z0-9_-]{16,}` | |
| Slack | `xox[baprs]-[A-Za-z0-9-]{8,}` | bot, app, user, refresh tokens |
| Slack webhook | path `services/T[A-Z0-9]{6,}/B[A-Z0-9]{6,}/` on a Slack hooks host | Critical |
| Google API key | `AIza[0-9A-Za-z_-]{20,}` | |
| Google OAuth secret | `GOCSPX-[A-Za-z0-9_-]{12,}` | |
| SendGrid | `SG\.[A-Za-z0-9_-]{16,}\.[A-Za-z0-9_-]{16,}` | |
| npm token | `npm_[A-Za-z0-9]{30,}` | |
| PyPI token | `pypi-AgEIcHlwaS5vcmc[A-Za-z0-9_-]+` | |
| Telegram bot | `\d{8,10}:[A-Za-z0-9_-]{30,}` | |
| DigitalOcean | `dop_v1_[a-f0-9]{32,}` | |
| Heroku | `heroku_[a-f0-9-]{32,}` | |
| Databricks | `dapi[a-f0-9]{32}` | |
| JWT | `eyJ[A-Za-z0-9_-]{10,}\.eyJ[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}` | High; could be a public token, confirm |

**Mask** Keep the prefix, replace the rest with `****`: `sk-****`, `ghp_****`, `xoxb-****`.

---

## S-04 Passwords and secrets assigned to a name — Critical

A key-like name on the left and a literal value on the right, in dotenv, JSON, YAML, TOML, INI, or
source code:

```
(?i)(?:password|passwd|pwd|pass|secret|token|api[_-]?key|apikey|access[_-]?key|secret[_-]?key|client[_-]?secret|private[_-]?key|auth|credential)s?\s*["']?\s*[:=]\s*["']?[^\s"'`,;<>{}()\[\]]{6,}
```

**Validate**

- Ignore when the value is a reference or an empty placeholder: `os.environ[...]`, `getenv(...)`,
  `process.env.*`, `import.meta.env.*`, `System.getenv(...)`, `${...}`, `{{...}}`, `<...>`,
  `null`, `none`, `false`, `true`, `undefined`, `empty`, `changeme`, `xxxx`, `***`.
- Ignore a bare type or variable name with no literal, for example `password: str` or
  `api_key: $API_KEY` — those are Low at most.
- A short literal of 6–11 characters is still Critical when the name is a real credential name
  and the value is not a reference. (Common hotel Wi-Fi or example strings that match a
  placeholder word are Low.)
- In source files, skip a match that is clearly a UI label (`"Password"`, `"비밀번호"`) — those
  are Low.

**Mask** `password: ****`

Also flag the pair `access key id` + `secret access key` (S-03 AWS pattern plus an assignment to
`secret_access_key` / `aws_secret_access_key`); the pair is Critical.

---

## S-05 Credentialed connection strings — Critical

```
(?:postgres(?:ql)?|mysql|mariadb|mongodb(?:\+srv)?|redis|rediss|amqp|amqps|mssql|sqlserver)://[^\s/@:]+:[^\s/@]+@
```

Also flag database URLs in dotenv or config with an inline password: `DATABASE_URL=...://user:pass@host`.

A connection string with no password (`postgres://localhost/db`, `redis://:6379`) is Low.

**Mask** `postgres://user:****@****`

---

## S-06 Authorization headers and bearer tokens — High

```
(?i)authorization\s*:\s*["']?bearer\s+[A-Za-z0-9._~+/-]{16,}=*
```

Also `Basic <base64>` with 16+ characters. A placeholder such as `Bearer <token>` or `Bearer $TOKEN`
is Low.

**Mask** `Authorization: Bearer ****`

---

## S-07 High-entropy strings without a known prefix — High (with a secret name) or Medium

Candidates:

```
["']?[A-Za-z0-9+/_=-]{24,}["']?
```

Estimate entropy over the candidate: flag when the Shannon entropy is at least 4.0 bits per
character and the string mixes at least three of: lowercase, uppercase, digits, symbols.

**Exclusions**

- Pure hexadecimal of length 32, 40, 64, or 128 (MD5, SHA-1, SHA-256, git commit SHAs) when no
  secret-like key name is on the line → not a finding.
- UUIDs (`8-4-4-4-12`) → not a finding.
- Base64 image data (`data:image/...`), font or asset hashes in lockfiles → Low.
- Semver, timestamps, ISO dates, URLs without user information, Korean prose with digits → not a
  finding.
- Long identifiers in source code (camelCase names, import paths) → Low.

**Severity** High when the line has a secret-like key name (S-04 list). Medium when it is a bare
high-entropy token with no context. Low when it matches an exclusion.

**Mask** first character or prefix + `****`.

---

## S-08 Environment and config hygiene — Medium

- A `.env` file in scope whose name is not an example template → Medium even if every value is a
  placeholder; Critical when a value looks real (S-04).
- A config or source file with a hard-coded fallback secret, for example a fallback after `??`,
  `||`, or `or` where the fallback is a literal → same severity as S-04.
- A `.gitignore` that does not list `.env` when dotenv files exist in the project → Low note in
  the report (not a finding on its own).

---

## Cross-rule placeholders

Low, does not drive the verdict, still listed in Exemptions:

- Values that are references or templates: `${...}`, `{{...}}`, `<...>`, `%ENV%`, `$VAR`.
- Values containing the whole word `YOUR_`, `xxxx`, `changeme`, `replace_me`, `placeholder`,
  `dummy`, `example`, `sample`.
- Provider test-mode keys: `sk_test_…` (Stripe test), `pk_test_…` (publishable key).
- A file marked as an example (`*.example`, `*.sample`, `*.template`, `*.dist`) whose values are
  all placeholders.

If a value carries FAKE or TEST inside itself (not in a file name), keep the pattern severity and
add the note "synthetic marker; confirm it is not a live-format credential". Do not drop it.

---

## Rotation checklist (for the report when a Critical is found)

Order matters: **revoke first, clean later**.

1. **Revoke.** In the provider console, deactivate or roll the exposed key, token, or password.
   If a key pair is involved, remove the access key and disable the user's old credentials.
2. **Issue a new one** with the least scope and a short expiry; store it in the secret manager, CI
   secret store, or local vault — never in a tracked file.
3. **Update the places that read it** (`.env` on servers, CI variables, hosting dashboard) and
   deploy; confirm the app uses the new value.
4. **Verify the old one is dead** by calling the provider with the old value and expecting an
   authentication error.
5. **Clean history** with the team's approved history rewrite (for example `git filter-repo` or
   BFG), force-push the affected branches, and ask the host to purge cached views and forks. If
   the history rewrite is not possible, rotation is the only reliable fix.
6. **Check for misuse**: provider usage logs, billing spikes, audit logs, new sessions or keys
   created since the exposure.
7. **Prevent repeats**: add `.env` and key files to `.gitignore`, keep `.env.example` with
   placeholders only, add this gate to the pre-commit routine, and consider enabling the host's
   own secret scanning.
8. **Re-scan** with Release Guard after the changes and attach the new report.
