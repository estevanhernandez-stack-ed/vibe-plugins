# Family baseline, 2026-12-01

Phase 0 of the [December family review](../superpowers/plans/2026-12-01-family-review-and-remediation.md).
Measured on Dunder (Windows 11, Claude Code 2.1.333, Node 22.19, pnpm 9.15.9, Python 3.13.7) from
fresh clones of every plugin. Raw logs: `~/.cwt/vibe-plugins-family-review/out/`.

A snapshot, not a roster. Derive the current plugin list from `.claude-plugin/marketplace.json`.

## The table

| Plugin | Stable pin | Validator at stable | Validator at main | Tests, fresh clone as documented | Tests, with setup | Strict gate | Open issues |
| --- | --- | --- | --- | --- | --- | --- | --- |
| vibe-cartographer | v1.13.2 | pass | pass | 22 pass | same | FAIL, 1 path | 0 |
| vibe-doc | v0.8.2 | pass | pass | no suite | n/a | pass | 0 |
| vibe-test | vibe-test-v0.4.1 | pass | pass | 316 pass, 1 fail, CLI package not reached | 317 + 11 pass | pass | #3 |
| vibe-sec | vibe-sec-v0.10.1 | pass | pass | 492 pass, 3 skipped, CLI smoke errors, exit 1 | 495 pass | pass | 0 |
| thesis-engine | v0.2.3 | pass | pass | no suite | n/a | pass | #1, #2 |
| vibe-thesis | v0.2.1 | pass, strict fails | pass, strict fails | no suite, one structural check passes | n/a | pass | 0 |
| vibe-keystone | v0.3.0 | pass | pass | no suite | n/a | pass | 0 |
| vibe-iterate | v1.4.0 | pass | pass | 79 pass, plus 158 reference and 11 schema checks | same | pass | 0 |
| vibe-taker | v0.2.1 | pass | pass | 23 pass, 88 skipped | 111 pass | FAIL, 1 path | 0 |
| vibe-walk | v0.3.0 | pass | pass | 219 Python + 23 JS pass | same | pass | 0 |
| vibe-insights | v0.4.0 | pass | pass | collection error, 0 run | 117 pass | FAIL, 1 path | PR #2 |
| vibe-wrap | v0.4.0 | **FAIL** | pass (fixed today) | 12 pass | same | pass | 0 |
| vibe-prompt | v0.8.3 | pass | pass | 1330 pass, plus 125 reference and 13 schema checks | same | FAIL, 3 paths | 0 |
| vibe-lingual | v0.1.1 | pass | pass | 339 pass | same | pass | #4 to #8 |
| vibe-access | v0.3.1 | pass | pass | 389 pass | same | pass | 0 |
| vibe-glow | v0.2.0 | pass | pass | no suite, one PowerShell lint passes | n/a | pass | 0 |
| vibe-runbook | v0.2.2 | pass | pass | 268 pass | same | pass | #2 |
| vibe-recall | v0.1.4 | pass | pass | 249 pass | same | pass | 0 |

Every plugin passes the family static check (`scripts/check-plugin.js`) on main as of today. Nine
had no such check in CI until today's PRs.

"Validator" is `claude plugin validate <plugin path>`. "Strict gate" is
`python scripts/marketplace_gate.py --paths-severity fail`, run locally with no denylist set, so it
covers personal-path shapes and not tenant terms. The tenant-term check runs only in CI.

## What the baseline found

Numbered B, to keep them apart from the plan's K list. All go to triage as known findings.

| # | Finding | Evidence |
| --- | --- | --- |
| B1 | No repo's CI runs its own test suite. | Every `check.yml` runs `node scripts/check-plugin.js` and nothing else. vibe-cartographer also runs one `node --test` file. The family holds 3,981 tests across 13 plugins, and none of them gate a merge or a release. |
| B2 | Four suites are not green from a fresh clone. | vibe-test and vibe-sec: root `pnpm test` exits 1 until `pnpm build` has run, because the CLI packages resolve the engine's `dist/`. vibe-insights: `pip install -e .` leaves `tests/test_scan.py` uncollectable; it needs the `.[shared]` extra. vibe-taker: without `jsonschema`, 88 of 111 tests skip and the run reports success; nothing in the repo names the dependency. |
| B3 | The vibe-test `runtime-flow` flake is real. | Failed once under load (`expect(result.ready).toBe(true)`, 6.2 s), passed alone and in a full rerun. Second sighting; the first was 2026-10-17. Cause not found. |
| B4 | Five plugins have no test suite. | vibe-doc, vibe-keystone, thesis-engine: none. vibe-thesis and vibe-glow: one structural check each. vibe-glow's lint fails under Windows PowerShell 5.1 and passes under PowerShell 7. |
| B5 | Every release caller runs another repo's workflow at `@main`. | 17 `release.yml` files call `estevanhernandez-stack-ed/6deux6/.github/workflows/cut-release.yml@main`. thesis-engine has no release caller. |
| B6 | vibe-wrap has 12 tests. | For a plugin whose job is gating commits and pushes across repos. Counted, not judged: the wave C lane reads what they cover. |
| B7 | The validator has things to say that the gate does not. | vibe-test: no LICENSE file and no `license` field, which the plugin directory refuses. vibe-thesis: a root `CLAUDE.md` the loader ignores. vibe-wrap: SessionEnd hook with unquoted `${CLAUDE_PLUGIN_ROOT}`. doc, sec, lingual, access: no marketplace install line in the shipped README. All 18: no directory icon; the validator accepts PNG or JPEG only, and takes the icon once, at first submission. |
| B8 | npm lags three plugins. | `@esthernandez/vibe-doc-cli` 0.8.0 (plugin 0.8.2). `@esthernandez/vibe-sec` 0.0.1 (repo 0.10.1). `@esthernandez/vibe-cartographer` 1.7.3 (plugin 1.13.2). `@esthernandez/vibe-test` is current at 0.4.1. |
| B9 | The six personal-path rows from June are all still shipped. | See the burn-down table in `docs/conventions/promotion-checklist.md`, re-verified today. |

## What Phase 0 changed

- Nine PRs merged, one per repo that lacked the static check: Vibe-Doc #2, vibe-sec #4,
  Thesis-Engine #3, vibe-Keystone #2, vibe-iterate #4, Vibe-Walk #13, vibe-insights #3,
  vibe-wrap #2, vibe-glow #3.
- vibe-wrap #2 also quotes four skill descriptions, which fixes the `session-logger` load failure
  on main. vibe-glow #3 quotes two command descriptions. No text changed in either.
- Nothing was tagged, released or promoted. Stable is exactly where it was.

## Still red at the exit gate

- ~~**vibe-wrap `v0.4.0` on stable** fails the validator.~~ Closed the same day: `v0.4.1` tagged and
  promoted (vibe-plugins #18). Stable now passes the validator.
- **Four plugins fail the strict gate** on personal paths (B9). Carried into triage.
