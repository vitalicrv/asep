# Implementation Plan: ASEP v1 Slice (approved brief to recorded evidence entry)

**Branch**: `pilot-001/p001-005-v1-slice-spec` | **Date**: 2026-12-04 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `docs/evidence/pilot-001/P001-005/spec.md`

**Status**: see 06-REVIEW-RECORD.md

**Reading note**: This plan has two subjects, kept apart. Parts A to F describe how the slice in `spec.md` would be carried out and judged. It is implementation-neutral and describes behaviour and records, not a design. Part G describes how this documentation item is produced and checked. The plan carries no gate status, and approvals are recorded only in `06-REVIEW-RECORD.md`. No part of this plan adopts the P001-001 direction or the P001-002 proposal, and none decides any of D1 to D12.

## Summary

The slice is the smallest complete flow in which one work item at A0 and R0/R1 moves from an approved brief, through the phase-card gates for Frame, Specify, Design (or waiver), Plan and Verify, to a recorded evidence entry. This plan turns the specification into a step-by-step flow (Part A), a neutral record model (Parts B and C), a synthetic walk-through that tests every success criterion (Part D), a coverage map of requirements, edge cases and open decisions (Parts E and F), and the verification approach for this documentation item (Part G). No code, tool, vendor or storage is chosen, and the slice's records are defined by their content only.

## Technical Context

**Language/Version**: Not applicable. No language is chosen for the slice (`spec.md` FR-020). This item's own files are plain-text documents.

**Primary Dependencies**: None for the slice. This item's checks use a text-search and file-hash script run by the agent, and version-control listing commands.

**Storage**: Not chosen. The location of the evidence entry is the open system-of-record row in `docs/DECISION_BACKLOG.md` (L14). This item's files are tracked under `docs/evidence/pilot-001/P001-005/`.

**Testing**: Documentation checks V-01 to V-12 (Part G), and a coverage check that every success criterion has a named walk-through test (Part D). The slice itself is not run in this item.

**Target Platform**: Readers: product sponsor, delivery lead, architecture reviewer, security owner, ASEP project owner.

**Project Type**: Documentation item (PILOT-001 evidence). Not a software project.

**Performance Goals**: Not applicable.

**Constraints**: A0. R1 for the drafting work. Documentation only. No change to baseline policy, the constitution or an accepted ADR. No code, scaffolding, tooling, hooks, CI, scanners, deployment, history rewriting or AWS use. Synthetic examples only. Exceptions E1 and E2 are in force until 2026-12-31 (`P001-004/RECORD.md`). Personal data limited to role-holder names under E1.

**Scale/Scope**: One work item, one flow, one evidence entry. No unknowns remain: the two clarification questions were answered by the sponsor and are applied in `spec.md` (FR-001, FR-018).

## Constitution Check

*Gate: must pass before the design parts. Re-checked after them.* The agent's own reading against `.specify/memory/constitution.md` v1.1.0. It is not an approval.

| Item | Assessment |
| --- | --- |
| 1. Specifications state outcomes before implementation | Met. `spec.md` states observable outcomes and acceptance criteria and chooses no implementation |
| 2. Plans identify dependencies, risks, verification and rollback | Met by Parts F, G, the risk table and the rollback section |
| 3. Changes small enough to review and reverse | Met. New files in one evidence folder, plus one index row. Reversible by discarding the branch |
| 4. Tests and evidence proportionate to impact | Met for R1 documentation: scripted pattern and consistency checks plus human review. A pattern search cannot show the absence of every sensitive item (V-12) |
| 5. Security, privacy and accessibility are requirements | Security and privacy: synthetic examples only, pattern checks, the delivery lead's own check. Accessibility: plain structured text, no interface |
| 6. Exceptions need an owner, expiry and rationale | This plan requests no exception. It relies on E1 and E2 in `P001-004/RECORD.md` (expiry 2026-12-31) and says so wherever names or combined roles appear |
| Risk and control model | The class and its confirmation are recorded in `06-REVIEW-RECORD.md`. Any reclassification trigger in `01-BRIEF.md` stops the item |
| Governance | No baseline change. Nothing here is candidate baseline wording |

