# P001-002 Decision Note: named approvers, public exposure and the personal-data trigger

> **Draft for the delivery lead and security owner. It decides nothing.** It approves no gate or exception, changes no baseline document, and does not change repository visibility or history. G3 stays pending. P001-003 stays paused. Agent views are marked non-binding. No email addresses or other identifying values are reproduced. Nothing here is legal advice.

**Status update, 2026-12-04 (after this note was written).** The delivery lead recorded the section 4 trigger outcome and the sponsor accepted P-1 to P-3 (both in `06-REVIEW-RECORD.md`). Separately from this item, the commit-address rewrite described in section 2, Option D, was carried out for the email addresses only, and the repository stays public. Names, the commit author and committer name fields and the two merge-commit messages that name a GitHub account handle were not changed. The statements below are kept as written and are not updated. The spec lines they call "unapplied" for P-1 to P-3 are now applied. The exception, the baseline change, the section 1 clarifications and G3 are still undecided.

**Facts relied on** (recorded 2026-12-04, kinds and counts only; see `08-DRAFT-EXCEPTION-REQUEST.md`, Part B1): the repository is public. The approver's full name is in 9 tracked evidence files on `main` and in 3 uncommitted P001-002 files. Public commit metadata holds 3 identities, one of them on an employer domain. Two merge commits name a GitHub account handle. A pattern search found no email addresses, profile paths, handles or phone-like numbers in the files. That search proves only that those patterns are absent.

## 1. Pilot records that state, or require, that no personal data is present

Principle for all of them: **keep the original text and approval history as it is. Add a dated clarification next to it. Do not edit, replace or delete an original statement, a recorded approval or retained check output.** A clarification says what the earlier statement did and did not cover. It does not claim the earlier statement was wrong in law, because ASEP does not define "personal data".

### 1a. Statements of fact that need a correction or clarification

These say the artefacts contain no personal data. The artefacts name the delivery lead and approvers, so the statements are incomplete as written, whatever the answer to the legal question is.

| Record | Statement | Suggested handling |
| --- | --- | --- |
| `docs/evidence/pilot-001/P001-001/06-REVIEW-RECORD.md` L23, L31, L50 | Data row says "No personal data, secrets or credentials" (confirmed). L31 and L50 quote the delivery lead's H-04 confirmation: "contain no secrets, personal data, or production credentials" | Append a dated clarification entry. Leave the quoted approval verbatim. Only the delivery lead can restate their own confirmation, so the agent can draft it and the delivery lead adopts it |
| `docs/evidence/pilot-001/P001-001/05-VERIFICATION-CHECKLIST.md` L30 | H-04 result recording the same pass | Add a note beneath the result. The result stays |
| `docs/evidence/pilot-001/P001-001/01-BRIEF.md` L54 | "It contains no personal data and no credentials" | Dated clarification below it |
| `docs/evidence/pilot-001/P001-001/07-MECHANICAL-CHECK-OUTPUT.md` L256 | Retained output that quotes the L31 confirmation | **Leave untouched.** It is retained unedited output. Point to the clarification from `06-REVIEW-RECORD.md` |

