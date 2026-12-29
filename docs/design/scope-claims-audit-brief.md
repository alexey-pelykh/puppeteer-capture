---
type: design-brief
date: 2026-11-15
source: scope-claims-audit-solution-design.md
workflow: /scope Stage 2 → /design-solution (autonomous, no person present)
status: ratified
---

# Design Brief: Scope-Document Claim Audit

Re-scoped 2026-12-28 to the audit design, after the owner split the 2026-11-15 corrections by domain. D-1 lives in
#354, D-2 in #355 and D-3 in #356.

## Problem

The six scope document sets of 2026-11-14 carry unchecked CI, runtime and tooling claims. The owner confirmed the PRD's problem
statement (§ 2) on 2026-12-29.

## Key Decisions

1. **D-4** — the audit corrects false claims in place only in phantom-required-checks, the one set no pending item
   freezes, and files one issue per false claim in the other five; capture-hang premise rows point at the premise
   item, the TypeScript 7 line at the owner's hold (owner-ratified 2026-12-28; resolves PRD OQ-6, OQ-7).
2. **D-5** — the audit runs as six items, one per set, each writing `docs/audits/{set}-claims-audit.md`
   (owner-ratified 2026-12-28).
3. **Stop rule** — each audit stops itself. An audit stops, records what it found, and returns to the owner when its
   own set needs rework beyond line corrections, or its claims outgrow one reviewable change; the other audits go on
   (PRD § 3, owner-ratified 2026-12-28).

## Design Tracks

| Track | Approach | Key trade-off |
|---|---|---|
| Technical Architecture | six items, one record per set (D-5) | correctness of documents over rewriting them |
| Security Architecture | security-relevant audit findings routed privately per `SECURITY.md` | the public record is knowingly incomplete on that axis |
| Testing Architecture | review of each record's shape and routing, and a diff check on each audit PR | review stands in for automation |

## Open Questions

- **PRD OQ-6, OQ-7** (audit routing): resolved by D-4, owner-ratified 2026-12-28.

## Ratification

Product lens CONFIRM; UX lens raised blocking concerns, resolved on its second re-check (design § 17). The owner
ratified every audit requirement (2026-12-12, 2026-12-28) and D-4 and D-5 (2026-12-28). No item is built before the
owner has ratified the PRD rows it cites.

## Full Design

[`scope-claims-audit-solution-design.md`](scope-claims-audit-solution-design.md)
