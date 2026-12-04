# P001-002 Brief

**Work item:** P001-002  
**Phase:** Frame  
**Risk class:** R1  
**Autonomy:** A0  
**Status:** Brief approved and classified by the product sponsor and delivery lead in chat, 2026-12-03. Both roles are held by Vitalii Sinkevych.

## Approved brief

> Draft a reviewable proposal for ASEP evidence retention, classification, access, and secret-redaction policy before expansion beyond PILOT-001. Include options, risks, verification, required security-owner decisions, and a delivery plan.

The text above is the sponsor's brief, reproduced without change.

## Problem, outcome, stakeholders, constraints

| Element | Record |
| --- | --- |
| Problem | `DECISION_BACKLOG.md` lists "Define evidence retention, classification and secret-redaction policy" with only an interim rule in place. `PILOT-001-START-RECORD.md` makes the security owner accountable for the "Evidence retention, classification and disposition policy" before expansion beyond PILOT-001. There is no reviewable proposal for the security owner to decide on. |
| Intended outcome | A human-reviewable proposal that lets the security owner accept, amend or reject a retention, classification, access and secret-redaction approach, with the open decisions listed and a plan for reaching them. |
| Stakeholders | Product sponsor, delivery lead, security owner, architecture reviewer, ASEP project owner (all Vitalii Sinkevych for this pilot). |
| Constraints | Documentation only. Non-binding draft. No change to baseline policy, the constitution or accepted ADRs. Drafts stay under `docs/evidence/pilot-001/P001-002/`. No secrets, personal data or production credentials. |

## Clarifications recorded with the approval (2026-12-03)

Given by the product sponsor and delivery lead (Vitalii Sinkevych) in chat. The approved brief text above is unchanged.

- **Inputs.** ASEP baseline documents, the P001-001 evidence, the interim rule in `PILOT-001-brief-to-approved-plan.md`, the `DECISION_BACKLOG.md` rows for this topic, ADR-003 and ADR-005.
- **Design tension to address.** The interim rule says evidence is not deleted by default. Secret remediation in a version-controlled record raises a tension with that rule. The proposal describes the remediation options and their trade-offs. It does not assert that history rewriting is always required.
- **Delivery plan.** It covers how the security owner would decide and how a later adoption could be planned. It is not execution of an adoption.
- **Later adoption.** Any later adoption of a policy is classified under ADR-005 by its actual scope and impact at that time, and its approvals follow from that class. This work item does not set the class or the approvals, and its own R1 classification does not carry over.

## Narrowing clauses

1. **Proposal only.** The output is a draft under `docs/evidence/pilot-001/P001-002/`. It may include candidate baseline wording but must not apply it to the constitution, an accepted ADR, or `PILOT-001-brief-to-approved-plan.md`.
2. **Access is documents only.** "Access" means who may read, write and approve evidence documents. The identity and least-privilege model is a separate security-owner decision, due before any work beyond A0. The draft refers to it and does not define it.
3. **Data classification is not the R-class.** Its labels are distinct from R0 to R3, to avoid a naming clash.
4. **No implementation.** No scanners, hooks, CI, git history rewrite, or deletion or archiving of existing evidence.
5. **Synthetic examples only.** No real keys or credential formats. No scanning for secrets beyond the repository-document pattern check used for P001-001.
6. **Open decisions stay open.** The security owner's decisions are listed as open. Nothing is decided in the draft.

## Reclassification triggers

Any of the following stops the item for the delivery lead to reclassify:

- an edit to baseline policy, the constitution or an accepted ADR;
- tooling, enforcement, hooks, CI or history rewriting;
- real secrets, personal data or production credentials;
- credential use or an external call;
- wording that presents the draft as approved or binding policy.

## Designated A0 draft artefacts

