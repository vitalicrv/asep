# ADR-004: Use repository-local governance

**Status:** Accepted  
**Date:** 2026-12-03  
**Decider:** ASEP project owner  
**Amended:** 2026-12-03 — clarified baseline precedence and exceptions
**Context:** A platform baseline must be consistent, while repositories have different technologies, risk profiles and delivery constraints.

## Decision

ASEP supplies a common constitution and operating model. Each repository records its local instructions, architecture decisions and verification requirements alongside its code. A repository may add stricter controls; it may not weaken an applicable ASEP baseline control except through an approved, documented and time-bounded exception.

## Consequences

Agents can apply a consistent baseline without ignoring local context. When applicable controls conflict, the stricter control wins; specificity alone does not override a baseline.
