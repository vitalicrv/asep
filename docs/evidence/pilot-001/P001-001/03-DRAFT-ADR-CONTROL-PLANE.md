# DRAFT ADR: Proposed technical direction for the ASEP orchestrator control plane

> **Draft for review. Not accepted, not numbered, not part of the baseline.** It sits in the pilot evidence area. Accepting it would need a separate, human-reviewed step to number it and place it in `docs/adr/`. Ratings and claims below are the A0 agent's analysis from baseline documents. Nothing was prototyped or measured, and no third-party technology was researched.
>
> **G2 outcome (2026-12-03):** the architecture reviewer approved Option A only as a provisional planning direction. This does not accept the ADR. It does not authorise implementation, AWS use, credentials or the validation spike.

**Status:** Proposed  
**Date:** 2026-12-03  
**Decider:** Architecture reviewer and ASEP project owner (Vitalii Sinkevych). Gate G2 (design review) was approved on 2026-12-03 as a provisional planning direction only. The ADR itself is not accepted.  
**Work item:** P001-001 (risk class R1, autonomy A0)  
**Supersedes:** none

## Context

`PRODUCT_VISION.md` says product form, orchestration topology, runtime and model-provider choices are undecided. The backlog item "Decide future platform form and orchestration topology" is open and is needed before platform implementation. This ADR proposes a technical direction for one component, the orchestrator control plane, so the decision has something concrete to test against. It does not decide product form.

**Working definition (assumption).** The control plane is the logical component that owns work-item state, risk classification records, autonomy and permission policy, gate enforcement, dispatch of tasks to workers, and the evidence ledger. A worker does the tool-specific work (for example drives Spec Kit or calls a model provider) and reports results.

**Sponsor decisions (2026-12-03, recorded in `02-SPECIFICATION.md` as SD-1 and SD-2).** The control plane must be deployable and operable locally. A later migration to AWS must remain feasible, but AWS is not a current requirement, and this work item does not authorise AWS access, credentials or services. Expected scale is unknown, and no numeric target is set or assumed in this ADR.

### Drivers taken from the baseline and the sponsor

| ID | Driver | Source |
| --- | --- | --- |
| D1 | Gates are enforced by the delivery mechanism, not by a prompt; agents cannot approve gates | ADR-005; phase-card gate rules |
| D2 | Agents act only within declared permissions, scope, budget and autonomy level | ADR-002; `AUTONOMY_MODEL.md` |
| D3 | Evidence is captured and linked, including tool, provider and model for each item | ADR-003; PILOT-001 evidence rules |
| D4 | Methodology stays tool-, vendor- and model-provider-agnostic | ADR-006; `SPECKIT_MAPPING.md` |
| D5 | Contracts come before integrations and are versioned | Architecture principle 2 |
| D6 | Least privilege and secret isolation; identity model is an open security-owner decision | Architecture principle 3; backlog |
| D7 | Observable operation | Architecture principle 4 |
| D8 | Reversible, incremental change | Architecture principle 5 |
| D9 | Repository-local governance; multi-repository governance is still open | ADR-004; backlog |
| D10 | The delivery team can build and operate the result (skill fit, toolchain count). **Recorded by the decider at G2 (2026-12-03):** capability for C# and Python is sufficient, and operating two runtimes locally is acceptable. This is the reviewer's statement and is not independently evidenced | Assumption, then reviewer statement |
| D11 | Deployable and operable locally | Sponsor decision SD-1 |
| D12 | A later AWS migration stays feasible: no design element depends on AWS-specific services, and state, secrets and identity are handled behind replaceable interfaces | Sponsor decision SD-1 |

## Options considered

| Option | Summary |
| --- | --- |
| **A. .NET/C# control plane, language-neutral worker contracts, Python agent adapters** | The brief's option. Contracts are owned by ASEP in a neutral format. Python adapters wrap agent and provider tooling behind them. |
| **B. Python control plane and Python workers** | One language and toolchain. |
| **C. TypeScript/Node control plane, with Python or TypeScript adapters** | One web-friendly language for the core, contracts in JSON Schema. |
| **D. Go control plane with Python adapters** | Compact services with native contract-first RPC tooling. |
| **E. Durable-workflow engine as the core, ASEP policy layer on top** | Reuse an existing workflow engine for retries, timers and state. It is combinable with A to D. No product was assessed here. |
| **F. Defer any technology choice** | Keep only the tool-agnostic responsibilities and contract sketches until pilot results and the identity model exist. |

