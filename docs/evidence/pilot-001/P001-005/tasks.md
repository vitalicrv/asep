# Tasks: ASEP v1 Slice (approved brief to recorded evidence entry)

**Input**: `docs/evidence/pilot-001/P001-005/spec.md` and `plan.md`, with the checks V-01 to V-12 defined in `plan.md` Part G and the walk-through tests WT-1 to WT-17 in `plan.md` Part D.

**Status**: see 06-REVIEW-RECORD.md

**Nature of these tasks**: They are documentation and verification tasks for finishing this specification item. They do not build the slice. No task builds, installs, deploys or produces application code, scaffolding, tooling, hooks, CI or scanners, none uses AWS or credentials, and none decides any of D1 to D12. The check commands run from the agent's scratchpad and are not part of the change set.

**Format**: `- [ ] T### [P] [HUMAN] [US#] Description with file path (traces)`. `[P]` means the task can run alongside others because it reads files and writes only to its own part of the check output. `[HUMAN]` means only a person may do it and the agent never does. `[US#]` is the spec user story: US1 brief becomes a framed work item, US2 gates and approvals, US3 evidence entry. A task has no `[US#]` label when it covers the whole item.

**Paths** (all under `docs/evidence/pilot-001/`): `P001-005/spec.md`, `P001-005/plan.md`, `P001-005/tasks.md`, `P001-005/07-CHECK-OUTPUT.md`, `P001-005/06-REVIEW-RECORD.md`, `P001-005/01-BRIEF.md`, `INDEX.md`.

**Dependency that blocks everything**: No task from T002 onward starts until `06-REVIEW-RECORD.md` records the human outcome for the plan and tasks. T001 checks this. A task list that exists is not an outcome.

---

## Phase 1: Preparation (agent)

- [ ] T001 Read `docs/evidence/pilot-001/P001-005/06-REVIEW-RECORD.md` and confirm it records a human outcome for the plan and tasks, bound to the SHA-256 of `plan.md` and `tasks.md` and to the SHA-256 of `spec.md` named in its entries. Recompute the three hashes and compare. If anything is missing or does not match, stop and report. Do not infer an outcome from these files existing. (Frozen-file rule in `plan.md` Part G)
- [ ] T002 Confirm the system date is on or before 2026-12-31 and that `docs/evidence/pilot-001/P001-004/RECORD.md` still shows exceptions E1 and E2 as in force. If the date has passed or the record shows an end, stop and report. (FR-004, FR-018)
- [ ] T003 Re-read the narrowing clauses and reclassification triggers in `docs/evidence/pilot-001/P001-005/01-BRIEF.md` and keep them as the stop list. Any trigger stops the item and is reported to the delivery lead. (FR-019, FR-020, FR-021)
- [ ] T004 Set up the check commands for V-01 to V-12 in the agent's scratchpad, outside the repository, as `plan.md` Part G defines them, and keep their raw output. Record the command lines in `docs/evidence/pilot-001/P001-005/07-CHECK-OUTPUT.md` when it is written (T019). (V-01 to V-12; all FR)

---

## Phase 2: US1 (P1), a brief becomes a classified, framed work item

**Goal**: FR-001 to FR-005 are traced to the baseline, quoted passages match, and each has a named test.

**Independent test**: A reader finds, for FR-001 to FR-005, a baseline trace or marker, a quotation that matches the file on `main`, and a named test in `plan.md` Part D.

- [ ] T005 [P] [US1] V-01 and V-08 for FR-001 to FR-005 in `docs/evidence/pilot-001/P001-005/spec.md`: list each requirement's source key, line and marker, and compare every quoted passage and cited line with the file as on `main` (for `PC`, `PB`, `A5`, `CN`, `RC`, `SR`). Record the result and any mismatch in `07-CHECK-OUTPUT.md`. (FR-001, FR-002, FR-003, FR-004, FR-005; SC-007)
- [ ] T006 [P] [US1] V-02 for FR-001 to FR-005 and SC-001 and SC-006: confirm each has a named test in `docs/evidence/pilot-001/P001-005/plan.md` Part D (WT-1, WT-8, WT-11, WT-12, WT-13, WT-15, WT-16) and that no requirement or criterion names a technology. List any without a test. (FR-001, FR-002, FR-003, FR-004, FR-005; SC-001, SC-006)

---

## Phase 3: US2 (P2), the work item passes the gates with recorded human approvals

**Goal**: FR-006 to FR-013 and FR-018 are traced, quoted passages match, and each has a named test.

