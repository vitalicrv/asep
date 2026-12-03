# P001-001 Specification

**Work item:** P001-001  
**Status:** Approved at gate G1 by the product sponsor (Vitalii Sinkevych) on 2026-12-03. See `06-REVIEW-RECORD.md`.  
**Input:** the approved brief in `01-BRIEF.md`.

The deliverable of this work item is a set of review documents. The "system" in the requirements below is the documentation set. The control plane itself is only the subject of the proposal.

## User scenarios and acceptance

### Story 1: Sponsor confirms scope (Priority: P1)

The sponsor can read the brief and specification and confirm what the work item will and will not produce.

**Independent test:** read `01-BRIEF.md` and this file only.

1. **Given** the approved brief, **when** the sponsor reads this specification, **then** every brief requirement (alternatives, risks, evidence requirements, verification approach, delivery plan, draft ADR) maps to a numbered requirement below.
2. **Given** the exclusions, **when** the sponsor checks them, **then** code, baseline-policy changes and use of credentials are explicitly out of scope.

### Story 2: Architecture reviewer judges the direction (Priority: P1)

The reviewer can compare the proposed .NET/C# direction against stated alternatives using the baseline's own principles.

**Independent test:** read `03-DRAFT-ADR-CONTROL-PLANE.md` only.

1. **Given** the draft ADR, **when** the reviewer reads the options, **then** each option has its trade-offs and a rating against the same criteria.
2. **Given** the proposed decision, **when** the reviewer looks for unknowns, **then** every undecided or unverified point is listed, not implied.
3. **Given** the ADR, **when** the reviewer wants to accept, amend or reject it, **then** the evidence needed to accept it is listed.
4. **Given** the sponsor's hosting constraint (SD-1), **when** the reviewer reads the options, **then** each option is assessed for local deployability and for feasibility of a later AWS migration, and no option relies on AWS access.

### Story 3: Delivery lead approves or rejects the plan (Priority: P1)

The delivery lead can decide whether the plan is complete using the phase-card Plan gate.

**Independent test:** read `04-DELIVERY-PLAN.md` and `05-VERIFICATION-CHECKLIST.md`.

1. **Given** the plan, **when** the lead checks it against the Plan gate, **then** ordered tasks, dependencies, risks and a verification approach are present.
2. **Given** a plan phase that needs code or credentials, **when** the lead reads it, **then** the phase is marked as not authorised and as requiring a separate workflow.

### Edge cases

- If an artefact contains a proposal that would change baseline policy, the change is stated as a recommendation for a separate human-reviewed amendment, never applied.
- If a claim about a third-party technology cannot be verified from the repository, it is marked as unverified.
- If an option or plan step would need AWS access, credentials or services, it is recorded as not authorised and as a separate future work item.
- If a statement needs a capacity or scale figure, it is recorded as unknown (SD-2). No figure is assumed.
- If the reviewer rejects the direction, the draft ADR is revised or the work returns to Specify or Frame. Valid upstream work is kept (phase-card rejection rule).

## Functional requirements

- **FR-001:** The draft ADR MUST assess the .NET/C# control plane with language-neutral worker contracts and Python agent adapters as the primary option.
- **FR-002:** The draft ADR MUST consider at least three realistic alternatives, including a deferral option, with trade-offs for each.
- **FR-003:** The draft ADR MUST state which control-plane responsibilities are fixed by the baseline (gate enforcement, autonomy limits, evidence, tool-agnosticism) and which decisions remain open.
- **FR-004:** The draft ADR MUST include a risk register and the evidence required before it can be accepted.
- **FR-005:** The draft ADR MUST follow `docs/templates/ADR_TEMPLATE.md` and carry the status "Proposed". It MUST NOT be numbered or placed in `docs/adr/`.
- **FR-006:** The delivery plan MUST be tool-agnostic and give ordered tasks, dependencies, risks, risk class per task and verification per task.
- **FR-007:** The delivery plan MUST mark every step involving code, credentials or external systems as not authorised by this work item.
- **FR-008:** The verification checklist MUST list the checks that show the artefacts meet this specification, and record which were run and which await a human.
- **FR-009:** No artefact may create or modify application code, baseline documents, accepted ADRs, the constitution, or files outside `docs/evidence/pilot-001/`.
- **FR-010:** The evidence index MUST contain a complete `P001-001` entry with risk class, evidence path, tool, provider, model, approvals and status.
- **FR-011:** No artefact may contain secrets, personal data or production credentials.
- **FR-012:** No artefact may record an approval made by an agent. Approvals appear only as human-supplied entries with approver and date.
- **FR-013:** The draft ADR and delivery plan MUST treat local deployability and operability as a constraint, keep a later AWS migration feasible, and state that AWS access, credentials and services are not authorised by this work item (SD-1).
- **FR-014:** No artefact may state a numeric scale, capacity or performance target. Scale is recorded as unknown until the sponsor supplies it (SD-2).

## Success criteria

- **SC-001:** Every FR above is checked in `05-VERIFICATION-CHECKLIST.md` with a method and a result.
- **SC-002:** A reviewer who has not seen this conversation can find, in the artefacts alone, the options, the proposed direction, the open decisions and the risks.
- **SC-003:** A diff of the work item against `main` touches only `docs/evidence/pilot-001/`.
- **SC-004:** The item reaches a recorded human disposition (accept, revise or reject) at each gate in `06-REVIEW-RECORD.md`.
- **SC-005:** The three sponsor decisions (SD-1 to SD-3) appear consistently in the brief, specification, draft ADR, delivery plan, review record and evidence index.

## Sponsor decisions (recorded 2026-12-03)

Given by the product sponsor (Vitalii Sinkevych) in chat and recorded by the A0 agent. They resolve the three open points of the earlier draft. They are decisions on open points, **not** approval of this specification: gate G1 stays pending.

- **SD-1: hosting.** The future control plane must be deployable and operable locally. A later migration to AWS must remain feasible. AWS is not a current deployment requirement, and this work item does not authorise AWS access, credentials or services.
- **SD-2: scale.** Expected scale (repositories, concurrent work items, agents) is unknown for now. No numeric targets are set or assumed. Any later figure comes from the sponsor.
- **SD-3: Spec Kit.** Accepted as not used for P001-001. Rationale, retained: this evidence-only item stays on `pilot-001/setup` and in `docs/evidence/pilot-001/`. Spec Kit commands may create a `specs/NNN-*` directory and an additional git branch, which would conflict with that. The Spec Kit path is recorded as "not used".

## Assumptions (to confirm at the Specify gate)

1. **"Delivery plan" means a plan for validating and, if approved later, delivering the control-plane direction.** It does not mean a plan to deliver the documents. The brief is ambiguous here. `04-DELIVERY-PLAN.md` covers the document review (Part 1) and the proposed delivery path (Part 2).
2. **The control plane is a logical role.** Deployment form (service, CLI-hosted, hosted product) is not decided beyond SD-1, because the baseline leaves product form undecided.

## Open points

- **[NEEDS CLARIFICATION]** Does the sponsor confirm assumptions 1 and 2 at the Specify gate?
- Scale remains unknown (SD-2). The ADR records evidence E-3 as the place a scale statement will be supplied.
