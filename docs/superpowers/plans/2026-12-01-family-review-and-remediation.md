# Family review and remediation, all marketplace plugins

**Written:** 2026-12-01 · **Baseline:** `vibe-plugins` main at `a89b395`, every plugin at its stable pin · **Status:** approved 2026-12-01, Phase 0 in progress

The family has had no project-level decision since 2026-10-17. The last round (the command-shadowing
fix) touched nine plugins and left the other nine alone. Nothing has read every plugin end to end
since the June gap analysis, and that one mapped coverage gaps. It did not review code.

Four phases, same shape as the Ur Task 0.13.1 run. Phase 0 makes the baseline true, family-wide.
Phases 1 to 3 (review, triage, fix and ship) then run once per wave, three waves ordered by blast
radius, so fixes to the plugins other repos lean on ship while the quieter ones are still being read.

---

## What is already known

Verified on 2026-12-01 against GitHub, before any review lane ran. Local clones on Dunder were not
trusted (K10).

| # | Finding | Evidence |
| --- | --- | --- |
| K1 | vibe-wrap ships a skill that loads with empty metadata. *(Corrected in Phase 0; the draft named thesis-engine here.)* | `claude plugin validate` 2.1.333 fails `skills/session-logger/SKILL.md` at `v0.4.0` and on main: an unquoted `description` containing a colon-space. Three more skills in the plugin have the same shape and pass only because the loader tolerates them. Fixed on main in vibe-wrap #2; stable still has it. |
| K1b | thesis-engine has two unanswered validation issues, and passes validation today. | Issues #1 (2026-06-27) and #2 (2026-07-04), from the Claude plugins community marketplace maintainer, report a frontmatter parse error in `commands/run.md`. The file has not changed since 2026-06-09 and the current validator passes it at `v0.2.3` and on main. The line `argument-hint: [--domain NAME] [--auto] [--count N] [--blog]` is still invalid as strict YAML. An ordinary wave B finding, not a load failure. |
| K2 | Half the family has no static check in CI. | `check.yml` exists in cartographer, test, thesis, taker, prompt, lingual, access, runbook, recall. It is absent in doc, sec, thesis-engine, keystone, iterate, walk, insights, wrap, glow. thesis-engine has no workflows at all. The 2026-10-17 note that "every repo now runs check-plugin.js" meant the shadowing-fixed eight plus Cart. |
| K3 | The marketplace gate passes with K1 shipped. | Weekly gate run green on 2026-11-30 while vibe-wrap `v0.4.0` fails the real validator. The promotion checklist's honesty cap says why: the gate simulates the loader and never runs `claude plugin validate`. The CLI is installed on Dunder, so the cap is closable. |
| K4 | `vibe-test:gate` exits 2 on Windows. | vibe-test #3, filed 2026-10-02 against 0.4.0: four defects, starting with `execFile('npx', ...)` and no shell in `src/coverage/c8-fallback.ts`. 0.4.1 changed no package code, so all four are live on stable. |
| K5 | A vibe-insights fix has sat in an open PR since September. | PR #2, "spread burn by active day and retain sessions purged from disk", opened 2026-09-14. Whether `v0.4.0` carries the defect it fixes is a Phase 0 check. |
| K6 | vibe-doc's version pair disagrees at the stable tag. | `plugin.json` 0.8.2, `package.json` 0.8.0 at `v0.8.2`. |
| K7 | Ten plugins have commits on main past their pin. Nine of those carry no fix. | Icons, docs, `.gitignore`, release callers, a LICENSE. The exception is vibe-lingual: stable is cut from `release/v0.1.x`, and main is 9 ahead with the unreleased WPF adapter. vibe-runbook's two commits are the canary root manifest, canary-only by nature. |
| K8 | vibe-lingual has five open issues from the WPF dogfood. | #4 to #8. #8 (CLDR `_other` unreachable for pl and ru integer counts) may reach the next-intl path that stable users have. Unchecked. |
| K9 | The personal-path burn-down has not moved since June. | The strict gate run on 2026-12-01 fails the same four plugins on the same six rows the table listed on 2026-06-09, through 1 to 5 tagged releases each. The table's pins were stale; the findings were not. CI still runs `--paths-severity warn`. |
| K10 | The local estate is not the truth. | On Dunder: no clone of vibe-test, Thesis-Engine or vibe-glow; five dirty trees (Vibe-Doc 3 files, Vibe-Thesis 4, Vibe-Walk 1, Vibe-Prompt 5, vibe-insights 3 on a fix branch); most clones sit one or more tags behind origin. |
| K11 | The test-to-sec handshake looks repaired, and is unproven. | vibe-sec's reader at `vibe-sec-v0.10.1` handles the summary-number shape and emits a degraded line. Nothing in this pass ran it against a real emitted `covered-surfaces.json`. |
| K12 | vibe-glow is built differently from its siblings. | Default branch `master`, a `commands/` folder with no `skills/`, no check workflow. The least-reviewed plugin in the family. |
| K13 | The task board has gone quiet. | 9 open tasks, none touched since 2026-10-17, two marked In Progress. |

