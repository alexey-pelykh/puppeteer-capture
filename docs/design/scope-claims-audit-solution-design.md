# Solution Design: Scope-Document Claim Audit (CI, runtime and tooling claims in the six 2026-11-14 scope sets)

**Created**: 2026-11-15
**PRD**: [`docs/requirements/scope-claims-audit-prd.md`](../requirements/scope-claims-audit-prd.md) (`dor_status: failed` — check 1, set before the owner confirmed the audit problem statement on 2026-12-29; the gate is re-run next; the owner confirmed the success criteria on 2026-12-28; every requirement is owner-ratified)
**Baseline**: `482eed3` (on `origin/main`), 2026-11-15
**Mode**: autonomous (no person present). Every decision below was written as an author-chosen default. The owner
ratified D-4 and D-5 on 2026-12-28 (§ 12). The design was put to the two ratification lenses (§ 17).
**Split by domain (2026-12-28)**: renamed from `corrections-2026-11-15-solution-design.md`. By the owner's decision,
C1 and D-1 moved to #354, C2 and D-2 to #355, and C3 and D-3 to #356, each with its building blocks, tests, risks
and open questions. This design keeps C4, the claim audit.

Tracks run: Technical Architecture, Security Architecture (disclosure only), Testing Architecture. Not run, with the
signal absent: Data Architecture (no persistent data), UX/IA, UX Prototype and UI/Visual (no interface), API Design
(no API change), Performance Architecture (no latency target), Integration (no external system).

## 1. Goals and Drivers

- G4: six audit records, one per 2026-11-14 set, list every CI, runtime and tooling claim in the sets with source and
  verdict, and every false claim is corrected, tracked or held (REQ-030–REQ-035).

G1 to G3 moved to #354, #355 and #356 on 2026-12-28.

## 1b. Non-Goals

- Any answer to a pending owner decision: watchdog default and off-switch, option and error names, `stop()` after a
  stall, release type, #341 priority, `waitForTimeout()` on stop, #332, #335, #338, #347.