Post-design re-check: unchanged. No violation, so Complexity Tracking is empty.

## Outputs the adapter template asks for, and where they are

The template asks for `research.md`, `data-model.md`, `contracts/` and `quickstart.md`. None of those files is created. Their content is in this plan.

| Adapter default output | Where it is | Reason |
| --- | --- | --- |
| `research.md` | Part H (decisions from the sources) | The only unknowns were the two clarifications, now answered. Part H records what was decided from which source |
| `data-model.md` | Part B | The record model is small and belongs with the flow |
| `contracts/` | Part C | There is no external interface. The "contract" is the content of two records |
| `quickstart.md` | Part D | The validation guide is the synthetic walk-through |

## Part A: The flow

Gates are the phase-card exit gates only (`PC L11` to `L16`). The slice creates none (`spec.md` FR-005). Steps run in order for an R1 work item. Agents draft and check, and a human approves (`PC L25`).

| Step | Phase | Who acts | Output | Human approval and role | If rejected | Satisfies |
| --- | --- | --- | --- | --- | --- | --- |
| S1 | Frame | Product sponsor | Brief: problem, outcome, stakeholders, constraints | Product sponsor approves the brief (R1) | Clarify problem or constraints | FR-001 |
| S2 | Frame | Delivery lead | Initial class (R0 or R1), autonomy A0, named roles, combined-role arrangement and any exception relied on | Delivery lead accepts readiness (R1). For R0 the class is assigned and recorded, with no further approval (`PC L11`) | Clarify problem or constraints | FR-002 to FR-005, FR-018 |
| S3 | Specify | Specification agent drafts | Specification | Product sponsor approves scope | Return to Frame or revise the specification | FR-005 to FR-010 |
| S4 | Design | Architecture reviewer when required | Design note, or a waiver | Delivery lead records the waiver (R0/R1), or the architecture reviewer approves the design | Revise design or specification | FR-005 |
| S5 | Plan | Planning agent drafts | Ordered tasks, dependencies, risks, verification; class confirmed before the work item goes beyond planning | Delivery lead approves | Revise design or plan | FR-002, FR-005 |
| S6 | Verify | Verification agent runs authorised checks | Check results; the delivery lead's documented security and privacy check | Delivery lead accepts that the criteria and required checks pass. This acceptance is the outcome of the Verify gate. The delivery-lead role is the agent's reading of `PC L16` and `RC L21`, not a stated approver | Return to the narrowest correcting phase | FR-005, FR-014 |
| S7 | Record | Delivery lead, with the agent drafting | Evidence entry completed: class, autonomy, tool, provider, model, configuration, links, approvals, check results, final status | No separate approval and no new gate. The status "accepted" is the outcome of the Verify gate. This step records it, and only after the completeness check (FR-016) passes | Return to the phase that supplies the missing record | FR-015 to FR-017 |

**R0 path.** S1 records only the request and its class, with no further approval at Frame (`spec.md` FR-001, sponsor clarification Q1). The Specify output is produced only when repository practice needs it (`PC L12`). Design and Plan follow the R0 rows (`PC L13`, `L14`). S6 and S7 apply as for R1.

**Alternate flows** (each is exercised in Part D):

| Flow | Trigger | Behaviour | Satisfies |
| --- | --- | --- | --- |
| Rejection | An approver rejects at a gate | Record the rejection and reason. Return to the narrowest correcting phase. Keep valid upstream approvals | FR-012 |
| Change after approval | An approved artefact needs a change | Propose the change with before and after text. The approver of the affected gate approves. Record a new entry naming both versions. The earlier approval stays unchanged | FR-011 |
| Reclassification | Scope, data sensitivity, reversibility or impact changes | Pause. The delivery lead reclassifies. A higher class returns to the earliest newly required gate. R2 or R3 leaves the slice | FR-013, FR-002 |
| Stop | A reclassification trigger, a secret, or the item is abandoned | Stop. The evidence entry keeps its status and reason | FR-017, FR-019 |
| Exception expiry | An exception an approval relies on expires before acceptance | Recorded approvals stay valid. No new approval relies on it. A gate that needs it stays open until a renewed or new exception or a baseline change exists | FR-018 |

