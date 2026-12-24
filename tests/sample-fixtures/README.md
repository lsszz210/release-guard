# Synthetic self-test fixtures

Everything in this folder is **fake**. The keys, tokens, numbers, emails, and addresses were
invented to test Release Guard and cannot authenticate to any service or identify any person.
Each file starts with a FAKE SYNTHETIC FIXTURE header.

Fixtures are split by the verdict the gate should return:

| Folder | Contains | Expected verdict |
| --- | --- | --- |
| `should-block/` | Fake provider keys, a fake private key block, a fake resident registration number | **BLOCK** |
| `should-hold/` | Fake mobile number, personal-looking email, bank account, business registration number, and an address with a unit | **HOLD** |
| `should-pass/` | Placeholders, a reserved example email, a dummy mobile, a commit hash, and a public landmark | **PASS** |

Do not copy these values into real configuration, and do not replace them with live credentials.
The short, hyphenated, or zero-padded shapes are intentional so that GitHub secret scanning and
push protection do not mistake this repository for a real leak.
