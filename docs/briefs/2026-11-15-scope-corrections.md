---
type: scope-brief
date: 2026-11-15
workflow: /scope
status: final
---

# Scope Brief: 2026-11-15 corrections (capture-hang premise, error name, Node lines, scope-document claims)

> 2026-12-28: the owner split this run's requirements by domain. REQ-001–004 now live in #354, REQ-010/011 in #355,
> REQ-020–022 in #356, and REQ-030–035 in `docs/requirements/scope-claims-audit-prd.md`.

## Problem

Four things in puppeteer-capture say something the code or CI does not do, or were never checked:

- The capture-hang documents and issues #339–#342 rest on "nothing bounds a frame request". In fact puppeteer-core
  rejects every CDP call after `protocolTimeout`, 180 000 ms by default at 24.3.1 and 25.17.0. Only `start()`'s
  deadlock, a `waitForTimeout()` pending when a stop ends the capture with no recorded frame failure, and the wait on
  ffmpeg's exit stay endless.
- The README names the missing-arguments error `MissingRequiredArgs`, while its `err.name` is
  `MissingHeadlessExperimentalRequiredArgs`.
- `engines.node` admits Node 24, but no CI job runs on it.
- The six scope document sets committed on 2026-11-14 state CI, runtime and tooling behaviour that nobody checked
  against its source.

## What's In Scope

1. **#354 — (docs) correct the capture-hang premise: puppeteer-core bounds each CDP call by protocolTimeout.** A
   cited bound table and a shared paragraph in the five capture-hang files. Every sentence about how long a call
   waits after a stall is inventoried by reading and sorted into five kinds; prose is reworded, protected text gets
   a per-call note on its own line. One comment on each of #339–#342 after merge, and a one-line notice at the top
   of each of those bodies linking it.
2. **#355 — (docs) README: state the runtime err.name of each error class and hold it with a test.** Both README
   error entries state their `err.name`; one unit test asserts the class and the exact string. No API change.
3. **#356 — (chore) ci: test Node 24 and name every tested Node line.** `build` adds `lts/krypton`; `integration`
   pins Node `26` instead of `lts/*`; `CLAUDE.md` lists the three lines.
