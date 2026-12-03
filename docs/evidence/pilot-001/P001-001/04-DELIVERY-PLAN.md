# P001-001 Delivery Plan

**Work item:** P001-001 (R1, A0)  
**Status:** Approved at gate G3 by the delivery lead (Vitalii Sinkevych) on 2026-12-03, plan only. This does not authorise implementation, credentials, AWS access, the validation spike or a merge. See `06-REVIEW-RECORD.md`.  
**Tool-agnostic:** nothing below depends on a particular agent tool, model or workflow engine.

This plan has two parts. Part 1 completes the work item. Part 2 is the proposed path for validating and, if later approved, delivering the control-plane direction. **Part 2 is a proposal only: no task in it is authorised by P001-001.** No dates are set, because none were supplied. The only fixed date is the pilot completion review on 2026-12-31.

## Part 1: complete P001-001 (documents only)

| ID | Task | Owner | Depends on | Class | Verification | Gate |
| --- | --- | --- | --- | --- | --- | --- |
| T-01 | Brief approved and classified R1 | Sponsor, delivery lead | none | R1 | Recorded in `01-BRIEF.md` | Done, 2026-12-03 |
| T-02 | Draft specification | Specification agent (A0) | T-01 | R1 | `02-SPECIFICATION.md` exists and maps to the brief | Draft complete |
| T-03 | Sponsor reviews and approves the specification and confirms assumptions 1 and 2 (the sponsor decisions SD-1 to SD-3 are already recorded) | Product sponsor | T-02 | R1 | Disposition in `06-REVIEW-RECORD.md` | **G1** |
| T-04 | Draft the design note and ADR | Specification agent (A0) | T-01 | R1 | FR-001 to FR-005 checks | Draft complete |
| T-05 | Architecture reviewer reviews the draft ADR and re-rates the matrix (E-1) | Architecture reviewer | T-04 | R1 | Disposition and revised ratings recorded | **G2** |
| T-06 | Draft this plan and the verification checklist | Planning agent (A0) | T-02, T-04 | R1 | FR-006 to FR-008 checks | Draft complete |
| T-07 | Run mechanical checks | Verification agent (A0) | T-02, T-04, T-06 | R1 | Results in `05-VERIFICATION-CHECKLIST.md`, output retained in `07-MECHANICAL-CHECK-OUTPUT.md` | n/a |
| T-08 | Delivery lead approves or rejects the plan. If an independent qualified reviewer is available, they review first | Delivery lead | T-03, T-05, T-07 | R1 | Disposition recorded | **G3** |
| T-09 | Complete the evidence-index entry and accept or reject the item | Delivery lead | T-08 | R1 | Index entry complete (FR-010) | **G4** |
| T-10 | Human review of the branch diff before any merge | Delivery lead | T-09 | R1 | Diff limited to `docs/evidence/pilot-001/` (SC-003) | Merge decision |

Rejection rule: a rejected artefact returns to the narrowest phase that can correct it (Specify for T-03, Design for T-05, Plan for T-08). Valid upstream work is kept.

## Part 2: proposed path for the control-plane direction

Each phase needs its own framing, risk classification and human authorisation. The class shown is the agent's initial view and the delivery lead sets it. Any phase involving code, credentials, external systems or sensitive data is above A0 documentation work and **requires a separate workflow and the identity and evidence-retention decisions named in the PILOT-001 completion review**.

| Phase | Purpose | Depends on | Expected class | Authorised by P001-001? | Exit evidence |
| --- | --- | --- | --- | --- | --- |
| P0 | Decide the direction: review the draft ADR, record accept, amend or reject. Any baseline change (ADR numbering, backlog update) goes through the normal amendment process | G2, G3 | R1 (documents) | Review only | Recorded disposition. E-1 to E-3 and E-7 |
| P1 | Prerequisite decisions: identity and least-privilege model (security owner), contract format and transport criteria, evidence system of record beyond the pilot, local deployment and operation model, and a paper portability review for a later AWS migration (ADR D11, D12) | P0 | R1 (documents). The identity decision touches security, so the delivery lead confirms the class | No | Decision records. E-4 |
| P2 | Contract definition v0: prose or schema for the envelopes in the ADR, plus conformance criteria | P0, P1 | R1 (documents). Schema files may count as code, to be decided at framing | No | Reviewed contract. E-5 |
| P3 | Validation spike run locally in a non-production sandbox with no real credentials and no AWS access: the scenarios in the ADR's verification approach, with Option B as a baseline | P1, P2, a code-authorisation proposal, and the sponsor's scale statement (E-3) or a recorded "scale unknown" | R1 if sandboxed and reversible. Reclassify upward on any credential, production or sensitive-data contact | No | Spike results against pre-set thresholds. E-6 |
| P4 | Walking skeleton of the control plane and one adapter, deployable and runnable locally | P3 accepted | To be classified at framing. Likely above A0 | No | Defined at framing |
| P5 | Controlled use on real repositories | P4, budget and release-governance decisions | Likely R2 or higher | No | Defined at framing |
| P6 | Optional: migrate to AWS, only if the sponsor later decides to | P4 or P5, identity and evidence-retention decisions, and a separate authorisation for AWS access | To be classified at framing. Likely R2 or higher | No. AWS access, credentials and services are not authorised | Defined at framing |

### Dependencies and external prerequisites

- Sponsor decisions of 2026-12-03 (SD-1 to SD-3 in `02-SPECIFICATION.md`): local deployability is a constraint on every phase and a later AWS migration must stay feasible. Scale is unknown, so a scale statement or a recorded "unknown" is needed before P3. Spec Kit is not used for P001-001.
- No Part 1 task and no phase P0 to P5 needs AWS access, a cloud account or credentials.
- Security owner decisions: identity and least-privilege model (needed before any agent execution beyond A0) and evidence retention policy (needed before expansion beyond PILOT-001).
- Project owner: PILOT-001 completion review on 2026-12-31 and any expansion proposal.
- Open backlog items that bound later phases: platform form and orchestration topology, cross-repository governance, budgets and cost enforcement.

### Risks to delivery

| Risk | Effect | Mitigation |
| --- | --- | --- |
| One person holds every human role, so review is not independent | Weak challenge of the direction | Accepted risk recorded in the start record. Use an independent reviewer for G3 when one is available. Re-rate the matrix independently (E-1). |
| Team skill fit for C# plus Python is unknown | Direction could be impractical | Record skill fit at P0 (E-2). |
| The spike measures the wrong thing | False confidence | Reviewer sets thresholds before the spike. Run Option B alongside. |
| Scope creep into code or baseline edits | Governance bypass | Specification FR-009. The diff check in T-10. Stop and reclassify on any such proposal. |
| Scale is unknown | Capacity of any option stays unvalidated | Record "unknown". Obtain the sponsor's statement before P3. Do not extrapolate from the spike. |
| A local-first design hides AWS migration problems | Costly rework in P6 | Paper portability review in P1. Replaceable interfaces for state, secrets and identity. |
| Pilot time limit (four weeks maximum) | Part 2 cannot finish within the pilot | Part 2 is a proposal. Only Part 1 belongs to the pilot. |

## Verification approach

- Part 1: the checks in `05-VERIFICATION-CHECKLIST.md` and the human gates G1 to G4.
- Part 2: each phase defines its own checks when framed. The expected checks for the direction are in the ADR's verification approach.

## Rollback

All Part 1 changes are new files on branch `pilot-001/setup`. Reverting means deleting the branch or the `docs/evidence/pilot-001/P001-001/` directory. Nothing is deployed or merged.