### Assessment against the drivers

Ratings are qualitative and unvalidated: **+** favourable, **0** neutral, **−** unfavourable, **?** unknown without evidence.

| Criterion | A | B | C | D | E | F |
| --- | --- | --- | --- | --- | --- | --- |
| Assurance of the gate and policy core (D1, D2): strong typing, explicit state machines | + | 0 (needs strict typing discipline) | + | + | ? | 0 |
| Enforced authority boundary: workers physically separate from gate state (D1, D2, D6) | + | − (in-process calls are tempting) | 0 | + | ? | 0 |
| Fit with agent and model tooling, which is Python-heavy (D4) | + (via adapters) | + | 0 | + (via adapters) | ? | 0 |
| Provider and tool neutrality (D4, D5) | + | 0 | 0 | + | − (engine coupling) | + |
| Toolchain and operational simplicity (D10) | − (two runtimes) | + | 0 | 0 (two runtimes) | − (extra system) | + |
| Local deployability and operability (D11): number of runtimes and systems to install and run on one machine | 0 (two runtimes) | + (one runtime) | 0 | 0 (two runtimes) | − (extra system to run locally) | + |
| Feasibility of a later AWS migration without AWS-specific coupling (D12) | + (process and contract boundaries map to separately deployed units) | 0 | 0 | + | ? (depends on the engine) | 0 |
| Skill fit of the delivery team (D10) | + (re-rated from ? at G2, 2026-12-03, see below) | ? | ? | ? | ? | ? |
| Observability and long-running service support (D7) | + | 0 | 0 | + | + | 0 |
| Reversibility (D8) | 0 (first contract release locks the shape) | 0 | 0 | 0 | − | + |
| Time to first validated evidence | − | + | 0 | 0 | 0 | + (no learning, though) |

The matrix does not name a clear winner. The main discriminators are the enforced authority boundary and the neutrality of contracts (favouring A and D), against toolchain simplicity and local operability (favouring B and F). Skill fit was the unknown that could change the result. For Option A it was re-rated at G2 (below), and it remains unknown for the other options. Scale is unknown (SD-2), so no criterion measures capacity, and the matrix says nothing about it.

**Re-rating at G2 (architecture reviewer, 2026-12-03).** Option A's "skill fit of the delivery team" moves from **?** to **+**. Rationale given by the reviewer: team capability for C# and Python is sufficient. This is the reviewer's judgment, not independently evidenced, and it is a reviewer statement, not a measurement. No other rating was changed, so all other ratings remain unvalidated. The reviewer also accepted operating two runtimes locally. The Option A ratings for toolchain simplicity and local deployability stay at their current values, because the number of runtimes is unchanged, and the cost is accepted.

### Trade-offs by option

**A.** Contracts owned outside any language keep gate authority in one place and let adapters be replaced or added, including in other languages. Costs: two toolchains to build, scan and release; code generation or validation across C# and Python; the risk of contract drift between them; churn in Python agent libraries that the adapter layer must absorb.

**B.** The cheapest path to a working spike and the closest to agent tooling. Costs: nothing structurally prevents workers from reaching into core state, so the contract-first principle depends on discipline, not on architecture. Assurance of the policy core relies on type-checking discipline.

**C.** One language for the core and any future interface; JSON Schema is native. Costs: similar boundary questions to A, with its own runtime and dependency-supply-chain trade-offs. No advantage over A is evident from the baseline alone.

**D.** Very good fit for contract-first RPC and small deployable services. Costs: two runtimes as in A; less expressive modelling of complex domain state than C# (analyst judgment, unvalidated).

**E.** Offloads durability, retries and timers. Costs: the gate, approver-identity and evidence semantics still have to be ours, and the engine becomes a dependency to evaluate (licence, hosting, language SDKs, lock-in). It can be layered under A or D, so it is a design question inside the chosen option, not a rival.

**F.** Keeps the baseline's "undecided" stance and avoids a premature commitment. Costs: delays contract thinking and gives the next phases no direction. The delay is limited if contract sketches are done anyway.

### Local deployment and AWS portability

The local-first constraint makes Option A's two runtimes the main cost to examine: a developer or operator must be able to install and run the C# core and the Python adapters together on one machine. Option E must also be runnable locally, or it fails the constraint. For D12, nothing in this ADR depends on an AWS service. Portability is kept by the contract and responsibility split (decisions 2 and 3 below) and by decision 6. A migration to AWS would be its own future work item, and nothing here authorises AWS access.

## Decision (proposed)

