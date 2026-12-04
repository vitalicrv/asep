# Feature Specification: ASEP v1 Slice (approved brief to recorded evidence entry)

**Feature Branch**: `pilot-001/p001-005-v1-slice-spec`

**Created**: 2026-12-04

**Status**: see 06-REVIEW-RECORD.md

**Input**: User description: "Draft a reviewable specification for the first slice of ASEP (v1 slice): the smallest end-to-end flow in which one work item moves from an approved brief to a recorded evidence entry, at autonomy A0 and risk classes R0/R1 only. Use the control-plane direction proposed in P001-001 and the evidence policy proposed in P001-002 as inputs only. Produce a specification, an implementation-neutral plan and tasks, with acceptance criteria, out-of-scope items, risks and open decisions listed. It must not create application code, change baseline policy, or decide any open security-owner decision." (The sponsor's brief, reproduced without change in `01-BRIEF.md`, which also holds the narrowing clauses and reclassification triggers.)

**Nature of this specification**: It states what the v1 slice must do and how it will be judged. It is implementation-neutral: it chooses no language, framework, database, hosting or orchestration. It does not adopt the P001-001 direction or the P001-002 proposal, and it decides none of D1 to D12. The flow could be carried out by people and documents today or by a future platform; this specification does not say which.

**The slice in one line**: Frame, Specify, Design (or waiver), Plan, then Verify and record, for one work item at A0 and R0/R1, using the phase-card exit gates and creating no new gate. Build, Release and Learn are not exercised (see Assumptions).

**Source keys** (baseline files; line numbers refer to the files as on `main`): PC = `docs/engineering/METHODOLOGY_V1_PHASE_CARDS.md`; RC = `docs/engineering/ROLE_CATALOGUE.md`; SM = `docs/engineering/SPECKIT_MAPPING.md`; PB = `docs/engineering/PILOT-001-brief-to-approved-plan.md`; A5 = `docs/adr/ADR-005-risk-classification-and-gates.md`; CN = `.specify/memory/constitution.md`; BL = `docs/DECISION_BACKLOG.md`; ME = `docs/METHODOLOGY.md`; PV = `docs/PRODUCT_VISION.md`; SR = `docs/evidence/pilot-001/START-RECORD.md` and IX = `docs/evidence/pilot-001/INDEX.md` (pilot records, not baseline text); EX = `docs/evidence/pilot-001/P001-004/RECORD.md` (approved exception E1 and E2, to 2026-12-31). "Assumption" and "new" mark requirements with no baseline passage behind them.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - A brief becomes a classified, framed work item (Priority: P1)

The product sponsor provides a brief. The delivery lead assigns a risk class (R0 or R1) and the autonomy level (A0), names the roles, and accepts readiness. The work item now exists with a recorded start and cannot move on without that record.

**Why this priority**: Every later gate depends on a recorded brief, class and set of roles. Without them there is nothing to approve against.

**Independent Test**: Offer a work item with no recorded class. The slice must not let it pass the next gate. Offer one with a recorded brief, class, autonomy level and named roles. It may proceed.

**Acceptance Scenarios**:

1. **Given** a brief with no risk class, **When** the work item is put forward for the Specify phase, **Then** it is refused and the missing class is stated.
2. **Given** a brief whose plausible class is R2 or R3, **When** the delivery lead classifies it, **Then** the work item is recorded as outside the slice and does not proceed.
3. **Given** a framed R1 work item, **When** a reviewer reads its record, **Then** they see problem, intended outcome, stakeholders, constraints, class, autonomy level and the named person in each role.

---

### User Story 2 - The work item passes the gates with recorded human approvals (Priority: P2)

The work item moves through Specify, Design (a design note, or a delivery-lead waiver for R0/R1), Plan and Verify. At each phase-card exit gate a human in the required role approves, rejects or waives, and the approval is recorded against the exact version of the artefact. Agents draft and check but never approve.

**Why this priority**: The gates are the control the slice exists to show. Evidence without trustworthy approvals is not evidence of governance.

**Independent Test**: Attempt an approval by an agent, by a person outside the required role, and for an artefact that has changed since it was approved. None may count as a pass. A valid approval by the right person for the right version does.

**Acceptance Scenarios**:

1. **Given** a draft specification, **When** an agent asserts it is approved, **Then** the gate stays not passed and the assertion is not recorded as an approval.
2. **Given** an approved plan, **When** its text is changed, **Then** the change is recorded as a new entry naming the before and after versions, and the earlier approval is not treated as covering the new version.
3. **Given** a gate where the approver rejects the artefact, **When** the rejection is recorded, **Then** the work item returns to the narrowest phase that can correct it and valid upstream approvals stay on record.
4. **Given** one person who holds several roles, **When** that person approves in each role, **Then** each approval names the role, and the record states that the roles were combined and under what arrangement.

---

### User Story 3 - The work item ends in a complete recorded evidence entry (Priority: P3)

When the checks and the delivery lead's security and privacy check are done, the work item is recorded as accepted, or as stopped or rejected. A single evidence entry lets a reviewer see what was done, with which tool, provider and model, who approved what, when, and on which versions.

**Why this priority**: The recorded evidence entry is the slice's end point, and the pilot's governance-bypass check depends on it.

**Independent Test**: A reviewer given only the evidence entry and its links reconstructs the class, autonomy level, tool, provider, model and configuration, every approval, and the final status. An entry with missing required evidence cannot be recorded as accepted.

**Acceptance Scenarios**:

1. **Given** a work item with all required evidence, **When** the delivery lead accepts it, **Then** the evidence entry shows each approval with role, named person, date and version, and the final status.
2. **Given** a work item with one required record missing, **When** acceptance is attempted, **Then** acceptance is refused and the entry states what is missing.
3. **Given** a work item that was rejected or stopped, **When** its entry is read, **Then** the entry shows that status and the reason, not an empty or absent entry.

---

### Edge Cases

- An approval is given by a person who does not hold the role the gate requires. It is not recorded as passing. The gate stays open.
- An artefact is edited after approval. The approval covers only the version approved. The edit is a proposed change, approved and recorded as a new entry, not an in-place change.
- Required evidence is missing at acceptance. Acceptance is refused and the gap is stated. A missing item is not filled by an agent's assertion.
- A gate is rejected. The work item returns to the narrowest phase that can correct the problem, not to the start, and valid upstream approvals are kept.
- One person holds several roles. Each approval still names its role. The record states that no approval was independent, and names the arrangement relied on (the pilot rule or an approved exception).
- Approval wording names a version that is not the current version of the artefact. The approval is void for the current version and the mismatch is recorded.
- Scope, data sensitivity, reversibility or impact changes mid-flow. Work pauses, the delivery lead reclassifies, and a higher class returns work to the earliest newly required gate. If the class becomes R2 or R3 the work item leaves the slice.
- Classification is uncertain. The higher plausible class applies.
- A secret, credential or production identifier is found in the evidence. The work item stops for the delivery lead. Remediation is outside the slice (D9 and D10 stay open).
- An agent drafts the wording of an approval statement. The record marks it as drafted by another party and keeps the approver's own reply apart from it.
- A work item is stopped before it reaches acceptance. It still has an evidence entry with its status.
- An exception that an approval relies on expires before the work item is accepted. See FR-018.

## Requirements *(mandatory)*

### Functional Requirements

Each requirement ends with its trace: a baseline passage (source key and line) or "assumption" or "new". The slice is the subject ("The slice MUST ...").

**Frame**

- **FR-001**: The slice MUST record, for each R1 work item, an approved brief stating problem, intended outcome, stakeholders and constraints, with the product sponsor's approval, and MUST record that approval before the work item passes the Frame gate. For an R0 work item the slice MUST record only the request and its class, and requires no further approval at Frame. *Trace: PC L11 ("R0: recorded request and class. R1+: problem, outcome, stakeholders, constraints and initial risk class; delivery lead accepts readiness"); PB L41 for the sponsor's approved brief. The delivery lead's acceptance of readiness at the Frame gate is FR-005.*
- **FR-002**: The slice MUST record an initial risk class (R0 or R1), assigned by the delivery lead, at the Frame gate, and MUST record that the class is confirmed before the work item proceeds beyond planning. Uncertain classification MUST default to the higher plausible class. A work item whose plausible class is R2 or R3 MUST be recorded as outside the slice and MUST NOT proceed. *Trace: PC L11 (initial risk class at Frame); A5 L13 ("assigned the highest applicable risk class before it proceeds beyond planning"); A5 L22 ("Uncertain classification defaults to the higher plausible class"); CN L18; SR L22.*
- **FR-003**: The slice MUST record the autonomy level for the work item as A0 and MUST treat any work needing a higher level as outside the slice. *Trace: SR L23; RC L34.*
- **FR-004**: The slice MUST record one named human delivery lead per work item, and for each approval the role and the named person. Where one person holds more than one role, the record MUST say so, MUST name the arrangement relied on (the PILOT-001 rule, or an approved exception) and MUST state that the approvals were not independent. *Trace: RC L32, L33, L36, L37; SR L35; EX.*

**Gates and approvals**

- **FR-005**: The slice MUST use the phase-card exit gates as its only gates: Frame (for R1, the delivery lead accepts readiness; for R0, the request and its class are recorded), Specify (sponsor approves scope), Design (design note, or a delivery-lead waiver for R0/R1), Plan (delivery lead approves ordered tasks, dependencies, risks and verification) and Verify (acceptance criteria and required checks pass; evidence reviewed; the delivery lead's acceptance of the work item is the outcome of this gate). The slice MUST NOT create a gate. For R0 the lighter outputs in the phase cards apply. *Trace: PC L11 to L14, L16; ME L5 to L14; RC L21. The delivery lead as the human role at Verify is a reading of PC L16 and RC L21, not a stated approver.*
- **FR-006**: A gate MUST pass only when its output exists as recorded evidence and the required human approval is recorded. An agent assertion, a workflow prompt or a workflow continuation MUST NOT count. *Trace: PC L22 ("A gate is satisfied only by recorded evidence and the required human approval; an agent assertion or workflow prompt is insufficient."); SM L11; A5 L22.*
- **FR-007**: Each approval record MUST state the gate, the approver's role and named person, the date, the artefact approved and its version identifier, and the outcome (approved, rejected or waived). *Trace: RC L33; SM L20; version identifier: new.*
- **FR-008**: The slice MUST NOT record a gate as passed on an approval by a person who does not hold the role the gate requires. *Trace: RC L21, L22; PC L22.*
- **FR-009**: The approval record MUST distinguish the approver's own words from any wording drafted by another party, including an agent. *Trace: new.*
- **FR-010**: Agents MAY draft artefacts and run authorised checks. The slice MUST NOT let an agent approve a gate, set or change a risk class, or grant a waiver. *Trace: PC L25; RC L21, L25 to L28.*
- **FR-011**: An approval MUST cover only the version approved. An approved artefact MUST NOT be changed in place. A change MUST be proposed, approved by the approver of the gate it affects, and recorded as a new entry naming the before and after versions. The earlier approval MUST remain on record unchanged. *Trace: new, from A5 L22 (gates enforced by the delivery mechanism) and PC L24 ("unless that work is itself invalidated").*
- **FR-012**: A rejection MUST return the work item to the narrowest phase that can correct it, MUST keep valid upstream work, and MUST record the rejection and the reason. *Trace: PC L24; ME L20; SM L18.*
- **FR-013**: When scope, data sensitivity, reversibility or impact changes, the slice MUST pause the work item for the delivery lead to reclassify. A higher class MUST return the work item to the earliest newly required gate. R2 or R3 MUST take the work item out of the slice. *Trace: PC L27; CN L18.*

**Evidence**

- **FR-014**: Each work item MUST have a recorded security and privacy consideration, which for R0 and R1 is the delivery lead's documented check, completed before the Verify gate. *Trace: PC L26; RC L38. The timing "before the Verify gate" is an assumption: PC L26 and RC L38 give no timing.*
- **FR-015**: Each work item MUST have an evidence entry recording: identifier, risk class, autonomy level, the tool, provider, model and configuration used, links to the brief, specification, plan, tasks, review record and check output where they apply, each approval (role, named person, date, version), and the final status. *Trace: PB L30 ("The evidence index records the tool, provider, model and configuration used for each item."); IX L18; RC L33.*
- **FR-016**: The slice MUST refuse to record a work item as accepted while required evidence is missing, and MUST state in the entry what is missing. *Trace: IX L18 ("Missing data is a governance bypass unless a recorded exception applies."); PC L22; ME L21.*
- **FR-017**: A work item MUST have an evidence entry from the time it is framed, with its current status, and the entry MUST still exist with a final status if the work item is rejected or stopped. *Trace: assumption, from IX L18 ("every listed item").*
- **FR-018**: The slice MUST record each exception an approval relies on, with its scope and expiry date. If an exception relied on by an approval expires before the work item is accepted, approvals already recorded MUST stay valid and no new approval MAY rely on the expired exception. A gate that needs the expired exception MUST stay open until a renewed or new exception or a baseline change exists. *Trace: CN L26 ("Every exception names an owner, scope, rationale, compensating controls and expiry date."); RC L37. The expiry handling is new: it is the sponsor's clarification Q2 (recorded in the review record).*
- **FR-019**: Evidence MUST follow the interim evidence rules in force: only R0/R1 material, no secrets, no production credentials, personal data only as an approved exception allows, and retention in read-only or archive form without deletion by default. The slice MUST NOT define retention, classification, access or redaction policy. *Trace: PB L30; SR L36; EX; the proposed policy in P001-002 is an input only.*

**Boundaries**

- **FR-020**: The slice MUST NOT require a particular tool, vendor, model, language, storage or orchestration. *Trace: SM L3 ("ASEP remains tool- and vendor-agnostic"); PV L7.*
- **FR-021**: At A0 and for R0/R1, the slice MUST NOT produce or require application code, deployment, production access or credentials. *Trace: PB L22 to L24 (out of scope); SR L23.*

### Key Entities *(include if feature involves data)*

- **Work item**: One bounded unit of change with an identifier, risk class (R0 or R1), autonomy level (A0), named delivery lead, current phase and final status. It is the subject of every other entity.
- **Brief**: The sponsor's statement of problem, intended outcome, stakeholders and constraints for a work item, with the sponsor's approval. For R0 it may be only a recorded request.
- **Gate**: A phase-card exit point (Frame, Specify, Design or waiver, Plan, Verify) with the required approver role, the output it needs and its outcome. Not a new control: the existing phase-card gates.
- **Approval record**: A human decision at a gate: gate, role, named person, date, artefact and version, outcome, the approver's own words, and any combined-role or exception reliance. Agents cannot create one.
- **Evidence entry**: The single record of a work item's end state: class, autonomy, tool, provider, model, configuration, links, approvals, check results, final status and anything missing.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In a walk-through of the slice on one synthetic work item, from approved brief to recorded evidence entry, every required gate has an approval record with role, named person, date and version. The target is 100% of required gates.
- **SC-002**: When tested, an approval by an agent and an approval by a person outside the required role are each refused as a gate pass. The target is 2 of 2 refused.
- **SC-003**: When an approved artefact is changed, the change appears as a new entry naming the before and after versions, and the earlier approval is unchanged. The target is 100% of changes in the walk-through, with no in-place change.
- **SC-004**: When a gate is rejected, the work item returns to the narrowest correcting phase and keeps valid upstream approvals. The target is 100% of rejection tests.
- **SC-005**: When one required record is missing, acceptance is refused and the gap is stated. The target is 100% of missing-record tests.
- **SC-006**: A reviewer given only the evidence entry and its links states the class, autonomy level, tool, provider, model, configuration, every approval and the final status without using any other source. The target is every one of those items.
- **SC-007**: Every functional requirement traces to a baseline passage or is marked assumption or new. The target is 100%.
- **SC-008**: Every dependency on D1 to D12 and on the decision-backlog rows the slice touches is listed with what it blocks, and none is decided. The target is 12 of 12 listed and 0 decided.

## Assumptions

- The slice is a flow, not a product. It may be carried out by people and documents or by future software, and the specification takes no position.
- The product sponsor, delivery lead and the other human roles are held by one person for this pilot, as recorded in `SR`. Exceptions E1 (role-holder names in new material) and E2 (combined roles) are in force from 2026-12-04 to 2026-12-31 (`EX`). They decide none of D1 to D12.
- The slice covers documentation work items at A0 and R0/R1. The Build, Release and Learn phases are not exercised: no implementation change is made at A0 for a documentation item, repository release practice (merge) is outside the slice, and the Learn phase has no output in the slice.
- The pilot's gate labels G0 to G4 map to Frame, Specify, Design or waiver, Plan, and Verify and record. The labels are pilot practice, not baseline text, and the slice uses the phase-card names.
- "Version identifier" means any way of identifying exactly which version of an artefact was approved. The specification does not choose one.
- The evidence entry corresponds to the index entry that the pilot already uses. The specification does not choose where it lives (the system of record is an open backlog row).
- The interim evidence rules in `PB L30` stay in force until the security owner decides otherwise.
- The P001-001 draft direction is Proposed and not accepted. The P001-002 proposal is accepted as evidence and not as policy. Both are inputs only.
- All examples are synthetic.

## Out of scope

- Any application code, scaffolding, tooling, hooks, CI, scanners, deployment, history rewriting or AWS use.
- Any language, framework, database, hosting, orchestration or vendor choice, and adoption of the P001-001 control-plane direction.
- More than one work item, multi-repository flows, and any autonomy level above A0.
- R2 and R3 work items, production access, credentials and sensitive data.
- The Build, Release and Learn phases, budgets and cost enforcement, and learn-loop change control.
- Defining or adopting a retention, classification, access or redaction policy, or the identity and least-privilege model.
- Changing baseline policy, the constitution or an accepted ADR, and creating or changing exceptions.

## Risks

| Risk | Effect | Mitigation recorded in this specification |
| --- | --- | --- |
| The slice is mistaken for approved policy or an adopted design | Governance bypass by reliance on a draft | Status line points to the review record. Inputs are named as inputs only. No decision on D1 to D12 |
| One person holds every role | No independent challenge at any gate | FR-004 records combined roles and states approvals were not independent. D12 stays open |
| Approval wording is drafted by an agent | A human assent is misattributed | FR-009 keeps the approver's own words apart from drafted wording |
| An approved artefact is edited | The approval no longer matches the artefact | FR-011 and SC-003 |
| An exception relied on expires | Approvals rest on a lapsed waiver | FR-018 |
| Scope creep into code, tooling or policy | Reclassification above R1 | FR-020, FR-021, the Out of scope list and the reclassification triggers in `01-BRIEF.md` |
| Sensitive content enters the evidence | Exposure that cannot be remedied inside the slice | FR-019 and the edge case on secrets. Remediation is D9 and D10 |

## Open decision dependencies

The slice depends on or borders these decisions and decides none of them. D1 to D12 are the security-owner decisions in `docs/evidence/pilot-001/P001-002/proposal.md` section 8.1. They are not baseline text.

| Decision | Relation to the slice | What it blocks | Handled here by |
| --- | --- | --- | --- |
| D1 Retention trigger and period | Evidence is kept under the interim rule (FR-019) | A retention rule beyond the interim one; expansion beyond PILOT-001 | Interim rule only; no period set |
| D2 Meaning of "read-only/archive form" and where evidence lives | The entry's storage is not chosen | A requirement to enforce a read-only form | Storage left unspecified |
| D3 End-of-retention handling | No disposal step in the slice | Any removal of evidence from the flow | No disposal defined |
| D4 Classification scheme | The slice carries the R0 to R3 class only, not an evidence label | Label-driven handling of evidence | No evidence labels |
| D5 Who assigns labels | Same as D4 | Same as D4 | Not addressed |
| D6 Are role-holder names personal data, and how handled | FR-004 and FR-007 record named people, relying on E1 for new material until 2026-12-31 | A durable rule for recording approvers after E1 expires | E1 relied on, D6 open |
| D7 Access model for evidence documents | The slice names who may approve, not who may read or write | Any access enforcement | Approval authority only (FR-008) |
| D8 Where restricted evidence may live, including visibility | Restricted evidence is outside the slice | Handling of any restricted item | Such items stop the work item |
| D9 Permitted secret-remediation options | A found secret stops the work item (edge case) | Any remediation inside the slice | Stop and report |
| D10 Action on the existing exposure | Not touched | Closing the open issue | Not addressed |
| D11 Timing of decisions before expansion | Not addressed | Expansion beyond PILOT-001 | Not addressed |
| D12 Independence of approvals | FR-004 records combined roles and no independence | Use of the slice beyond R0/R1 at A0 | Recorded, not enforced; E2 does not settle D12 |

Decision-backlog rows the slice touches (`BL`): identity, authorisation and least-privilege model (L10, open; not needed at A0, blocks any agent execution beyond A0); evidence retention, classification and secret-redaction policy (L11, interim rule in place; see D1 to D10); system of record for specifications, approvals and evidence (L14, interim rule in place; the slice names no store); platform form and orchestration topology (L13, open; the slice is neutral and the P001-001 direction is an input only; blocks platform implementation); select pilot team (L9, in assignment). Rows out of scope: baseline distribution (L12), budgets (L15), cross-repository governance (L16), learn-loop change control (L17), tenancy and external-customer scope (L18).
