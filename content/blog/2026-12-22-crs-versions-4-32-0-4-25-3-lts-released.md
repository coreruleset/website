---
title: 'CRS versions 4.32.0 and 4.25.3 LTS released'
date: '2026-12-22'
author: fzipi
categories:
    - Blog
tags:
    - CRS-News
    - Release
---

The OWASP CRS team is pleased to announce two coordinated releases today: **v4.32.0** (main branch) and **v4.25.3** (v4 LTS). Together they fix eleven security vulnerabilities, published today as GitHub security advisories. One of them is rated critical. Users on either supported v4 line are strongly encouraged to update.

For downloads and installation instructions, please refer to the [Installation](https://coreruleset.org/docs/deployment/install/) page.

## Security fixes

Nine advisories affect both release lines. GHSA-xx7v-85hc-25x7 affects only v4.26.0 and later, so it is fixed in v4.32.0 only. GHSA-2f4p-gfgj-6xh8 affects only the LTS line, so it is fixed in v4.25.3 only. CVE identifiers have been requested and will be added to the advisories once assigned; assignment currently takes around 12 weeks.

### Detection bypass across collection variables in the SQL injection rules ([GHSA-xgw6-x86j-693f](https://github.com/coreruleset/coreruleset/security/advisories/GHSA-xgw6-x86j-693f))

**Severity:** CRITICAL — CVSS 3.1 score 9.3 (`AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:L/A:N`)  
**CWE:** CWE-693 — Protection Mechanism Failure

#### Impact

Rules 942130 and 942131 detect SQL tautologies such as `1=1` or `'a'<>'b'`. They capture the two operands of a comparison and then compare them in a chained rule. With a collection like `ARGS`, the chained rule only saw the pair captured from the **last** matching argument. A tautology in one argument was therefore hidden by any later argument that also contains a comparison: `?a=1' or 1=1--&b=a=b` was not detected. Rule 942521 had the same problem with the `and`/`or` words it captures.

#### Fix

Rules 942130 and 942131 now store every captured pair, and two new rules check all of them: **942133** (equality) and **942134** (inequality). Rule 942521 now checks the words captured in every variable. Rule 942522 matches the operator in any case.

#### Workaround

None at the rule level. Please update.

Credit goes to [@mamba666uyee](https://github.com/mamba666uyee) for reporting this issue and to [@airween](https://github.com/airween) for the fix.

### File upload extension bypass with a trailing backslash or colon ([GHSA-pp34-c549-grgj](https://github.com/coreruleset/coreruleset/security/advisories/GHSA-pp34-c549-grgj))

**Severity:** MEDIUM — CVSS 3.1 score 6.8 (`AV:N/AC:H/PR:N/UI:N/S:C/C:N/I:H/A:N`)  
**CWE:** CWE-434 — Unrestricted Upload of File with Dangerous Type; CWE-693 — Protection Mechanism Failure

#### Impact

Rules 933110 (PHP) and 944140 (Java) block uploads of script files by extension, and rule 933220 does the same for PHP session files. A trailing backslash (`shell.php\`) or a colon followed by anything, as in the Windows alternate data stream form `shell.php::$DATA`, got past all three, both in multipart file names and in the `X-Filename` headers.

#### Fix

The trailing anchor of all three rules now also accepts backslashes and a colon followed by anything.

#### Workaround

Validate file names in the application (reject `\` and `:`), and store uploads outside the webroot under random names. The advisory also contains a custom rule with the fixed regex.

This issue was found by the CRS team while fixing an earlier upload report, and fixed by [@fzipi](https://github.com/fzipi).

### Match-limit and slow-regex issues

Eight advisories share one cause: a regular expression that can read the same characters in many ways. Depending on the pattern, a crafted argument either makes PCRE2 give up at `SecPcreMatchLimit`, so the rule doesn't run and the attack goes undetected, or keeps the WAF worker busy for seconds while staying under the limit.

| Advisory | Rules | Effect | CVSS 3.1 |
|---|---|---|---|
| [GHSA-96g6-4x2c-2fhw](https://github.com/coreruleset/coreruleset/security/advisories/GHSA-96g6-4x2c-2fhw) | 941160 | A long run of `"` takes quadratic time (about 7 seconds of CPU for a 128 KB body) without reaching the match limit | 7.5 HIGH |
| [GHSA-4j35-h5q6-mfc4](https://github.com/coreruleset/coreruleset/security/advisories/GHSA-4j35-h5q6-mfc4) | 942330, 942360–942362 | Whitespace, line-break or quote padding exceeds the match limit on ModSecurity v2 and takes seconds on libmodsecurity3 | 6.5 MEDIUM |
| [GHSA-c45g-2f24-mj29](https://github.com/coreruleset/coreruleset/security/advisories/GHSA-c45g-2f24-mj29) | 941160 | `<` followed by a run of `:` exceeds the match limit | 5.3 MEDIUM |
| [GHSA-xf3w-pvhr-9rj8](https://github.com/coreruleset/coreruleset/security/advisories/GHSA-xf3w-pvhr-9rj8) | 932125, 932220, 932230–932232, 932235, 932236, 932238, 932239, 932250, 932260, 932340, 932350, 932370, 932371, 932380 | Runs of quotes, whitespace or `(` in the Unix and Windows command prefixes exceed the match limit | 5.3 MEDIUM |
| [GHSA-gcqw-prm8-pp9m](https://github.com/coreruleset/coreruleset/security/advisories/GHSA-gcqw-prm8-pp9m) | 941310 | A long run of `<` takes quadratic time | 5.3 MEDIUM |
| [GHSA-r5qm-vwh2-5phm](https://github.com/coreruleset/coreruleset/security/advisories/GHSA-r5qm-vwh2-5phm) | 942190 | The time needed to reach the match limit grows with the limit | 5.3 MEDIUM |
| [GHSA-grgx-h7f3-45qr](https://github.com/coreruleset/coreruleset/security/advisories/GHSA-grgx-h7f3-45qr) | 933210 | Text after a PHP variable function call exceeds the match limit | 5.3 MEDIUM |
| [GHSA-xx7v-85hc-25x7](https://github.com/coreruleset/coreruleset/security/advisories/GHSA-xx7v-85hc-25x7) | 934200 | A padded template tag before an SSTI payload exceeds the match limit (v4.26.0 and later) | 5.3 MEDIUM |

All eight are CWE-1333 — Inefficient Regular Expression Complexity. They affect ModSecurity v2 and libmodsecurity3. Coraza uses Go's regular expression engine, which runs in linear time and has no match limit, so the match-limit bypasses don't apply to it. Only GHSA-c45g-2f24-mj29 was tested on Coraza (not affected); the CPU cost of the other patterns on Coraza was not measured.

#### Fix

Each rule now reads every run of characters in only one way, or stops a scan at the next place a match could start. Most fixes keep exactly what the rule matches. The fixes for GHSA-xf3w-pvhr-9rj8, GHSA-c45g-2f24-mj29, GHSA-gcqw-prm8-pp9m and GHSA-r5qm-vwh2-5phm change detection at the edges; the advisories and `CHANGES.md` list each change.

On v4.32.0, part of rule 942190 moves to a new rule, **942570** (`exec … xp_cmdshell` and `select … user(`). The LTS line keeps a single rule 942190, because a point release does not add rule IDs for this.

#### Workaround

ModSecurity sets `TX:MSC_PCRE_LIMITS_EXCEEDED` when a regular expression exceeds the match limit, but CRS doesn't check it. A rule that runs after CRS, for example in a plugin's `*-after.conf` file, blocks every request where that happens. This covers the match-limit bypasses above, though not the slow-but-under-the-limit cases:

```apache
SecRule TX:MSC_PCRE_LIMITS_EXCEEDED "!@streq 0" \
    "id:9999005,phase:2,t:none,log,deny,status:403,msg:'PCRE match limit exceeded: %{MATCHED_VAR_NAME}'"
```

Credit goes to:

- [@t3lesph0re](https://github.com/t3lesph0re) for reporting GHSA-96g6-4x2c-2fhw
- [@zeeemughal](https://github.com/zeeemughal) for reporting GHSA-xf3w-pvhr-9rj8 and GHSA-r5qm-vwh2-5phm, and, with [@mrpremt](https://github.com/mrpremt), GHSA-c45g-2f24-mj29
- Md. Tawfiqul Bari for reporting GHSA-4j35-h5q6-mfc4 and proposing the fix
- [@theseion](https://github.com/theseion) for the 942190 fix on v4.32.0, and [@fzipi](https://github.com/fzipi) for the other fixes

GHSA-gcqw-prm8-pp9m, GHSA-grgx-h7f3-45qr and GHSA-xx7v-85hc-25x7 were found by the CRS team.

### XML attribute inspection removed from the Java rules on LTS ([GHSA-2f4p-gfgj-6xh8](https://github.com/coreruleset/coreruleset/security/advisories/GHSA-2f4p-gfgj-6xh8))

**Severity:** MEDIUM — CVSS 3.1 score 5.8 (`AV:N/AC:L/PR:N/UI:N/S:C/C:N/I:L/A:N`)  
**CWE:** CWE-693 — Protection Mechanism Failure  
**Affects:** v4.25.1 and v4.25.2 only

#### Impact

On the LTS line, rule 901181 removes XML attribute inspection from rules that gained it in v4.25.1, unless `tx.crs_xml_attr_inspect` is enabled. It selected those rules by the `attack-rce` tag, which the 944 Java rules carry too, although they already inspected XML attributes in v4.25.0. With the default settings, the 944 rules therefore stopped inspecting XML attribute values.

#### Fix

Rule 901181 now selects the rules by the `OWASP_CRS/ATTACK-RCE` tag, which only the 932 rules carry, so the 944 rules keep inspecting XML attributes.

#### Workaround

Enable XML attribute inspection by uncommenting rule 900510 in `crs-setup.conf` (`tx.crs_xml_attr_inspect=1`).

This issue was found by the CRS team.

## Changes in v4.32.0

### New features and detections

- **Unicode line terminators in the request filename** — Rule 921290 detects Unicode line and paragraph separators in `REQUEST_FILENAME`. ([#5011](https://github.com/coreruleset/coreruleset/pull/5011))

### Other changes

- **Slow matching in rules 941140, 941200, 942260, 942340 and 942370** — Long inputs could exceed the match limit or take seconds to evaluate; each regex now reads its runs one way. ([#5003](https://github.com/coreruleset/coreruleset/pull/5003), [#5042](https://github.com/coreruleset/coreruleset/pull/5042), [#5043](https://github.com/coreruleset/coreruleset/pull/5043), [#5044](https://github.com/coreruleset/coreruleset/pull/5044), [#5046](https://github.com/coreruleset/coreruleset/pull/5046))
- **`builtin` false positives** — The Unix command `builtin` no longer matches inside words such as `builtin-dark-template`. ([#4791](https://github.com/coreruleset/coreruleset/pull/4791))
- **Rule 941170** — The `-moz-binding` check is restricted to avoid slow matching on long benign inputs. ([#4852](https://github.com/coreruleset/coreruleset/pull/4852))
- **Rule 913100** — The `BFAC` scanner entry no longer matches hex IDs inside ordinary user agents. ([#5025](https://github.com/coreruleset/coreruleset/pull/5025))

## Changes in v4.25.3 LTS

This release backports security and selected bug fixes onto the v4.25.x LTS branch.

### Security fixes

All advisories described above except GHSA-xx7v-85hc-25x7, which does not affect the LTS line.

### Bug fixes

- **Unix command prefixes** — `command`, `env`, `eval`, `time` and `watch` no longer match the word anywhere earlier in the value (`There isn't time to finish the test.`). ([#4837](https://github.com/coreruleset/coreruleset/pull/4837))
- **Rule 932260** — No longer inspects `REQUEST_FILENAME`, which since v4.25.2 blocked ordinary URL paths such as `/recipes/chef-salad`. ([#4842](https://github.com/coreruleset/coreruleset/pull/4842))
- **Rule 953101** — Drops the truncated `The function` entry, which matched ordinary documentation pages at PL2. ([#4857](https://github.com/coreruleset/coreruleset/pull/4857))
- **Rule 901181** — Fixed tag list for the XML attribute gate (`attack-injection-php`, `attack-injection-generic`, `attack-ssrf`, `language-ldap`). ([#4935](https://github.com/coreruleset/coreruleset/pull/4935))
- **Rule 901370** — Only allows `+json` subtypes with characters that rule 920470 accepts. ([#4862](https://github.com/coreruleset/coreruleset/pull/4862))
- **The slow-matching, `builtin`, 941170 and 913100 fixes** from v4.32.0. ([#5003](https://github.com/coreruleset/coreruleset/pull/5003), [#5042](https://github.com/coreruleset/coreruleset/pull/5042), [#5043](https://github.com/coreruleset/coreruleset/pull/5043), [#5044](https://github.com/coreruleset/coreruleset/pull/5044), [#5046](https://github.com/coreruleset/coreruleset/pull/5046), [#4791](https://github.com/coreruleset/coreruleset/pull/4791), [#4493](https://github.com/coreruleset/coreruleset/pull/4493), [#5025](https://github.com/coreruleset/coreruleset/pull/5025))

## Upgrading

Both releases are available on the [CRS GitHub releases page](https://github.com/coreruleset/coreruleset/releases).

- **New rule IDs.** Both releases add rules 942133 and 942134, which now report the SQL tautologies that 942130 and 942131 used to report. v4.32.0 also adds rule 942570. If your exclusions target 942130, 942131 or 942190, review whether they should also cover the new rules.
- **Command injection rules (932xxx).** The GHSA-xf3w-pvhr-9rj8 fix detects a few new forms (for example a root-level command right after a pipe, `x|/nc`) and stops detecting some rare ones (for example `nohupcmd` or `time)cmd`). If you tune the 932 rules, review the full list in `CHANGES.md`.
- **Log format.** Rule 942133's log data lists each stored pair as `#N <variable> <left>/<right>`.

If you have questions or concerns, please reach out via the [CRS GitHub repository](https://github.com/coreruleset/coreruleset), in our Slack channel (#coreruleset on [owasp.slack.com](https://owasp.slack.com/)), or on our [mailing list](https://groups.google.com/a/owasp.org/g/modsecurity-core-rule-set-project).
