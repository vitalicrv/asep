# Feature Specification: Evidence Retention, Classification, Access and Secret-Redaction Policy Proposal

**Feature Branch**: `pilot-001/p001-002-evidence-policy`

**Created**: 2026-12-03

**Status**: Approved at G1 by the product sponsor on 2026-12-04, scope only (see `06-REVIEW-RECORD.md`). It is not a retention or security policy and not an implementation approval. Agent-drafted under A0. Revised 2026-12-04 before G1: removed the agent-chosen review-time target (former SC-008), reworded FR-011 and added FR-016. Revised again on 2026-12-04, after G1, on the sponsor's acceptance of proposed changes P-1, P-2 and P-3: SC-002, SC-006 and User Story 3 Acceptance Scenario 2 were reworded as drafted in `plan.md`. The sponsor then accepted proposed change P-4 (also 2026-12-04, after G1): the User Story 3 introduction and its Independent Test were reworded. No other text changed. The G1 approval entry is kept as it was, and the revision has its own entry in `06-REVIEW-RECORD.md`.

**Input**: User description: "Draft a reviewable proposal for ASEP evidence retention, classification, access, and secret-redaction policy before expansion beyond PILOT-001. Include options, risks, verification, required security-owner decisions, and a delivery plan." (Approved brief, G0 approved 2026-12-03. See `01-BRIEF.md` for the narrowing clauses and reclassification triggers.)

**Nature of this specification**: It states what the proposal document must contain and how it will be judged. It does not choose any retention period, classification scheme, access rule or redaction method. Those are open decisions for the security owner.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Security owner can decide from the proposal alone (Priority: P1)

The security owner opens the proposal and finds, for each of the four topics (retention, classification, access, secret redaction), the problem, the realistic options, the trade-offs and risks, and a clearly stated decision to make. They can accept, amend or reject each topic without reading anything else except cited sources.

**Why this priority**: The backlog and the PILOT-001 start record make this policy a security-owner decision due before expansion beyond PILOT-001. Without a reviewable proposal there is nothing to decide.

**Independent Test**: A reviewer reads only the proposal and records, for each topic, a disposition (accept, amend, reject) and the options considered. The test passes if no topic needs outside explanation to reach a disposition.

**Acceptance Scenarios**:

1. **Given** the completed proposal, **When** the security owner reads the retention section, **Then** they see the current interim rule, at least two alternatives, the trade-offs, and the decision they must make.
2. **Given** the completed proposal, **When** the security owner reads the secret-redaction section, **Then** they see several remediation options with the conditions under which each applies, and no option is presented as required in every case.
3. **Given** the completed proposal, **When** the security owner looks for what only they can decide, **Then** a single list of required security-owner decisions gives, for each, the options, the consequence of not deciding, and what it blocks.

---

### User Story 2 - Delivery lead can see how adoption would be planned (Priority: P2)

The delivery lead reads the delivery plan and can see the stages that would take an accepted proposal toward adoption, who is accountable at each stage by role, which gates and evidence apply, and how adoption could be stopped or reversed. The plan describes a future workflow. It does not perform or authorise any step.

**Why this priority**: The brief asks for a delivery plan, and the pilot's rule is that expansion needs a separate, authorised workflow. The plan makes that handover reviewable.

**Independent Test**: A reviewer checks that every plan stage names an accountable role, an exit condition and the evidence it produces, and that no stage is stated as already approved.

**Acceptance Scenarios**:

1. **Given** the delivery plan, **When** the delivery lead reads a stage, **Then** it names the accountable role, the evidence produced and the exit condition.
2. **Given** the delivery plan, **When** the delivery lead looks for the risk class and security approvals needed for adoption, **Then** the plan says adoption is classified by its actual scope and impact under ADR-005 at that time, and does not set the class or the approvals in advance.

---

### User Story 3 - Pilot reviewer can confirm the draft stayed within its boundaries (Priority: P3)

A pilot reviewer checks that the draft is non-binding, changes no baseline policy, contains no secrets or credentials and no personal data beyond the role-holder names accepted in the 2026-12-04 decision, and introduces no tooling or enforcement. They use the verification approach in the proposal and the repository's evidence-index checks.

**Why this priority**: PILOT-001 allows only R0/R1 documentation work at A0. The reviewer needs a simple way to see that this item did not drift above that ceiling.

**Independent Test**: A reviewer applies the reclassification triggers in `01-BRIEF.md` to the final change set and records each trigger that occurred and its recorded outcome.

**Acceptance Scenarios**:

