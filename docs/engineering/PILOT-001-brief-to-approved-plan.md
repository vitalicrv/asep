# PILOT-001: Brief to Approved Delivery Plan

**Status:** Ready for team assignment  
**Autonomy level:** A0 — Assist only  
**Risk ceiling:** R1  
**Pilot duration:** Maximum four weeks; aim for ten representative work items

## Objective

Validate whether ASEP can turn an approved product brief into a human-approved delivery plan with clear scope, risk classification, tasks, verification approach and durable review evidence.

## In scope

1. Frame an approved brief.
2. Produce and review a specification.
3. Produce and review a design note or ADR when required.
4. Produce a delivery plan, task breakdown and verification checklist.
5. Capture the classification, reviewer feedback and final approval in the pilot repository.

## Out of scope

- Code generation, code modification, deployment or production access.
- Sensitive data and work classified above R1.
- Automated approval, release, budget enforcement or cross-repository orchestration.

## Interim evidence, provenance and record rules

The ASEP repository is the system of record for this first pilot. Evidence is stored under `docs/evidence/pilot-001/`, linked to its work item through `INDEX.md`, and reviewed through the repository's normal branch and pull-request process. A later adoption-validation pilot may use a separate repository.

The pilot may contain only R0/R1 material and must not place secrets, personal data or production credentials in evidence. A0 agents may send R0/R1 pilot content only to the organisation-approved model-provider account. The evidence index records the tool, provider, model and configuration used for each item. Evidence is retained in read-only/archive form after the completion review until the security owner approves a durable retention, classification and disposition policy; it must not be deleted by default.

## Required roles

- Product sponsor
- Delivery lead
- Architecture reviewer when a design decision is needed
- Specification and planning agents operating at A0

## Entry gate

The product sponsor provides an approved brief; the delivery lead completes `PILOT-001-START-RECORD.md`, assigns named roles and records the initial R0/R1 classification.

## Exit gate

The delivery lead accepts the plan only when the specification, tasks, dependencies, risks, verification approach and reviewer disposition are recorded. Rejected work returns to the narrowest phase needing correction.

## Success measures

| Measure | Target |
| --- | --- |
| Completed work items | Up to 10 representative briefs completed within four weeks; report the actual sample size |
| Governance bypasses | 0; detect through the evidence-index check and final review against the phase-card gates |
| Plans accepted with at most one review revision | At least 70% |
| Required evidence present at final review | 100% |
| Median brief-to-approved-plan time | Recorded for baseline comparison, not pre-optimised |
| Human review effort and agent cost | Recorded per item |

For R1 documentation-only work, “automated evidence” in ADR-005 means automated evidence where applicable. The pilot instead requires the recorded review and evidence-index entries described above.

## Completion review

The project owner reviews the metrics, qualitative feedback, exceptions and failure modes. Expansion to code changes requires a separate proposal, identity and evidence-retention decisions, and an updated risk assessment.