- Editing existing issue bodies, titles, labels or states.
- Correcting `docs/design/typescript-7-adoption-solution-design.md:25` (held by the owner behind #335).

## 2. Constraints

- `/scope` writes planning documents only; every change here is executed later by `/do` in a pull request.
- The repository is public and `SECURITY.md` forbids public disclosure of vulnerabilities (REQ-034).
- Commit messages `(type) description`, no issue numbers; `Closes #N` in PR bodies (project `CLAUDE.md`).

## 3. Context and Scope

| Change | Files touched | External systems |
|---|---|---|
| C4 claim audit | one new audit record; line corrections in free sets; new issues for claims in held or pending sets | GitHub Issues |

C1 and C4 both read the capture-hang set; C4 references C1 (now #354) for that set (REQ-035) and edits none of its
files.

## 4. Solution Strategy

### C4 — claim audit

C4 runs as six items, one per set (§ 12, D-5). The Stage 3 granularity evaluation split it by set: the six sets
together hold more claims than one reviewable change can carry, and each set can be audited on its own. A set is
exactly the files its 2026-11-14 scope commit added (`git show --name-only --format= {commit}`):

| Set | Scope commit | Pending item that freezes its text |
|---|---|---|
| deepmerge-alert | `d45a98b` | #332 |
| phantom-required-checks | `b1206f7` | none |
| minimatch-alert | `f5fb700` | #338 |
| typescript-7-blocked | `425ccb0` | #335, and the owner's hold on the TypeScript 7 doc line |
| bump-invariants-unchecked | `36aa730` | #347 |
| capture-hang | `482eed3` | the pending capture-hang decisions (#339–#342) |

**The record.** Each set's record is its own file, `docs/audits/{set}-claims-audit.md` (the repository has no
`docs/audits/` yet; one file per set lets the six items merge in any order without conflicts). Its header carries:
the set name, the set's scope commit, the audit baseline (`git rev-parse --short HEAD` and
`date -u +%Y-%m-%dT%H:%M:%SZ` at the start of the audit), the extraction command and its hit count, the versions
checked, and one sentence saying any security-relevant finding was routed per `SECURITY.md`. Each row carries
eight fields:

| Field | Content |
|---|---|
| `#` | row number |
| `file:line` | where the claim sits, at the set's scope commit |
| claim | the sentence, quoted |
| kind | `CI`, `runtime` or `tooling` |
| source checked | a `file:line` at a named revision, a command with the line it printed, or a vendor document with its version or retrieval date |
| version checked | the version or versions the source was read at (REQ-033), or `n/a` |
| verdict | `holds`, `false` or `unverifiable` |
| routing | `—` for `holds`; see step 5 for the others |

1. Pin the audit baseline and record it in the record's header.
2. In the set, walk every file and extract each sentence that asserts how CI, a runtime (Node,
   Chrome, puppeteer) or a tool (npm, Jest, ts-jest, TypeScript, Dependabot, GitHub Actions, `gh`) behaves. A
   decision, a recommendation or a requirement is not a claim; a statement of current behaviour it rests on is.
3. Check each claim at its source: repository files at the baseline, a command run with its printed line, or a
   vendor document with version or retrieval date. Version-dependent claims are checked at the version the subject
   uses and at the oldest supported (REQ-033) — for puppeteer, `24.3.1` and the current pin.
4. Verdict per row: `holds`, `false` or `unverifiable` (with the reason, and the check that would settle it).
5. Route each row that is not `holds` (D-4). The set table above decides, so the executor never judges which set
   is free:
   - **phantom-required-checks** (no pending item): correct a `false` line in the audit's own PR; its routing
     reads `corrected in PR #N`, the audit PR's own number, which exists once the PR is opened.
   - **The other five sets**: leave every document unchanged (REQ-032). File one new issue per `false` claim that
     quotes it and links the pending item (`Related: #N`); its routing names that issue.
   - **By reference, no new item** (REQ-035): a capture-hang premise row names the premise item only where that
     item's committed inventory lists the line (so the capture-hang audit runs after the premise item merges); a premise claim the inventory lacks is a `false` row of a frozen set,
     and gets its own new issue that links the premise item. The TypeScript 7
     doc line (`docs/design/typescript-7-adoption-solution-design.md:25`) gets one row, which quotes only its Node-line
     clause about `.github/workflows/ci.yml` and reads `held: the owner's TypeScript 7 call (#335)`. Any clause of
     that line about another workflow gets no row and is routed per step 6.
   - **`unverifiable`**: where an open issue's acceptance criteria or specification rest on the claim, file one
     issue per such row (`Related:` that issue) and name it; otherwise the routing reads `recorded`.
6. Leave out of the record and of every issue the audit files, whatever the verdict, each claim about a GitHub Actions workflow other than `.github/workflows/ci.yml` and each claim whose correction would describe a security weakness; route them privately per `SECURITY.md` (REQ-034).
7. Circuit breaker (PRD § 3): if a set needs rework beyond line corrections, or its claims outgrow one reviewable
   record, stop and report rather than widen the item.

## 5. Building Blocks

CB-1 to CB-4 moved to #354, CB-5 to CB-7 to #355, and CB-8 to CB-10 to #356 on 2026-12-28.

| Component | Kind | Change | Requirements |
|---|---|---|---|
| CB-11 audit records | six committed documents, `docs/audits/{set}-claims-audit.md`, one per set | C4 | REQ-030, REQ-033, REQ-034, REQ-035 |
| CB-12 false-claim routing | line corrections and new issues | C4 | REQ-031, REQ-032 |

No entity model: no persistent data.

## 6. Runtime View

### 6b System interactions

- C4 has no runtime; its only interaction is `gh issue create`.

## 11. Crosscutting Concepts

### Security
- REQ-034: C4's executor keeps security-relevant claims out of the audit record and the new issues, and reports them
  through the private channel `SECURITY.md` names. The record carries one sentence saying such findings were routed
  that way, and nothing more.

### Master test plan (Testing Architecture)

Scope: C4, the claim audit. Its verification is review and a command with an expected output.

| Capability | Risk | Verification | Level | Bound to |
|---|---|---|---|---|
| CAP-AUDIT-SHAPE | a claim row lacks a source or verdict | review: per set, the header fields and the eight row fields of § 4 C4 | review | REQ-030, REQ-033 |
| CAP-AUDIT-ROUTING | a false claim left untracked | every `false` row names `corrected in PR #N`, an issue, the premise item or the hold; every `unverifiable` row names an issue or `recorded` | review | REQ-031, REQ-035 |
| CAP-AUDIT-NO-EDIT | a held/pending document edited | `git diff --stat {base}...HEAD` of each audit PR: only `docs/audits/{set}-claims-audit.md`, plus, for phantom-required-checks alone, lines of that set's files | config check | REQ-032 |
| CAP-DISCLOSURE | a security finding in public | review of the record and new issues | review | REQ-034 |

Quality gates: C4 passes its document checks and a review. No AI component: the plan's AI/LLM section is N/A.

## 12. Architecture Decisions

D-1 moved to #354, D-2 to #355 and D-3 to #356 on 2026-12-28, each with its § 12b alternatives.

| ID | Decision | Alternatives | Why | Status |
|---|---|---|---|---|
| D-4 | C4 corrects false claims in place only in phantom-required-checks, the one set no pending item freezes, and files one issue per false claim in the other five | (b) file an issue for every false claim; (c) correct everything in place; (d) decide per line whether a pending decision covers it | (b) adds an issue for each one-line fix in the free set, where D-4 fixes them in place; (c) breaks REQ-032; (d) leaves the executor to judge what the owner's pending calls cover, which is the judgment REQ-032 exists to withhold | owner-ratified 2026-12-28 (resolves PRD OQ-6, OQ-7) |
| D-5 | C4 runs as six items, one per set, each writing its own record `docs/audits/{set}-claims-audit.md` | (b) one item and one record with a section per set; (c) one issue comment per set | (b) exceeds one reviewable change, and six PRs appending to one file conflict; (c) a comment is not reviewable alongside the corrections and is not a dated committed snapshot (PRD § 15.6) | owner-ratified 2026-12-28 |

## 12b. Alternatives Considered and Drawbacks

- D-4's drawback: corrections in free sets ride in the audit PR, so that PR mixes a new record with edits; reviewers
  read the record's `false` rows against the diff.

## 13. Quality Requirements

| Attribute | Target | Met by |
|---|---|---|
| Claim fidelity (`FalseClaimsOpen`) | 0 false claims with no correction, item or hold at 30 days | D-4, CAP-AUDIT-ROUTING |

## 14. Risks and Open Questions

### Feasibility

| Component | Verdict | Basis |
|---|---|---|
| CB-11, CB-12 | FEASIBLE | six sets of reading, one item each; bounded by the PRD § 3 circuit breaker |

### Risk register

RK-1 and RK-2 moved to #354, RK-3 to #355 and RK-5 to #356 on 2026-12-28.

| ID | Risk | L | I | Score | Mitigation |
|---|---|---|---|---|---|
| RK-4 | The audit's claim density is higher than one PR can carry | 2 | 2 | 4 MEDIUM | circuit breaker; Stage 3 granularity evaluation may split per set |
| RK-6 | A security-relevant claim reaches a public record | 1 | 3 | 3 LOW | REQ-034, CAP-DISCLOSURE |

No HIGH risks. No rabbit holes: each change survives a tenfold overrun of any one part except CB-11, which the
circuit breaker bounds.

### Open questions

PRD OQ-1 to OQ-4 and Q-9 moved to #354, PRD OQ-5 to #355, and Q-8 to #356 on 2026-12-28.

| ID | Question | Load-bearing for this design? |
|---|---|---|
| PRD OQ-6, OQ-7 | audit routing | Resolved by D-4, owner-ratified 2026-12-28 |

## 15. Glossary

| Canonical name | Definition | Aliases by track |
|---|---|---|
| audit record | CB-11 | Testing: CAP-AUDIT-SHAPE |
| free set / held set | a scope doc set (or line) with no / with a pending owner decision or hold | none |

## 16. Requirement-to-Track Coverage Matrix

| Requirement | Tracks | Covered at | Capability | Status |
|---|---|---|---|---|
| REQ-030 | Technical, Testing | § 4 C4 steps 1–4, CB-11 | CAP-AUDIT-SHAPE | covered |
| REQ-031 | Technical | § 4 C4 step 5, CB-12, D-4 | CAP-AUDIT-ROUTING | covered |
| REQ-032 | Technical | § 4 C4 step 5 | CAP-AUDIT-NO-EDIT | covered |
| REQ-033 | Technical, Testing | § 4 C4 step 3 | CAP-AUDIT-SHAPE | covered |
| REQ-034 | Security | § 11 Security, § 4 C4 step 6 | CAP-DISCLOSURE | covered |
| REQ-035 | Technical | § 4 C4 step 5 | CAP-AUDIT-ROUTING | covered |

No UNCOVERED rows.

## 16b. Element-to-Requirement Backward-Coverage Matrix

No UX track ran, so there are no screens or calls to action, and no entities. The tracked elements are the building
blocks.

| Element | Type | Traces to | Provenance | Status |
|---|---|---|---|---|
| CB-11 | component | REQ-030, REQ-033, REQ-034, REQ-035 | § 5 | traced |
| CB-12 | component | REQ-031, REQ-032 | § 5 | traced |

No PHANTOM rows. Every traced requirement is owner-ratified (PRD § 14: 2026-12-12, and 2026-12-28 for REQ-034 and
REQ-035).

## 17. Ratification

Two lenses read the PRD and this document on 2026-11-15, each in its own context. No person was present then. On
2026-12-28 the owner ratified D-4 and D-5. The design's status is `ratified`. The lens table below is the record of
the 2026-11-15 review of the whole design, before the split; what it raised about C1, C2 and C3 is already applied
in the text that moved to #354, #355 and #356.

| Lens | Verdict | What it raised | What changed |
|---|---|---|---|
| Product | CONFIRM | the premise grep would match this run's own documents; it missed `feature.md:29` and the CI-stall clause; which audit sets are free was left to the executor; the error-name test could remove a flag #352 deletes; the README entry could read as a naming rule; no item should be built before the owner ratifies | the grep runs over the five files; C1 step 3 inventory and the stall review; the set table names the one free set (D-4); the test omits `--enable-begin-frame-control`; the README text sets no rule; the gate below |
| UX | BLOCKING-CONCERN; first re-check STILL-BLOCKING; second re-check RESOLVED | C1 corrected one sentence and left other "unbounded" sentences contradicting it with nothing saying which wins; the `0` cells lacked citations; the audit record had no path, header or full row schema; `unverifiable` rows had no next step; a row could not name a commit not yet merged; only one README error entry would state its `err.name` | C1 steps 2–3: the paragraph says `start()` stays endless; the inventory is built by reading, with the search only a seed; five kinds; per-call notes that cite a table row, on their own line; the inventory committed beside the table; an independent full-read review in CAP-PREMISE; a fourth table row for `start()` setup calls; citations added; § 4 C4 gives the path, header and eight fields; step 5 routes `unverifiable` rows and uses `corrected in PR #N`; both README entries state `err.name` |

**Build gate.** The owner ratified every PRD § 14 row, one at a time, on 2026-12-12 and 2026-12-28. The PRD's
`dor_status` stays `failed`, on check 1 only, until the gate is re-run: the owner confirmed the audit problem
statement on 2026-12-29 (the success criteria were confirmed on 2026-12-28). `/do`
confirms the owner has ratified the PRD § 14 rows an item cites before it builds that item.