Adopt **Option A as a provisional planning direction**, with the following scope and limits. Option F's caution applies to everything not listed as decided.

**Architecture review outcome (G2, 2026-12-03, Vitalii Sinkevych as architecture reviewer).**
- Option A is accepted as a **provisional planning direction only**.
- Team capability for C# and Python is sufficient, and operating two runtimes locally is acceptable.
- The reviewer agrees with the authority split in decision 3: workers cannot change risk classification, autonomy, gate state or approvals.
- Option A's skill-fit rating is re-rated from ? to + (see the matrix). All other ratings remain unvalidated.
- This does **not** accept the ADR, and it does not authorise implementation, AWS use, credentials or the validation spike. Each needs its own authorisation.
- Security owner review of the authority split (E-4) is still outstanding.

1. **Planning direction only.** Use A to drive design-time work (contract definition, prerequisite decisions). Do not start implementation until the acceptance evidence below exists and a separate workflow authorises code.
2. **Contract-first.** The worker contract is a primary artefact owned by ASEP in a language-neutral, versioned form. It is not generated from either the C# or the Python code.
3. **Responsibility split (non-normative sketch).**
   - The control plane owns work-item state, risk class, autonomy level and permissions, gate state and approver identity, dispatch, and the evidence and provenance ledger.
   - Workers own tool-specific execution only. A worker cannot change risk class, autonomy level or gate state, and cannot approve.
4. **Python adapters are thin.** Each adapter translates between the contract and one tool or provider (for example Spec Kit, a model provider). No ASEP policy logic lives in an adapter.
5. **Contract content, to be specified in a follow-up:** task envelope (work-item id, risk class, autonomy level, scope, permission set, budget), result and evidence envelope (inputs, actions, outputs, exceptions, tool, provider, model, configuration), gate request and decision records (approver identity and role), heartbeat and cancellation, and an explicit version and compatibility rule.
6. **Local-first, portable by design.** The control plane and its workers must run on a single local machine without any cloud account. State storage, secret handling and identity sit behind replaceable interfaces, and the design takes no dependency on an AWS-specific service. The interface choices are for the follow-up work and the security owner. A later AWS migration is a separate work item and is not authorised here.

### Explicitly not decided here

- Product form and deployment topology (service, CLI-hosted, hosted product), beyond the local-deployability constraint in decision 6.
- Any AWS service, account or hosting design, and expected scale or capacity (unknown, SD-2).
- Contract format and transport (for example a schema language with RPC, or JSON Schema over HTTP or a queue). A follow-up ADR sets criteria and decides.
- Persistence and the system of record beyond the Git records used in the pilot.
- Whether to use a durable-workflow engine (Option E).
- The identity, authorisation and credential model. It is an open security-owner decision and a prerequisite for any agent execution beyond A0.
- Multi-repository topology, release governance, budgets and cost enforcement.
- Any change to the constitution, accepted ADRs, `DECISION_BACKLOG.md` or other baseline documents.

## Consequences

**Positive**
- Gate and policy logic sits in one component that can be reviewed and tested on its own.
- Agent tooling can change without touching the policy core.
- The contract is the audit surface for D3: every worker interaction is a recorded, versioned message.

**Negative**
- Two languages mean two toolchains, dependency-scanning pipelines and skill sets.
- A contract-first approach adds up-front design effort before any visible feature.
- Running two runtimes locally means packaging and documenting both, which Option B would avoid.
- Because scale is unknown, the direction is not validated for capacity. Suitability at any particular load is unknown.
- Keeping state, secrets and identity behind replaceable interfaces costs some design effort now to keep an AWS migration feasible later.
- Contract version management becomes a standing cost.

**Operational**
- Observability must span two runtimes (D7). Correlation identifiers belong in the contract.
- Worker isolation and credential handling depend on the open identity model.
- Local operation must be documented and repeatable. Local credential and secret handling still depends on the open identity model.

**Migration**
- None now: no code exists. A later move to AWS would be its own work item, with its own risk class, and would need identity and evidence-retention decisions first. The cost of changing direction is lowest before the first published contract version and rises after it.

## Risks