4. **#357–#362 — (docs) audit the {set} scope documents' CI, runtime and tooling claims against their sources**, one
   per set: deepmerge-alert (#357), phantom-required-checks (#358), minimatch-alert (#359), typescript-7-blocked
   (#360), bump-invariants-unchecked (#361), capture-hang (#362, blocked by #354). Each writes
   `docs/audits/{set}-claims-audit.md`.

## Held and Excluded

- **Held — the TypeScript 7 design's Node line** (`docs/design/typescript-7-adoption-solution-design.md:25` says CI
  runs Node `lts/jod` in every integration cell; integration cells run `lts/*`). The owner holds it behind the
  TypeScript 7 call (#335): no item, and #360 records it by reference to the hold.
- Not in this run: pending owner decisions on #332, #335, #338, #339–#342 and #347; edits to any existing issue,
  apart from the one-line notices #354 adds to #339–#342.

## Key Decisions

Written as pipeline defaults. The owner ratified D-2 to D-5 on 2026-12-28. D-1 follows from owner-ratified REQ-004.
Item 6 was settled on 2026-12-28 without asking the owner, for the reason it states.

1. **D-1 — the premise correction answers no pending decision.** It adds facts, a bound table and notes, and changes
   no requirement, decision, option name, error name or default. The bearing on the watchdog default, release type,
   #341 priority and `waitForTimeout()` on stop becomes open-question rows.
2. **D-2 — the error name is fixed by documentation plus a test**, not by renaming or re-exporting (PRD OQ-5).
3. **D-3 — two `build` cells for Node 24 and an explicit Node 26 pin for `integration`**, not 118 more cells.
4. **D-4 — only phantom-required-checks is corrected in place**, the one set no pending item freezes. A false claim
   in any other set gets its own new issue (PRD OQ-6, OQ-7).
5. **D-5 — the audit runs as six items with one record file each.** The cardinality guard fired: the six sets hold
   more claims than one reviewable change can carry.
6. **No epic.** The repository has no epics, and the earlier scopes filed flat items linked from their brief.

## Stats

- **Work Items**: 9 in GitHub Issues (alexey-pelykh/puppeteer-capture)
- **Ready**: 9/9, each certified on its own by an independent readiness judge (Stage 4, rounds 1–4, 2026-12-29 to
  2026-12-30). Round blockers, all closed in the items' own bodies: #354's sweep and trace records moved from the PR
  body into committed files; #356 gained a propagation sweep whose every left-as-is line carries its reason; the
  audits' AC-7 now separates `false` from `unverifiable` rows; #358 runs after #356 (owner decision 2026-12-30).
- **Gaps accepted**: 0/9
- **Deferred**: 0/9

## Coverage Quality Gate (Stage 3.7)

**Verdict: PASS-WITH-FINDINGS** (independent re-run on 2026-12-29, a fresh-context judge over commit `0a025e8`). No
blocking finding is open.

Gate history:

- 2026-11-15: FAIL. Every requirement was pipeline-authored and not yet ratified. The owner then ratified each one, one
  at a time (2026-12-12, and 2026-12-28 for REQ-034 and REQ-035).
- 2026-12-28: FAIL on three blocking findings, all closed before the re-run. #360 could have quoted a clause about a
  workflow other than `.github/workflows/ci.yml`; it now quotes only the Node-line clause. #354's four puppeteer-core
  links now quote their anchored line in the link text. #356's Node release links are pinned or carry a no-anchor
  note.
- 2026-12-29: PASS-WITH-FINDINGS. Every requirement traces to an owner answer, every requirement has an item that
  builds it, and every item has a requirement behind it.

The owner decided four findings on 2026-12-29: REQ-034 wins over REQ-031 and REQ-032 for claims about other workflows;
a premise claim #354's inventory missed gets its own new issue (REQ-035 amended); #355 keeps its
NotChromeHeadlessShell line; #354 drops its PR-body copy of the inventory.

The five "not applicable" category calls (i18n, observability, recoverability, auth/authz, data concerns) were kept by
the orchestrator on 2026-12-28, not by an owner answer: none of those surfaces exists in a change made of documents,
one CI matrix edit and one unit test.

Open non-blocking findings, not fixed:

- No item owns the 30- and 60-day readings of G1, G2 and D1.
- The audits' AC-2 sample is drawn from the auditor's own extraction method.
- The audits judge claims at the current baseline, so a CI Node claim's verdict depends on whether #356 merged first.
- #358 has no route for a false claim that an open #333 or #334 body rests on.
- The appetite's size was stated, not put to the owner; all nine items are Should or Could.

## Artifacts Produced

**Assertion**: 5/5 declared artifacts verified, 1 amended-absent (feature files, per the Stage 3.5 record), 0 repaired
**Disposition**: 5 tracked, 0 committed here, 0 ignored, 0 undeterminable, 0 filed — of 5 artifacts (`T+C+G+D` partitions `S`; `F` counts filings and overlaps `G` and `D`)

- **PRD** — `docs/requirements/scope-claims-audit-prd.md` [committed here] — lean profile: EARS
  requirements REQ-030 to REQ-035 (REQ-001 to REQ-022 moved to #354, #355 and #356 on 2026-12-28). `dor_status: passed` (re-run 2026-12-29).
- **Requirements run report** — `docs/briefs/2026-11-15-requirements-corrections.md` [committed here]
- **Solution design** — `docs/design/scope-claims-audit-solution-design.md` [committed here], brief
  `docs/design/scope-claims-audit-brief.md` [committed here] — brief `status: ratified` since 2026-12-28: the
  requirements and D-2 to D-5 are owner-ratified, and D-1 follows from owner-ratified REQ-004.
- **Feature files** — none (amended-absent): every item is prose or configuration work, and each acceptance
  criterion names the command or review that decides it.
- **Scope brief** — `docs/briefs/2026-11-15-scope-corrections.md` [committed here]
- **Work items** — 9 in GitHub Issues: #354–#362, all READY (#362 blocked by #354; #358 blocked by #356)
- _No `user-stories` document_ — requirements are EARS; story-shaped work is tracked items.

## Next Steps

- Done: the owner ratified each requirement one at a time (2026-12-12, 2026-12-28), amended REQ-031, REQ-032 and
  REQ-035 (2026-12-29), ratified D-2 to D-5 (2026-12-28), split the requirements by domain (2026-12-28), confirmed
  the success criteria and the audit problem statement, and ordered #358 after #356 (2026-12-30). Q-8 was settled as
  fix first. The five out-of-pattern "not applicable" category calls were kept by the orchestrator.
- Next: merge PR #363 before any audit starts: #357–#362 cite `docs/requirements/scope-claims-audit-prd.md` and
  `docs/design/scope-claims-audit-solution-design.md`, which reach `main` only with it.
- Then `/do` #354 (priority high) first; #362 waits for it. #358 waits for #356. #355, #356, #357 and #359–#361 do
  not depend on any other item here.
- The TypeScript 7 design's Node line stays held behind #335.
