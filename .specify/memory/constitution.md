# ASEP Spec Kit Constitution

**Version:** 1.1.0  
**Ratified:** 2026-12-03  
**Last amended:** 2026-12-03

## Principles

1. Specifications state observable outcomes and acceptance criteria before implementation.
2. Plans identify dependencies, risks, verification and rollback where relevant.
3. Changes remain small enough to review and reverse.
4. Tests and evidence are required in proportion to impact.
5. Security, privacy and accessibility are requirements, not post-release checks.
6. Exceptions require an explicit owner, expiry and recorded rationale.

## Risk and control model

Every work item is classified R0–R3 according to ADR-005 before it passes the applicable Plan gate. The assigned class determines the minimum specification, evidence, approval and autonomy controls. Work that becomes higher risk pauses for reclassification and returns to the earliest newly required gate.

## Governance

This constitution is the default for ASEP repositories. It governs the adoption of ASEP; it is not itself an implementation specification for a future ASEP software platform.

The precedence order is: applicable law and platform policy; this constitution and accepted ADRs; repository-local instructions; task instructions. When applicable controls conflict, the stricter rule prevails.

An approved exception is a specific, bounded waiver to a named baseline control, not a general precedence level. The delivery lead may request an exception. The ASEP project owner approves it; the security owner must co-approve any exception involving security, privacy, data, identity or credentials. Every exception names an owner, scope, rationale, compensating controls and expiry date.

Amendments require a documented proposal, impact assessment and approval by the ASEP project owner. Material amendments increment the minor version; clarifications increment the patch version.
