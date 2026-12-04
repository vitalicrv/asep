# PILOT-001 Combined Exception Request: role-holder identity (E1) and combined roles (E2)

> **Request text. Approval and request status are recorded only in RECORD.md, against this file's SHA-256. Any later edit voids them.**

This text was drafted by an A0 agent for the delivery lead. Whether it has been requested or approved is recorded only in RECORD.md. It does not request, approve or reject anything, and it is not part of the baseline. It supersedes the draft `docs/evidence/pilot-001/P001-002/08-DRAFT-EXCEPTION-REQUEST.md`, which stays unsigned and unchanged.

The request holds two controls, E1 and E2. They are kept separate. Each can be approved or rejected on its own, and neither depends on the other.

Authority: under the constitution (`.specify/memory/constitution.md` line 26), an approved exception is "a specific, bounded waiver to a named baseline control". The delivery lead may request it. The ASEP project owner approves it. The security owner co-approves any exception involving security, privacy, data, identity or credentials. Every exception names an owner, scope, rationale, compensating controls and expiry date. The role catalogue repeats this (`docs/engineering/ROLE_CATALOGUE.md` line 35).

## 1. Named controls

### E1: the personal-data statements

The statements that pilot evidence contains no personal data, and that none is sent to the model provider:

- `docs/engineering/PILOT-001-START-RECORD.md` line 33 (attestation): "pilot evidence will contain no secrets, personal data or production credentials".
- `docs/engineering/PILOT-001-brief-to-approved-plan.md` line 30 (interim rule): the pilot "must not place secrets, personal data or production credentials in evidence".
- `docs/evidence/pilot-001/START-RECORD.md` line 36 (data sent to the provider): "No secrets, personal data, production credentials or other sensitive material may be sent to the model provider."

E1 waives these statements only as far as the full name, the role and the date of a PILOT-001 role holder or gate approver, which the role catalogue's approver-identity rule needs (`ROLE_CATALOGUE.md` line 33: "Human approvals identify the approving role and person in the work item's evidence."). E1 also waives them as far as the further in-scope items in section 2: the name in the author and committer name fields of commits, and text that GitHub itself generates in merge messages and that names an account handle.

### E2: the combined-roles rule

The combined-roles rule in `docs/engineering/ROLE_CATALOGUE.md` line 36: "For PILOT-001 only, product sponsor and delivery lead may be the same person as an accepted, documented risk. ... This arrangement is not allowed for R2/R3 work." Line 37 adds: "Conflicting roles or inadequate separation of duties outside that pilot rule require a documented exception."

E2 extends the combined-roles arrangement beyond the sponsor-and-delivery-lead allowance to every human role that `docs/evidence/pilot-001/START-RECORD.md` (lines 11 to 16) shows as held by one person:

- ASEP project owner
- Methodology owner
- Product sponsor
- Delivery lead
- Architecture reviewer
- Security owner

This includes the same person requesting an exception (delivery lead), approving it (ASEP project owner) and co-approving it (security owner). The approval is therefore formal. It records a decision and gives no independent challenge.

E2 covers PILOT-001 R0/R1 work and autonomy A0 only. It does not extend to R2/R3 work, to production, to credentials, or to any later phase.

## 2. Scope

### E1 scope

| In scope (permitted under E1) | Out of scope (not permitted) |
| --- | --- |
| Role-holder full names, the role and the date, in evidence documents under `docs/evidence/pilot-001/` created or revised after approval and before expiry | Email addresses, phone numbers, postal addresses, government or employee identifiers |
| The name in the author and committer name fields of commits | Account handles written into documents, and user-profile paths |
| Text that GitHub itself generates in merge messages and that names an account handle (not authored by anyone and not used otherwise) | Biographical or employment details, and anything about a third party |
| | Any other personal data |
| | Existing files, history and repository visibility (see below) |

Existing files, existing history and repository visibility are not covered by this request and are not decided by it. It does not rule out and does not authorise any action on them. Any such action needs its own decision.

### E2 scope

| In scope (permitted under E2) | Out of scope (not permitted) |
| --- | --- |
| The six roles listed in section 1 held by one person | R2/R3 work |
| PILOT-001 R0/R1 work at autonomy A0 | Production and credentials |
| The same person requesting, approving and co-approving an exception | Any later phase or autonomy above A0 |
| | Any role or person not listed in the start record |

## 3. Rationale

### E1

