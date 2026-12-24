# Korean personal data rules

Patterns for personal and business identifiers that commonly leak from Korean projects: 실명
documents, contact pages, receipts, `.env` files, seed data, and test fixtures. Every rule has a
pattern, a validator that must pass, exceptions that keep false positives down, and a mask.

All patterns use ASCII digits unless stated. Apply them line by line and keep the line number.
A candidate that fails its validator is not a finding; count it under Exemptions with the rule
name only, never the value.

Severity drives the verdict (see `SKILL.md` §5): Critical and High and Medium all stop a clean
PASS; only Critical blocks.

---

## K-PII-01 주민등록번호 (resident registration number) — Critical

**Pattern**

```
(?<![\d-])\d{6}[-–]\s?[1-8]\d{6}(?![\d-])
```

**Validator** (all must hold)

1. The first six digits are a real calendar date: `YYMMDD`.
2. The seventh digit (century and gender code) maps to a century: `1,5,9 → 1900s`; `2,6,0 → 1900s`;
   `3,7 → 2000s`; `4,8 → 2000s`; `9,0` are 1800s and fail the date range. The resulting date must
   fall between 1900-01-01 and today.
3. The last seven digits are not all the same digit.
4. Do not use the old checksum. Numbers issued since October 2020 have no check digit, so a
   checksum failure is not a rejection.

**False-positive exceptions**

- A 6-7 digit string whose first six digits are not a real date (for example `991332-1234567`).
- Any match that is actually a phone number (`010-...`), a date with a suffix, or part of a longer
  hyphenated number.
- Numbers written without a hyphen (13 digits) are ambiguous with account numbers. Report only
  when the line has a keyword such as `주민`, `주민등록`, `RRN`, `생년월일`, `resident`; otherwise
  treat as unclassified long number (Low).

**Mask** `******-*******`

---

## K-PII-02 휴대폰 번호 (mobile number) — High

**Pattern**

```
(?<![\d-])(?:\+82[-\s]?10|010)[-\s]?\d{4}[-\s]?\d{4}(?![\d-])
```

**Validator**

1. The last eight digits contain at least three distinct digits.
2. The last eight digits are not a repeated sequence: `00000000`, `11111111`, `12345678`,
   `87654321`, or two pairs such as `11112222` (two distinct digits only).

**False-positive exceptions**

- The dummy `010-0000-0000` and the sequential `010-1234-5678`.
- A number used as an example for a business (고객센터) is still a phone number; mark Low when the
  same line names a company switchboard, and keep High for a personal mobile.

**Mask** `010-****-****`

---

## K-PII-03 이메일 주소 (email address) — Medium personal, Low role

**Pattern**

```
(?<![\w.+/:-])[A-Za-z0-9][A-Za-z0-9._%+-]*@[A-Za-z0-9-]+(?:\.[A-Za-z0-9-]+)*\.[A-Za-z]{2,}(?![\w-])
```

**Validator and exemptions** (any one exempts the match)

- Local part is a role, not a person: `noreply`, `no-reply`, `git`, `user`, `username`, `you`,
  `your`, `name`, `me`, `someone`, `example`, `test`, `foo`, `bar`, `support`, `info`, `security`,
  `hello`, `contact`, `admin`, `your-email`, `youremail` → Low.
- Host is a reserved example domain: `example.com`, `example.org`, `example.net`, `*.example`,
  `*.test`, `*.invalid`, `localhost` → Low.
- Host is a code hosting or mail no-reply domain: `users.noreply.github.com`,
  `noreply.github.com` → Low.
- Host ends with a file extension: `.png`, `.jpg`, `.jpeg`, `.gif`, `.svg`, `.webp`, `.js`, `.ts`,
  `.css`, `.json`, `.py` → not an email.
- Placeholder local part in angle brackets or braces → Low.

**Severity** A personal-looking address (a name or handle at a real-looking domain) is Medium.
Role addresses and examples are Low.

**Mask** `t***@***.***` (keep the first character only of the local part; mask the domain)

---

## K-PII-04 계좌번호 (bank account number) — High

**Pattern** Candidate: 2 to 6 digits, then one to four groups of 2 to 6 digits separated by a
hyphen or space.

```
(?<![\d-])\d{2,6}(?:[-\s]\d{2,6}){1,4}(?![\d-])
```

**Validator**

1. Total digit count is 10 to 16.
2. The same or an adjacent line (within two lines) has an account or bank keyword: `계좌`, `입금`,
   `송금`, `은행`, `뱅크`, `농협`, `국민`, `신한`, `우리`, `하나`, `기업`, `카카오뱅크`,
   `토스뱅크`, `케이뱅크`, `NH`, `KB`, `IBK`, `account`, `acct`, `bank`.
