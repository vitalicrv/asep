# PILOT-001 Evidence Index

This is the PILOT-001 evidence index, stored at `docs/evidence/pilot-001/INDEX.md`. The delivery lead maintains it and checks it at final review to detect governance bypasses.

## Work-item identifier

Use `P001-NNN`, beginning with `P001-001`. The same identifier appears in the brief, specification, plan, review record and this index. If Spec Kit creates `specs/NNN-*`, record that path below.

| Work item | Risk | Spec Kit path | Evidence path | Tool / provider / model | Classification and approvals | Final status |
| --- | --- | --- | --- | --- | --- | --- |
| P001-001 | R1 | Not used. The sponsor accepted this on 2026-12-03 (SD-3 in `02-SPECIFICATION.md`): this evidence-only item stays on `pilot-001/setup` with no `specs/NNN-*` directory or additional branch | `docs/evidence/pilot-001/P001-001/` (`01-BRIEF.md` to `06-REVIEW-RECORD.md`, plus retained check output in `07-MECHANICAL-CHECK-OUTPUT.md`) | Claude Code 2.1.335 (Claude desktop app) / Anthropic / `claude-sonnet-5-5`. Autonomy A0. Spec Kit 1.4.7 `claude` integration configured but no Spec Kit command run | Classified R1 by the delivery lead on 2026-12-03. Approved: brief and classification (G0, Vitalii Sinkevych, 2026-12-03). Sponsor decisions recorded 2026-12-03, not gate approvals: local hosting with a feasible later AWS migration and no AWS access (SD-1), scale unknown (SD-2), Spec Kit not used (SD-3). Approved: specification (G1, Vitalii Sinkevych, 2026-12-03). Approved: design review (G2, Vitalii Sinkevych, 2026-12-03), as a provisional planning direction only; the ADR is not accepted. Approved: plan (G3, Vitalii Sinkevych, 2026-12-03), plan only, with no implementation, credentials, AWS access, validation spike or merge authorised. Approved: final acceptance (G4, Vitalii Sinkevych, 2026-12-03), documentation work item only; the ADR remains Proposed, and no implementation, AWS use, credentials, validation spike, commit or merge is authorised | Accepted documentation evidence (G4, 2026-12-03). Final human diff review complete (H-06, Vitalii Sinkevych, 2026-12-03). Committed as `6bb4704` (with correction `3be0030`) on `pilot-001/setup`. Merged to `main` via PR #1 (merge commit `108610b`, 2026-12-03). P001-001 is merged |

## Required check

At final review, the delivery lead confirms that every listed item has an initial classification, required artefacts, review disposition, provenance, and a link to its evidence path. Missing data is a governance bypass unless a recorded exception applies.
