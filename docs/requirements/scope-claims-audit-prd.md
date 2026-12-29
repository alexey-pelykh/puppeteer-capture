---
scope: Checking the CI, runtime and tooling claims in the six 2026-11-14 scope sets against their sources
created: 2026-11-15
profile: lean
formulation:
  technical-architecture: complete
  security-architecture: complete
  testing-architecture: complete
features:
  claim-audit: {stage: designed, tracks: [technical-architecture, security-architecture, testing-architecture]}
artifacts:
  design-doc: docs/design/scope-claims-audit-solution-design.md
  design-brief: docs/design/scope-claims-audit-brief.md
dor_status: passed
---

# Scope-Document Claim Audit: CI, Runtime and Tooling Claims in the Six 2026-11-14 Scope Sets — Product Requirements Document

**Version**: 1.3
**Created**: 2026-11-15
**Last Updated**: 2026-12-29
**Status**: Requirements ratified — the owner ratified every requirement one at a time on 2026-12-12 and 2026-12-28 (§ 14). The owner confirmed the success criteria (§ 4) on 2026-12-28. The owner confirmed the problem statement (§ 2) on 2026-12-29; the Readiness gate is re-run next. Captured in autonomous mode on 2026-11-15; see § 8, § 12 and § 14. Split by domain on 2026-12-28 by the owner's decision (§ 16).
**Baseline**: `alexey-pelykh/puppeteer-capture` at `482eed3` (on `origin/main`), read 2026-11-15T07:55Z
**Sources**:
- S1 — the scope run's working document, kept outside the repository (Stage 0, 2026-11-15): § Candidate findings, § Owner checkpoint, § Corpus Read.
- S2 — owner checkpoint answers of 2026-11-15, recorded in S1 § Owner checkpoint: the four selected findings, the corrective classification, the hold on the TypeScript 7 doc line.
- S3 — facts re-run by this stage on 2026-11-15 (commands and printed lines in § 2 Evidence).

S1 is local, gitignored scratch. Every fact this PRD relies on is restated in-band below, so the document does not
depend on it.

> **Provenance note.** No person was present during capture. The owner selected the four findings and confirmed
> them as corrective work (S2). Every requirement below is pipeline-authored (`AI-inferred-expansion`), and the
> owner ratified each one at a time: REQ-030 to REQ-033 on 2026-12-12, REQ-034 and REQ-035 on 2026-12-28 (§ 14).
> The problem statement and success criteria are normally the owner's to author; they were composed from the
> sources. The owner confirmed the success criteria (§ 4) on 2026-12-28 and the problem statement (§ 2) on
> 2026-12-29.

> **Split by domain (2026-12-28).** The owner split the 2026-11-15 corrections by domain. REQ-001 to REQ-004 now
> live in #354, REQ-010 and REQ-011 in #355, and REQ-020 to REQ-022 in #356. This PRD keeps the claim audit
> (REQ-030 to REQ-035). § 14 points at each moved requirement.

## 1. TL;DR

