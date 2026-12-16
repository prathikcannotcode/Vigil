# Changelog

## Unreleased

### Guardrails
- `write-guard` blocks a path whose name ends in a dot or space, or holds a colon. Windows drops the first two and reads `name:stream` as the file itself, so a new `report.json.` skipped its schema. nodal has had this since 0.1.3.
- `layout.json` narrows `.github/**` to the issue and pull request templates, so an agent cannot rewrite the CI workflow that runs the validator and the tests. The `aranya/**` rule is gone: Aranya is its own repository now.

### Scripts
- `run-headless` works with a Windows `--target` that ends in a backslash, such as `C:\code\app\`. The backslash escaped the closing quote, so Claude got the path and the prompt as one broken argument. `--dry-run` now prints the command.
- `export-sarif` names a missing `--input` file instead of crashing with a stack trace.

### Examples
- The tamarind-lend run 1 summary no longer links a `data-map.json` that was never committed.

## 0.4.0 (11 November 2026)

### Guardrails
Most of these come from a review of commit 731a3f9 that used synthetic data only.
- The personal-data filter catches +91 mobiles split 5+5, such as `+91 98765 43210`, and PAN in lower case. Both passed before.
- The write-guard blocks a hook event it cannot read: invalid JSON, no `tool_name` or `tool_input`, or a file tool with no path. It allowed all of these before.
- NotebookEdit goes through the write-guard. It could write a notebook anywhere before.
- Every reference in a finding's `clause` must name a DPDP section (1-44) or rule (1-23), or a GDPR article (1-99), in the finding's own framework. "Section 999 of the Imaginary Act" passed before. Sub-clauses and `cross_reference` are still unchecked.
- The post-write validator reports a hook event it cannot read instead of skipping it.
- The schema-validation test runs on a copy of the tracked demo, so a local audit can't turn `npm test` red.

### Accuracy
- Second blind, separately scored run: `examples/tamarind-lend`, a synthetic fintech app with sector-rule gaps, scored in `examples/tamarind-lend.run-1`. 13 of 13 planted issues found, and 1 of 4 sector-only duties filed as a DPDP finding. A subagent of the session that built the app ran the audit, so it is weaker evidence than kadamba-fit.
- `/dpdp-catalog` gains detail on CERT-In, the RBI Digital Lending Directions and a row for the RBI KYC Master Direction, checked against cert-in.org.in and rbi.org.in on 11 November 2026.

### Docs
- The README's accuracy table covers both blind runs, Quick start names Claude Code 2.1.295 as the minimum, and the plugin section says which skills need a Vigil workspace.
- `SECURITY.md` says agents can edit the skills, `AGENTS.md`, `CLAUDE.md` and `.github/`.
- `SECURITY.md` lists what the guards do not cover: shell and MCP writes, identifiers other than Aadhaar, PAN and +91 mobiles, what a clause means or whether it applies, and sector rules.
- A sector-only duty, such as CERT-In's 6-hour report, goes in the assessment summary instead of a DPDP finding standing in for it. `AGENTS.md`, `/audit` and the three sector guides say so, and the guides say sector counsel has not reviewed them.

### Plugin
- Vigil installs as a Claude Code plugin: `.claude-plugin/plugin.json` and a marketplace file. Skills only. The hooks stay in the workspace, because a plugin-wide write guard would block every edit in a project with no layout.

## 0.3.1 (9 November 2026)

- The README and disclaimer say it once and plainly: AI can make mistakes, and a licensed attorney should check every finding before you rely on it.

## 0.3.0 (9 November 2026)

### Accuracy
- First blind, separately scored run: `examples/kadamba-fit.run-1` holds the report and score. 16 of 16 planted issues found, 3 of 13 should-not-flag items flagged. The README's "How accurate is it?" section has the details.

### Skills
Changes from the first real run of `/onboard` and `/audit`, on `examples/acme-demo`.
- `AGENTS.md` says what to do when nobody can answer, a schema has no value, a hook blocks a write, a skill has no mode for the step, or the only evidence is an absence. A run ends with a partial result instead of a guess.
- `/onboard` records unknowns rather than `false` or `0`, and asks whether a financial company is RBI-regulated.
- New modes that `/audit` already assumed: `/dpdp-rights audit`, `/dpdp-breach readiness` and `/gdpr-draft review`.
- `/audit` defines the id's `{scope}`, `law_as_at` and the coverage count, names where posture and the data map go, adds a sector check, and caps findings based only on an absence at medium.
- `/dpdp-catalog` gains the Rule 3 and Rule 6 sub-clauses and RBI's Digital Lending Directions 2025. `/gdpr-catalog` states its last-verified date.
- Personal data in logs is cited to Rule 6(1)(a), masking, not 6(1)(c), which covers access logs. Corrected in `sample-co` and the acme-demo key, which also accepts Rule 3(a) or 3(b) for bundled consent.
- From the blind re-run of `/audit`: `/pii-scan` files a finding for realistic-format fixture identifiers even when a README calls them synthetic, `/dpdp-breach readiness` lists Rule 7(2)(a) and 7(2)(b) separately, and `/gdpr-audit` names the Art. 32(1) limb for logged data and credentials.
- `npm test` counts only the tracked demo data, so a local audit no longer turns it red.
- `company-details` gains `unknowns`, and `data-map` gains `notes` and a `none_identified` basis. Booleans in those schemas no longer default to `false`, so a missing answer stops reading as "no".

### Exports
- OSCAL: `target-id` is now a valid token. Every finding failed NIST's 1.1.2 schema before.
- SARIF: rules carry `fullDescription` and `help`. Findings with no file and closed findings are left out, because code scanning needs a location and would show them as live alerts. The exporter names what it left out.
- OCSF: a remediated finding is `status_id` 4 (Resolved), not 3 (Suppressed). In-progress findings are 2.
- Exporters use each company's latest report, so a re-audit no longer doubles the findings, and they exit 1 for a company with no report.

### Guardrails
- Hooks find the guard under `${CLAUDE_PROJECT_DIR}`, or relative to the working directory in a session that moved here from elsewhere, and find the workspace from the event's `cwd`. Before, a `cd` into a subdirectory made the hook crash with exit 1, which does not block, so writes went through.
- The write-guard fails closed: a broken layout blocks the write, and `onFailure: block` covers a hook that cannot start (Claude Code 2.1.295 or newer).
- `.claude/scripts`, `.claude/schemas` and `.claude/settings.json` are out of the writable layout. Agents could rewrite their own guards before.
- New: Aadhaar (with its check digit), PAN and +91 mobile numbers are blocked in company and assessment data.
- Secret patterns catch OpenSSH keys, `github_pat_` and `sk-ant-` keys, and JSON-style passwords. "password: hardcoded" in prose no longer blocks a write.
- The append-only check ignores CRLF differences.
- `npm run validate` rejects a skill description that is not valid YAML. All 20 are now quoted.

### Usability
- `examples/acme-demo`: a synthetic app with planted problems and a list of what an audit should find. The README no longer calls the hand-written `sample-co` files real output.
- `examples/kadamba-fit`: a second synthetic app to audit, with a key and a run sheet for a blind run and separate scoring.
- `run-headless.mjs --target <dir>` points a headless run at a codebase. The timeout is 2 hours, up from 30 minutes, and a failed run saves its transcript.
- `npm run kpis -- --company <id>`. KPIs count each company's latest report only.
- `company-details` accepts the address, user count and turnover that `/onboard` asks for. `/penalty` reads the turnover.
- `report.json` can record the target repo and commit, model, Vigil version and law-as-at date. Finding `file` paths must be relative.
- `/penalty` reports DPDP exposure per finding and per provision, because the per-finding total grows with how finely an audit splits its findings.
- `/export` documents what the scripts do. The import, Component Definition and Maxwell sections described things that did not exist.
- Real company data is gitignored by default. `"private": true` in `package.json`, because `vigil` on npm is an unrelated package. Added `CITATION.cff`.

## 0.2.0 (2 November 2026)

### Skills are real slash commands now
- All 16 skills and 4 workflows moved to `.claude/skills/<name>/SKILL.md` with frontmatter. In 0.1.0 Claude Code never discovered them; it had to stumble on the files. Now `/audit`, `/posture`, `/dpdp-breach notify-board` and the rest show up in the slash menu.

### Guardrails do what the README said
- `npm run validate` and the post-write hook now validate every file against its schema. In 0.1.0 they only checked that the JSON parsed.
- Append-only enforcement for `breach-log.jsonl` and `rights-log.jsonl`. In 0.1.0 it was a rule in a markdown file; now the write-guard rejects any write whose result does not start with the existing log.
- `layout.json` is the single source of truth: the write-guard reads it instead of a hardcoded list, and each rule names its schema.
- The post-write hook exits 2, so the agent sees validation errors (exit 1 only reached the user).
- The path check uses `path.relative`, closing a prefix bypass (`/repo` vs `/repo-evil`). MultiEdit is guarded too.

### Legal accuracy
- DPDP section and rule numbers corrected throughout. Penalties are s.33 and the Schedule (not s.18); the Board is s.18 (not s.19); application is s.3 (not s.4); the Rules numbering now matches the notified text (notice is Rule 3, Consent Managers Rule 4, rights Rule 14).
- Breach: Rule 7(2)(b) 72-hour detailed report to the Board; no harm threshold; no public-notice substitute for individual intimation.
- Grievances: up to 90 days under Rule 14(3), not 30 days under s.13.
- DPO: s.10(2)(a) requires an individual responsible to the Board of Directors, not a Key Managerial Person.
- Dark patterns: sourced to the CCPA Guidelines 2023, not the DPDP Rules.
- Phased commencement table (13 Nov 2025, 13 Nov 2026, 13 May 2027), the Removal of Difficulties Order 2026, the RBI Cybersecurity Directions 2026, and MeitY's pending 12-month proposal.
- UK: DUAA 2025 keeps the DPO. The Senior Responsible Individual was a DPDI Bill idea and never became law.
- GDPR penalty calculator applies Art. 83(3): linked processing operations are capped at the gravest infringement, not summed.
- Example notices: s.7 legitimate uses relabelled correctly (employment is s.7(i), medical emergency s.7(f)); DPDP has no legitimate-interests ground.

### New
- Synthetic demo company `sample-co` with a full baseline audit: report, posture, summary, breach and rights logs, consent record, DPIA.
- `npm run export:ocsf` (documented in 0.1.0, missing until now).
- Schemas for assessment reports, breach log entries and rights log entries; findings gain `owner`, `due_date`, `remediated_at`, `cross_reference`.
- Test suite (`npm test`, Node's built-in runner, no dependencies) and GitHub Actions CI.

### Fixed
- `export:sarif --company` ignored the company. SARIF output is now valid 2.1.0 (no `fixes` without `artifactChanges`).
- OSCAL output includes the required `reviewed-controls` and links observations to findings.
- KPIs: real cost from Claude Code's `total_cost_usd`, remediation time from `remediated_at`, coverage with a denominator, posture and penalty trends.
- Headless runner: validates every argument before it reaches the shell, records the real start time, uses `opencode run`, and lets Claude Code write reports (`acceptEdits`, still fenced by the write-guard).

## 0.1.0

Initial release.
