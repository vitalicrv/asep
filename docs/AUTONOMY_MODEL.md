# Autonomy Model

ASEP uses four levels of delegated authority.

| Level | Agent authority | Human role |
| --- | --- | --- |
| A0 — Assist | Draft, analyse and recommend; may write designated draft artefacts in a controlled worktree or branch | Owns approvals, merges and all consequential actions |
| A1 — Execute | Perform reversible, pre-approved actions | Reviews outputs and exceptions |
| A2 — Bounded delivery | Complete scoped tasks under policy | Approves plans, gates and releases |
| A3 — Managed operation | Optimise recurring workflows within controls | Owns policy, audit and intervention |

Agents must escalate when scope, risk, permissions, cost limits or confidence thresholds are exceeded. Autonomy is assigned per repository, workflow and action type; it is never inferred from a task. A0 draft writing does not authorise branch merges, external calls, deployment, credential use or approval of a gate. Actions at risk class R2 or R3 require the gates defined in ADR-005.
