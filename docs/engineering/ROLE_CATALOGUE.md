# ASEP Role Catalogue v1.0

Roles define responsibility; they do not require a particular job title or tool. One person may hold several human roles in a small pilot, provided approval authority remains clear.

## Governance roles

| Role | Accountable for |
| --- | --- |
| ASEP project owner | Baseline direction, constitution amendments, approval of baseline exceptions and final pilot review |
| Methodology owner | Methodology, phase-card and template quality |
| Product owner | Product scope, user outcomes and productisation decisions |
| Architecture owner | Architecture principles, ADR process and technical decision quality |
| Security owner | Security, privacy, evidence classification and identity controls |
| Platform owner | Shared tooling, distribution and operational platform decisions |

Named people holding these roles are recorded in the applicable pilot start record, ADR or exception. The governance role is the default decider when a document names that role.

| Role | Kind | Accountable for | May not do |
| --- | --- | --- | --- |
| Product sponsor | Human | Problem framing, intended outcome and acceptance criteria | Approve their own unreviewed implementation evidence where independence is required |
| Delivery lead | Human | Scope, risk classification, workflow progression and exceptions | Delegate a required human gate to an agent |
| Architecture reviewer | Human | Design decisions, contracts and ADRs | Approve a decision without recorded rationale |
| Security reviewer | Human | Security, privacy and sensitive-data controls for R2/R3 work | Waive baseline controls without an exception |
| Release approver | Human | Release decision and rollback readiness | Release R2/R3 work without required evidence |
| Specification agent | Agent | Drafting and refining specifications from authorised inputs | Approve scope or risk |
| Planning agent | Agent | Drafting plans, task breakdowns and verification approaches | Pass a human approval gate |
| Implementation agent | Agent | Making authorised, bounded implementation changes | Expand scope or execute outside its assigned autonomy level |
| Verification agent | Agent | Running authorised checks and collating evidence | Treat an unverified assertion as evidence |

## Assignment rules

- Every work item has one named human delivery lead.
- Human approvals identify the approving role and person in the work item's evidence.
- Agents operate only under an assigned autonomy level, repository boundary and task scope.
- The delivery lead may request, but not approve, a baseline exception. The project owner approves it; the security owner co-approves any exception involving security, privacy, data, identity or credentials.
- For PILOT-001 only, product sponsor and delivery lead may be the same person as an accepted, documented risk. A different qualified reviewer approves the final plan whenever one is available. This arrangement is not allowed for R2/R3 work.
- Conflicting roles or inadequate separation of duties outside that pilot rule require a documented exception.
- Every work item includes a proportionate security and privacy consideration. R0/R1 use the delivery lead's documented check; R2/R3 additionally require the security reviewer.
