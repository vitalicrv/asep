# P001-005 Brief

**Work item:** P001-005  
**Phase:** Frame  
**Risk class:** R1 (proposed; adopted only at G0, see `06-REVIEW-RECORD.md`)  
**Autonomy:** A0  
**Status:** see `06-REVIEW-RECORD.md`. This file carries no gate status. Approvals are recorded only in the review record.

## Brief

> Draft a reviewable specification for the first slice of ASEP (v1 slice): the smallest end-to-end flow in which one work item moves from an approved brief to a recorded evidence entry, at autonomy A0 and risk classes R0/R1 only. Use the control-plane direction proposed in P001-001 and the evidence policy proposed in P001-002 as inputs only. Produce a specification, an implementation-neutral plan and tasks, with acceptance criteria, out-of-scope items, risks and open decisions listed. It must not create application code, change baseline policy, or decide any open security-owner decision.

The text above is the sponsor's brief, reproduced without change.

## Brief provenance

The wording was drafted by the advisory session and presented to the user with the question "Adopt this brief for P001-005 as drafted?". The user's reply, verbatim: "Adopt as drafted". This is the brief adoption. It is not a gate approval. G0 is separate and is recorded only in `06-REVIEW-RECORD.md`. The wording was not typed by the user; only the reply is the user's own.

## Problem, outcome, stakeholders, constraints

| Element | Record |
| --- | --- |
| Problem | The baseline describes phases, gates, roles and evidence in documents (`docs/engineering/METHODOLOGY_V1_PHASE_CARDS.md`, `ROLE_CATALOGUE.md`, `SPECKIT_MAPPING.md`). No reviewable specification states what the smallest complete flow from an approved brief to a recorded evidence entry must do, so a future implementation of ASEP has nothing testable to be built against. |
| Intended outcome | A human-reviewable specification, plan and tasks for the v1 slice, with acceptance criteria, out-of-scope items, risks and the open decisions it depends on, so the sponsor can approve the scope of the slice before anything is built. |
| Stakeholders | Product sponsor, delivery lead, security owner, architecture reviewer, ASEP project owner. One person holds every one of these roles for this pilot (`../START-RECORD.md`). |
| Constraints | Documentation only. Non-binding draft. No change to baseline policy, the constitution or an accepted ADR. Drafts stay under `docs/evidence/pilot-001/P001-005/`. No secrets, credentials or production identifiers. |

## Clarifications

None were given with the brief adoption. Any later clarification from the sponsor (for example answers to Spec Kit NEEDS CLARIFICATION questions at Stop B) is recorded only in the "Sponsor clarifications" section of `06-REVIEW-RECORD.md`, verbatim, and not here, so that this file stays unchanged after G0.

## Inputs

- Baseline: `docs/PRODUCT_VISION.md`, `docs/DECISION_BACKLOG.md`, `docs/METHODOLOGY.md`, `docs/engineering/METHODOLOGY_V1_PHASE_CARDS.md`, `docs/engineering/ROLE_CATALOGUE.md`, `docs/engineering/SPECKIT_MAPPING.md`, `docs/engineering/PILOT-001-brief-to-approved-plan.md`, `docs/adr/ADR-005-risk-classification-and-gates.md`, `.specify/memory/constitution.md`, `docs/evidence/pilot-001/START-RECORD.md`.
- Inputs only, not decisions: `P001-001/03-DRAFT-ADR-CONTROL-PLANE.md` (draft ADR, status Proposed) and `P001-001/04-DELIVERY-PLAN.md`; `P001-002/proposal.md` (accepted as evidence, not as policy; its D1 to D12 are undecided).
- Exception: `P001-004/EXCEPTION-REQUEST.md` and `P001-004/RECORD.md`. Exceptions E1 and E2 are in force from 2026-12-04 to 2026-12-31.
- Structural precedent only, not content: the P001-002 brief, review record, `spec.md`, `plan.md`, `tasks.md` and `07-CHECK-OUTPUT.md`.

## Narrowing clauses

1. **Specification only.** No application code, scaffolding, tooling, hooks, CI, scanners, history rewriting, deployment or AWS use. No `specs/` directory. No credentials, and no external calls beyond git and the GitHub CLI for pushing and opening the pull request, which happen only in Phase E and are recorded in the review record.
2. **One slice only.** One work item from approved brief to recorded evidence entry, at A0, R0/R1. No multi-repository flow, no autonomy above A0, no R2/R3.
3. **Implementation-neutral.** No language, framework, database, hosting or orchestration choice. The P001-001 direction may be named as an input. The specification must not depend on it or adopt it.
4. **Derive, do not invent.** Each functional requirement cites the baseline passage it derives from (file and line or section) or is marked "assumption" or "new". The phase-card gates are reused. No new gates are created.
5. **Open decisions stay open.** The specification lists each dependency on D1 to D12 (`P001-002/proposal.md`) and on the `DECISION_BACKLOG.md` rows the slice touches, and what is blocked, without deciding any.
6. **Synthetic examples only.** No real keys, credentials or production identifiers.
7. **Clarification markers.** At most three Spec Kit NEEDS CLARIFICATION markers. Each is put to the user as a question at Stop B. The agent never answers one.