- The role catalogue requires human approvals to identify the approving role and person in the work item's evidence (`ROLE_CATALOGUE.md` line 33). `docs/engineering/SPECKIT_MAPPING.md` line 20 says no Spec Kit gate is accepted as enforceable until it records approver identity, evidence and outcome.
- The start record names the role holders, so the pilot cannot show who approved a gate without their names.
- The pilot rule and attestation say evidence contains no personal data, and the start record says none is sent to the model provider. Role-holder names are in the evidence, and the model provider reads the repository documents in these sessions. The records conflict (see `docs/evidence/pilot-001/P001-002/proposal.md`, X1).
- On 2026-12-04 the delivery lead and security owner roles recorded that role-holder names are accepted in this public repository, and stated that this is not an exception and changes no baseline wording (`docs/evidence/pilot-001/P001-002/06-REVIEW-RECORD.md`, entries of 2026-12-04). That leaves the conflict without a documented exception. E1 is that exception, for new material only.
- The baseline does not define "personal data".

### E2

- The role catalogue allows the combined-roles arrangement only for the product sponsor and delivery lead, only for PILOT-001, and not for R2/R3 work. It requires a documented exception for conflicting roles or inadequate separation of duties outside that rule (`ROLE_CATALOGUE.md` lines 36 and 37).
- The start record shows one person holding six human roles (`docs/evidence/pilot-001/START-RECORD.md` lines 11 to 16 and 35). Roles beyond the sponsor and delivery lead are outside the allowance.
- The security owner stated on 2026-12-04 that no such exception exists (`P001-002/06-REVIEW-RECORD.md`, T018 entry; `proposal.md`, X7 and D12).
- The start record provides for an independent qualified reviewer only "if" one becomes available (line 35), so none is recorded as available.

### Limits of this request

This request makes no claim that names are or are not personal data. It gives no legal advice. Applicable law takes precedence over ASEP rules (`constitution.md` line 24).

## 4. Owner

The delivery lead, being the person recorded as delivery lead in `docs/evidence/pilot-001/START-RECORD.md`. To be confirmed.

## 5. Expiry

2026-12-31, the PILOT-001 completion review target (START-RECORD.md line 29). The exception owner may end it earlier by a dated record, for example when a baseline clarification is adopted or an independent reviewer takes over. It lapses at expiry without renewal. A renewal is a new request. Expiry or an earlier end stops the future permission only. It does not change anything that already exists.

## 6. Compensating controls

1. **Data minimisation.** Only the in-scope elements in section 2 appear in new material.
2. **Visibility of use.** Each work item's check output lists every named person as a finding.
3. **Honest checks.** Pattern searches cannot show that no other personal data is present, and the records say so.
4. **Provider data.** Content sent to the model provider stays limited to repository documents under the approved account.
5. **Stop rule.** Any personal data outside scope stops the work item for reclassification.
6. **Public repository, as recorded.** The security owner's T018 entry records a plan to keep the repository public, and to fork it to a private repository if ASEP is deployed to an organisation AWS account. This request asks for no visibility change.
7. **Formal approvals labelled.** Every approval and gate entry records "decided by one person holding every role, not independently reviewed".
8. **Drafted wording labelled.** Wording drafted by the advisory session or by an agent is labelled as such. Only the user's reply is their own wording.
9. **Limits of E2.** No R2/R3 work, no production and no credentials under E2.
10. **Independent reviewer not waived.** The rule that a different qualified reviewer approves the final plan whenever one is available (`ROLE_CATALOGUE.md` line 36) is not waived.
11. **Independent review when available.** If an independent qualified reviewer becomes available, they review this exception and its use before expiry.
12. **Review at expiry.** The exception and its use are reviewed at expiry.

## 7. Same person

The delivery lead who requests, the ASEP project owner who approves and the security owner who co-approves are the same person (`docs/evidence/pilot-001/START-RECORD.md` lines 11 to 16). The approvals are therefore a record of a decision. They are not independent challenge, and no reader should treat them as such. The constitution requires them, and this request meets that requirement in form only. E2 cannot make its own approval independent. The approval of E2 is formal in the same way as every approval under it.

## 8. What this request does not do

- It changes no baseline text, including the constitution, the role catalogue and the pilot documents.
- It does not adopt the P001-002 proposal and decides none of D1 to D12. The T018 entry says that whether to document an exception for conflicting roles is a D12 decision. This request does not record that decision as made. Approving it documents the exception only, and D12 stays open.
- It does not alter the 2026-12-04 records or the P001-003 clarifications. They say "not an exception" and stay true for the period before approval.
- It approves no gate.
- It does not decide visibility, history or removal of anything.

## 9. Approval fields

Request and approvals: see RECORD.md
