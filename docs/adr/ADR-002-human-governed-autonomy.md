# ADR-002: Use human-governed bounded autonomy

**Status:** Accepted  
**Date:** 2026-12-03  
**Decider:** ASEP project owner  
**Context:** Full autonomy is inappropriate for R2/R3 work or for actions outside an agent's explicitly assigned authority.

## Decision

Agents may act only within declared permissions, scope, budget and autonomy level. Defined gates require an accountable human approval. Autonomy levels are not risk classes: A0 and A1 may be used for R0/R1 within policy; A2 may be used for R1/R2 only under explicit policy; A3 is not authorised by this baseline and requires a dedicated, approved workflow policy.

## Consequences

The platform needs policy enforcement, escalation routes and audit records. Delivery may pause at gates, but responsibility stays clear.
