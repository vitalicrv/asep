# PILOT-001 Start Record

Complete this record before the first pilot work item. Store it in the ASEP repository at `docs/evidence/pilot-001/START-RECORD.md`.

> **Status: complete as of 2026-12-03.** The A0 agent drafted this record from repository and tool facts. The role assignments, the confirmations and the attestation below were supplied by Vitalii Sinkevych in chat on 2026-12-03 and entered by the agent on their instruction. Only the delivery lead may change them.

| Field | Record |
| --- | --- |
| Pilot repository | ASEP repository |
| Start date | 2026-12-03 |
| ASEP project owner | Vitalii Sinkevych |
| Methodology owner | Vitalii Sinkevych |
| Product sponsor | Vitalii Sinkevych |
| Delivery lead | Vitalii Sinkevych |
| Architecture reviewer | Vitalii Sinkevych |
| Security owner | Vitalii Sinkevych |
| Evidence-index location | `docs/evidence/pilot-001/` |
| Agent tool | Claude Code 2.1.335, run from the Claude desktop app (Code tab) |
| Model provider and organisation account | Anthropic. The delivery lead confirmed in chat on 2026-12-03 that the account used by Claude Code is approved for this R0/R1 pilot |
| Default model | `claude-sonnet-5-5` (Sonnet 5.5), confirmed by the delivery lead as the approved default model |
| Spec Kit adapter version/configuration | Spec Kit 1.4.7; integration `claude` (skills enabled); script type `ps`; sequential feature numbering (from `.specify/init-options.json` and `.specify/integration.json`) |
| Permitted risk classes | R0 and R1 only |
| Agent autonomy | A0 only |

## Pilot assignments and due dates

| Decision or activity | Accountable person | Target date |
| --- | --- | --- |
| Pilot completion review | Vitalii Sinkevych (ASEP project owner) | 2026-12-31 |
| Evidence retention, classification and disposition policy | Security owner | Before expansion beyond PILOT-001 |
| Identity and least-privilege model | Security owner | Before any work beyond A0 |

## Accepted risk and related decisions

- **Combined roles.** One person holds every human role, including product sponsor and delivery lead. The delivery lead accepts this as a documented risk for this A0, R0/R1, documentation-only pilot, under the PILOT-001 rule in `ROLE_CATALOGUE.md`. If an independent qualified reviewer becomes available, they approve the final plan. This arrangement does not extend to R2/R3 work.
- **Data sent to the provider.** No secrets, personal data, production credentials or other sensitive material may be sent to the model provider.
- **Draft locations.** A0 draft artefacts for `P001-001` live under `docs/evidence/pilot-001/` and are not merged into the baseline without human review.

## Attestation

The delivery lead confirms that pilot evidence will contain no secrets, personal data or production credentials; that every work item will be listed in the evidence index with its tool, provider, model and configuration; and that any reclassification above R1 stops the item pending a new authorised workflow.

**Delivery lead name:** Vitalii Sinkevych (entered by the A0 agent on the delivery lead's instruction in chat)  
**Date:** 2026-12-03