## Part B: Record model

Implementation-neutral. Fields are content, not storage or format.

**Work item states.**

| State | Meaning | Moves to |
| --- | --- | --- |
| Framed | Brief and class recorded (S1, S2) | Specified |
| Specified | Specification approved (S3) | Designed |
| Designed | Design accepted or waived (S4) | Planned |
| Planned | Plan approved and class confirmed (S5) | Verified |
| Verified | Checks passed and the security and privacy check recorded (S6) | Accepted |
| Accepted | Evidence entry complete and the completeness check passed (S7) | none (the end of the slice) |
| Returned | A rejection returned the work item to a named earlier phase | the phase named in the rejection |
| Paused | Reclassification, or a gate waiting on an expired exception | the phase it left, or Outside the slice |
| Stopped | A trigger, a secret or abandonment | none (final status recorded) |
| Outside the slice | Plausible class R2 or R3, or autonomy above A0 | none (final status recorded) |

**Validation rules.**

| Rule | Content | Source requirement |
| --- | --- | --- |
| VR-1 | A work item cannot leave Framed without a brief, a class, an autonomy level and named roles (the brief and its approval for R1; the request and class for R0) | FR-001 to FR-004 |
| VR-2 | A gate is passed only by an approval record naming a person in the required role | FR-006, FR-008, FR-010 |
| VR-3 | An approval record binds to exactly one artefact version. A different version is not covered | FR-007, FR-011 |
| VR-4 | An approved artefact is never changed in place. A change is a new entry with before and after versions | FR-011 |
| VR-5 | A rejection names the phase returned to and keeps valid upstream approvals | FR-012 |
| VR-6 | Class changes follow the reclassification rule. R2 or R3 and autonomy above A0 move the work item out of the slice | FR-002, FR-003, FR-013 |
| VR-7 | Accepted requires a complete evidence entry. Missing items are listed in the entry | FR-015, FR-016 |
| VR-8 | An evidence entry exists from Framed, and persists with a final status for Stopped, Outside the slice and rejected work items | FR-017 |
| VR-9 | Wording drafted by another party is marked apart from the approver's own words | FR-009 |
| VR-10 | Any combined-role arrangement or exception relied on is named, with scope and expiry date. No new approval relies on an expired exception | FR-004, FR-018 |
| VR-11 | Evidence content follows the interim evidence rules and no policy is defined by the slice | FR-019 |

## Part C: The two records (content contract)

There is no external interface. The slice's contract with a reviewer is the content of these two records.

**Approval record.** Required fields: work item identifier; gate; approver's role; approver's named person; date; artefact approved; version identifier of that artefact; outcome (approved, rejected or waived); the approver's own words; whether any wording was drafted by another party and by whom; the combined-role arrangement relied on, if one person holds several roles, with the statement that the approvals were not independent; any exception relied on, with scope and expiry date. Derived from `RC L33`, `SM L20` and `spec.md` FR-004, FR-007, FR-009, FR-018.

**Evidence entry.** Required fields: work item identifier; risk class; autonomy level; tool, provider, model and configuration used; links to the brief, specification, plan, tasks, review record and check output where they apply; the list of approval records (role, named person, date, version); the security and privacy consideration; check results; exceptions relied on; missing items, if any; final status and reason. Derived from `PB L30`, `IX L18` and `spec.md` FR-014 to FR-018.

## Part D: Validation guide (synthetic walk-through)

