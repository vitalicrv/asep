# P001-001 Brief

**Work item:** P001-001  
**Phase:** Frame  
**Risk class:** R1  
**Autonomy:** A0  
**Status:** Brief approved and classified by the product sponsor and delivery lead in chat, 2026-12-03. Both roles are held by Vitalii Sinkevych.

## Approved brief

> Define a proposed technical direction for ASEP's future orchestrator control plane. The work item must produce a reviewable, tool-agnostic delivery plan and draft ADR only; it must not create application code or make baseline-policy changes. Assess a .NET/C# control plane with language-neutral worker contracts and Python agent adapters. Include alternatives, risks, evidence requirements, and a verification approach.

The text above is the sponsor's brief, reproduced without change.

## Problem, outcome, stakeholders, constraints

| Element | Record |
| --- | --- |
| Problem | `PRODUCT_VISION.md` leaves runtime, orchestration topology and product form undecided. `DECISION_BACKLOG.md` lists "Decide future platform form and orchestration topology" as open. There is no reviewable technical direction to test against. |
| Intended outcome | A human-reviewable proposal, with a delivery plan, that lets the architecture reviewer accept, amend or reject a technical direction for the control plane. |
| Stakeholders | Product sponsor, delivery lead, architecture reviewer, security owner, ASEP project owner (all Vitalii Sinkevych for this pilot). |
| Constraints | Documentation only. No application code. No change to baseline policy or accepted ADRs. Tool-agnostic plan. Drafts stay under `docs/evidence/pilot-001/`. No secrets, personal data or production credentials. |

## Sponsor clarifications after brief approval (2026-12-03)

Given by the product sponsor (Vitalii Sinkevych) in chat and recorded by the A0 agent. The approved brief text above is unchanged. These are decisions on open points, not gate approvals. Details are in `02-SPECIFICATION.md` (SD-1 to SD-3).

- **Hosting:** the future control plane must be deployable and operable locally. A later migration to AWS must stay feasible. AWS is not a current requirement, and this work item does not authorise AWS access, credentials or services.
- **Scale:** unknown for now. No numeric targets are set.
- **Spec Kit:** not used for P001-001.

## Designated A0 draft artefacts

| Artefact | File |
| --- | --- |
| Brief | `01-BRIEF.md` |
| Specification | `02-SPECIFICATION.md` |
| Design note and draft ADR | `03-DRAFT-ADR-CONTROL-PLANE.md` |
| Delivery plan | `04-DELIVERY-PLAN.md` |
| Verification checklist | `05-VERIFICATION-CHECKLIST.md` |
| Review and gate record | `06-REVIEW-RECORD.md` |
| Evidence-index entry | `../INDEX.md` |

`06-REVIEW-RECORD.md` holds only the gate record that the Specify and Plan gates require. It contains no approvals made by the agent.

## Classification (ADR-005)

R1: the change is limited, reversible and non-production, inside the ASEP repository boundary. It is a set of draft documents on a review branch, with no code, no sensitive data and no production access. Uncertain scope defaults upward, so any proposed code, credential use or external call stops the item for reclassification.

## Security and privacy consideration

Drafted by the agent for the delivery lead's confirmation (see `06-REVIEW-RECORD.md`):

- The item uses only ASEP baseline documents and the brief. It contains no personal data and no credentials.
- Content sent to the model provider is limited to those repository documents.
- No AWS access, credentials or services are authorised or used. AWS appears only as a possible future migration target.
- The draft ADR proposes a direction for security-relevant design (identity, credential isolation). It does not decide any of them, because the identity model is an open security-owner decision.
