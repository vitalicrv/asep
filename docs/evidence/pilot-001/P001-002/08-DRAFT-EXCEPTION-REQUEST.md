# DRAFT Exception Request: identity information of PILOT-001 role holders and approvers

> **Draft for review. Not submitted, not approved, not part of the baseline.** Drafted by the A0 agent for the delivery lead. It changes no baseline document and it does not approve itself. Every approval field below is empty and only a human can complete it. It does not itself remove, redact or rewrite anything, and it does not rule any of that out.

**Related work item:** P001-002 (R1, A0). This request is Option 2 in the "Open issue" section of `plan.md`. Options 1, 3 and 4 there are alternatives to it. `09-DECISION-NOTE.md` sets out the decisions around it.

**Status update, 2026-12-04.** The delivery lead has since recorded that role-holder names are accepted in this public repository, and the commit-address rewrite was carried out separately for the email addresses only. This draft is unchanged, still unsigned and not approved. The Part B1 counts of commit identities describe the history before that rewrite.

**Two things are kept apart.**
- **Part A, the proposed future permission.** This is all that this request asks for.
- **Part B, the existing exposure.** This request makes no decision about it, authorises nothing about it and rules nothing out.

## Part A: the proposed future permission

### A1. Named control

The pilot rule that evidence contains no personal data:

- `docs/engineering/PILOT-001-START-RECORD.md`, attestation: pilot evidence will contain no secrets, personal data or production credentials.
- `docs/engineering/PILOT-001-brief-to-approved-plan.md`, interim evidence rules: the pilot must not place secrets, personal data or production credentials in evidence.

Under the constitution, an approved exception is "a specific, bounded waiver to a named baseline control". This request would waive only the personal-data part of those two statements, only as scoped below, and only for evidence documents created or revised after approval and before expiry.

### A2. Scope: the minimum identity information needed

| In scope (would be permitted) | Out of scope (not permitted) |
| --- | --- |
| The full name of a person, as already recorded in `START-RECORD.md`, where that person is a PILOT-001 role holder or a gate approver | Email addresses, phone numbers, home or postal addresses, government or employee identifiers |
| The role the person holds or exercises (for example delivery lead, security owner) | Account handles and usernames, except where an approval cannot otherwise be identified |
| The date of the approval or assignment | Photographs, biographical or employment details, anything about a third party |
| Where it appears: PILOT-001 evidence documents under `docs/evidence/pilot-001/` | Local file paths or machine details that include a user profile name |
| | Commit author metadata, merge-commit text and repository visibility. These belong to Part B |

The in-scope set is the minimum that the role catalogue's rule needs: human approvals identify the approving role and person in the work item's evidence.

### A3. Rationale

- `docs/engineering/ROLE_CATALOGUE.md` requires human approvals to identify the approving role and person in the work item's evidence. The phase-card gate rules say a gate is satisfied only by recorded evidence and the required human approval, and `docs/engineering/SPECKIT_MAPPING.md` says a gate is not accepted as enforceable until it records approver identity, evidence and outcome.
- The pilot's start record names the role holders, so the pilot cannot show who approved a gate without this information.
- The baseline does not define "personal data", so the two requirements are not reconciled. Whether a work-role name is personal data is not settled by ASEP documents. Applicable law takes precedence over ASEP rules under the constitution, and this request gives no legal advice.

### A4. Owner

**Proposed exception owner:** the delivery lead (the requester), the person recorded as delivery lead in `START-RECORD.md`. The requester confirms or changes this. An exception must name an owner.

### A5. Expiry

**Proposed:** 2026-12-31, the PILOT-001 completion review target date, or earlier if a baseline clarification (Option 1) or a classification policy covering this information is adopted. A renewal is a new request. The requester sets the final date. The expiry ends the future permission only. It does not by itself change anything that already exists.

### A6. Proposed compensating controls

