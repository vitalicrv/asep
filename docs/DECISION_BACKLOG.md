# Decision Backlog

These are unresolved decisions. Only items whose **Needed before** value is **Pilot start** block PILOT-001; remaining items are sequenced before the capability they govern. The project owner assigns named decision makers and due dates in the pilot start record.

| State | Priority | Decision | Accountable role | Needed before |
| --- | --- | --- | --- | --- |
| Resolved | — | Define human and agent role catalogue, including escalation and approval authority | Project owner | See `engineering/ROLE_CATALOGUE.md` |
| Resolved | — | Decide whether to extend Spec Kit or maintain a separate, explicit lifecycle mapping | Methodology owner | ADR-006 and `engineering/SPECKIT_MAPPING.md` |
| In assignment | 1 | Select pilot team | Project owner | Pilot start; workflow and measures are in `engineering/PILOT-001-brief-to-approved-plan.md` |
| Open | 1 | Define identity, authorisation and least-privilege credential model | Security owner | Any agent execution beyond A0 |
| Interim rule in place | 1 | Define evidence retention, classification and secret-redaction policy | Security owner | Expansion beyond PILOT-001; interim controls are in `engineering/PILOT-001-brief-to-approved-plan.md` |
| Open | 2 | Decide baseline distribution, versioning and drift detection | Platform owner | Multi-repository adoption |
| Open | 2 | Decide future platform form and orchestration topology | Product and architecture owners | Platform implementation |
| Interim rule in place | 2 | Define system of record for specifications, approvals and evidence | Architecture owner | Expansion beyond PILOT-001; Git repository records are used for the pilot |
| Open | 2 | Define budgets, cost units, ownership and enforcement | Project owner | A2 or A3 use |
| Open | 3 | Define cross-repository change and release governance | Architecture owner | Multi-repository pilot |
| Open | 3 | Define learn-loop change control and migration policy | Methodology owner | Template or policy automation |
| Open | 3 | Decide tenancy and external-customer scope | Product owner | Productisation |