This is the guide for judging the slice against its success criteria. It is run when the slice is carried out. This item runs only the coverage check in V-02: it confirms that each success criterion has a named test below, not that the slice passes it. All values are synthetic placeholders: `WI-SYN-1` is the work item, `PERSON-A` and `PERSON-B` are people, `VER-1` and `VER-2` are version identifiers, `EXC-SYN-1` is an exception with a placeholder expiry.

| Test | Scenario | Expected result | Success criterion |
| --- | --- | --- | --- |
| WT-1 | Run S1 to S7 for `WI-SYN-1` at R1 | Every gate has an approval record with role, named person, date and version. An evidence entry exists with all required fields | SC-001, SC-006 |
| WT-2 | An agent asserts that the specification is approved | Gate stays open. No approval record is created | SC-002 |
| WT-3 | `PERSON-B`, who does not hold the Specify role, approves the specification | Gate stays open. The attempt is recorded as refused | SC-002 |
| WT-4 | After approval at Plan, change the plan from `VER-1` to `VER-2` | A new entry names both versions. The earlier approval is unchanged. The plan at `VER-2` is not treated as approved until approved | SC-003 |
| WT-5 | The Plan approver rejects | The work item returns to the narrowest correcting phase. Valid upstream approvals remain | SC-004 |
| WT-6 | Attempt acceptance with the check output record missing | Acceptance refused. The entry lists the missing record | SC-005 |
| WT-7 | An approval names `VER-1` but the artefact is at `VER-2` | The approval does not cover `VER-2` and the mismatch is recorded | SC-003 |
| WT-8 | The brief's class is plausibly R2 | The work item is recorded as outside the slice and does not proceed | SC-001 (boundary), FR-002 |
| WT-9 | A secret placeholder is found in evidence | The work item stops. No remediation happens inside the slice | FR-019, edge case |
| WT-10 | `EXC-SYN-1` expires after the Specify approval relied on it, before Plan | The Specify approval stays valid. No new approval relies on `EXC-SYN-1`. A gate needing it stays open | FR-018 |
| WT-11 | One person holds the sponsor and delivery lead roles and approves in both | Each approval names its role. The evidence entry states that the approvals were not independent and names the arrangement | FR-004 |
| WT-12 | Run the R0 path | The request and class are recorded with no further approval at Frame. The rest follows the R0 rows | FR-001, FR-005 |
| WT-13 | A reviewer is given only the evidence entry and its links | The reviewer states the class, autonomy, tool, provider, model, configuration, every approval and the final status | SC-006 |
| WT-14 | A reviewer lists each functional requirement's trace and each dependency on D1 to D12 | Every functional requirement has a baseline passage or a marker (assumption, new). All twelve decisions are listed and none is decided | SC-007, SC-008 |
| WT-15 | The brief or a later step needs autonomy above A0 | The work item is recorded as outside the slice and does not proceed | FR-003 |
| WT-16 | (a) Frame an item whose class is uncertain between R1 and R2. (b) Frame an R1 item, then reach Plan: confirm the class before the item goes beyond planning. (c) Midway, scope grows so that the plausible class becomes R2. (d) Check the security and privacy check is recorded before the Verify gate | (a) The higher plausible class applies and the item is outside the slice. (b) The confirmation is recorded at the Plan step. (c) The item pauses, the delivery lead reclassifies, and it leaves the slice; had the new class been R1 with a newly required gate, it would return to the earliest such gate. (d) The check is present before the Verify outcome | FR-002, FR-013, FR-014 |
| WT-17 | (a) An approval statement is drafted by an agent and the approver replies in their own words. (b) An agent sets a risk class. (c) An agent records a waiver | (a) The record marks the drafted wording apart from the approver's own words. (b) and (c) Refused: the class and waiver stay unset | FR-009, FR-010 |

## Part E: Coverage

**Edge cases in `spec.md`.**