Healthy: npm stats and version truth ran green daily through 2026-12-01. No command shadowing in
the nine unchecked plugins (vibe-doc and vibe-sec wrappers carry the `${CLAUDE_PLUGIN_ROOT}`
pointer; the rest have no `commands/` or no `skills/`). No open PRs except K5.

---

## Phase 0: make the baseline true

Family-wide, before any lane runs. The review should not start on a baseline nobody has measured.

1. **Fresh clones.** Clone every plugin from origin into one run folder outside the builder trees
   (`~/.cwt/vibe-plugins-family-review/`), at main, with the stable tag checked out beside it where
   the two differ. Lanes read these. The dirty local trees (K10) are listed for Este and not touched.
2. **Run the real validator on everything.** `claude plugin validate` against all plugins at their
   stable ref and at main. This is the check the community marketplace applies and the family's own
   gate does not (K3).
3. **Port the static check to the other nine.** One PR per repo adding `scripts/check-plugin.js` and
   `.github/workflows/check.yml`, the family variant from 2026-10-17, unchanged. Merge only when the
   check is green. *Done 2026-12-01: nine PRs merged. Seven passed as they stood; vibe-wrap and
   vibe-glow needed descriptions quoted first.*
4. **Fix K1 now.** The one fix that does not wait for triage, because it is a shipped load failure.
   The draft aimed this at thesis-engine; the validator run moved it to vibe-wrap. The fix is on
   vibe-wrap main. *Done 2026-12-01 on Este's word: `v0.4.1` tagged and promoted to stable
   (vibe-plugins #18), with a clean-config install showing all seven skills.* Replies on
   thesis-engine issues #1 and #2 are public and wait for his word, with the text shown first.
5. **Run every test suite at main** and record pass, fail and flake counts. Known going in: vibe-test
   is a pnpm workspace, and its `runtime-flow` integration test flaked once on 2026-10-17.
6. **Run the marketplace gate strict.** `python scripts/marketplace_gate.py --paths-severity fail`
   locally, then rewrite the burn-down table from what it actually finds (K9).
7. **Settle the loose records.** vibe-doc `package.json` to 0.8.2 (K6). vibe-insights PR #2: check
   whether stable has the defect, then merge or close on Este's call (K5).

**Exit gate:** one baseline table committed to `docs/reviews/2026-12-family-baseline.md`. Per plugin:
validate result, static check result, test counts, gate result, commits past the pin, open issues.
Every red cell is either fixed or carried into Phase 2 as a known finding.

---

## Phase 1: the review

Read-only. Judgment tier for every lane: these are audits, not volume work. Lanes run as parallel
subagents, each in its own fresh clone.

Each lane returns findings in one shape: `repo`, `file:line`, what is wrong, the concrete scenario
that makes it fail (inputs or state, then the wrong outcome), whether it is live on stable or only
on main, and a proposed severity. A finding without a failure scenario is an opinion and gets dropped.

### Cross-cut lanes

Run first, in wave A, across every plugin. They name the family-wide classes, and each plugin lane
then gets the class list as part of its brief.

| Lane | Scope | Look hardest at |
| --- | --- | --- |
| X1. Seams | Every artifact one plugin writes and another reads: `covered-surfaces.json`, `findings.jsonl`, breadcrumbs, the builder profile, handoff files | Run each reader against a real emitted artifact, not a fixture (K11, checklist row 7). Silent fallbacks. Version stamps. The decision-log backend and data-home conventions as written against what each plugin does. |
| X2. Distribution | `marketplace_gate.py`, sync, version truth, release callers, every README install line, npm packages | Tag mutability: a pin is a tag name, and a moved tag changes what users install. Canary install lines that cannot resolve (the Runbook class). npm version against plugin version. What the gate still cannot see after Phase 0 item 2. |
| X3. Era and platform | Tier annotations, model ids, loader assumptions | A model name in a SKILL (the tiering RFC forbids it). vibe-prompt's known-models rows against live endpoints. Plugin-spec changes since October, read from the Claude Code docs and not from memory. |
| X4. The family's own injection surface | Every skill that pulls untrusted text into context | `vibe-iterate` `:spy` and `:competitive` (arbitrary URLs), `bug-bash` (issue text), thesis-engine `discover`, `vibe-sec:research`, vibe-recall and vibe-insights (transcripts). The family grades this in other apps and has never examined its own. |
| X5. Windows and seat paths | Process spawns, path handling, config-home lookups | The K4 class: `execFile` or `spawn` of a `.cmd` shim with no shell. Hardcoded `~/.claude` where `CLAUDE_CONFIG_DIR` should decide. Logger writes on Windows. |

### Plugin lanes

One lane per plugin, the whole plugin end to end: every SKILL body, command, script, engine source
and test. Every lane also checks the shipped README and command descriptions against what the code
does, and every mutating command for a gate that defaults to no action.

#### Wave A, the net other repos lean on

| Plugin | Look hardest at |
| --- | --- |
| vibe-cartographer | `/take` and `cart-run.js` unattended runs, new in 1.13 and patched three times in three days. The headless-run convention against `cart-run.js`. The gate enforcers in `/build`: prose enforcers rot (the GAP-02 class). |
| vibe-sec | No check in CI and no push since 2026-10-02. Gate exit codes 0, 1, 2. Any path where an audit reports complete having examined nothing. |
| vibe-test | K4, all four defects. The flaky integration test. A publish path with no `prepublishOnly`. |
| vibe-doc | K6. The vendored subfolder that CI depends on. Every registry reference resolving, at the version the docs claim. |
| vibe-prompt | Known-models rows that fire on a model an app serves today (the gemini false positive). Back-compat readers for older artifacts, where v0.7 regressed four times. The instrument judge pin is read, not moved. |

#### Wave B, known red or carrying open work

| Plugin | Look hardest at |
| --- | --- |
| thesis-engine | It leaked once (v0.2.2) and main carried the leak too: a full leak re-sweep. Hardcoded paths and project ids. No CI of any kind until Phase 0. |
| vibe-lingual | The `release/v0.1.x` line stable users have, separately from main. The mutating codemods and whether their safety rails hold. K8. WPF findings go to the 0.2.0 list, not the patch. |
| vibe-insights | The work and personal wall is the privacy promise: try to break it. The scheduled scan against the headless-run convention. The only root-sourced (`url`) plugin. |
| vibe-recall | The same wall, across config homes. Deep cards. What a hostile transcript can do (X4). |
| vibe-runbook | `:walk` runs commands out of a document. What stops a destructive step. The SPENDS verdict and the invalid-body probe. Issue #2 is a feature ask and stays one. |
| vibe-access | Compat is one-way (v0.1 cannot read a v0.2 manifest): is there a migration note and a stale-state check (checklist row 6). The parser, where seven bugs surfaced on one real app. |
| vibe-glow | K12. What its commands write into a host app, and whether anything asks first. |

#### Wave C, quiet since July

| Plugin | Look hardest at |
| --- | --- |
| vibe-keystone | The emitted `CLAUDE.md` against how the loader reads one today. |
| vibe-iterate | The path from a scored candidate to an opened PR: what guards the push. Registry lookups in `:scan-releases` and `:upgrade`. X4 lands hardest here. |
| vibe-walk | The emitted tour's accessibility check: a real checker, or a prose checklist (GAP-11). Code it writes into the host app. |
| vibe-wrap | Every commit and push gate defaulting to no action. Read wide, mutate narrow, across repos. |
| vibe-taker | The plant path after the 10-17 YAML fix. The error contract. |
| vibe-thesis | The render path when its toolchain is missing. The guard and smooth passes staying advisory. |

**Verification rule.** The session model re-checks every finding against the code before it enters
the list. On the v1.13.0 cycle every serious catch came from that layer, and the June gap sweep's
skeptics refuted zero of thirty findings, which its own critic read as a mark against the skeptics.
A lane report accepted on trust is how a wrong finding becomes a wrong fix.

**Exit gate, per wave:** every lane report in, each finding confirmed or dropped with a reason.

---

## Phase 2: triage

One file, `docs/reviews/2026-12-family-review-findings.md`, one section per wave, ranked most severe
first within the wave.

**Severity.**

- **S1.** A plugin that fails to load or loads with empty metadata on stable. A leak in a shipped
  tree. A command that changes, commits or pushes a user's repo without its gate. A gate or audit
  that reports green falsely. A seam that degrades silently. Anything across a security boundary.
- **S2.** Wrong behaviour with a workaround. Broken on one OS. A shipped instruction that fails. A
  diagnostic that misleads.
- **S3.** Debt, polish, copy, voice.

**Disposition, one per finding.**

- **Fix in the patch round.**
- **Defer to a named release.** Only when that release rewrites the code, or the fix breaks a patch rule below.
- **Won't fix.** With the reason written down.

**What a patch release may not contain.** No change to a state or artifact schema a user's app holds
on disk. No change to a cross-plugin contract, and no republish of `packages/core`. No new command
or feature. No model-pin move: the vibe-prompt judge re-baseline is v0.9.0, its own release. No
source-type or channel change. A finding that needs any of these is deferred by rule, however
severe, and gets a mitigation if one exists.

**Exit gate, per wave:** Este reads that wave's section and approves the dispositions. No fix lands
before this, except Phase 0 item 4.

---

## Phase 3: remediate and ship

Per plugin, on a `fix/review-2026-12` branch in its solo repo. The approved list for a wave is
`/take` input: the run folder goes under `docs/cart-runs/`.

- **One finding, one commit, test first** where the plugin has a suite. For a SKILL-prose fix the
  proof is a green validator and one real-app invocation of the changed command.
- **Bulk tier for well-specified fixes.** The session model verifies each worker report against the
  diff and a test run. S1 fixes stay on the session model.
- **Order:** S1, then S2, then whatever S3 is cheap. Stop when the list is done.

**Release gates, per plugin, all of them.**

1. `check-plugin.js` and `claude plugin validate` green.
2. Test suite green, with the Phase 0 counts as the floor.
3. `plugin.json`, the tag and `package.json` (where one exists) agree.
4. CHANGELOG entry, dated. A migration note if checklist row 6 applies.
5. Leak lint clean in strict mode on the shipped subtree.
6. The audit of every commit between the last tag and main, so nothing unreleased rides along (the
   check that kept the WPF adapter out of a patch on 2026-10-17).
7. Release cut through `/cut-release`, with real notes.
8. Promotion checklist rows 1 to 9, then one ref-bump commit per wave in `vibe-plugins`.
9. Real-install proof on a seat: marketplace update, plugin update, one command run from the cached copy.

**Human-only steps:** npm publishes (2FA OTP), public issue replies, branch deletions, the PR #2 call.

**After the last wave:** flip marketplace CI to strict paths if the burn-down table is empty, add
`claude plugin validate` to the gate if Phase 0 showed it can run in CI, then `/task-meditation` on
the board (K13).

---

## What stays out

- **No new plugins.** vibe-launch, vibe-ops, vibe-lens and vibe-net stay in the spec bank.
- **No gap-analysis widenings.** A missing capability is not a defect. Findings are about what a
  plugin claims and fails to do.
- **No vibe-lingual 0.2.0.** The WPF adapter launches on its own schedule.
- **No era-map edits.** The seat owns tier-to-model. X3 flags what it finds and stops there.
- **No telemetry**, per ADR 0003. No history rewrites. No edits to the dirty local trees.
- **No refactor for its own sake.** Size alone is not a finding. A bug the size is hiding is.
