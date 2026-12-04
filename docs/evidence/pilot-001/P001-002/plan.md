# Implementation Plan: Evidence Retention, Classification, Access and Secret-Redaction Policy Proposal

**Branch**: `pilot-001/p001-002-evidence-policy` | **Date**: 2026-12-04 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `docs/evidence/pilot-001/P001-002/spec.md` (approved at G1 by the product sponsor on 2026-12-04, scope only; revised after G1 on 2026-12-04 by the sponsor-accepted changes P-1 to P-4, recorded as new entries in `06-REVIEW-RECORD.md` with the G1 entry unchanged)

**Status**: Draft plan (A0). Not reviewed. G2 is waived (delivery lead, 2026-12-04). G3 is not passed. Revised 2026-12-04, before G3, after a read-only consistency analysis, and revised again the same day to follow P-1 to P-4 and the 2026-12-04 decisions on role-holder names. An unsigned draft exception request exists and is not approved. Nothing in this plan approves a gate, adopts a policy or decides a retention, classification, access or redaction choice.

## Summary

This plan describes how the A0 agent would produce one document, `proposal.md`: a non-binding proposal for ASEP evidence retention, classification, access and secret-redaction policy, for the security owner to accept, amend or reject. The spec says what the proposal must contain. This plan fixes its outline, sources, how options are developed, how it is checked and where human gates fall. It is a plan for writing a document. It is not a software plan, and no code is involved.

## Technical Context

**Language/Version**: Markdown (GitHub-flavoured)

**Primary Dependencies**: None. Git and standard text-search commands are used only for the checks below.

**Storage**: Git-tracked Markdown files in the ASEP repository, under `docs/evidence/pilot-001/P001-002/`

**Testing**: Documentation review checks (see Verification approach). There is no automated test suite.

**Target Platform**: Readers of the ASEP repository: security owner, delivery lead, architecture reviewer, project owner

**Project Type**: Documentation proposal (PILOT-001 evidence item), not a software project

**Performance Goals**: Not applicable

**Constraints**: A0 autonomy. R1 for the drafting work only. Documentation only, no code, scanners, hooks, CI or history rewriting. Non-binding draft. No change to baseline policy, the constitution or accepted ADRs. Synthetic placeholder examples only. No secrets or credentials, and no personal data beyond the role-holder names accepted in the 2026-12-04 decision (see the open issue below).

**Scale/Scope**: One proposal document covering four topics, one decision list, one risk assessment and one delivery plan for decision and later adoption. No unknowns remain that need clarification.

## Constitution Check

*Gate: must pass before Phase 0. Re-checked after Phase 1.* The agent's own reading, against `.specify/memory/constitution.md` v1.1.0. It is not an approval.

| Item | Assessment |
| --- | --- |
| 1. Specifications state outcomes before implementation | Met. The spec was approved at G1 (scope only) before this plan. |
| 2. Plans identify dependencies, risks, verification and rollback | Met by this plan. Rollback is simple: the work is uncommitted Markdown on a review branch, so it can be discarded or reverted without touching anything else. |
| 3. Changes small enough to review and reverse | Met, with a watch item. One new proposal file plus small record edits. The proposal covers four topics, so its length is a review risk. The outline below keeps each topic to a fixed shape. |
| 4. Tests and evidence proportionate to impact | Met for R1 documentation. There are mechanical checks and human review, no automated tests. A pattern search cannot prove the absence of every sensitive item, so the delivery lead's own check remains necessary. |
| 5. Security, privacy and accessibility are requirements | Security and privacy are addressed by the synthetic-only rule and the credential-pattern check. The pilot records name approvers, which conflicts with the pilot's "no personal data" wording. That is an open issue (see below), not something this plan resolves or waives. The topic is security, and the security owner and delivery lead are the same person in this pilot (accepted risk for R0/R1 only). Accessibility: plain Markdown with headings and tables, no user interface. |
| 6. Exceptions need an owner, expiry and rationale | No exception is requested or assumed by this plan. An unsigned draft exception request exists (`08-DRAFT-EXCEPTION-REQUEST.md`). It is not submitted or approved, and no task depends on it. The combined-roles arrangement is the accepted PILOT-001 rule for R0/R1, not an exception, and does not extend to R2/R3 work or to later adoption. |
| Risk and control model | The drafting work is R1 (recorded at G0, `01-BRIEF.md`). On 2026-12-04 the personal-data trigger in `01-BRIEF.md` was engaged under the conservative reading. The delivery lead confirmed R1 and A0 (`06-REVIEW-RECORD.md`), and the item continues. Any later adoption is classified under ADR-005 by its actual scope and impact at that time (spec FR-011). R1 does not carry over to it. |
| Governance | No baseline change is planned. Candidate baseline wording, if the proposal includes any, is marked as a candidate and is not applied to any baseline file. |