The six scope document sets committed on 2026-11-14 contain claims about CI, runtime and tooling behaviour that
nobody checked against their source; two such claims are already known to be false. The deliverable is the claim
audit: six tracked work items, one per set (#357–#362). It does not decide any of the owner decisions still pending
on the capture-hang, dependency-alert or TypeScript 7 work.

## 2. Problem Statement

**Owner-confirmed 2026-12-29**.

The six 2026-11-14 scope sets carry CI, runtime and tooling claims that nobody checked against their source; two are
known false; the owner's pending decisions on #332, #335, #338, #347 and the capture-hang choices rest on those
documents.

- **Evidence** (S3, re-run 2026-11-15 at `482eed3` unless stated):
  - **Unchecked claims in scope documents.** The six 2026-11-14 sets (§ 10.4) total several thousand lines across
    `docs/requirements/`, `docs/design/`, `docs/briefs/` and `docs/features/`. Two claims in them are already known
    false: the hang premise (its evidence is in #354), and `docs/design/typescript-7-adoption-solution-design.md:25`,
    whose Node clause reads "CI runs on `ubuntu-24.04` and `windows-2022`, Node `lts/jod`" while the integration job runs
    `lts/*`. The second is held (§ 3).

## 3. Boundaries

- **Appetite**: small batch — six set audits, one per set (D-5), over several thousand lines of committed
  documents. Hours of hands-on work per item.
  Circuit breaker: each audit stops itself. An audit stops, records what it found, and returns to the owner when its
  own set needs rework beyond line corrections, or its claims outgrow one reviewable change; the other audits go on.
  (Owner-ratified 2026-12-28.)
- **Out of scope, not yet**:
  - The TypeScript 7 doc line (`docs/design/typescript-7-adoption-solution-design.md:25`). **Held** by the owner
    behind the TypeScript 7 decision (#335). No requirement here corrects it; the audit records it and leaves it.
  - A finding about a dangling section reference in the operator's own Claude configuration. It lives in another
    repository and is tracked there.
- **Explicitly not building**:
  - Rewriting the six scope document sets. The audit checks claims and routes corrections; it does not restyle.

## 4. Success Criteria

The owner confirmed these success criteria on 2026-12-28. L1, G2 and D2 moved to #354, L2 to #355 and L3 to #356 on
2026-12-28 (owner decision: split by domain).

- **Serves**: the documents say what the code and CI actually do.
- **Leading indicators (within two weeks of each item merging)**:
  - L4 `AuditComplete`: each of the six sets has its own record under `docs/audits/`, and every row cites a source.
- **Lagging indicators (30 / 60 days)**:
  - G1 `FalseClaimsOpen`: number of claims the audit judged false that have neither a correction merged nor an
    open tracked item. Goal 0 at 30 days.
- **Decision gates**:
  - D1: if the audit judges false at least one claim in two or more sets other than capture-hang and TypeScript 7,
    the owner decides whether the scoping process needs a claim-verification step (a change outside this
    repository).

## 5. Proposed Solution

Sketch altitude; the design belongs to the solution design document.

- **Claim audit**: list every CI, runtime or tooling claim in the six sets with its source and verdict, and route
  each false one to a correction or a tracked item.

## 6. Risks and Mitigations

R1 and R2 moved to #354, R3 to #355 and R4 to #356 on 2026-12-28 (owner decision: split by domain).

| ID | Risk | L | I | Mitigation |
|---|---|---|---|---|
| R5 | The audit grows into a rewrite of six document sets | M | M | § 3 circuit breaker; REQ-031 routes corrections instead of applying them all |
| R6 | The audit edits a document whose correction waits on a pending owner decision | M | H | REQ-032 |
| R7 | The audit record discloses a security-sensitive finding in a public document | L | H | REQ-034 |

## 7. Dependencies

- #335 (TypeScript 7; holds `docs/design/typescript-7-adoption-solution-design.md:25`).
- #332, #338, #347 (their doc sets are in the audit; their decisions are pending).

## 8. Open Questions

The owner answered OQ-6 and OQ-7 on 2026-12-28 by ratifying design decision D-4. OQ-1 to OQ-4 (still open) moved
to #354 and OQ-5 to #355 on 2026-12-28 (owner decision: split by domain).

| ID | Question | Pending decision it touches | Default if unanswered |
|---|---|---|---|
| OQ-6 | Should the audit correct false claims in its own change, or file one item per false claim? | none pending | Answered: correct in the audit's own change in phantom-required-checks only; file one new issue per false claim in the other five sets (design D-4, owner-ratified 2026-12-28) |
| OQ-7 | Claims in the deepmerge, minimatch, TypeScript 7, capture-hang and bump-invariants sets whose correction would pre-empt a pending decision (#332, #338, #335, capture-hang calls, #347): record only, or also file? | #332, #338, #335, #347, capture-hang calls | Answered: record, and file one new issue per false claim, linked to the pending decision; leave the document unchanged (design D-4, owner-ratified 2026-12-28) |

## 10. Requirements

Object model omitted by the lean profile. Objects named here: the **scope document sets** (§ 10.4), and the **audit
record**.

EARS pattern noted after each statement.

§ 10.1 Hang premise moved to #354, § 10.2 Error name to #355 and § 10.3 Node lines to #356 on 2026-12-28 (owner
decision: split by domain). The section number § 10.4 is kept so existing references stay valid.

### 10.4 Scope-document claim audit {#feature-claim-audit}

The six sets, as committed at `482eed3`:

| Set | Files |
|---|---|
| bump-invariants-unchecked | `docs/requirements/bump-invariants-unchecked-prd.md`, `docs/design/bump-invariants-unchecked-solution-design.md`, `docs/design/bump-invariants-unchecked-design-brief.md`, `docs/briefs/2026-11-14-scope-bump-invariants-unchecked.md`, `docs/features/bump-invariants-checker.feature.md`, `docs/features/bump-puppeteer-precommit-check.feature.md` |
| minimatch-alert | `docs/requirements/minimatch-alert-prd.md`, `docs/requirements/minimatch-alert-requirements-brief.md`, `docs/design/minimatch-alert-solution-design.md`, `docs/design/minimatch-alert-brief.md`, `docs/briefs/2026-11-14-scope-minimatch-alert.md` |
| deepmerge-alert | `docs/requirements/deepmerge-alert-prd.md`, `docs/design/deepmerge-alert-solution-design.md`, `docs/design/deepmerge-alert-brief.md`, `docs/briefs/2026-11-14-scope-deepmerge-alert.md` |
| typescript-7-blocked | `docs/requirements/typescript-7-toolchain-prd.md`, `docs/requirements/typescript-7-toolchain.feature.md`, `docs/design/typescript-7-adoption-solution-design.md`, `docs/design/typescript-7-adoption-brief.md`, `docs/briefs/2026-11-14-scope-typescript-7-blocked.md` |
| capture-hang | `docs/requirements/capture-hang-prd.md`, `docs/requirements/capture-hang.feature.md`, `docs/design/capture-hang-solution-design.md`, `docs/design/capture-hang-brief.md`, `docs/briefs/2026-11-14-scope-capture-hang.md` |
| phantom-required-checks | `docs/requirements/phantom-required-checks-prd.md`, `docs/requirements/phantom-required-checks.feature.md`, `docs/design/phantom-required-checks-solution-design.md`, `docs/design/phantom-required-checks-brief.md`, `docs/briefs/2026-11-14-scope-phantom-required-checks.md` |

- **REQ-030**: The audit record shall list every claim about CI, runtime or tooling behaviour in the six sets, each with its `file:line`, the claim quoted, the source checked (a `file:line` at a named revision, a command with the line it printed, or a vendor document with its version or retrieval date), and a verdict of `holds`, `false` or `unverifiable`. *(ubiquitous)*
  - AC: Given a set's audit record, When read, Then its header names the set, its scope commit and the audit baseline, and every row carries `file:line`, the claim quoted, its kind, the source checked, the version checked, the verdict and the routing, BUT NOT a `holds` or `false` verdict with no cited source.
- **REQ-031**: When the audit judges a claim `false`, the claim shall be corrected in a merged change, or covered by an open tracked item that quotes it, or — for a claim the owner holds — marked with that hold, or — for a claim REQ-034 covers — routed privately per `SECURITY.md`, and the audit record shall name which (owner amendment 2026-12-29: REQ-034 wins). *(event-driven)*
  - AC: Given the audit record, When each `false` row is read, Then it names the pull request that corrects it (`corrected in PR #N`), an open issue `#N`, the premise-correction item, or the owner's hold, BUT NOT a `false` row with none of these.
- **REQ-032**: If a claim belongs to a document whose correction would pre-empt a pending owner decision (#332, #335 including the held TypeScript 7 doc line, #338, #347, or the pending capture-hang decisions), then the audit shall record the claim and its verdict and leave the document unchanged. *(unwanted behaviour)*
  - AC: Given an audit pull request, When `git diff --stat` against its base runs, Then it modifies only its own record under `docs/audits/` and, for the phantom-required-checks set alone, lines of that set's files, BUT NOT the omission of the other sets' false claims from their records, except a claim REQ-034 covers (owner amendment 2026-12-29).
- **REQ-033**: Where a claim concerns a tool, library or service whose behaviour depends on its version, the audit shall check it at the version the subject uses at the audit's baseline, and at the oldest version the subject supports when the claim covers a range. *(optional feature)*
  - AC: Given a row about puppeteer, Node or a GitHub Action, When read, Then it names the version(s) checked, BUT NOT only the newest version for a claim that covers the CI matrix.
- **REQ-034**: If the audit finds a claim about a GitHub Actions workflow other than `.github/workflows/ci.yml`, whatever its verdict, or a claim whose correction would describe a security weakness, then the audit record and every issue the audit files shall leave it out, and the claim shall be reported through the private channel `SECURITY.md` names. *(unwanted behaviour)*
  - AC: Given the audit record, When read, Then it states that security-relevant findings were routed per `SECURITY.md`, BUT NOT any such finding itself.
- **REQ-035**: The capture-hang premise claims and the TypeScript 7 doc line shall appear in the audit record by reference to the item or hold that owns them, not as new correction items. A capture-hang premise claim that the premise-correction item's committed inventory does not list gets one new issue that quotes it and links that item (owner amendment 2026-12-29). *(ubiquitous)*
  - AC: Given the capture-hang and typescript-7-blocked records, When read, Then those rows name the premise-correction item and the hold respectively, BUT NOT a second item for the same claim.

## 12. Assumption Registry

A-1 and A-2 moved to #354, and A-3 and A-4 to #356, on 2026-12-28 (owner decision: split by domain).

| ID | Assumption | Type | Confidence | Evidence | Validation plan | Risk if wrong |
|---|---|---|---|---|---|---|
| A-5 | The six sets hold few enough CI/runtime/tooling claims for one audit item | scope | 🟡 | several thousand lines; claim density unknown | Stage 3 granularity evaluation | the audit item splits; falsified at Stage 3, split into one item per set (#357–#362) |
| A-6 | The appetite (small batch) holds | scope | 🟡 | pipeline-proposed | The owner ratified the stop rule "each audit stops itself" (§ 3) on 2026-12-28, inside a question that stated the small-batch size as fact; the size itself was not put to the owner | rescoping |

## 14. Source Traceability

`user-stated` is reserved for the owner's 2026-11-15 checkpoint answers (S2). Every requirement below is
pipeline-authored, and the owner ratified each one at a time, on the date in the `Ratified` column.

| Req ID | Source | Object | Feature | Layer | Confidence | Origin | Ratified |
|---|---|---|---|---|---|---|---|
| REQ-030 | S1 § Seed enrichment Bucket 3, S2 | audit record | claim-audit | functional | 🟢 | AI-inferred-expansion | owner 2026-12-12 |
| REQ-031 | S2 | audit record | claim-audit | functional | 🟢 | AI-inferred-expansion | owner 2026-12-12; amendment owner 2026-12-29 (REQ-034 wins) |
| REQ-032 | S2 (hold; pending decisions) | audit record | claim-audit | constraint | 🟢 | AI-inferred-expansion | owner 2026-12-12; AC amendment owner 2026-12-29 (REQ-034 wins) |
| REQ-033 | S3 (the Stage 0 finding cited only 25.17.0) | audit record | claim-audit | constraint | 🟢 | AI-inferred-expansion | owner 2026-12-12 |
| REQ-034 | `SECURITY.md` | audit record | claim-audit | constraint | 🟢 | AI-inferred-expansion | owner 2026-12-28 |
| REQ-035 | S2 | audit record | claim-audit | constraint | 🟢 | AI-inferred-expansion | owner 2026-12-28; amendment owner 2026-12-29 (missed premise claim) |

Moved requirements (each row, with its ratification date, now lives in the issue named):

- REQ-001: moved to #354 on 2026-12-28 (owner decision: split by domain)
- REQ-002: moved to #354 on 2026-12-28 (owner decision: split by domain)
- REQ-003: moved to #354 on 2026-12-28 (owner decision: split by domain)
- REQ-004: moved to #354 on 2026-12-28 (owner decision: split by domain)
- REQ-010: moved to #355 on 2026-12-28 (owner decision: split by domain)
- REQ-011: moved to #355 on 2026-12-28 (owner decision: split by domain)
- REQ-020: moved to #356 on 2026-12-28 (owner decision: split by domain)
- REQ-021: moved to #356 on 2026-12-28 (owner decision: split by domain)
- REQ-022: moved to #356 on 2026-12-28 (owner decision: split by domain)

## 15. Cross-Cutting and Non-Functional Concerns

### 15.1 Security
- REQ-034 keeps security-relevant findings out of public documents and routes them per `SECURITY.md`.
- No item touches secrets, permissions or workflow triggers.

### 15.2 Compliance and Regulatory
N/A — open-source documentation; no regulated data or obligation is touched.

### 15.3 Reliability and Observability
- Claim fidelity — TAG `FalseClaimsOpen`; SCALE: claims judged false with no merged correction and no open item;
  METER: the audit record's `false` rows checked against `gh issue view` and `git log`; GOAL: 0 at 30 days.

### 15.4 Performance and Scalability
N/A — the audit changes documents and files issues only. The Node-line cell budget moved to #356 on 2026-12-28.

### 15.5 Operational
- Every item is executed by `/do` in a pull request; `/scope` edits none of the affected files.
- Rollback: each item is a revert of its own commit.

### 15.6 Lifecycle
- The audit record is a dated snapshot at its baseline; it is not maintained after the corrections land.

## 16. Change Log

| Version | Date | Change | Rationale | Impact |
|---|---|---|---|---|
| 1.0 | 2026-11-15 | Created from the 2026-11-15 findings and the owner's checkpoint answers | Corrective route (owner-confirmed) | New PRD; feeds `/design-solution` |
| 1.1 | 2026-12-28 | Owner ratification applied: every requirement ratified (§ 14); REQ-003 amended to add a body notice (Q-9); § 3 circuit breaker made per set (A-6); OQ-5 to OQ-7 answered by D-2 and D-4; DoR re-run, `failed` on check 1 | Owner ratification sitting, 2026-12-12 and 2026-12-28 | OQ-1 to OQ-4 stay open |
| 1.2 | 2026-12-28 | Split by domain: renamed from `corrections-2026-11-15-prd.md`; REQ-001 to REQ-004 (with L1, G2, D2, A-1, A-2, OQ-1 to OQ-4, R1, R2 and the premise evidence) moved to #354; REQ-010 and REQ-011 (with L2, OQ-5, R3) to #355; REQ-020 to REQ-022 (with L3, A-3, A-4, R4) to #356; § 2 replaced by the audit's problem, awaiting owner confirmation; `dor_status` `failed` on check 1 | Owner decision "Split by domain", 2026-12-28 | This PRD holds REQ-030 to REQ-035; § 14 points at each moved requirement; OQ-1 to OQ-4 stay open in #354 |
| 1.3 | 2026-12-29 | Owner confirmed § 2. Owner amendments: REQ-031 and REQ-032's check defer to REQ-034 for claims REQ-034 covers; REQ-035 gives a premise claim the premise-correction item's inventory missed its own new issue. Coverage-gate fixes applied. | Owner answers of 2026-12-29 and the coverage-gate findings | `dor_status` re-run by an independent judge: passed |
## Readiness (Definition of Ready, `/capture-requirements` § dor-gate)

`dor_status: passed`. Re-run on 2026-12-29 by an independent judge in a fresh context, after the owner confirmed § 2:
1 validated problem statement pass (owner-confirmed 2026-12-29); 2 explicit out-of-scope pass; 3 success and telemetry
metrics pass (owner-confirmed 2026-12-28); 4 non-functional concerns pass; 5 feature completeness N/A (lean profile);
6 requirement provenance pass (REQ-030 to REQ-035 owner-ratified, with the owner's 2026-12-29 amendments).

The table below is the run of 2026-12-28 before the split, kept as the record of that run. It graded the PRD while it
still held all four findings.

Re-run on 2026-12-28, after the owner's ratification, by a reviewer in a fresh context that read this document in
full.

| Check | Result | Note |
|---|---|---|
| 1 Validated problem statement | **FAIL** | § 2 has content: current state, affected users, why now, evidence re-run at `482eed3`. But the framing was composed autonomously, and the provenance note under the header says it is still ratification-pending; no owner answer validates it. The 2026-11-15 run graded this check `pass (content)` on the same facts |
| 2 Explicit out-of-scope | pass | § 3, four deferrals and three never-builds |
| 3 Success and telemetry metrics | pass | leading L1–L4, lagging G1–G2, gates D1–D2 |
| 4 Non-functional concerns | pass | § 15, every subsection content or N/A with rationale |
| 5 Feature completeness | N/A | lean profile omits § 13 by declaration |
| 6 Requirement provenance | pass | all fifteen requirements are pipeline-authored and each is owner-ratified one at a time (§ 14); REQ-003's amendment comes from the owner's 2026-12-28 answer to Q-9 |

Verdict of that 2026-12-28 run: `failed` on check 1 only. The owner's confirmations (§ 4 on 2026-12-28, § 2 on
2026-12-29) and the 2026-12-29 re-run above cleared it.