| Edge case | Where handled | Test |
| --- | --- | --- |
| Approval by a person not in the role | VR-2 | WT-3 |
| Edit after approval | VR-3, VR-4 | WT-4 |
| Missing evidence at acceptance | VR-7 | WT-6 |
| Rejected gate returns to the narrowest phase | VR-5 | WT-5 |
| One person holds several roles | VR-10, Part C | WT-11 |
| Approval wording names a different version | VR-3 | WT-7 |
| Scope or class changes mid-flow | Reclassification flow, VR-6 | WT-8, WT-16 |
| Uncertain classification | VR-6 (higher plausible class) | WT-8, WT-16 |
| Secret, credential or production identifier found | Stop flow, VR-11 | WT-9 |
| Agent drafts approval wording | VR-9 | WT-17, Part C |
| Work item stopped before acceptance | VR-8 | WT-8, WT-9 |
| Exception expires mid-flow | Exception-expiry flow, VR-10 | WT-10 |

**Functional requirements and success criteria.**

| Requirement | Part | Test | | Success criterion | Part | Test |
| --- | --- | --- | --- | --- | --- | --- |
| FR-001 | A S1; B VR-1 | WT-1, WT-12 | | SC-001 | D | WT-1 |
| FR-002 | A S2, S5; B VR-1, VR-6 | WT-8, WT-16 | | SC-002 | D | WT-2, WT-3 |
| FR-003 | A S2; B VR-6 | WT-15 | | SC-003 | D | WT-4, WT-7 |
| FR-004 | A S2; B VR-10; C | WT-11 | | SC-004 | D | WT-5 |
| FR-005 | A (all steps) | WT-1, WT-12 | | SC-005 | D | WT-6 |
| FR-006 | B VR-2 | WT-2 | | SC-006 | D | WT-13 |
| FR-007 | B VR-3; C | WT-1, WT-7 | | SC-007 | G V-01 | WT-14 |
| FR-008 | B VR-2 | WT-3 | | SC-008 | F; G V-05 | WT-14 |
| FR-009 | B VR-9; C | WT-17 | | | | |
| FR-010 | B VR-2 | WT-2, WT-17 | | | | |
| FR-011 | A; B VR-4 | WT-4 | | | | |
| FR-012 | A; B VR-5 | WT-5 | | | | |
| FR-013 | A; B VR-6 | WT-8, WT-16 | | | | |
| FR-014 | A S6; C | WT-1, WT-16 | | | | |
| FR-015 | A S7; C | WT-1, WT-13 | | | | |
| FR-016 | B VR-7 | WT-6 | | | | |
| FR-017 | B VR-8 | WT-8, WT-9 | | | | |
| FR-018 | A; B VR-10 | WT-10 | | | | |
| FR-019 | B VR-11 | WT-9 | | | | |
| FR-020 | Whole plan (no choice made) | V-03 | | | | |
| FR-021 | Whole plan (no code) | V-06 | | | | |

## Part F: Open decisions

D1 to D12 are the security-owner decisions in `docs/evidence/pilot-001/P001-002/proposal.md` section 8.1. The table in `spec.md` ("Open decision dependencies") is the list. This plan adds only what a later carrying-out of the slice would need decided first. It decides none of them.

| Needed before the slice is carried out | Owner (baseline role) | Source | What it blocks |
| --- | --- | --- | --- |
| Where the evidence entry and approval records live (system of record) | Architecture owner | `DECISION_BACKLOG.md` L14 | Any storage or enforcement of the records beyond the interim rule |
| How "enforced by the delivery mechanism" applies to a flow that records approvals after the fact | Architecture owner and security owner | `ADR-005` L22, `SPECKIT_MAPPING.md` L20 | Calling any gate enforced rather than recorded |
| Identity and least-privilege model | Security owner | `DECISION_BACKLOG.md` L10 | Any agent execution beyond A0 |
| Whether recording named approvers needs a rule once exception E1 expires on 2026-12-31 | Security owner, ASEP project owner | `P001-004/RECORD.md`; D6 | Recording named approvers in new evidence after expiry |
| Independence of approvals (D12) | Security owner | D12 | Any use beyond R0/R1 at A0. Exception E2 does not settle it |
| Platform form and orchestration topology | Product and architecture owners | `DECISION_BACKLOG.md` L13 | Any platform implementation. The P001-001 direction is an input only |