Post-design re-check (after Phase 1): unchanged. No violation, so Complexity Tracking is empty.

## Phase 0 and Phase 1 outputs, and deviations from the adapter default

Phase 0 (research): no unknowns remain. The Technical Context has no clarification markers. The sources are repository documents (listed below) and no external research is needed. Legal and platform-policy questions are out of scope (spec assumption), so **`research.md` is not created**.

| Adapter default output | This plan | Reason |
| --- | --- | --- |
| `research.md` | Not created | No unknowns to resolve |
| `data-model.md` | Not created | The spec's Key Entities are the data model for a policy document |
| `contracts/` | Not created | No external interfaces |
| `quickstart.md` | Not created | The validation guide is the Verification approach below |

These deviations are recorded for the adapter trial. They follow the instruction to keep outputs proportionate and avoid duplicate artefacts. `tasks.md` is not created by this command.

## Proposal outline

The deliverable is `docs/evidence/pilot-001/P001-002/proposal.md`. It will be drafted only after the plan passes G3. Each of the four topic sections has the same shape: current position (interim rule and sources), decision dimensions, at least two alternatives plus the interim rule, trade-offs and risks, and the decision the security owner must make. That shape makes SC-001 and SC-002 checkable.

| # | Section | Satisfies | Main sources |
| --- | --- | --- | --- |
| 1 | Status, purpose, scope and source list; what is left to the security owner | FR-001, FR-013 | Spec; `01-BRIEF.md`; `docs/DECISION_BACKLOG.md` |
| 2 | Retention | FR-002, SC-001, SC-002 | Interim rule in `docs/engineering/PILOT-001-brief-to-approved-plan.md`; ADR-003; backlog row on retention |
| 3 | Classification of evidence (labels distinct from R0 to R3) | FR-003, SC-001, SC-002 | ADR-005; constitution; `docs/GLOSSARY.md`; P001-001 evidence for what pilot evidence contains |
| 4 | Access to evidence documents (identity model referenced, not defined) | FR-004, FR-015, SC-001, SC-002 | `docs/engineering/ROLE_CATALOGUE.md`; ADR-004; backlog row on identity model |
| 5 | Secret redaction and remediation (at least six options, none mandated) | FR-005, SC-003 | Interim rule; ADR-003; PILOT-001 attestation in `START-RECORD.md` |
| 6 | Risk assessment per topic | FR-006 | All of the above; Architecture Principles 3 and 5 |
| 7 | Verification approach for the proposal and for a future adopted policy | FR-007 | This plan's verification section; ADR-003; ADR-005 |
| 8 | Required security-owner decisions (single list) | FR-008, SC-004 | Sections 2 to 5; backlog |
| 9 | Delivery plan for decision and later adoption; adoption classified by actual scope and impact | FR-009, FR-011 | Constitution; ADR-005; phase cards; `docs/AUTONOMY_MODEL.md` |
| 10 | Alignment check: conflicts, gaps and any candidate baseline wording | FR-010 | ADR-003; ADR-005; constitution; interim rule; backlog |
| 11 | Dependencies and boundaries with other open decisions | FR-015 | Backlog (identity model, system of record, cross-repository governance) |
| 12 | Source and assumption register | FR-013, SC-005 | Each claim cites a source or is labelled an assumption or the agent's judgement |

FR-012 (no code, tooling, real secrets) applies to every section. FR-014 (index entry, review record, no agent approvals) and FR-016 (tracked changes kept apart from the ignored `.specify/feature.json`) are met by the work-item records, not by the proposal text. SC-006 and SC-007 are met by the checks below.

## How options will be developed

For each topic the agent will:

