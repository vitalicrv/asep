# Tasks: Evidence Retention, Classification, Access and Secret-Redaction Policy Proposal

**Input**: `docs/evidence/pilot-001/P001-002/spec.md` (G1 approved 2026-12-04, scope only; revised after G1 on 2026-12-04 by the sponsor-accepted changes P-1 to P-4, recorded as new entries in `06-REVIEW-RECORD.md` with the G1 entry unchanged) and `plan.md` (draft; G2 waived 2026-12-04; G3 pending). An unsigned draft exception request (`08-DRAFT-EXCEPTION-REQUEST.md`, not approved) and a decision note (`09-DECISION-NOTE.md`, which decides nothing) sit beside them. No task here depends on or assumes an exception.

**Status**: Draft task list (A0). Not reviewed. G3 is not passed. Nothing here approves a gate. Revised 2026-12-04, before G3, after a read-only consistency analysis (current position, edge-case coverage, one complete check run, a defined claim sample, terminology), and revised again the same day to follow P-1 to P-4 and the delivery lead's and security owner's 2026-12-04 decisions on role-holder names.

**Terminology**: *end-of-retention handling* is what the spec's FR-002 calls "disposition". *Review disposition* is a reviewer's accept, amend or reject. *Current position* is the interim rule where one exists, otherwise a statement that none exists plus the effective baseline position with its source (see `plan.md`).

**Dependency that blocks all drafting**: No task from T002 onward may start until the delivery lead has approved G3 in `06-REVIEW-RECORD.md`. T001 checks this. `proposal.md` does not exist yet and is not drafted by this command.

**Nature of these tasks**: They are documentation tasks for writing a non-binding proposal. No code, scanners, hooks, CI, history rewriting, deletion or archiving of existing evidence, and no credentials. No task decides a retention, classification, access or redaction choice, or sets the class or approvals of a later adoption.

**Format**: `- [ ] T### [HUMAN] [US#] Description with file path (traces)`. `[HUMAN]` means only a person may do it and the agent never does. `[US#]` is the spec user story: US1 security owner decides from the proposal, US2 delivery lead sees the adoption plan, US3 reviewer confirms boundaries. No `[P]` marker is used: all drafting edits one file, so tasks run in order.

**Paths** (all under `docs/evidence/pilot-001/`): `P001-002/proposal.md` (deliverable), `P001-002/07-CHECK-OUTPUT.md` (one final check run), `P001-002/06-REVIEW-RECORD.md`, `P001-002/01-BRIEF.md`, `INDEX.md`.

---

## Phase 1: Preparation (agent, after G3)

- [ ] T001 Read `docs/evidence/pilot-001/P001-002/06-REVIEW-RECORD.md` and confirm the G3 row shows a human approval with approver and date. If it does not, stop and report. Do not infer approval from this task list existing. (Plan: stages)
- [ ] T002 Re-read the sources named in the "Proposal outline" table of `docs/evidence/pilot-001/P001-002/plan.md`, then create `docs/evidence/pilot-001/P001-002/proposal.md` with a non-binding status banner, the twelve section headings of the outline, and an empty source and assumption register at section 12. (FR-001, FR-013)
- [ ] T003 Re-read the narrowing clauses and reclassification triggers in `docs/evidence/pilot-001/P001-002/01-BRIEF.md` and keep them as a checklist while drafting. The personal-data trigger was engaged on 2026-12-04 and its outcome is recorded in `06-REVIEW-RECORD.md` (delivery lead: R1 and A0 confirmed, role-holder names accepted). That known, dispositioned trigger does not stop the item again. Any other trigger stops the item and is reported to the delivery lead. So does any new occurrence of the personal-data trigger, meaning personal data beyond the accepted role-holder names or a change to what was accepted. (FR-011, FR-012)

---

## Phase 2: Draft proposal sections (agent)

### US1 (P1): Security owner can decide from the proposal alone

**Goal**: For retention, classification, access and secret redaction, the proposal gives the interim rule, at least two alternatives, trade-offs and risks, and the decision to make.

**Independent test**: A reviewer reads only these sections of `proposal.md` and records a review disposition for each topic.

