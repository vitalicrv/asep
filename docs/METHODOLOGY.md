# ASEP Methodology — Lifecycle Outline

This is the tool-agnostic lifecycle outline for Methodology v1.0. The detailed [phase cards](engineering/METHODOLOGY_V1_PHASE_CARDS.md), [role catalogue](engineering/ROLE_CATALOGUE.md) and [Spec Kit mapping](engineering/SPECKIT_MAPPING.md) define the initial operating model.

## Lifecycle

1. **Frame** — establish problem, outcomes, constraints and stakeholders.
2. **Specify** — write testable requirements and acceptance criteria.
3. **Design** — select architecture and record consequential decisions.
4. **Plan** — create small, ordered work packages with owners and risks.
5. **Build** — implement within the approved boundary.
6. **Verify** — run automated and human checks; attach evidence.
7. **Release** — deploy through controlled promotion and rollback paths.
8. **Learn** — measure outcomes and feed improvements back into reusable practices.

## Working rules

- Each phase consumes explicit inputs and produces reviewable outputs.
- Parallel work is allowed only where dependencies and merge ownership are clear.
- A failed verification returns work to the narrowest phase that can correct it; it does not automatically terminate the overall change.
- Completion means acceptance criteria and required evidence are satisfied.