1. State the **current position** and the baseline requirement it serves. Where an interim rule exists, quote it. The interim retention rule is that evidence is kept in read-only or archive form after the completion review and is not deleted by default. Where no interim rule exists, say so, and give the effective baseline position with its source. Do not write an interim rule that the baseline does not contain. As an expectation to confirm against the sources when drafting: retention has an interim rule, while classification, access and secret redaction have only partial positions (for example the pilot attestation, the pilot's Git and pull-request practice, and the role catalogue).
2. List the decision dimensions. Examples: for retention, trigger, period, form and end-of-retention handling; for classification, number of labels and who assigns them; for access, which document actions are controlled and who approves.
3. Build at least two alternatives that differ on those dimensions, from lighter to stricter, besides the current position. The "do nothing" case is the current position itself.
4. Assess each alternative against the baseline drivers: evidence must be linked and retained with access controls (ADR-003), proportionate controls (ADR-005), small reviewable changes (constitution), the pilot's single-person role arrangement, and the fact that Git history is durable.
5. For secret remediation, describe the six option categories from FR-005 (prevention at source, credential revocation or rotation, forward redaction with an annotation, history rewriting, restricted quarantine or archive, recording the exposure unchanged). For each, say when it applies, its trade-offs, and its tension with "not deleted by default". The text will not say that any one option is required in every case.
6. Give no recommendation unless it is labelled as the agent's non-binding recommendation, and keep it separate from the decision list.

**Terminology.** "Disposition" has two meanings in this item. In the spec's FR-002 it means how evidence is handled at the end of retention. In the plan, tasks and review record it means a reviewer's accept, amend or reject. From here on, the plan and tasks say **end-of-retention handling** for the first and **review disposition** for the second.

**Spec wording and current position.** SC-002 says "in addition to the current interim rule". Where no interim rule exists, this plan reads that as "in addition to the current position" (step 1). The sponsor accepted proposed change P-1 on 2026-12-04, and SC-002 now says "current position" (see below).

### Edge cases from the spec

The spec's seven edge cases are each assigned to a section and a task, so none is left without coverage. The edge cases are unchanged. The only spec changes after G1 are the three accepted ones below.

| Spec edge case | Proposal section | Task |
| --- | --- | --- |
| A secret is found in existing evidence while evidence is not deleted by default | 5 | T007 |
| Evidence contains personal data or other sensitive material despite the pilot attestation: what each classification option would require next, without defining a remediation procedure | 3, and 5 for secrets | T005, T007 |
| Classification labels confused with R0 to R3: distinct names, and how the two relate | 3 | T005 |
| One person holds every role, including security owner: which proposed access or approval rules would not give separation of duties | 4, and 9 for adoption approvals | T006, T010 |
| A retention or end-of-retention handling option conflicts with applicable law or platform policy, which takes precedence | 2 and 10 | T004, T012 |
| A decision depends on another open decision (identity model, system of record) | 11 | T013 |
| Candidate baseline wording mistaken for approved policy | 10 | T012 |

## Verification approach

Checks for this documentation item. They produce evidence and approve nothing.

| ID | Check | How | Satisfies |
| --- | --- | --- | --- |
| V-01 | Diff boundary | List tracked changes and untracked files. All must be under `docs/evidence/pilot-001/` | SC-007 |
| V-02 | No baseline change | The change set against `main` has no change in `docs/adr/`, `.specify/memory/`, `docs/engineering/`, the top-level `docs/*.md` files, `AGENTS.md` or `CLAUDE.md` | SC-007, FR-010 |
| V-03 | No `specs/` directory and no non-Markdown files under the evidence area | Directory and file listing | FR-012 |
| V-04 | Credential-pattern search over the P001-002 files and `INDEX.md` | The same pattern search used earlier in this item, as defined by the V-03 check in `docs/evidence/pilot-001/P001-001/07-MECHANICAL-CHECK-OUTPUT.md`, which quotes the full pattern list (key, token, password, `AKIA`, private-key and email-address patterns). The exact pattern list, and any change to it, is recorded in `07-CHECK-OUTPUT.md` (T015). A match must be a labelled synthetic placeholder. The patterns look for credential-like strings and email-address patterns only. They do not detect names or other personal data, or production identifiers, and a clean result is not evidence that none are present | SC-006, credential-like limb only |
| V-05 | Synthetic-example and identifier read check | Read every example secret or credential-like string and confirm it is a labelled placeholder. Read the files for production identifiers. For this check, a **production identifier** is a string that identifies a real production system or record: an account ID, hostname, ARN, resource name, customer, order or payment reference, or credential store. Also read for other identifying strings (email addresses, account handles, phone-like numbers, user-profile paths, machine names). Each is a finding, and none is counted as a pass. List each place where a named person appears as a finding. The current treatment of named role holders and approvers is the 2026-12-04 decision that role-holder names are accepted in this public repository (delivery lead and security owner entries in `06-REVIEW-RECORD.md`). That decision is not an exception and not a baseline change, and it leaves the open issue below unresolved. A role holder's or approver's name is therefore listed as a finding "accepted under the 2026-12-04 decision". Any other identifying string, or a person who is not a role holder or approver, is listed as an unresolved finding for the security owner and may engage the personal-data trigger again (T003). The result for personal data is a finding, not a pass or fail, until the open issue is resolved. The read covers only what the reader sees | FR-012, SC-006 |
| V-06 | Traceability | The proposal contains a table mapping each of FR-001 to FR-016 and SC-001 to SC-007 to a section or record. Read to confirm no gap | FR-013 |
| V-07 | Topic completeness | Each topic states its current position with its source (the interim rule where one exists, otherwise a statement that none exists plus the effective baseline position), at least two alternatives besides it, trade-offs and a decision. The remediation section has at least six options. A text search finds no wording that makes history rewriting always required. This is a read check. It confirms that these elements are present. It cannot establish that the alternatives are exhaustive or that the trade-offs are correct, which is for the security owner's review | SC-001 to SC-003, FR-005 |
| V-08 | Decision list completeness | Each decision has options, consequence of deferring, what it blocks and dependencies | SC-004 |
| V-09 | Source labelling and citation sample | Fixed, repeatable sample defined below. Each sampled claim cites a source or is labelled an assumption or the agent's judgement, and each cited source is opened to confirm it says what is claimed | FR-013, SC-005 |
| V-10 | Baseline alignment | Compare against ADR-003, ADR-005, the constitution, the interim rule and the backlog, and list conflicts and gaps | FR-010 |
| V-11 | Adoption wording | The proposal does not set the class or approvals for later adoption and does not treat R1 as carrying over | FR-011 |
| V-12 | `feature.json` handling | `.specify/feature.json` is recorded in `01-BRIEF.md` and is not counted in the change set | FR-016 |
| V-13 | Human review | Security owner review disposition for each topic. Delivery lead's security and privacy check. Final human diff review | Gates |

**Claim-review sample (V-09).** A *substantive claim* is a statement of fact about a baseline document, a rule, a role, a date or a number, or an assertion of a trade-off or risk. Headings, option names, linking sentences and recommendations already labelled as the agent's recommendation are not claims. The sample is: for each of sections 2 to 11, the first five substantive claims in document order (all of them if there are fewer than five). If any sampled claim in a section is unlabelled or uncited, every claim in that section is reviewed. The result table in `07-CHECK-OUTPUT.md` lists section, claim, citation or label, whether the source was opened, and the outcome. Another reviewer applying the same rule gets the same sample.

**Check runs.** V-01 to V-12 are run as a complete set after drafting, so reviewers see the results, and again as a complete set after the last revision. `07-CHECK-OUTPUT.md` holds only the latest complete run, rewritten whole and never appended or patched, with the run date, branch and a SHA-256 of each evidence file. Earlier runs are not retained. That keeps administrative evidence proportionate, and the hashes show which versions the run covered. A pattern search cannot prove that no sensitive item is present. That judgement belongs to the delivery lead's own check, and the check cannot settle the open issue below.

## Work-item stages and human gates

| Stage | Who does it | Gate or review |
| --- | --- | --- |
| Specify | Done. Spec drafted by the agent | G1 approved by the product sponsor on 2026-12-04, scope only |
| Design | Waived | **G2: the delivery lead waived a separate design note on 2026-12-04** (recorded in `06-REVIEW-RECORD.md`). Rationale: R1 work that produces a non-binding proposal, adopts no policy and makes no architecture decision. The security owner must still review the proposal's options and decisions. |
| Plan | This plan, then `tasks.md` (generated by `/speckit-tasks`, draft) | **G3 is pending.** The delivery lead approves the plan and tasks. |
| Draft | A0 agent writes `proposal.md` after G3 | None. Agent output only |
| Check | Agent runs V-01 to V-12 as a complete set after drafting, and again after the last revision | Evidence only |
| Review | Security owner reviews each topic and records accept, amend or reject. Delivery lead completes the security and privacy check and reviews the final diff | Human review dispositions. They are not adoption of a policy |
| Revise | Agent revises the smallest section needed | Returns to the narrowest correcting phase |
| Accept | Delivery lead accepts the documentation work item | G4. The work item is accepted as evidence, not as policy |

Commit, push and merge need separate human instructions. Rejection returns the work to the smallest responsible stage and does not discard valid upstream work.

## Risks to this work item

| Risk | Mitigation |
| --- | --- |
| The proposal is mistaken for approved policy | Status banner, non-binding wording, candidate text marked as candidate, no baseline file touched (V-02, V-11) |
| The agent decides a choice that belongs to the security owner | Options and decision list only. Recommendations labelled and kept separate (V-07, V-08) |
| A real secret or personal data enters the evidence | Synthetic placeholders only, pattern search, delivery lead's check (V-04, V-05) |
| Scope creep into the identity model, system of record or tooling | Section 11 lists boundaries. Reclassification triggers in `01-BRIEF.md` stop the item |
| The proposal is too long to review | Fixed shape per topic, one decision list, one register. The delivery lead may ask for a section to be split or cut |
| Single-person roles remove independent review | Accepted PILOT-001 risk for R0/R1. If an independent qualified reviewer becomes available, they review the final plan. Not extended to later adoption |

## Open dependencies

- **G2 design note or design waiver**: waived by the delivery lead on 2026-12-04. The security owner's review of the proposal is still required.
- **G3 plan and tasks approval**: pending.
- **Identity, authorisation and least-privilege model**: open, security owner, due before any work beyond A0. The proposal references it and does not define it.
- **System of record for specifications, approvals and evidence**: interim Git rule in place. The proposal does not decide it.
- **Cross-repository governance**: open. Out of scope.
- **PILOT-001 completion review**: target 2026-12-31. The proposal is an input to expansion decisions and does not depend on the review to be drafted.
- **Open issue: named approvers and the "no personal data" wording**: unresolved, see the next section. It affects SC-006 and checks V-04 and V-05.
- **Sponsor decision on proposed spec changes P-1 to P-3**: accepted and applied on 2026-12-04 (see below and `06-REVIEW-RECORD.md`). This is a new entry after G1. The G1 entry is unchanged.
- **Personal-data trigger outcome**: recorded by the delivery lead on 2026-12-04 (see the open issue section and `06-REVIEW-RECORD.md`). G3 is still pending.

## Open issue: named approvers in pilot records and the "no personal data" wording

**What the records say.**
- `docs/engineering/PILOT-001-START-RECORD.md` has the delivery lead attest that pilot evidence will contain no secrets, personal data or production credentials. `docs/engineering/PILOT-001-brief-to-approved-plan.md` says the same as a pilot rule.
- `docs/engineering/ROLE_CATALOGUE.md` says human approvals identify the approving role and person in the work item's evidence.
- A named approver appears in 12 pilot evidence files (69 occurrences, counted on 2026-12-04), including `START-RECORD.md`, `INDEX.md` and the briefs and review records of P001-001 and P001-002. The P001-001 files are already on `main`.
- The baseline does not define "personal data". Outside the evidence area it appears only in the two pilot sentences above.

**Status.** These two baseline requirements conflict as written, or at least are not reconciled, and nothing recorded settles which reading applies. This plan does not resolve it. It does not claim that any search shows personal data to be absent, it removes no names, and it assumes no exception. Whether a named approver is personal data under applicable law is outside ASEP's rules, and this plan gives no legal advice.

**Options for resolving the conflict under the constitution.** The decision belongs to the security owner and, for baseline changes, the ASEP project owner. None can be made inside this work item.

| Option | What it does | Constitution route and limits |
| --- | --- | --- |
| 1. Clarify the baseline wording | State that the names and roles of people who hold ASEP roles or approve gates, recorded as the role catalogue requires, are not "personal data" for the pilot attestation, or define the term for ASEP. Existing records become consistent without being altered | A baseline change: a documented proposal, an impact assessment and project-owner approval, with security-owner input because it concerns data and privacy. A baseline change is a reclassification trigger here, so it needs its own framed workflow and a classification based on its actual impact under ADR-005 |
| 2. Approved, time-bounded exception | Waive the "no personal data" control for approver and role-holder names in pilot evidence, with an owner, scope, rationale, compensating controls and an expiry date | The delivery lead requests it, the project owner approves it, and the security owner co-approves it because it involves privacy, data and identity. All three roles are one person here, so the approvals would not be independent, and the record would have to say so. It waives the conflict for a period and does not remove it. This plan does not assume it |
| 3. Change how future evidence identifies approvers | Record a role plus a pseudonymous identifier, resolved in a restricted record | Needs a baseline change to the role catalogue wording. It cannot alter records already committed without history rewriting. This work item excludes that (brief narrowing clause 4), but a separately framed remediation workflow would not be bound by that exclusion. It is in tension with "not deleted by default", which is a default and not a prohibition. It may not satisfy the requirement to identify the person. It depends on the access and classification decisions this proposal covers |
| 4. Record it as a security-owner decision and proceed | Add "do approver and role-holder names count as personal data, and how are they handled?" to the required security-owner decisions (classification topic), and leave existing records and the pilot wording unchanged | Within this work item's scope (FR-008, FR-015). It claims no compliance, assumes no exception and resolves nothing by itself |

**Agent view (non-binding).** Option 4 is the only one within this work item, so the plan uses it. Option 1 removes the conflict where Option 2 only waives it for a period, but the choice is the security owner's and the project owner's.

**Findings added 2026-12-04.** The repository is **public**. The named approver appears in 9 tracked evidence files on `main` and in 3 uncommitted P001-002 files, and nowhere else in tracked files. Commit metadata in the public history holds 3 author and committer identities (one GitHub service identity and two email addresses). The kinds and counts are recorded without reproducing details in `08-DRAFT-EXCEPTION-REQUEST.md`. The P001-002 brief also lists "personal data" among its reclassification triggers, and whether approver names trip it is part of this open issue. The delivery lead decides that, and this plan assumes nothing.

**Delivery lead's trigger outcome (2026-12-04).** The delivery lead recorded that the personal-data trigger was engaged under the conservative reading, that P001-002 stays R1 and A0 (documentation only, and the exposure predates the item), and that role-holder names are accepted in this public repository. Remediation, including the commit-address rewrite, is separate work. The decision was taken by one person holding every role and was not independently reviewed. The same person then recorded the decision on role-holder names in the security owner role. Both are verbatim in `06-REVIEW-RECORD.md`. It is a decision on this item only. It is not an exception, it does not change the pilot wording in the baseline and it does not resolve the conflict above, so Options 1 to 4 stay as they are. Status of the commit-address rewrite: it was carried out separately from this item after the findings above were recorded. Its effect on the commit metadata described above is not reflected in this plan's counts.

**Draft for Option 2.** An unsigned draft exception request is in `08-DRAFT-EXCEPTION-REQUEST.md`. It is not submitted or approved. It covers only a future permission for new evidence (Part A) and takes no position on the existing exposure (Part B), so it does not rule out visibility changes, file correction or history rewriting.

**Decision note.** `09-DECISION-NOTE.md` lists the pilot records that need a clarification, the options for the existing exposure, and whether the personal-data trigger requires a pause or reclassification, and who decides. It decides nothing.

**Effect on this item.** The proposal's classification section (T005) treats the question as a worked case. SC-006's personal-data limb is reported as a finding against this issue and is not counted as a pass (V-05). The pilot's own attestation wording is untouched.

## Changes to the G1-approved spec (accepted by the sponsor and applied, 2026-12-04)

The sponsor accepted P-1, P-2 and P-3 as drafted below on 2026-12-04, and later the same day accepted P-4 (below the P-3 block). They were applied to `spec.md` and recorded as a new entry after G1 in `06-REVIEW-RECORD.md`. The G1 entry is unchanged. The "Proposed" wordings below are what was applied, and the "Current" wordings are what the G1 version said. This was revision 2 of the drafts (2026-12-04): it added what each check can and cannot establish. The first proposal was only shown in chat and was not approved.

**P-1: SC-002 (`spec.md`, Success Criteria).**
- Current: "Every one of the four topics presents at least two alternatives in addition to the current interim rule, with trade-offs for each. The target is 100%."
- Proposed: "Every one of the four topics states its current position (the interim rule where one exists, otherwise a statement that none exists and the effective baseline position, with its source) and presents at least two alternatives in addition to it, with trade-offs for each. The target is 100%. A read check can confirm that the current position, its source, the alternatives and the trade-offs are present. It cannot establish that the alternatives are exhaustive or that the trade-offs are correct. That is for the security owner's review."

**P-2: SC-006 (`spec.md`, Success Criteria).**
- Current: "A search of the final documents finds no real credential, personal data or production identifier. The only matches are clearly labelled synthetic placeholders."
- Proposed: "Two checks are made on the final documents. A pattern search finds no credential-like string other than clearly labelled synthetic placeholders. It can show only that the listed patterns are absent, and cannot show that no secret or personal data is present. A read check finds no production identifier and confirms that each example is a labelled placeholder. It covers only what the reader sees. Neither check establishes that personal data is absent. Each place where a named person appears is reported as a finding and is handled under the open issue in `plan.md` (a security-owner decision, a baseline change or an approved exception), not counted as a pass."

**P-3: User Story 3, Acceptance Scenario 2 (`spec.md`).**
- Current: "**Given** the final documents, **When** the reviewer searches for credential-like or personal data, **Then** only clearly labelled synthetic placeholders are found."
- Proposed: "**Given** the final documents, **When** the reviewer runs the pattern search and the read check described in the plan, **Then** only clearly labelled synthetic placeholders are found among credential-like strings, no production identifier is found, and each named person is listed as a finding for resolution under the open issue in `plan.md`. The reviewer understands that these checks do not show that personal data is absent."

**P-4: User Story 3, introduction and Independent Test (`spec.md`).** Accepted by the sponsor and applied after the analysis found that the G1 wording could not be satisfied once the personal-data trigger had been engaged.
- Current (introduction): "...changes no baseline policy, contains no secrets or personal data, and introduces no tooling or enforcement."
- Applied: "...changes no baseline policy, contains no secrets or credentials and no personal data beyond the role-holder names accepted in the 2026-12-04 decision, and introduces no tooling or enforcement."
- Current (Independent Test): "A reviewer applies the reclassification triggers in `01-BRIEF.md` to the final change set and records that none occurred."
- Applied: "A reviewer applies the reclassification triggers in `01-BRIEF.md` to the final change set and records each trigger that occurred and its recorded outcome."
- Not changed: the edge case about personal data despite the pilot attestation (`spec.md` L64), left as the sponsor instructed.

## Project Structure

### Documentation (this feature)

```text
docs/evidence/pilot-001/P001-002/
├── 01-BRIEF.md             # Frame record (exists)
├── 06-REVIEW-RECORD.md     # Gate and disposition record (exists)
├── spec.md                 # Specification (exists, G1 approved, scope only)
├── checklists/
│   └── requirements.md     # Agent self-check of the spec (exists)
├── plan.md                 # This file (/speckit-plan output)
├── tasks.md                # Draft task list (generated by /speckit-tasks)
├── 08-DRAFT-EXCEPTION-REQUEST.md  # Unsigned draft for Option 2 of the open issue (not approved)
├── 09-DECISION-NOTE.md     # Decision note for the delivery lead and security owner (decides nothing)
├── proposal.md             # The deliverable, drafted after G3
└── 07-CHECK-OUTPUT.md      # One final run of the checks, unedited output
```

Also changed: `docs/evidence/pilot-001/INDEX.md` (the work item's row).

Not part of the change set: `.specify/feature.json`, a local gitignored Spec Kit file that points to this directory. It is recorded in `01-BRIEF.md`.

**Structure Decision**: The work item has no source code. All files are Markdown in the existing PILOT-001 evidence area, and nothing is created under `specs/`.

## Complexity Tracking

No Constitution Check violations. Nothing to justify.