| Artefact | File |
| --- | --- |
| Brief | `01-BRIEF.md` |
| Review and gate record | `06-REVIEW-RECORD.md` |
| Specification (Spec Kit, draft) | `spec.md` |
| Specification quality checklist (Spec Kit, agent self-check, draft) | `checklists/requirements.md` |
| Plan (Spec Kit, approved at G3 on 2026-12-04) | `plan.md` |
| Tasks (Spec Kit, approved at G3 on 2026-12-04) | `tasks.md` |
| Proposal (agent draft, non-binding, not yet reviewed by a human) | `proposal.md` |
| Check output (agent's own checks, not independent review) | `07-CHECK-OUTPUT.md` |
| Draft exception request (unsigned, not approved) | `08-DRAFT-EXCEPTION-REQUEST.md` |
| Decision note (decides nothing) | `09-DECISION-NOTE.md` |
| Evidence-index entry | `../INDEX.md` |

`06-REVIEW-RECORD.md` holds only the gate record. It contains no approvals made by the agent.

## Classification (ADR-005)

R1: the change is limited, reversible and non-production, inside the ASEP repository boundary. It is a set of draft documents on a review branch, with no code, no sensitive data and no production access. R0 is not available because the subject is security, privacy and data governance. The topic is the risk, not the draft. Enforceable policy, tooling or baseline text is outside this approved drafting scope. Any such change would require a separately framed workflow and a classification based on its actual impact under ADR-005. Uncertain scope defaults upward, so any reclassification trigger above stops the item.

## Security and privacy consideration

Drafted by the agent for the delivery lead's confirmation (see `06-REVIEW-RECORD.md`):

- The item uses only ASEP baseline documents, the P001-001 evidence and the brief. It contains no credentials. It names approvers and role holders as the gate rules require. Whether that counts as personal data under the pilot wording is an open issue (see `plan.md`).
- Content sent to the model provider is limited to those repository documents.
- No AWS access, credentials or services are authorised or used.
- The draft proposes options for security-relevant policy. It does not decide any of them. Those decisions belong to the security owner.
- Examples of secret patterns in the draft are synthetic placeholders only.

## Spec Kit adapter use

- **Feature directory.** `SPECIFY_FEATURE_DIRECTORY` is set to `docs/evidence/pilot-001/P001-002/`. The default `specs/NNN-*` location is not used. `create-new-feature.ps1` is not used because it hard-codes `specs/`.
- **Branch.** `pilot-001/p001-002-evidence-policy`, created manually from `main`. No Spec Kit branch hook is installed.
- **Commands in scope now.** `/speckit-specify` only. `/speckit-plan` and `/speckit-tasks` stay possible later in this work item, subject to the approved scope and the gates. They are not run before the G1 review.
- **Local side effect.** `.specify/feature.json` is gitignored (rule `.specify/.gitignore:6`) and does not appear in a diff. Recorded here so the review can see it.

## `.specify/feature.json` record

| Field | Record |
| --- | --- |
| Created | 2026-12-03, by `/speckit-specify` step 3, which persists the resolved feature directory |
| Path | `.specify/feature.json` (local to this checkout, gitignored, not committed) |
| Content | `{"feature_directory":"docs/evidence/pilot-001/P001-002"}` |
| Effect | Later Spec Kit commands in this checkout (`/speckit-plan`, `/speckit-tasks`, `/speckit-clarify` and others) resolve to this feature directory without further input. The file is per checkout and not per branch, so after switching back to `main` it still points at this path, which does not exist there |
| Cleanup | The file stays in place while the trial continues. Deleting it, or pointing it at another feature, is a separate step taken only when the delivery lead asks |
| Not created | No `specs/` directory. `create-new-feature.ps1` was not run. No branch hook ran (no `.specify/extensions.yml`) |

## Revision note (added 2026-12-04)

This file was revised after the G0 approval. The sponsor and delivery lead approved the brief in chat at about 17:36 UTC on 2026-12-03, and this file was first written about 20 seconds later. The approved brief text in the blockquote above is unchanged. The revisions below are all that this session's transcript shows, from its record of every edit tool call to this file. The file has not been committed, so there is no version history in Git. Edits made outside that session, if any, would not appear in it, and I cannot rule them out.

| When (UTC) | Passage | Change |
| --- | --- | --- |
| 2026-12-03, about 17:38 | "Spec Kit adapter use", the "Local side effect" bullet | Added the ignored-file rule reference and a pointer to the `.specify/feature.json` record |
| 2026-12-04, about 11:42, before G1 | "Clarifications recorded with the approval", the "Later adoption" bullet | Reworded so that any later adoption is classified by its actual scope and impact under ADR-005, and this item's R1 does not carry over |
| 2026-12-04, about 11:44, before G1 | "Classification (ADR-005)" paragraph | Replaced the statement that enforceable policy, tooling or baseline text would automatically be above R1 with a statement that such changes are outside this drafting scope and need a separately framed workflow and a classification by actual impact. This was made on the sponsor's instruction in chat |
| 2026-12-04, about 12:13, after G1 and G2 | "Security and privacy consideration", the first bullet | Replaced "It contains no personal data and no credentials." with a statement that it contains no credentials, names approvers and role holders as the gate rules require, and that whether this is personal data under the pilot wording is an open issue (see `plan.md`). `plan.md` did not exist at G0 |
| 2026-12-04, after G3, during task T017 | "Designated A0 draft artefacts" table | Added rows for `plan.md`, `tasks.md`, `proposal.md`, `07-CHECK-OUTPUT.md`, `08-DRAFT-EXCEPTION-REQUEST.md` and `09-DECISION-NOTE.md`, as `tasks.md` T017 requires. No existing row was changed. The brief's approved text is otherwise unchanged. The listing of a file is not an approval of it |

The G0 approval and its verbatim statement in `06-REVIEW-RECORD.md` are unchanged. This note does not re-approve the revised text, and none of these revisions is itself a gate approval.