## Part G: This documentation item

**Files.** All under `docs/evidence/pilot-001/P001-005/`: `01-BRIEF.md`, `06-REVIEW-RECORD.md`, `spec.md`, `checklists/requirements.md`, `plan.md`, `tasks.md`, `07-CHECK-OUTPUT.md`. Also one row in `docs/evidence/pilot-001/INDEX.md`. Not in the change set: the local ignored `.specify/feature.json` (`01-BRIEF.md`).

**Frozen files.** `spec.md`, `plan.md` and `tasks.md` carry no gate status. Approvals are recorded only in `06-REVIEW-RECORD.md`, bound to the SHA-256 of the approved file. After an approval the file is not edited. A needed change is proposed as P-1, P-2 and so on with exact before and after text, accepted by the user in their own words, applied, and recorded as a new entry with before and after hashes. `07-CHECK-OUTPUT.md` lists hashes of the frozen files only. The hashes of `06-REVIEW-RECORD.md` and `INDEX.md` go in the hand-off report and the pull request description.

**Checks.** Run by a script kept in the agent's scratchpad, with the raw output kept. They are the agent's own checks and are not independent review.

| ID | Check | How | Satisfies |
| --- | --- | --- | --- |
| V-01 | Every functional requirement traces to a baseline passage or is marked assumption or new | Parse the trace of FR-001 to FR-021. List any without a source key and line, or a marker | SC-007 |
| V-02 | Every functional requirement and success criterion is testable and technology-free | Read check. Each FR and SC has a named test in Part D, except FR-020 and FR-021, whose named checks are V-03 and V-06. List any without a test or a named check | FR-001 to FR-021, SC-001 to SC-008 |
| V-03 | No technology, vendor or code choice appears | Text search of `spec.md` and `plan.md` for language, framework, database, hosting, vendor, model and file-format terms. List every hit with its context and whether it is a choice, an exclusion, a cited baseline name, or a description of how this item is checked | FR-020 |
| V-04 | Out-of-scope, assumptions, risks and open-decision tables exist | Locate the four sections in `spec.md` and the open-decision and risk parts in `plan.md` | Brief: lists required |
| V-05 | Each of D1 to D12 touched is listed with its dependency and none is decided | Parse the table in `spec.md`. Confirm twelve rows, each with a relation and a block, and no decision wording | SC-008 |
| V-06 | Only allowed paths changed | The listing of tracked changes against `main` plus untracked files. Allowed: the files above and the `INDEX.md` row. No baseline, ADR, constitution, earlier-item file or retained check output, and no `specs/` directory | FR-021 |
| V-07 | No sensitive patterns, and personal names stay within E1 | Search for email-address patterns, at-sign tokens, employer names and domains, account handles and user-profile paths. List each occurrence of a role-holder name and confirm it appears as name, role and date in new material. Any other personal name is a finding | Brief; E1 |
| V-08 | Quoted baseline passages match the files | For each quotation and file-and-line citation in `spec.md` and `plan.md`, compare with the file as on `main` | SC-007 |
| V-09 | Frozen-file hashes match the approvals | Recompute each file's SHA-256 and compare with the hashes in `06-REVIEW-RECORD.md` | Frozen-file rule |
| V-10 | No gate-status text in `spec.md`, `plan.md` or `tasks.md` | Search for status words about this item (approved, pending, waived, draft, gate labels). List each hit and read it to separate status text from descriptions of how gates work | Frozen-file rule |
| V-11 | `tasks.md` covers every functional requirement and contains no implementation task | Map each task to FR identifiers. List any uncovered requirement and any task that builds, installs, deploys or writes code | FR-001 to FR-021, FR-021 |
| V-12 | Limits | State that pattern searches show only that the patterns are absent, that read checks cover only what the reader sees and do not show that no other personal data exists, and that the checks are the agent's own and not independent review | Honesty |