## Reclassification triggers

Any of the following stops the item for the delivery lead to reclassify:

- an edit to baseline policy, the constitution or an accepted ADR;
- tooling, enforcement, hooks, CI or history rewriting;
- real secrets, personal data outside exception E1 scope, or credentials;
- credential use, or an external call other than the Phase E git and GitHub calls;
- autonomy above A0, or R2/R3 content;
- wording that presents a draft as approved or binding;
- a decision on any of D1 to D12.

Exception E1 and E2 are in force from 2026-12-04 to 2026-12-31. If the date passes 2026-12-31 before this item is finished, the item stops and is reported.

## Designated A0 draft artefacts

| Artefact | File |
| --- | --- |
| Brief | `01-BRIEF.md` |
| Review and gate record | `06-REVIEW-RECORD.md` |
| Specification (Spec Kit, draft) | `spec.md` |
| Specification quality checklist (Spec Kit, agent self-check) | `checklists/requirements.md` |
| Plan (Spec Kit, draft) | `plan.md` |
| Tasks (Spec Kit, draft) | `tasks.md` |
| Check output (agent's own checks, not independent review) | `07-CHECK-OUTPUT.md` |
| Evidence-index entry | `../INDEX.md` |

`06-REVIEW-RECORD.md` holds the gate record. It contains no approvals made by the agent. The listing of a file is not an approval of it.

## Classification (ADR-005)

**Proposed by the advisory session. Adopted only at G0.** R1, autonomy A0, Spec Kit path, with a separate design note intended to be waived at G2.

Reasoning (drafted by the agent on the advisory session's proposal of R1, for the delivery lead to adopt or change): the change is limited, reversible and non-production, inside the ASEP repository boundary. It is a set of draft documents on a review branch, with no code, no sensitive data and no production access. R0 is not proposed because the subject is gates, approvals and evidence, which are governance and security-adjacent controls. Uncertain scope defaults upward (`docs/adr/ADR-005-risk-classification-and-gates.md`), so any reclassification trigger above stops the item. R2 or R3 content is outside this item.

## Security and privacy consideration

Drafted by the agent for the delivery lead's confirmation (see `06-REVIEW-RECORD.md`):

- The item uses only ASEP baseline documents, earlier pilot evidence and the brief. It contains no credentials. It contains no personal data beyond the role-holder names accepted under exception E1 (P001-004).
- Content sent to the model provider is limited to those repository documents, to the account approved for this pilot.
- No AWS access, credentials or services are authorised or used.
- The draft does not decide any security-relevant choice. The open security-owner decisions D1 to D12 stay open.
- Examples in the draft are synthetic placeholders only.

## Spec Kit adapter use

- **Feature directory.** `SPECIFY_FEATURE_DIRECTORY` is set to `docs/evidence/pilot-001/P001-005`. The default `specs/NNN-*` location is not used. `create-new-feature.ps1` is not used because it hard-codes `specs/`.
- **Branch.** `pilot-001/p001-005-v1-slice-spec`, created manually from `main`. No Spec Kit branch hook is installed.
- **Commands in scope.** `speckit-specify`, `speckit-plan`, `speckit-tasks` and `speckit-analyze` (read-only). No other Spec Kit command. Each runs only after the preceding stop in `06-REVIEW-RECORD.md`.
- **Plan outputs.** If the plan template asks for `research.md`, `data-model.md`, `contracts/` or `quickstart.md`, that content goes into sections of `plan.md` and those files are not created.
- **Local side effect.** `.specify/feature.json` is gitignored (rule `.specify/.gitignore:6`) and does not appear in a diff. Recorded here so the review can see it.

## `.specify/feature.json` record

| Field | Record |
| --- | --- |
| Observed at Phase 0 | The file was absent in this checkout on 2026-12-04, before any Spec Kit command. The task instruction expected it to exist and point at P001-002. The difference is recorded and was not acted on |
| Created | By the first Spec Kit command in this item, which persists the resolved feature directory (as `speckit-specify` did for P001-002) |
| Path | `.specify/feature.json` (local to this checkout, gitignored, not committed) |
| Expected content | `{"feature_directory":"docs/evidence/pilot-001/P001-005"}`. The actual content is read and reported in `07-CHECK-OUTPUT.md` |
| Effect | Later Spec Kit commands in this checkout resolve to this feature directory without further input. The file is per checkout and not per branch, so after switching back to `main` it still points at this path, which does not exist there |
| Cleanup | The file stays in place. Deleting it, or pointing it at another feature, is a separate step taken only when the delivery lead asks |
| Not created | No `specs/` directory. `create-new-feature.ps1` is not run. No branch hook runs (no `.specify/extensions.yml`) |