**Independent test**: The same reader finds, for these requirements, a trace or marker (FR-009 and FR-011 are marked "new", and FR-018 is marked as the sponsor's clarification), a matching quotation and a named test.

- [ ] T007 [P] [US2] V-01 and V-08 for FR-006 to FR-013 and FR-018 in `docs/evidence/pilot-001/P001-005/spec.md`: list each source key, line and marker, and compare every quotation and cited line with the file as on `main` (for `PC`, `RC`, `SM`, `A5`, `CN`, `ME`). Record the result in `07-CHECK-OUTPUT.md`. (FR-006, FR-007, FR-008, FR-009, FR-010, FR-011, FR-012, FR-013, FR-018; SC-007)
- [ ] T008 [P] [US2] V-02 for FR-006 to FR-013 and FR-018 and SC-002 to SC-005: confirm each has a named test in `docs/evidence/pilot-001/P001-005/plan.md` Part D (WT-2 to WT-7, WT-10, WT-16, WT-17) and is technology-free. List any without a test. (FR-006, FR-007, FR-008, FR-009, FR-010, FR-011, FR-012, FR-013, FR-018; SC-002, SC-003, SC-004, SC-005)

---

## Phase 4: US3 (P3), the work item ends in a complete recorded evidence entry

**Goal**: FR-014 to FR-017 and FR-019 are traced, quoted passages match, and each has a named test.

**Independent test**: The same reader finds, for these requirements, a trace or marker (FR-014's timing and FR-017 are marked as assumptions), a matching quotation and a named test.

- [ ] T009 [P] [US3] V-01 and V-08 for FR-014 to FR-017 and FR-019 in `docs/evidence/pilot-001/P001-005/spec.md`: list each source key, line and marker, and compare every quotation and cited line with the file as on `main` (for `PC`, `RC`, `PB`, `IX`, `SR`). `IX` is read from `main`, where its cited line is 18. Record the result in `07-CHECK-OUTPUT.md`. (FR-014, FR-015, FR-016, FR-017, FR-019; SC-007)
- [ ] T010 [P] [US3] V-02 for FR-014 to FR-017 and FR-019 and SC-006: confirm each has a named test in `docs/evidence/pilot-001/P001-005/plan.md` Part D (WT-1, WT-6, WT-8, WT-9, WT-13, WT-16) and is technology-free. List any without a test. (FR-014, FR-015, FR-016, FR-017, FR-019; SC-006)

---

## Phase 5: Cross-cutting checks (agent)

**Purpose**: The checks that cover the whole item. They run after Phases 2 to 4, and produce one complete set (V-01 to V-12) with raw output.

- [ ] T011 V-03 over `docs/evidence/pilot-001/P001-005/spec.md` and `plan.md`: search for language, framework, database, hosting, vendor, model and file-format terms. List every hit with its context and classify it as a choice, an exclusion, a cited baseline name, or a description of how this item is checked. A choice is a failure. This is also the V-02 evidence for FR-020, whose named check is V-03. (FR-020; SC-007)
- [ ] T012 V-04: locate in `docs/evidence/pilot-001/P001-005/spec.md` the Out of scope, Assumptions, Risks and Open decision dependencies sections, and in `plan.md` the risk and open-decision parts. Record the line of each. (SC-008; brief requirement that these are listed)
- [ ] T013 V-05: parse the open-decision table in `docs/evidence/pilot-001/P001-005/spec.md`. Confirm that D1 to D12 each have a relation and a block, that the backlog rows are listed, and that no row contains decision wording. (SC-008; FR-019)
- [ ] T014 V-06: list tracked changes against `main` and untracked files (`git diff --name-status main` plus untracked files). Confirm that only the files named in `plan.md` Part G changed and that `INDEX.md` differs only by this item's row (and, after acceptance, its final status). Confirm there is no `specs/` directory and no change to a baseline file, ADR, constitution, earlier-item file or retained check output. This is also the V-02 evidence for FR-021, whose named check is V-06. (FR-021, FR-020)
- [ ] T015 V-07: search all files in `docs/evidence/pilot-001/P001-005/` and the `INDEX.md` row for email-address patterns, at-sign tokens, employer names and domains, account handles and user-profile paths. List each occurrence of a role-holder name and confirm it appears as name, role and date in new material, within exception E1. Any other personal name is a finding. (FR-019; exception E1 in `P001-004/RECORD.md`)
- [ ] T016 V-10: search `docs/evidence/pilot-001/P001-005/spec.md`, `plan.md` and `tasks.md` for status words about this item (approved, pending, waived, draft) and gate labels. List each hit and read it to separate status text about this item from descriptions of how gates work. Status text about this item is a failure. (Frozen-file rule; FR-005, FR-006)
- [ ] T017 V-11: using the Coverage table at the end of `docs/evidence/pilot-001/P001-005/tasks.md`, confirm FR-001 to FR-021 each map to at least one task, and that no task builds, installs, deploys or produces code. List any gap. (FR-001 to FR-021)
- [ ] T018 V-09: recompute the SHA-256 of `spec.md`, `plan.md` and `tasks.md` and compare each with the hash recorded in `docs/evidence/pilot-001/P001-005/06-REVIEW-RECORD.md`, following any recorded change entries. (Frozen-file rule)
- [ ] T019 V-12 and the record: read `.specify/feature.json` and report its actual content against the expected content in `01-BRIEF.md`. Then write `docs/evidence/pilot-001/P001-005/07-CHECK-OUTPUT.md` whole, with the run date (UTC), the branch, the raw output of every check kept as produced, the result and findings for each check, and the SHA-256 of `spec.md`, `plan.md` and `tasks.md` only. State the limits: a pattern search shows only that its patterns are absent, a read check covers only what the reader sees and does not show that no other personal data exists, the checks are the agent's own and not independent review. Hashes of `06-REVIEW-RECORD.md` and `INDEX.md` go in the hand-off report, not in the file. (V-12; FR-019, FR-020, FR-021)

---

## Phase 6: Human review and acceptance

- [ ] T020 [HUMAN] The delivery lead completes the security and privacy check by confirming each row in the table in `docs/evidence/pilot-001/P001-005/06-REVIEW-RECORD.md`, with the agent's factual findings from `07-CHECK-OUTPUT.md` filled in beside the agent-drafted entries. The agent drafts the entries and confirms nothing on the delivery lead's behalf. (FR-014, FR-019)
- [ ] T021 [HUMAN] The delivery lead decides whether to accept the work item as evidence for a documentation item, and whether to authorise the commit, a push without force and a pull request with no merge. The agent records the reply verbatim and acts only as the reply says. (FR-017)
- [ ] T022 Record the delivery lead's reply to T021 in `docs/evidence/pilot-001/P001-005/06-REVIEW-RECORD.md`, quoted verbatim and bound to the hashes in `07-CHECK-OUTPUT.md`, and only then set the final status in this item's row in `docs/evidence/pilot-001/INDEX.md`. Change nothing else in `INDEX.md`. (FR-017)
- [ ] T023 Only if the reply to T021 authorises it: re-run V-06, V-07 and V-09, confirm the configured commit email ends with the platform's no-reply address (otherwise stop), record the git and GitHub CLI calls in the external-calls section of `06-REVIEW-RECORD.md` before the commit, then make one commit, push without force, and open a pull request into `main` with no merge, no reviewers, no labels and no auto-merge. These are delivery steps for the documents, not implementation. (FR-021; brief clause 1)
- [ ] T024 [HUMAN] The delivery lead decides whether to delete or repoint the local, ignored `.specify/feature.json`. It is not part of the change set. (FR-021)

---

## Dependencies and order

- T001 gates everything. T002 to T004 follow it.
- T005 to T010 follow T004 and are independent of each other (`[P]`). Each story's checks stand alone. They write to separate parts of the check output.
- T011 to T018 follow T005 to T010. They can run in any order, except that T018 reads the review record last.
- T019 follows T011 to T018 because it writes the single check output from their results.
- T020 follows T019. T021 follows T020. T022 follows T021. T023 follows T022 and the authorisation in the reply. T024 is independent.

## Parallel example

```text
Run together after T004:
Task: "V-01 and V-08 for FR-001 to FR-005 (T005)"
Task: "V-01 and V-08 for FR-006 to FR-013 and FR-018 (T007)"
Task: "V-01 and V-08 for FR-014 to FR-017 and FR-019 (T009)"
```

## Implementation strategy

There is no software to build. The smallest reviewable part is Phase 2 (US1), which shows the Frame requirements are traced and testable. The item is not complete without Phases 3 and 4, because FR-001 to FR-021 all apply, and not without Phase 5, which produces the single complete check run.

## Coverage

Every functional requirement is covered by at least one task. T001 to T004, T016, T018 and T019 apply to the whole item.

| Requirement | Tasks |
| --- | --- |
| FR-001 to FR-005 | T005, T006 |
| FR-006 to FR-013 | T007, T008 |
| FR-014 to FR-016 | T009, T010, T020 |
| FR-017 | T009, T010, T021, T022 |
| FR-018 | T002, T007, T008 |
| FR-019 | T003, T009, T010, T013, T015, T020 |
| FR-020 | T003, T011, T014, T019 |
| FR-021 | T003, T014, T019, T023, T024 |

**Counts**: 24 tasks. Preparation 4 (T001 to T004), US1 2 (T005, T006), US2 2 (T007, T008), US3 2 (T009, T010), cross-cutting checks 9 (T011 to T019), human review and acceptance 5 (T020 to T024). Three are `[HUMAN]` (T020, T021, T024). Six carry `[P]` (T005 to T010).
