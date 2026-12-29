---
type: scope-brief
date: 2026-11-15
workflow: /scope
status: open-pending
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
- **Ready**: none certified — Stage 4 did not run (see the gate below); ratification finished on 2026-12-28 and the gates have not re-run since
- **Gaps accepted**: 0/9
- **Deferred**: 0/9

## Coverage Quality Gate (Stage 3.7)

**Verdict: FAIL** — one blocking finding is left, and only the owner can clear it: every requirement (REQ-001 to REQ-004, REQ-010, REQ-011,
REQ-020 to REQ-022, REQ-030 to REQ-035) was written by the planning pipeline rather than stated by the owner, and await the owner's ratification. Readiness
certification (Stage 4) did not begin, because the gate forbids it on an un-excepted FAIL. Since then the owner has
ratified every requirement one at a time (2026-12-12, and 2026-12-28 for REQ-034 and REQ-035); the gate has not been
re-run.

Fixed after the gate, in this run, and not re-gated:

- The audits could have quoted claims about other workflows into public records. #357–#362 step 7 and AC-6, PRD
  REQ-034 and design C4 step 6 now leave out every claim about a workflow other than `.github/workflows/ci.yml`,
  whatever its verdict, and route it through the private channel `SECURITY.md` names.
- #354 now links each puppeteer-core source line it cites at the 24.3.1 and 25.17.0 tags. #356 titles its links and
  says Node 24 has been in maintenance since 2026-10-20.
- The category sweep ran: PASS-WITH-FINDINGS. The "not applicable" calls fall outside the documented library
  pattern (i18n, observability, recoverability, auth/authz, data concerns). All five were kept on 2026-12-28: none of
  those surfaces exists in a change made of documents, one CI matrix edit and one unit test.

Open non-blocking findings: #354's Context names only the caller's `stop()` where its Specification covers any stop;
D-4's rejection of alternative (b) reads against the routing it applies; the audits judge claims at the current
baseline rather than at each set's scope commit, which interacts with #356; #358 has no route for a false claim
tied to #333 or #334; audit AC-2 samples are graded by the auditor; no item owns the PRD's D1 and G1 measurements;
REQ-035 and #362's routing differ. Two cut candidates, recommended only: the NotChromeHeadlessShell `err.name` line
in #355, and the inventory copy in #354's PR body.

## Artifacts Produced

**Assertion**: 5/6 declared artifacts verified, 1 amended-absent, 0 repaired
**Disposition**: 0 tracked, 5 committed here, 0 ignored, 0 undeterminable, 0 filed — of 5 artifacts (`T+C+G+D` partitions `S`; `F` counts filings and overlaps `G` and `D`)

- **PRD** — `docs/requirements/scope-claims-audit-prd.md` [committed here] — lean profile: EARS
  requirements REQ-030 to REQ-035 (REQ-001 to REQ-022 moved to #354, #355 and #356 on 2026-12-28). `dor_status: failed` on the problem-statement check only (re-run 2026-12-28).
- **Requirements run report** — `docs/briefs/2026-11-15-requirements-corrections.md` [committed here]
- **Solution design** — `docs/design/scope-claims-audit-solution-design.md` [committed here], brief
  `docs/design/scope-claims-audit-brief.md` [committed here] — brief `status: ratified` since 2026-12-28: the
  requirements and D-2 to D-5 are owner-ratified, and D-1 follows from owner-ratified REQ-004.
- **Feature files** — none (amended-absent): every item is prose or configuration work, and each acceptance
  criterion names the command or review that decides it.
- **Scope brief** — `docs/briefs/2026-11-15-scope-corrections.md` [committed here]
- **Work items** — 9 in GitHub Issues: #354–#362 (#362 blocked by #354)
- _No `user-stories` document_ — requirements are EARS; story-shaped work is tracked items.

## Next Steps

- Done: the owner ratified each requirement one at a time (2026-12-12, 2026-12-28) and D-2 to D-5 (2026-12-28), and
  answered Q-9 (comment plus body notice on #339–#342). Q-8 (a red Node 24 cell, #356) was settled as fix first, and
  the five out-of-pattern "not applicable" category calls were kept.
- Next: Stage 3.7 is re-run and Stage 4 certifies #354–#362. The PRD's `dor_status` is `failed` on check 1 until
  the gate is re-run: the owner confirmed its problem statement on 2026-12-29 and its success criteria on 2026-12-28.
- `/do` #354 first once certified; #362 waits for it. #355, #356 and #357–#361 do not depend on it.
- The TypeScript 7 design's Node line stays held behind #335.