| ID | Risk | Likelihood | Impact | Mitigation / owner |
| --- | --- | --- | --- | --- |
| R-1 | Team skills do not match C# plus Python (D10) | Reduced by the reviewer's G2 statement that capability is sufficient. Not independently evidenced | High | Statement recorded (E-2). Revisit if team capacity changes. Architecture reviewer. |
| R-2 | Contract drift between the C# core and Python adapters | Medium | Medium | Single neutral contract source, version rule, conformance checks defined in the follow-up. |
| R-3 | Two toolchains inflate operating cost | Medium | Medium | Keep adapters thin. Compare against Option B in the validation spike. |
| R-4 | Premature commitment before pilot results | Medium | Medium | Planning direction only. Review trigger at the PILOT-001 completion review. |
| R-5 | Gate enforcement is weakened because workers hold credentials or shared state | Low if the design holds | High | Authority split (decision 3). Security owner reviews it with the identity model. |
| R-6 | Python agent-library churn breaks adapters | High | Low to medium | Adapter isolation behind the contract. Pin and test per adapter. |
| R-7 | Unvalidated claims about alternatives bias the result | Medium | Medium | Mark ratings as unvalidated. Independent reviewer re-rates them when available. |
| R-8 | Draft is mistaken for accepted baseline | Low | Medium | Status banner, no ADR number, location outside `docs/adr/`. |
| R-9 | A local-first design hides problems that appear only when moving to AWS (state, secrets, identity, networking) | Medium | Medium | Replaceable interfaces (decision 6). Paper portability review in the verification approach. No AWS access in this work item. Security owner. |
| R-10 | Scale is unknown, so a choice may fail at real load | Unknown | Unknown | Record scale as unknown. The sponsor supplies a scale statement (E-3) before any spike. The spike reports what it measured, without extrapolating. |

## Evidence and review

### Evidence required before acceptance

| ID | Evidence | Who supplies it |
| --- | --- | --- |
| E-1 | Reviewer re-rating of the assessment matrix, with rationale for each change | Architecture reviewer (independent where available) |
| E-2 | Recorded statement of team skill fit and operating capacity (D10) | Decider |
| E-3 | A scale statement from the sponsor. Today it is recorded as unknown (SD-2) and no figure is assumed. The hosting constraint is already recorded (SD-1) | Product sponsor |
| E-4 | Security owner review of the authority split against the identity model, once that model exists | Security owner |
| E-5 | Contract sketch (prose or schema) covering the envelopes in decision 5, reviewed for completeness | Follow-up work item |
| E-6 | Validation spike results against criteria set beforehand by the reviewer (see verification approach). **Needs code, so it needs a separate authorised workflow.** | Future work item |
| E-7 | PILOT-001 completion review outcome | ASEP project owner |

E-1 to E-4 and E-7 are achievable with documents and human review. E-5 is documentation. E-6 is not authorised by P001-001.

**Status after G2 (2026-12-03).**
- **E-1:** partly met. Only Option A's skill-fit rating was re-rated. The other ratings stay unvalidated, and no independent re-rating exists.
- **E-2:** supplied as a reviewer statement (capability sufficient, two runtimes locally acceptable). It is not independently evidenced.
- **E-3:** outstanding. Scale is recorded as unknown.
- **E-4 to E-7:** outstanding.

### Verification approach

For this work item (documents only): the checks in `05-VERIFICATION-CHECKLIST.md`, plus human gate dispositions in `06-REVIEW-RECORD.md`.

For the direction itself, in order:
1. **Paper review.** Trace each driver D1 to D10 to a design element or to an explicit unknown.
2. **Threat-model walk-through.** The security owner checks that no path lets a worker approve a gate or reach credentials it was not granted.
3. **Contract review.** Walk one work item end to end (frame, gate request, approval, worker task, evidence) on paper against the contract sketch.
4. **Portability review (paper).** For state storage, secret handling, identity and networking, list the local assumption and what would have to change to run elsewhere. Confirm that no design element depends on an AWS-specific service (D12).
5. **Validation spike (separate authorisation).** It runs locally, in a non-production sandbox with no real credentials and no AWS access. It shows that: a gate request round-trips between a C# core and a Python adapter; a contract version change is detected and rejected or accepted by rule; a worker cannot change gate state; evidence records carry tool, provider and model. It also records the effort to install and run both runtimes locally (D11). The reviewer sets pass thresholds before the spike. The same scenarios run on Option B to test R-3. With scale unknown, the spike reports only what it measured.

### Review triggers

Revisit this ADR when any of the following happens: the PILOT-001 completion review reports (2026-12-31); the identity and least-privilege model is decided; the platform-form decision changes the control-plane definition; the sponsor supplies a scale statement or changes the hosting constraint, including any decision to move to AWS; spike evidence shows the polyglot cost outweighs the boundary benefit; or the delivery team's capacity changes.