- [ ] T004 [US1] Draft section 2 (Retention) in `docs/evidence/pilot-001/P001-002/proposal.md`: the current position (the interim rule, quoted), decision dimensions (trigger, period, form, end-of-retention handling), at least two alternatives, trade-offs, and the decision for the security owner. Note that applicable law and platform policy take precedence over ASEP rules and give no legal advice. Cite sources or label claims. (FR-002, FR-013, SC-001, SC-002; spec edge case on law precedence)
- [ ] T005 [US1] Draft section 3 (Classification) in `docs/evidence/pilot-001/P001-002/proposal.md`: the current position (state that no interim classification scheme exists if the sources show none, and give the effective baseline position with its source), at least two alternative schemes, who assigns a label, what changes when a label changes, label names distinct from R0 to R3 and how the two relate. Say what each option would require next if personal data or other sensitive material is found despite the pilot attestation, without defining a remediation procedure. Treat the named-approver question in the "Open issue" section of `plan.md` as a worked case and do not resolve it. (FR-003, FR-013, SC-001, SC-002; spec edge cases on sensitive material and on label confusion)
- [ ] T006 [US1] Draft section 4 (Access) in `docs/evidence/pilot-001/P001-002/proposal.md`: the current position (state if no interim access rule exists, with the effective baseline position and source), who may read, write and approve evidence documents, with alternatives and trade-offs. State which proposed access or approval rules would not give separation of duties while one person holds every role. Reference the identity and least-privilege model as a separate open decision and do not define it. (FR-004, FR-015, SC-001, SC-002; spec edge case on separation of duties)
- [ ] T007 [US1] Draft section 5 (Secret redaction and remediation) in `docs/evidence/pilot-001/P001-002/proposal.md`: the current position (state that no interim remediation rule exists if the sources show none), and at least the six option categories in FR-005, each with when it applies, trade-offs and its tension with "not deleted by default". Do not state that any option is required in every case. Use only clearly labelled synthetic placeholders. (FR-005, FR-012, SC-001, SC-002, SC-003; spec edge case on a secret in existing evidence)
- [ ] T008 [US1] Draft section 6 (Risk assessment) in `docs/evidence/pilot-001/P001-002/proposal.md`: main risks per topic with qualitative likelihood, impact and mitigations. (FR-006)
- [ ] T009 [US1] Draft section 8 (Required security-owner decisions) in `docs/evidence/pilot-001/P001-002/proposal.md` as one list. Each decision gives options, the consequence of deferring, what it blocks and its dependencies. Include the named-approver and "personal data" question from the "Open issue" section of `plan.md`, with its options. A recommendation is allowed only if labelled as the agent's non-binding recommendation. (FR-008, SC-004)

### US2 (P2): Delivery lead can see how adoption would be planned

**Goal**: The proposal describes the stages that would take an accepted proposal toward adoption, and how verification and reversal would work, without performing or authorising any step.

**Independent test**: Every stage names an accountable role, an exit condition and the evidence it produces, and none is stated as approved.

- [ ] T010 [US2] Draft section 9 (Delivery plan for decision and later adoption) in `docs/evidence/pilot-001/P001-002/proposal.md`: ordered stages, accountable roles, gates, evidence, exit conditions and the means to stop or reverse. State that any later adoption is classified under ADR-005 by its actual scope and impact at that time and that approvals follow from that class. Do not set the class or approvals, and do not treat this item's R1 as carrying over. State which adoption approvals would lack separation of duties under single-person roles. (FR-009, FR-011; spec edge case on separation of duties)
- [ ] T011 [US2] Draft section 7 (Verification approach) in `docs/evidence/pilot-001/P001-002/proposal.md`: how a reviewer checks this proposal, and how a future adopted policy could be verified. Describe only. Do not run anything for the future policy. (FR-007)

### US3 (P3): Pilot reviewer can confirm the draft stayed within its boundaries

**Goal**: The draft is non-binding, changes no baseline policy, contains no secrets or credentials and no personal data beyond the role-holder names accepted in the 2026-12-04 decision, and introduces no tooling. The checks cannot show that other personal data is absent (see SC-006).

**Independent test**: A reviewer applies the reclassification triggers in `01-BRIEF.md` to the final change set and records each trigger that occurred and its recorded outcome.

- [ ] T012 [US3] Draft section 10 (Alignment check) in `docs/evidence/pilot-001/P001-002/proposal.md`: compare the proposal with ADR-003, ADR-005, the constitution, the interim rule and the decision-backlog rows, and list conflicts and gaps, including the named-approver and "no personal data" conflict. Say that applicable law and platform policy take precedence. Mark any candidate baseline wording as a candidate and do not apply it to any baseline file. (FR-010; spec edge cases on law precedence and on candidate wording)
- [ ] T013 [US3] Draft section 11 (Dependencies and boundaries) in `docs/evidence/pilot-001/P001-002/proposal.md`: name the identity and least-privilege model, the system of record and cross-repository governance as open decisions this proposal does not decide. (FR-015)
- [ ] T014 [US3] Complete sections 1 and 12 in `docs/evidence/pilot-001/P001-002/proposal.md`: purpose, scope and status, the source and assumption register, and a table mapping each of FR-001 to FR-016 and SC-001 to SC-007 to a section or record. (FR-001, FR-013, SC-005)

---

## Phase 3: Checks and records (agent)