P001-001 is merged to `main` (PR #1), so a clarification there is a new change on a new branch and a new review. It is not an amendment of the merged commits.

### 1b. Rules and attestations that conflict with the role catalogue, and need clarification (not a factual correction)

These are forward-looking requirements. They are not wrong as statements of fact. They are unreconciled with the rule that approvals identify the person.

| Record | Statement | Who can change it |
| --- | --- | --- |
| `docs/engineering/PILOT-001-START-RECORD.md` L33 and `docs/engineering/PILOT-001-brief-to-approved-plan.md` L30 (baseline) | Pilot evidence will contain no secrets, personal data or production credentials | **Baseline.** Option 1 or 2 in `plan.md`. A baseline change needs its own framed workflow and the project owner, with the security owner for data and privacy. Not part of this work item |
| `docs/evidence/pilot-001/START-RECORD.md` L36 and L41 | L36: no personal data may be sent to the model provider. L41: evidence will contain no personal data | The file's own rule (L5) says only the delivery lead may change entries. L36 matters beyond evidence: the named records are read by the model provider in these sessions. A clarification should say so |
| `docs/evidence/pilot-001/P001-001/01-BRIEF.md` L22 and `02-SPECIFICATION.md` L60 (FR-011) | Constraint and requirement: no personal data | Dated clarification. P001-001 is closed, so the clarification is a note |
| `docs/evidence/pilot-001/P001-002/01-BRIEF.md` L22, L48 | L22 constraint. L48 is the reclassification trigger (see section 4) | L22: clarification. L48 is the trigger itself and must not be reworded without the delivery lead's decision |
| `docs/evidence/pilot-001/P001-002/spec.md` L48, L57, L64, L112 | Scenario and success criterion wording (SC-006) | **G1-approved.** Do not change silently. Proposed P-1 to P-3 in `plan.md` cover L57 and L112 and remain unapplied. L48 and L64 need a sponsor decision if they are to change. A change after G1 gets a new entry in `06-REVIEW-RECORD.md` and the G1 entry stays |
| `docs/evidence/pilot-001/P001-002/plan.md` L29 and other references | Constraint wording | A draft, not yet G3-approved. Can be revised in place before G3, with the revision stated |

### 1c. Already accurate

`P001-002/01-BRIEF.md` L72 and `P001-002/06-REVIEW-RECORD.md` L24 already say that approvers are named and that whether this is personal data is an open issue. The `INDEX.md` row does not make a "no personal data" claim.

**Non-binding view.** Apply 1a as one dated clarification per file after the delivery lead decides section 4, so that the clarifications and the decision agree. Do not make 1b edits to baseline files in this work item.

## 2. Options for the existing public exposure

This is **not decided here, not requested by the exception, and not within P001-002's drafting scope**. Each option needs a separately framed workflow, classified by its actual impact under ADR-005. The security owner and the delivery lead decide. The options combine. Choosing one does not exclude another.

| Option | What it changes | Trade-offs and limits |
| --- | --- | --- |
| A. Leave the repository public and change nothing | Nothing | No cost and no disruption. Leaves the exposure and gives the security owner no recorded decision unless one is made. If the names count as personal data, continued publication is a continuing exposure rather than a one-off. Public commit metadata includes an employer-domain address, which the security owner may want to compare with the employer's own policy |
| B. Make the repository private | Visibility only. History, SHAs and files stay | Quick, reversible and stops new public reads. Stars and watchers are lost, and any Pages site would be unpublished (there is none). It does not remove anything that was already copied. Clones, forks, caches and archives made while public are outside our control and cannot be counted. At last check there were 0 forks, 0 stars and 0 watchers, and the repository's public life was about one day. That lowers the likelihood of copies and does not prove there are none. Check GitHub's documentation for how public forks and cached views behave on a visibility change. The agent has not verified this |
| C. Correct current files in a new commit (replace names with roles or placeholders) | The tip of `main` only | Easy and reversible. **History still holds every earlier version**, so it does not remove the exposure. It conflicts with the role catalogue's rule that approvals identify the person, and so needs Option 1 or 3 in `plan.md` first. It alters merged evidence, so it needs the clarification approach in section 1 |
| D. Rewrite history (for example filter the repository) and force-push | Every file version and the commit metadata. All SHAs from the first changed commit onward | The only option that changes what history shows. It is irreversible once the old objects are gone. It breaks everything that cites a SHA or file hash (commit SHAs are cited in 3 evidence files and file hashes in 1), so those records need an explanatory note. Closed pull requests, GitHub's own caches and any existing clone can still show the old content until GitHub support purges it, and the agent has not confirmed how that works. It overrides the interim "evidence is not deleted by default" rule, which is a default, so the departure must be recorded. It is outside PILOT-001's documentation-only boundary. As a non-binding view it is above R1 because of irreversibility. The delivery lead classifies it |
| E. Create a new private repository from sanitised content and retire the old one | New history with no original commits | Cleaner than D and keeps the old repository untouched for comparison. It loses provenance, PR history and the link between evidence and commits. The old repository still has to be made private or deleted, so it is combined with B or F |
| F. Delete the public repository | Removes the public copy | Irreversible for the hosted copy unless a local clone exists. Does not reach copies made while public. A local clone could rebuild a private repository |
| G. Set a no-reply or non-identifying commit identity for future commits | Future commits only | Cheap and prevents further identity spread. **Changes nothing about the existing 3 identities in history.** Needs a decision on which identity is the right one for each future commit |

**What none of the options can do.** None can show that no copy exists elsewhere. None of them answers whether the names are personal data. That is a legal question outside ASEP's rules.

**Non-binding view.** B is the smallest step. It is reversible, needs no baseline change and does not use up any other option. Taking it does not decide C to F, and it can be reversed. It is the delivery lead's and security owner's decision. This note does not assume it.

## 3. Revised draft exception

`08-DRAFT-EXCEPTION-REQUEST.md` is revised. Changes:

- It is split into **Part A, the proposed future permission** (new evidence, name, role and date, until expiry) and **Part B, the existing exposure** (not requested, not decided).
- Removed the statements that assumed removal or rewriting was ruled out: "Nothing here removes evidence or rewrites history", the "No removal and no history rewriting" compensating control, and the sentences that said commit metadata cannot be changed.
- Part B now says visibility, file correction and history rewriting are all open for the security owner. The exception takes no position and does not exclude any option.
- Added compensating control 4: new evidence with in-scope information is not pushed to a public repository until the security owner records a visibility decision.
- Expiry now ends only the future permission and changes nothing that already exists.
- All approval fields are empty. It is not approved, and it is not submitted.

`plan.md` is also adjusted: the file tree and INDEX row list this note, Option 3 no longer calls history rewriting prohibited for every workflow (the exclusion is this item's), and the "Draft for Option 2" paragraph says the draft leaves existing exposure open.

## 4. Does the personal-data trigger require a pause or reclassification?

**The rule.** `01-BRIEF.md` L42 to L50: "Any of the following stops the item for the delivery lead to reclassify". One listed trigger is "real secrets, personal data or production credentials".

**What it requires and what it does not.** It says the item **stops** so that the delivery lead can reclassify. It does not say the item must be reclassified upward. The delivery lead may reclassify, or confirm the existing class and record why.

**Is it engaged?** That depends on what "personal data" means. ASEP does not define it. Outside the evidence area the term appears only in the two pilot sentences. Two readings:

- **(a)** The names, an email address and a handle in public history are personal data, so the trigger is engaged.
- **(b)** The trigger concerns personal data beyond the role-holder identity that the role catalogue and gate rules require, so approver names do not trip it.

The records do not say which. These rules point towards treating it as engaged until decided:

- `docs/adr/ADR-005-risk-classification-and-gates.md` L22: uncertain classification defaults to the higher plausible class.
- `.specify/memory/constitution.md` L24: applicable law comes first in the precedence order, and when controls conflict the stricter rule prevails. Whether names are personal data under applicable law is for the security owner, not for the agent.
- `.specify/memory/constitution.md` L18 and `docs/engineering/METHODOLOGY_V1_PHASE_CARDS.md` L27: when data sensitivity or reversibility changes, work pauses and the delivery lead reclassifies. A higher class returns the work to the earliest newly required gate.
- `docs/engineering/PILOT-001-START-RECORD.md` L33: any reclassification above R1 stops the item pending a new authorised workflow.

**Does P001-002 itself have to pause?** The drafting work does not add personal data. Its documents name the approvers, as the gate rules require. The newly found facts are about the **existing** public exposure, which exists whatever happens to P001-002. Two points follow:

1. **Proposal drafting is already blocked** by the pending G3. The plan says drafting starts only after G3. So a pause costs nothing now. Keeping the item stopped until the delivery lead records a decision is the cautious reading of L42 to L50 and of ADR-005 L22.
2. **A pause is not a reclassification.** The delivery lead has three realistic outcomes, all within their authority: (i) treat reading (b) as correct, confirm R1 and record why, which then removes the stop; (ii) treat reading (a) as correct but find that the drafting is still R1, because it adds nothing new that raises impact, and record that finding, with the existing exposure handled separately; (iii) reclassify above R1. Under the START-RECORD that stops the item pending a new authorised workflow. Reclassification is more likely if the item takes on any remediation, because those actions are irreversible and outside the documentation-only boundary. Remediation in Section 2 is separate work and is classified by its own impact. It is not part of P001-002.

**Who decides.**

| Decision | Decider | Basis |
| --- | --- | --- |
| Whether the trigger is engaged, and whether to continue, reclassify or stop P001-002 | **Delivery lead** | They classify (ADR-005, phase-card rule) |
| Whether approver names and commit identities are personal data for ASEP, and how they are handled | **Security owner** (and a legal view outside ASEP, which this note does not give) | Data and privacy decision. It is already a required security-owner decision in the proposal (plan Option 4) |
| An exception (`08-DRAFT-EXCEPTION-REQUEST.md`) | **Project owner approves, security owner co-approves** | Constitution L26 |
| Baseline wording change (Option 1 or 3 in `plan.md`) | **Project owner**, with the security owner | Baseline change, separately framed |
| Any action on visibility, files or history (Section 2) | **Security owner and delivery lead**, classified by actual impact | Separate workflow |
| Spec changes P-1 to P-3 | **Sponsor** | G1-approved scope |

In this pilot the delivery lead, project owner, security owner and sponsor are all one person, so these decisions are not independent. The record of each decision should say so. That does not change who holds each role. It is the documented PILOT-001 arrangement for R0 and R1 only, and the role catalogue does not allow it for R2 or R3. If the outcome is above R1, that arrangement stops being available, which is a further reason to settle the classification before any remediation.

**Non-binding view.** Keep G3 pending and drafting paused. Ask the delivery lead to record one of the three outcomes above before G3. Handle Section 2 as separate work. Hold the exception and the clarifications in Section 1 until the decision is recorded.

## Decisions requested, in order

1. **Delivery lead:** the trigger outcome (Section 4).
2. **Security owner and delivery lead:** the immediate visibility decision (Section 2, Options A and B), and whether to open a separate workflow for Options C to G.
3. **Delivery lead:** whether to apply the Section 1a clarifications, once item 1 is decided.
4. **Project owner and security owner:** the exception (Option 2) or a baseline clarification (Option 1), or neither.
5. **Sponsor:** P-1 to P-3.

Nothing above is approved by this note.