1. **Data minimisation.** Only the in-scope elements in A2 appear in new evidence. Nothing in the out-of-scope column is added.
2. **Visibility of use.** Each work item's check run lists every place a named person appears as a finding (check V-05 in `plan.md`), so use beyond scope shows up.
3. **Honest checks.** The credential-pattern search and read checks continue. They cannot establish that no other personal data is present, and the records say so.
4. **Publication gate.** New evidence containing in-scope information is not pushed to a public repository until the security owner has recorded a decision on the repository's visibility (Part B). The permission does not depend on which decision is made.
5. **Review at expiry.** The exception and its use are reviewed at expiry. Without a renewal it lapses.
6. **Independent reviewer.** If an independent qualified reviewer becomes available, they review this request before it is approved.
7. **Provider data.** Content sent to the model provider stays limited to repository documents under the approved account, as the start record already says.
8. **Stop rule.** Any personal data outside the in-scope set stops the work item for reclassification, as the P001-002 brief already states.

## Part B: the existing exposure (not requested, not decided here)

### B1. Findings recorded on 2026-12-04

These record kinds and counts only. No personal details are reproduced here.

| Check | Result |
| --- | --- |
| Repository visibility | **Public.** Checked with the GitHub CLI against the repository's remote. It is not a fork. `main` has 8 commits. The P001-002 branch and its files are not pushed |
| Repository activity | Created and last pushed on 2026-12-03. 0 forks, 0 stars, 0 watchers, no Pages site, 2 pull requests |
| Full name in tracked files on `main` | 9 files, all evidence documents. No file outside `docs/evidence/` contains it. Three more working-tree files of P001-002 contain it and are uncommitted |
| Email addresses in tracked files on `main` and in P001-002 files | None found by pattern search |
| User-profile paths, account handles and phone-like numbers in evidence files | None found by pattern search |
| Git commit metadata (public history) | 3 distinct author and committer identities: 1 GitHub service identity, 1 email address on an employer domain, 1 other email address |
| Merge-commit messages | 2 name a GitHub account handle |

Limits: a pattern search shows only that the listed patterns are absent. It cannot show that no other identifying information is present, and it cannot show whether copies exist outside this repository.

### B2. What is left open

Visibility (public or private), the identifying information in current files, the identifying information in commit history and merge text, and any removal, redaction or history rewriting are all open for the security owner. This request does not authorise them and does not exclude them. `09-DECISION-NOTE.md` describes the options and their limits. Any such action would be framed and classified separately by its actual impact. The interim rule that evidence is not deleted by default is a default, not a prohibition, and a decision to depart from it would be recorded.

### B3. Interaction with the P001-002 brief

The brief lists "personal data" among its reclassification triggers. Whether approver names trip that trigger is part of the same open issue. The delivery lead decides how to treat it, as `09-DECISION-NOTE.md` explains. This draft assumes nothing.

## Same-person review risk

The delivery lead (requester), the ASEP project owner and the security owner are the same person in this pilot, as `START-RECORD.md` records. The constitution requires the project owner to approve an exception and the security owner to co-approve one involving security, privacy, data or identity. Here both approvals would come from the requester, so they are not independent. The PILOT-001 combined-role arrangement is an accepted documented risk for R0/R1 work only, and the role catalogue does not allow it for R2/R3 work. An approval under it is a record of the decision and does not provide independent challenge. Compensating controls 5 and 6 are meant to limit that.

## Existing inconsistency

The pilot's own records require approver identity (role catalogue, gate rules) and also say evidence contains no personal data (start record, interim rules). The pilot's evidence already names its role holders and approvers, including in files merged to `main`. The records themselves are in conflict. This exception would document and bound that conflict for new evidence. It would not resolve it, and it would not correct statements already made. A baseline clarification (Option 1 in `plan.md`) would resolve it and is a separate baseline-change workflow.

## What this request does not do

- It does not change any baseline document, the pilot wording or the constitution.
- It does not decide, authorise or exclude any action on existing files, commits or repository visibility (Part B).
- It does not state that names are or are not personal data.
- It does not cover any identifying information outside A2.
- It does not approve a gate, change a classification or pre-approve any later policy adoption.

## Approval fields

All fields are empty. An agent cannot complete them.

| Role | Disposition | Name | Date | Notes |
| --- | --- | --- | --- | --- |
| Requested by (delivery lead) | | | | |
| Exception owner (confirm or change A4) | | | | |
| Final expiry date (confirm or change A5) | | | | |
| ASEP project owner approval | | | | |
| Security owner co-approval (required: privacy, data and identity) | | | | |
| Independent reviewer, if available | | | | |