3. The digits are not a mobile number, card number, resident number, business registration
   number, or date handled by another rule; those rules take precedence.
4. Not all digits are the same, and not a dummy such as `000-0000-0000`.

**False-positive exceptions**

- A date, an order number, or a phone number on a line without a bank keyword.
- An account number already flagged as a business registration number (valid BRN checksum on a
  line with `사업자`).

**Mask** `***-****-****`

---

## K-PII-05 사업자등록번호 (business registration number) — Medium

**Pattern**

```
(?<![\d-])\d{3}-\d{2}-\d{5}(?![\d-])
```

Also consider ten unhyphenated digits only when the line has `사업자` or `사업자등록`.

**Validator** (checksum must pass)

1. Take the ten digits `d[0]` to `d[9]`, ignoring hyphens. All zeros and all-equal digits fail.
2. Weights `1, 3, 7, 1, 3, 7, 1, 3, 5` on `d[0]` to `d[8]`; sum them.
3. Add the integer quotient `floor(d[8] * 5 / 10)`.
4. Check digit is `(10 - sum % 10) % 10`; it must equal `d[9]`.

A checksum pass means the format is possible, not that the business exists. A failing checksum
is not a business number; drop it or report it as an unclassified number (Low).

**Severity** Medium. Business numbers are often published on purpose (footers, invoices); the
report asks the user to confirm it is intended before publishing.

**Mask** `***-**-*****`

---

## K-PII-06 주소 (Korean address) — High with unit, Medium without

**Road-name shape**

```
[가-힣0-9]+(?:대로|로|길)\s?\d+(?:-\d+)?
```

**Lot-number shape**

```
[가-힣]+(?:동|읍|면)(?:\s?[가-힣]+(?:리|가))?\s?\d+(?:-\d+)?(?:번지)?
```

**Validator**

1. The candidate is on a line with an address keyword (`주소`, `소재지`, `거주지`, `사업장`,
   `배송지`, `우편번호`, `도로명`, `address`, `addr`) **or** the match or the next 40 characters
   contain a unit marker: `동`, `호`, `층`, `번지`, `아파트`, `빌라`, `오피스텔`, `호수`.
2. A road-name match needs a building number. A lot-number match needs a number or `번지`.

**Severity**

- **High** when a unit marker follows (동/호/층/아파트/빌라/오피스텔), which usually identifies a
  residence.
- **Medium** when only the street or lot and building number are present alongside an address
  keyword.

**False-positive exceptions**

- A road name in ordinary prose with no number, or a number with no address keyword or unit.
- A public landmark with no unit (for example a city hall or a station) → Low, note as public.
- Service or documentation examples that use an obvious placeholder street name (`테스트로`,
  `예시로`, `샘플길`) → Low.

**Mask** Keep the city and district only, then `***`: `서울특별시 강남구 ***` (or the first
administrative division visible).

---

## K-PII-07 카드번호 (payment card number) — Critical

**Pattern**

```
(?<![\w-])(?:[2-6]\d{3}([ -]?)\d{4}\1\d{4}\1\d{4}|3[47]\d{2}[ -]?\d{6}[ -]?\d{5})(?![\w-])
```

**Validator**

1. Luhn check passes.
2. At least four distinct digits.
3. Not one of the published test numbers: `4242424242424242`, `4111111111111111`,
   `4000056655665556`, `5555555555554444`, `5105105105105100`, `2223003122003222`,
   `378282246310005`, `371449635398431`, `6011111111111117`, `4012888888881881`,
   `3530111333300000`, `3566002020360505`. These are Low.

**Mask** `****-****-****-****`

---

## Cross-rule exclusions

A value is Low and does not drive the verdict when it is clearly a placeholder or example:

- Wrapped in angle brackets, braces, or a template variable: `<...>`, `{{...}}`, `${...}`.
- Contains `YOUR_`, `xxxx`, `changeme`, `replace_me`, `placeholder`, `dummy`, `example`, or
  `sample` as the whole value.
- Obvious dummy digits: all zeros, one repeated digit, or the published dummy values named
  above.

If a file header or file name says FAKE or TEST, do not exempt the value: keep the pattern
severity and add the note "synthetic marker; confirm it is not a live-format value". Test
fixtures are still published with the repository, so the user has to confirm them.

When two rules match the same span, report the higher severity once and name both rules.
