# ASEP Engineering Methodology v1.0 — Phase Cards

This document completes the lifecycle outline with minimum responsibilities, gates and evidence. It remains tool-agnostic; [the Spec Kit mapping](SPECKIT_MAPPING.md) is an adapter, not the methodology itself.

## Risk baseline

Apply ADR-005 before planning. R0 and R1 use the controls below. R2 and R3 add the named human approvals and enhanced evidence required by ADR-005; R3 work requires a dedicated workflow definition before execution.

| Phase | Inputs | Primary owner | Output and exit gate | Minimum evidence | Rejection path |
| --- | --- | --- | --- | --- | --- |
| Frame | Validated request | Product sponsor | R0: recorded request and class. R1+: problem, outcome, stakeholders, constraints and initial risk class; delivery lead accepts readiness | Brief or request and classification | Clarify problem or constraints |
| Specify | Approved brief | Product sponsor, supported by specification agent | R0: only when needed by repository practice. R1+: testable specification; sponsor approves scope | Specification and review disposition when applicable | Return to Frame or revise specification |
| Design | Approved specification | Architecture reviewer when required | Design note; ADR for consequential choices. A delivery lead may record a design waiver for R0/R1; R2/R3 waivers require architecture-owner approval | Design rationale, options and ADR or waiver where applicable | Revise design or specification |
| Plan | Accepted design or explicit design waiver | Delivery lead, supported by planning agent | R0: optional lightweight plan. R1+: ordered tasks, dependencies, risks and verification; delivery lead approves | Plan and verification checklist when applicable | Revise design or plan |
| Build | Approved plan | Implementation agent under assigned autonomy | Bounded implementation change; scope remains within plan | Change record and execution log | Return to Plan or Build |
| Verify | Implementation change | Verification agent and delivery lead | Acceptance criteria and required checks pass; evidence is reviewed | Test, review and security results as applicable | Return to narrowest correcting phase |
| Release | Verified change | Release approver | R0/R1: repository release practice. R2+: controlled promotion and confirmed rollback readiness | Approval, deployment result and rollback record as applicable | Return to Verify, Build or Plan |
| Learn | Released change and operating data | Delivery lead | Retrospective, metric record and approved improvements | Metrics, findings and improvement decision | Create a new framed improvement item |

## Gate rules

- A gate is satisfied only by recorded evidence and the required human approval; an agent assertion or workflow prompt is insufficient.
- For R2, a human approves the plan and release. For R3, named accountable approvers approve both, with enhanced evidence.
- A rejection corrects the smallest responsible phase. It does not discard valid upstream work unless that work is itself invalidated.
- Agents may draft artefacts and perform authorised actions, but cannot approve gates.
- Every work item records a proportionate security and privacy consideration. R2/R3 require a security-reviewer gate; R0/R1 use the delivery lead's documented check.
- When scope, data sensitivity, reversibility or impact changes, work pauses and the delivery lead reclassifies it. A higher classification returns work to the earliest newly required gate.
