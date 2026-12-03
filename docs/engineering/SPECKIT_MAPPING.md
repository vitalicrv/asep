# Spec Kit Mapping for ASEP v1.0

Spec Kit is ASEP's first workflow adapter, not its source of truth. ASEP remains tool- and vendor-agnostic.

| ASEP phase | Initial Spec Kit support | Required operating rule |
| --- | --- | --- |
| Frame | No direct command | Record approved brief and risk class before `/speckit-specify` |
| Specify | `/speckit-specify` | Treat the generated specification as a draft until sponsor approval |
| Design | Partly `/speckit-plan` | Record consequential choices as ADRs; do not merge design review into plan approval |
| Plan | `/speckit-plan`, `/speckit-tasks` | Delivery lead approves the plan and tasks before implementation |
| Build | `/speckit-implement` | Use only after the Plan gate; do not interpret workflow continuation as approval |
| Verify | No complete command | Run repository checks and attach results to the work item |
| Release | No complete command | Use repository delivery controls and a recorded release approval |
| Learn | No direct command | Record metrics and improvement decisions separately |

## Adapter constraints

- `on_reject: abort` means the current workflow run stops; it does not mean the engineering change is abandoned. Resume at the phase identified by the rejection path.
- The adapter must add an explicit review gate between tasks and implementation.
- No Spec Kit gate is accepted as enforceable until it records approver identity, evidence and outcome in the repository's chosen system of record.
- The existing Claude-oriented configuration is an implementation choice for the pilot only; it does not establish a provider commitment for ASEP.