1. **Given** the final change set, **When** the reviewer lists the changed files, **Then** all are under `docs/evidence/pilot-001/` and none is baseline policy, a constitution file or an accepted ADR.
2. **Given** the final documents, **When** the reviewer runs the pattern search and the read check described in the plan, **Then** only clearly labelled synthetic placeholders are found among credential-like strings, no production identifier is found, and each named person is listed as a finding for resolution under the open issue in `plan.md`. The reviewer understands that these checks do not show that personal data is absent.

---

### Edge Cases

- A secret is found in existing evidence, and the interim rule says evidence is not deleted by default. The proposal explains the options and the trade-offs and does not assume one answer.
- Evidence contains personal data or other sensitive material despite the pilot attestation. The proposal says what each classification option would require next, without defining a remediation procedure.
- Evidence classification labels could be confused with the R0 to R3 risk classes. The proposal uses distinct names and says how the two relate.
- One person holds every role in the pilot, including security owner. The proposal states which proposed access or approval rules would not give separation of duties under that arrangement.
- A retention or disposition option conflicts with applicable law or platform policy. The proposal notes that these take precedence over ASEP rules under the constitution.
- A decision depends on another open decision, such as the identity and least-privilege model or the system of record for specifications, approvals and evidence. The proposal lists the dependency and does not decide the other item.
- The proposal's candidate baseline wording is mistaken for approved policy. Any such wording is labelled as a candidate and is not applied to any baseline file.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The proposal MUST state its purpose, scope, status (non-binding draft) and source documents, and MUST state which decisions it leaves to the security owner.
- **FR-002**: The proposal MUST cover **retention** with the current interim rule, at least two alternatives, and for each: retention triggers and periods, the form in which evidence is kept, how disposition would work, and the trade-offs.
- **FR-003**: The proposal MUST cover **classification** of evidence with at least two alternative schemes, who would assign a label, what changes when a label changes, and how labels are kept distinct from the R0 to R3 risk classes.
- **FR-004**: The proposal MUST cover **access** to evidence documents (who may read, write and approve) with alternatives and trade-offs. It MUST treat the identity and least-privilege model as a separate security-owner decision, referenced and not defined.
- **FR-005**: The proposal MUST cover **secret redaction and remediation** by describing the available options, including at least: prevention at source, credential revocation or rotation, forward redaction with an annotation, history rewriting, restricted quarantine or archive, and recording the exposure without changing the record. For each option it MUST give when it applies, its trade-offs and its tension with the rule that evidence is not deleted by default. It MUST NOT state or imply that history rewriting is required in every case.
- **FR-006**: The proposal MUST include a risk assessment for each topic that names the main risks, their qualitative likelihood and impact, and mitigations.
- **FR-007**: The proposal MUST describe a verification approach: how a reviewer can check the proposal itself (traceability, consistency with baseline documents, absence of sensitive content), and how a future adopted policy could be verified. The approach is described, not executed, for the future policy.
- **FR-008**: The proposal MUST contain one list of required security-owner decisions. For each decision it MUST give the options, the consequence of deferring, what it blocks, and its dependencies. It MAY include a labelled agent recommendation, which is not a decision.
- **FR-009**: The proposal MUST contain a delivery plan with ordered stages, accountable roles, gates, evidence produced, exit conditions and the means to stop or reverse adoption.
- **FR-010**: The proposal MUST be checked for alignment with the interim rule in `PILOT-001-brief-to-approved-plan.md`, the decision-backlog rows, ADR-003, ADR-005 and the constitution, and MUST list any conflicts or gaps it finds. Candidate baseline wording, if included, MUST be marked as a candidate and MUST NOT be applied to any baseline file.
- **FR-011**: The proposal MUST state that any later adoption of a policy is classified under ADR-005 by its actual scope and impact at that time, and that the approvals and evidence follow from that class. It MUST NOT pre-set the class or the approvals, and MUST NOT treat the R1 classification of this drafting work as the class of adoption.
- **FR-012**: The work item MUST NOT include code, scanners, hooks, CI changes, history rewriting, or deletion or archiving of existing evidence, and MUST NOT use credentials or real secrets. Examples of secrets MUST be synthetic placeholders that are clearly labelled.
- **FR-013**: Each substantive claim in the proposal MUST cite a source document or be labelled as an assumption or as the agent's judgement.
- **FR-014**: The work item MUST have an evidence-index entry and a review record. The agent MUST NOT record an approval for any gate. Human approvals are entered only on the human's stated approval.
- **FR-015**: The proposal MUST name the other open decisions it depends on or borders (the identity and least-privilege model, the system of record, cross-repository governance) and MUST state that it does not decide them.
- **FR-016**: The work item's evidence MUST distinguish the tracked evidence changes (the files in the change set) from the ignored local Spec Kit state in `.specify/feature.json`. That file does not appear in a diff, so its existence, content and effect MUST be recorded separately, and it MUST NOT be counted as part of the change set or as evidence of review.