- [ ] T015 Run the mechanical checks V-01 to V-04 and V-12 from `plan.md`, as the first half of one complete run (V-01 to V-12), and write the unedited output to `docs/evidence/pilot-001/P001-002/07-CHECK-OUTPUT.md` with the run date, branch and a SHA-256 of each evidence file. Record in the file the exact pattern list used for V-04 and its source (the V-03 pattern search quoted in `docs/evidence/pilot-001/P001-001/07-MECHANICAL-CHECK-OUTPUT.md`, or, if a pattern is added or changed, the new list and the reason). State in the file that the search can show only that the listed patterns are absent, that a pattern search cannot prove no sensitive item is present, and that V-04 does not test for names or other personal data (beyond its email-address pattern) or for production identifiers. (FR-012, FR-016, SC-006, SC-007)
- [ ] T016 Run the read checks V-05 to V-11 from `plan.md` as the second half of the same complete run, and record each result, the lines read and any finding in the same file `docs/evidence/pilot-001/P001-002/07-CHECK-OUTPUT.md`. V-05 reports each place a named person appears, and any other identifying string, as a finding tied to the 2026-12-04 decision and the open issue, not as a pass or fail. State in the file what the read checks cannot establish: that they cover only what the reader sees and do not show that personal data is absent, and, for V-07, that it cannot establish that the alternatives are exhaustive or the trade-offs correct. V-09 uses the fixed claim sample defined in `plan.md`. (FR-005, FR-008, FR-010, FR-011, FR-013, SC-001 to SC-005, SC-006)
- [ ] T017 Update the P001-002 row in `docs/evidence/pilot-001/INDEX.md` and the artefact table in `docs/evidence/pilot-001/P001-002/01-BRIEF.md` to list `plan.md`, `tasks.md`, `proposal.md` and `07-CHECK-OUTPUT.md`, and also `08-DRAFT-EXCEPTION-REQUEST.md` (unsigned draft, not approved) and `09-DECISION-NOTE.md` (decides nothing) as supporting records that are not deliverables. `INDEX.md` already lists 08 and 09. Keep `.specify/feature.json` recorded separately as the ignored local file. Do not record any approval. (FR-014, FR-016)

---

## Phase 4: Human review and revision

- [ ] T018 [HUMAN] [US1] The security owner reviews each of the four topics and the decision list in `docs/evidence/pilot-001/P001-002/proposal.md` and records a review disposition (accept, amend or reject) for each in the disposition log of `docs/evidence/pilot-001/P001-002/06-REVIEW-RECORD.md`. This is a review of a proposal. It does not adopt a policy. (FR-008, SC-001)
- [ ] T019 Revise the smallest section of `docs/evidence/pilot-001/P001-002/proposal.md` that each review disposition requires. After the last revision, re-run the complete set V-01 to V-12 and rewrite `docs/evidence/pilot-001/P001-002/07-CHECK-OUTPUT.md` whole with that run (new date and hashes). Do not append to or patch the earlier output, and do not keep it. Return to an earlier phase only if the review disposition says so. (FR-006, FR-007)
- [ ] T020 [HUMAN] The delivery lead completes the security and privacy check by confirming each Pending row in `docs/evidence/pilot-001/P001-002/06-REVIEW-RECORD.md`. The named-approver question was already treated on 2026-12-04: the delivery lead's trigger outcome, the security owner's decision on role-holder names and the sponsor's P-1 to P-4 entries are in the disposition log. This task cites those entries and does not re-ask the question. The escalation-trigger row is confirmed against the 2026-12-04 trigger entry. Confirming a row does not decide the open issue in `plan.md` (the pilot wording, an exception and a baseline change stay undecided). (FR-012, SC-006)
- [ ] T021 [HUMAN] The delivery lead reviews the final change set and records the result in `docs/evidence/pilot-001/P001-002/06-REVIEW-RECORD.md`. (SC-007)

---

## Phase 5: Final acceptance

- [ ] T022 [HUMAN] The delivery lead decides whether to accept the work item at G4. The review record has no G4 row yet, so the agent adds an empty G4 row to `docs/evidence/pilot-001/P001-002/06-REVIEW-RECORD.md` when the work reaches this phase, and the delivery lead fills it. Acceptance covers the documentation item as evidence and is not policy adoption. (FR-014)
- [ ] T023 After T022, record the human's G4 statement verbatim and the final status in `docs/evidence/pilot-001/INDEX.md`. The agent writes the entry only on the human's stated approval. (FR-014)
- [ ] T024 [HUMAN] Decide whether and when to commit, push, open a pull request or merge. The agent does none of these without a separate instruction. (Plan: stages)
- [ ] T025 [HUMAN] Decide whether to delete or repoint the local, ignored `.specify/feature.json`. It is not part of the change set. (FR-016)

---

## Dependencies and order

- T001 gates everything. T002 and T003 follow it.
- Phase 2 order: T004 to T007, then T008 and T009 (they use the topic sections), then T010 and T011, then T012 to T014. T014 comes last because it indexes the other sections.
- Phase 3 follows Phase 2. T015 then T016 then T017, because all write the same files.
- T018 follows T017. T019 follows T018. T020 and T021 follow T019. T022 follows T020 and T021. T023 follows T022.
- Parallel work: none. Every drafting task edits `proposal.md`, and the checks write one file.

## Review order and scope

- **Smallest reviewable slice**: T004 to T009 (US1) give the security owner everything needed for review dispositions. The work item is not complete without US2 and US3 (T010 to T014), because FR-001 to FR-016 all apply.
- **Counts**: 25 tasks in total: 3 preparation, 11 drafting (6 US1, 2 US2, 3 US3), 3 checks and records, 4 review and revision, 4 acceptance. Six are HUMAN (T018, T020, T021, T022, T024, T025). The G3 approval that T001 depends on is a human gate outside this list.