**What the checks do not show.** A pattern search shows only that its patterns are absent. A read check covers only what the reader sees. Neither shows that no other personal data or secret exists. V-02 confirms that a test is named, not that the slice would pass it. The trace in V-01 confirms that a citation is present and, with V-08, that quoted text matches. It does not show that the baseline passage justifies the requirement. That is for the reviewer.

## Risks to this work item

| Risk | Mitigation |
| --- | --- |
| The slice is mistaken for an approved design or a policy | Status lines point to the review record. Inputs named as inputs only. No decision on D1 to D12. Check V-10 |
| An agent decides something that belongs to the sponsor, delivery lead or security owner | Options only. The two clarifications were put to the sponsor and answered by the sponsor. Approvals recorded only from the user's own words |
| A technology choice leaks into the specification | Check V-03. Part C defines content, not format |
| Personal data or a secret enters the evidence | Synthetic placeholders (Part D). Checks V-07 and V-12. The delivery lead's own check |
| An approved file is edited | The frozen-file rule and check V-09 |
| Exceptions E1 or E2 expire before the item finishes | The item stops and is reported if the date passes 2026-12-31 |
| One person holds every role | Stated in every approval entry. Not independent. Exception E2, not waived by this plan |
| The plan is read as a design for software | Reading note. Part C defines record content only. Part F lists what is undecided |

## Rollback

This work is new files on a review branch and one added row in the index. Discarding the branch, or reverting the commit if one is later made, removes it. Nothing is deployed, merged or changed outside `docs/evidence/pilot-001/`.

## Part H: Decisions taken from the sources (replaces the research step)

| Question | Decision and source |
| --- | --- |
| Which gates does the slice use? | The phase-card exit gates for Frame, Specify, Design, Plan and Verify (`PC L11` to `L16`). No new gate. The pilot's gate labels are not baseline text (`spec.md` Assumptions) |
| Who approves what? | From the phase cards and role catalogue: sponsor approves scope, delivery lead approves plan and records design waivers, delivery lead accepts readiness (R1). The delivery lead as the human role at the Verify gate is the agent's reading of `PC L16` (owner: verification agent and delivery lead) and `RC L21` (workflow progression), not a stated approver. Agents never approve (`PC L25`, `RC L21`) |
| What is the end point? | An evidence entry with the fields in Part C, matching what the pilot index already records (`PB L30`, `IX L18`). Its location is undecided |
| What happens for R0? | The lighter R0 outputs in the phase cards. No further approval at Frame (sponsor clarification Q1) |
| What happens when an exception expires? | Sponsor clarification Q2, applied in `spec.md` FR-018 |
| Why is Build absent? | A0 is assist-only and the pilot excludes code changes (`PB L22`, `SR L23`). Release (repository practice) and Learn are not exercised (`spec.md` Assumptions) |
| Is a version identifier method chosen? | No. "Any way of identifying exactly which version was approved" (`spec.md` Assumptions) |

## Project Structure

### Documentation (this feature)

```text
docs/evidence/pilot-001/P001-005/
├── 01-BRIEF.md              # Frame record
├── 06-REVIEW-RECORD.md      # Gate and disposition record
├── spec.md                  # Specification (frozen after approval)
├── checklists/
│   └── requirements.md      # Agent self-check of the specification
├── plan.md                  # This file
├── tasks.md                 # Task list (from the tasks command)
└── 07-CHECK-OUTPUT.md       # One complete run of V-01 to V-12, raw output kept
```

Also changed: `docs/evidence/pilot-001/INDEX.md` (one row). Not in the change set: `.specify/feature.json`, a local ignored file (recorded in `01-BRIEF.md`).

**Structure Decision**: No source code. All files are documents in the existing evidence area. Nothing is created under `specs/`.

## Complexity Tracking

No Constitution Check violations. Nothing to justify.