### Key Entities *(include if feature involves data)*

- **Evidence record**: A document or artefact kept as evidence of a work item. Key attributes: work item, kind, classification label, retention state, who may access it.
- **Evidence classification label**: A category describing how sensitive an evidence record is and how it is handled. It is separate from the R0 to R3 risk class.
- **Retention rule**: When evidence is kept, in what form, for how long, and what happens at the end.
- **Document access rule**: Who may read, write and approve a given class of evidence document. It does not cover identity or credentials.
- **Secret exposure**: An instance of a secret or credential appearing in an evidence record.
- **Remediation option**: A way to respond to a secret exposure, with its applicability conditions and trade-offs.
- **Security-owner decision**: A choice that only the security owner may make, with its options, consequence of deferring and dependencies.
- **Adoption stage**: A step in the future workflow that would take an accepted proposal toward adoption, with its accountable role, evidence and exit condition.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: For each of the four topics, a reviewer can record a disposition (accept, amend or reject) from the proposal alone. The target is 4 of 4 topics.
- **SC-002**: Every one of the four topics states its current position (the interim rule where one exists, otherwise a statement that none exists and the effective baseline position, with its source) and presents at least two alternatives in addition to it, with trade-offs for each. The target is 100%. A read check can confirm that the current position, its source, the alternatives and the trade-offs are present. It cannot establish that the alternatives are exhaustive or that the trade-offs are correct. That is for the security owner's review.
- **SC-003**: The secret-remediation section presents at least six options, and none is stated as mandatory for every case.
- **SC-004**: Every item in the security-owner decision list has options, a consequence of deferring and a stated dependency. The target is 100%.
- **SC-005**: Every substantive claim cites a source or is labelled an assumption or the agent's judgement. A reviewer's sample check finds no unlabelled claim.
- **SC-006**: Two checks are made on the final documents. A pattern search finds no credential-like string other than clearly labelled synthetic placeholders. It can show only that the listed patterns are absent, and cannot show that no secret or personal data is present. A read check finds no production identifier and confirms that each example is a labelled placeholder. It covers only what the reader sees. Neither check establishes that personal data is absent. Each place where a named person appears is reported as a finding and is handled under the open issue in `plan.md` (a security-owner decision, a baseline change or an approved exception), not counted as a pass.
- **SC-007**: The tracked change set contains no file outside `docs/evidence/pilot-001/`, no code, and no change to baseline policy, the constitution or an accepted ADR. The ignored local file `.specify/feature.json` is not part of the tracked change set and is recorded separately (FR-016).

## Assumptions

- The product sponsor, delivery lead, security owner and project owner are all Vitalii Sinkevych for this pilot, as recorded in `../START-RECORD.md`.
- The proposal serves the repository-based evidence model used in PILOT-001. Cross-repository evidence, other organisations' records and customer data are out of scope.
- "Access" means access to evidence documents only. The identity and least-privilege model remains a separate decision, due before any work beyond A0.
- The interim rule (evidence is retained in read-only or archive form after the completion review and is not deleted by default) stays in force until the security owner decides otherwise.
- Applicable law and platform policy take precedence over ASEP rules, as the constitution's precedence order says. The proposal does not give legal advice.
- The proposal may include an agent recommendation, labelled as such. The security owner decides.
- Adopting a policy is separate from drafting this proposal. The R1 classification applies to the drafting work only. A later adoption is classified by its actual scope and impact (for example, whether it changes baseline rules, adds tooling, or affects sensitive data), and its approvals follow from that class.
- `.specify/feature.json` is local, gitignored Spec Kit state. It is a side effect of running `/speckit-specify`, not a deliverable, and it is recorded in `01-BRIEF.md` apart from the tracked evidence changes.
- The security owner's answers to any question raised while drafting are recorded as sponsor or security-owner decisions and are not gate approvals.
- This specification stays a draft until the product sponsor approves it at gate G1. `/speckit-plan` and `/speckit-tasks` are not run before that review.
- The Spec Kit feature directory is `docs/evidence/pilot-001/P001-002/` and not `specs/`, because the PILOT-001 evidence location is the system of record for this pilot.
