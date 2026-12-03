# ADR-005: Use a common risk classification and gate model

**Status:** Accepted  
**Date:** 2026-12-03  
**Decider:** ASEP project owner

## Context

The baseline used inconsistent terms—material, consequential and proportionate—to describe when human review, evidence or autonomy limits apply. A shared classification is needed before methodology phase cards and enforceable gates can be defined.

## Decision

Every change is assigned the highest applicable risk class before it proceeds beyond planning.

| Class | Definition | Minimum control |
| --- | --- | --- |
| R0 | No production, sensitive-data, security, customer or irreversible impact | Normal repository checks; A0 or A1 allowed |
| R1 | Limited, reversible and non-production impact within an approved repository boundary | Specification and automated evidence where applicable, otherwise reviewable evidence; A1 or A2 allowed by policy |
| R2 | Production impact, or customer, operational, financial, legal or security impact with an approved rollback path | Human approval of plan and release; reviewable evidence; A2 only under explicit policy |
| R3 | Irreversible, production-wide, sensitive-data, regulated, safety-critical or high-security impact | Named accountable human approval at plan and release; enhanced evidence; no autonomous execution beyond assistance unless a specific policy permits it |

Uncertain classification defaults to the higher plausible class. A gate must be enforced by the delivery mechanism in use; a prompt alone is not a gate.

## Consequences

ASEP documents use R0–R3 rather than undefined qualitative terms. The detailed methodology must define phase-specific evidence and rejection paths for each class. Repositories may classify work more strictly but may not downgrade the common controls without an approved exception.
