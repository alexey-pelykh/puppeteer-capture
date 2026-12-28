---
type: design-brief
date: 2026-11-15
source: corrections-2026-11-15-solution-design.md
workflow: /scope Stage 2 → /design-solution (autonomous, no person present)
status: ratified
---

# Design Brief: 2026-11-15 Corrections

## Problem

The capture-hang documents and issues #339–#342 say nothing bounds a frame request, yet puppeteer-core rejects every
CDP call after `protocolTimeout` (180 000 ms by default at 24.3.1 … 25.17.0). The README names the missing-arguments
error by its export while `err.name` holds another name. CI never tests Node 24. And the six scope document sets of
2026-11-14 carry unchecked CI, runtime and tooling claims. Readers making the pending capture-hang decisions, library
users and Node 24 users are misled or exposed.

## Key Decisions

1. **D-1** — the premise correction adds a cited paragraph and a per-call bound table, inventories, by reading, every
   sentence in the five files about how long a call waits after a stall, sorts it into one of five kinds, rewords
   the prose ones and adds a per-call note beside the ones inside requirement or decision text. It changes no requirement, decision, option name, error name or default, so no
   pending owner decision is answered. Follows from owner-ratified REQ-004.
2. **D-2** — the error-name fix is documentation plus a test; no public API change
   (owner-ratified 2026-12-28; resolves PRD OQ-5).
3. **D-3** — CI adds `lts/krypton` to `build` (+2 cells) and pins `integration` to Node `26` instead of `lts/*`
   (owner-ratified 2026-12-28).
4. **D-4** — the audit corrects false claims in place only in phantom-required-checks, the one set no pending item
   freezes, and files one issue per false claim in the other five; capture-hang premise rows point at the premise
   item, the TypeScript 7 line at the owner's hold (owner-ratified 2026-12-28; resolves PRD OQ-6, OQ-7).
5. **D-5** — the audit runs as six items, one per set, each writing `docs/audits/{set}-claims-audit.md`
   (owner-ratified 2026-12-28).

## Design Tracks

| Track | Approach | Key trade-off |
|---|---|---|
| Technical Architecture | four independent pull requests, documents and tests only on the recommended routes | correctness of documents over rewriting them |
| Infrastructure (CI) | two `build` cells for Node 24; explicit Node 26 for `integration` | a pinned line needs a commit when Node 28 arrives |
| Security Architecture | security-relevant audit findings routed privately per `SECURITY.md` | the public record is knowingly incomplete on that axis |
| Testing Architecture | command checks for documents and CI, one unit test for the error name | review stands in for automation on the bound table |

## Open Questions

- **PRD OQ-1 to OQ-4** (watchdog default and off-switch, release type, #341 priority, `waitForTimeout()` on stop):
  the premise item records them as questions in the capture-hang documents. Not load-bearing for this design; they
  are the owner's, and deferring them only delays #339–#341.
- **Q-8** (settled: fix first): if a Node 24 cell fails, it is fixed before C3 merges; C3 never lands with a red
  cell. The owner's 2026-11-14 decision that the aggregate `ci-ok` job requires `build` and every integration cell
  (#333, #334) makes a known-red cell block every merge. CI run 40667214538 (2026-10-28) printed `node: v24.21.0` and
  `Tests:       90 passed, 90 total`.
- **Q-9** (owner-ratified 2026-12-28: comment plus body notice): the premise item adds a one-line notice at the top of
  each #339–#342 body, linking its comment (REQ-003, amended).

## Ratification

Product lens CONFIRM; UX lens raised one blocking concern (the premise correction left contradicting sentences),
resolved by the inventory in D-1. The owner ratified every PRD requirement (2026-12-12, 2026-12-28) and D-2 to D-5
(2026-12-28); D-1 follows from owner-ratified REQ-004. No item is built before the owner has ratified the PRD rows it
cites.

## Full Design

[`corrections-2026-11-15-solution-design.md`](corrections-2026-11-15-solution-design.md)
