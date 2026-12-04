# Specification Quality Checklist: ASEP v1 Slice (approved brief to recorded evidence entry)

**Purpose**: Validate specification completeness and quality before proceeding to planning
**Created**: 2026-12-04
**Feature**: [spec.md](../spec.md)

**This is the A0 agent's self-check. It is not a gate approval.** Gate status is recorded only in `../06-REVIEW-RECORD.md`.

## Content Quality

- [x] No implementation details (languages, frameworks, APIs)
- [x] Focused on user value and business needs
- [x] Written for non-technical stakeholders
- [x] All mandatory sections completed

## Requirement Completeness

- [x] No [NEEDS CLARIFICATION] markers remain
- [x] Requirements are testable and unambiguous
- [x] Success criteria are measurable
- [x] Success criteria are technology-agnostic (no implementation details)
- [x] All acceptance scenarios are defined
- [x] Edge cases are identified
- [x] Scope is clearly bounded
- [x] Dependencies and assumptions identified

## Feature Readiness

- [x] All functional requirements have clear acceptance criteria
- [x] User scenarios cover primary flows
- [x] Feature meets measurable outcomes defined in Success Criteria
- [x] No implementation details leak into specification

## Notes

- **Clarifications.** The first draft had two `[NEEDS CLARIFICATION]` markers, in FR-001 (R0 Frame approval) and FR-018 (expiry of an exception an approval relies on). The agent did not answer either. Both were put to the sponsor at Stop B. The sponsor's replies are recorded verbatim in `../06-REVIEW-RECORD.md` under "Sponsor clarifications", and were applied to FR-001 (through F-3) and FR-018. No marker remains. The agent did not choose the answers.
- **Agent revisions before G1.** F-1 (FR-002), F-2 (FR-014 trace) and F-3 (FR-001) were presented by the advisory session and applied by the agent. They are recorded in `../06-REVIEW-RECORD.md`. The checklist was re-read against the revised spec and every item passes on the agent's own reading.
- The specification is about a flow, so "System MUST" is rendered as "The slice MUST", as in P001-002's checklist. This is an adapter adaptation to record for the pilot.
- "Written for non-technical stakeholders" is read as: plain language except for ASEP baseline terms (gate, phase, risk class, autonomy level, role names), which are defined in the baseline documents.
- The specification names a language, a framework, a database and AWS only in the Out of scope list and the boundary requirements (FR-020, FR-021), as excluded choices. It names no technology as a choice.
- "Version identifier" (FR-007, FR-011) is deliberately left undefined so that no mechanism is chosen.
- FR-009, FR-011 and FR-007's version identifier are marked "new" and FR-017 is marked "assumption", because no baseline passage states them. Every other requirement cites a baseline passage by file and line. The line citations were checked against the files on `main` by script (recorded in `../07-CHECK-OUTPUT.md` at Phase D).
- Items marked complete mean the agent found no failure against the checklist. They do not mean the sponsor has reviewed or accepted anything.
