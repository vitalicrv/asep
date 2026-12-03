# ADR-001: Use specification-first delivery

**Status:** Accepted  
**Date:** 2026-12-03  
**Decider:** ASEP project owner  
**Context:** AI-generated implementation can move quickly but drifts without stable intent and acceptance criteria.

## Decision

Every R1–R3 change begins with a specification containing the problem, scope, constraints, acceptance criteria and verification approach. R0 changes follow repository practice. The assigned risk class determines the minimum specification depth.

## Consequences

Work is more reviewable and agents have clearer bounds. Small changes may use lightweight specifications, but no change may rely solely on implicit chat context.
