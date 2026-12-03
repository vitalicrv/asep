# P001-001 Mechanical Check Output

Retained evidence for the agent checks V-01 to V-13 in `05-VERIFICATION-CHECKLIST.md`. The output below is unedited command output from one complete run of the check script by the A0 verification agent (Claude Code, `claude-sonnet-5-5`). Nothing was added or backfilled.

## Provenance and limits

- **Final run.** This run was made against the final versions of all evidence files, after every link and wording change. The run date, branch and a SHA-256 hash of every other evidence file are the first lines of the output. Those hashes identify the exact versions checked. This file cannot hash itself, so it is the only file without a hash.
- **Earlier runs.** Fifteen earlier runs on 2026-12-03 passed against earlier versions of the artefacts. The fourteenth (16:54 UTC) is the one in the committed version of this file. The fifteenth (16:59 UTC, after the commit) was in an uncommitted working-tree version that this record replaces. The first was not retained. The second (14:54 UTC), third (15:04 UTC), fourth (15:19 UTC), fifth (15:55 UTC), sixth (16:00 UTC), seventh (16:01 UTC), eighth (16:16 UTC), ninth (16:24 UTC), tenth (16:26 UTC), eleventh (16:28 UTC), twelfth (16:31 UTC), thirteenth (16:51 UTC) and fourteenth (16:54 UTC) were kept in earlier versions of this file, which this record replaces. The artefacts changed afterwards (sponsor decisions SD-1 to SD-3, the G1 approval, the G1 status corrections, the H-07 pass, the G2 decision with its ADR update, the G3 approval, the correction of the plan's status line, the H-04 confirmation with its additional statement, the G4 acceptance, and the H-06 final review), so those runs no longer describe the current files, and this run does.
- **Checks added.** V-11 to V-13 were added for the new requirements FR-013 and FR-014 and success criterion SC-005.
- **Complete file set.** V-02 lists the whole set of files under `docs/evidence`, including this file, and checks that none is other than Markdown. This file's name and extension were present at run time, and its content was replaced by this final text and the output afterwards.
- **Secret-pattern scan (V-03).** The scan covers every evidence file. The only exclusion is the output section of this file, from the "Output" heading downward, because that section quotes the search patterns and would match itself. This header is scanned separately, with the same patterns.
- **Read checks.** V-05 and V-07 to V-13 are read checks. For V-11 and V-12 the output is a listing for a human to read, and a pass there means the agent read it and found no AWS authorisation and no numeric scale target. The output shows the lines the agent read, so a reviewer can judge them directly. Exit code `1` from `grep` means no match, which is the expected result for V-10's blank-cell search and for the "draft" count in V-04.
- **V-03 match.** The one match is the checklist row that describes the check, because that row names the patterns. It is not a secret.
- **V-01 note.** The files are now tracked on `pilot-001/setup` after commit `6bb4704`. `git diff --name-only main` therefore lists every evidence file, and the check passes when none of them is outside `docs/evidence/pilot-001/`. `git diff --name-only HEAD` lists only what changed since the commit, and it must be limited to `INDEX.md`, `05-VERIFICATION-CHECKLIST.md` (the V-01 result text) and this file.
- **Commit and this correction.** The previous run (16:54 UTC) was made before commit `6bb4704`, while the files were untracked. Its output is part of the committed version of this file, and the commit was not amended. This run was made after the commit, for a correction limited to `INDEX.md` (commit status), the V-01 result text in `05-VERIFICATION-CHECKLIST.md`, and this header (H-04 wording and the post-commit checks).
- **H-04 correction.** An earlier version of this header said the delivery lead's security and privacy check (H-04) remained pending. That was stale: H-04 passed in full on 2026-12-03, as recorded in `06-REVIEW-RECORD.md` and `05-VERIFICATION-CHECKLIST.md`.
- **Not covered.** A pattern search cannot prove the absence of every sensitive item. That judgment belongs to the delivery lead's own check (H-04), which passed in full. This record is evidence only. It approves no gate. G1 to G4 are approved in `06-REVIEW-RECORD.md` by their human approvers, and the final human diff review (H-06) is recorded there. The merge decision is outstanding.

## Output

~~~~text
Run date (UTC): 2026-12-03 17:01:05Z
Branch: pilot-001/setup
HEAD: 6bb4704 (docs(evidence): record P001-001 planning review); hashes below identify the checked working-tree versions
SHA-256 of every evidence file except 07-MECHANICAL-CHECK-OUTPUT.md (a file cannot hash itself):
9a609b2d0d5e267b65f079c40b917e69a5e0a3791e5d131ecfe866493e7ab1ec *./INDEX.md
f2b60541afc392f6dc8139d5513f5cc4acdd90c6e83bf18a87a7253bafa80e77 *./P001-001/01-BRIEF.md
cb59e0e5c9c3590d18b7e6ae938556064e127902bc11aef144dcabd606b96520 *./P001-001/02-SPECIFICATION.md
b4bb963651c91adcdbcf9532db049fa04bb823abd0186f7b5238dca754dd0d73 *./P001-001/03-DRAFT-ADR-CONTROL-PLANE.md
845b912bd9c9244d4793dabcbac5c30e8fda35476551ceed52a28e5a74dce141 *./P001-001/04-DELIVERY-PLAN.md
2d167bb50ed206b3b873ed20e114fad76bf9bdb30d432acc18d26e2ac2b47741 *./P001-001/05-VERIFICATION-CHECKLIST.md
c16a1d541eeb03e614eefafa3a055eed933a28e70f698bb3bc86383a3e191738 *./P001-001/06-REVIEW-RECORD.md
ebf9c9878e6f694165513a954eeca003bb3d3626cd9ba744ff4bdc0a619c7006 *./START-RECORD.md

### V-01: diff against main limited to docs/evidence/pilot-001/

$ git log --oneline main..HEAD
6bb4704 docs(evidence): record P001-001 planning review
[exit code: 0]

$ git status --short
 M docs/evidence/pilot-001/INDEX.md
 M docs/evidence/pilot-001/P001-001/05-VERIFICATION-CHECKLIST.md
 M docs/evidence/pilot-001/P001-001/07-MECHANICAL-CHECK-OUTPUT.md
[exit code: 0]

$ git diff --name-only HEAD
docs/evidence/pilot-001/INDEX.md
docs/evidence/pilot-001/P001-001/05-VERIFICATION-CHECKLIST.md
docs/evidence/pilot-001/P001-001/07-MECHANICAL-CHECK-OUTPUT.md
[exit code: 0]

$ git diff --name-only main
docs/evidence/pilot-001/INDEX.md
docs/evidence/pilot-001/P001-001/01-BRIEF.md
docs/evidence/pilot-001/P001-001/02-SPECIFICATION.md
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md
docs/evidence/pilot-001/P001-001/04-DELIVERY-PLAN.md
docs/evidence/pilot-001/P001-001/05-VERIFICATION-CHECKLIST.md
docs/evidence/pilot-001/P001-001/06-REVIEW-RECORD.md
docs/evidence/pilot-001/P001-001/07-MECHANICAL-CHECK-OUTPUT.md
docs/evidence/pilot-001/START-RECORD.md
[exit code: 0]

$ echo "files differing from main outside pilot-001: $(git diff --name-only main | grep -vc '^docs/evidence/pilot-001/')"
files differing from main outside pilot-001: 0
[exit code: 0]

$ git status --short -- . ':!docs/evidence'
[exit code: 0]

$ git ls-files --others --exclude-standard | grep -v '^docs/evidence/pilot-001/' ; echo "untracked files outside pilot-001: $(git ls-files --others --exclude-standard | grep -vc '^docs/evidence/pilot-001/')"
untracked files outside pilot-001: 0
[exit code: 0]

### V-02: complete final file set, Markdown only (07 included)

$ find docs/evidence -type f | sort
docs/evidence/pilot-001/INDEX.md
docs/evidence/pilot-001/P001-001/01-BRIEF.md
docs/evidence/pilot-001/P001-001/02-SPECIFICATION.md
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md
docs/evidence/pilot-001/P001-001/04-DELIVERY-PLAN.md
docs/evidence/pilot-001/P001-001/05-VERIFICATION-CHECKLIST.md
docs/evidence/pilot-001/P001-001/06-REVIEW-RECORD.md
docs/evidence/pilot-001/P001-001/07-MECHANICAL-CHECK-OUTPUT.md
docs/evidence/pilot-001/START-RECORD.md
[exit code: 0]

$ echo "file count: $(find docs/evidence -type f | wc -l)"
file count: 9
[exit code: 0]

$ find docs/evidence -type f ! -name '*.md'
[exit code: 0]

$ echo "non-Markdown count: $(find docs/evidence -type f ! -name '*.md' | wc -l)"
non-Markdown count: 0
[exit code: 0]

### V-03: secret-like strings and email addresses
(a) every evidence file except 07; (b) the 07 header only, i.e. above its 'Output' heading. The 07 output section is the only excluded text, because it quotes the pattern.

$ grep -rniE --exclude=07-MECHANICAL-CHECK-OUTPUT.md 'AKIA|BEGIN [A-Z ]*PRIVATE|api[_-]?key|secret[_ ]?key|password\s*[:=]|token\s*[:=]|[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[a-z]{2,}' docs/evidence
docs/evidence/pilot-001/P001-001/05-VERIFICATION-CHECKLIST.md:11:| V-03 | FR-011 | No secret-like strings or email addresses in the artefacts | Pattern search for key, token, password, `AKIA`, private-key and email patterns | PASS: the only match is the checklist row that describes this check. Only the output section of `07-MECHANICAL-CHECK-OUTPUT.md` is excluded, because it quotes the patterns; its header is scanned |
[exit code: 0]

$ sed '/^## Output/,$d' docs/evidence/pilot-001/P001-001/07-MECHANICAL-CHECK-OUTPUT.md | grep -niE 'AKIA|BEGIN [A-Z ]*PRIVATE|api[_-]?key|secret[_ ]?key|password\s*[:=]|token\s*[:=]|[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[a-z]{2,}'
[exit code: 1]

$ echo "07 header lines scanned: $(sed '/^## Output/,$d' docs/evidence/pilot-001/P001-001/07-MECHANICAL-CHECK-OUTPUT.md | wc -l)"
07 header lines scanned: 18
[exit code: 0]

### V-04: draft ADR structure

$ grep -nE '^## |^### |^\*\*Status' docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md
7:**Status:** Proposed  
13:## Context
21:### Drivers taken from the baseline and the sponsor
38:## Options considered
49:### Assessment against the drivers
71:### Trade-offs by option
85:### Local deployment and AWS portability
89:## Decision (proposed)
110:### Explicitly not decided here
121:## Consequences
144:## Risks
159:## Evidence and review
161:### Evidence required before acceptance
175:**Status after G2 (2026-12-03).**
181:### Verification approach
192:### Review triggers
[exit code: 0]

$ grep -nE '^## ' docs/templates/ADR_TEMPLATE.md
8:## Context
12:## Options considered
16:## Decision
20:## Consequences
24:## Evidence and review
[exit code: 0]

$ ls docs/adr | grep -ci draft
0
[exit code: 1]

### V-05: options listed in the draft ADR

$ grep -nE '^\| \*\*[A-F]\. ' docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md
42:| **A. .NET/C# control plane, language-neutral worker contracts, Python agent adapters** | The brief's option. Contracts are owned by ASEP in a neutral format. Python adapters wrap agent and provider tooling behind them. |
43:| **B. Python control plane and Python workers** | One language and toolchain. |
44:| **C. TypeScript/Node control plane, with Python or TypeScript adapters** | One web-friendly language for the core, contracts in JSON Schema. |
45:| **D. Go control plane with Python adapters** | Compact services with native contract-first RPC tooling. |
46:| **E. Durable-workflow engine as the core, ASEP policy layer on top** | Reuse an existing workflow engine for retries, timers and state. It is combinable with A to D. No product was assessed here. |
47:| **F. Defer any technology choice** | Keep only the tool-agnostic responsibilities and contract sketches until pilot results and the identity model exist. |
[exit code: 0]

### V-06: risk register and evidence-required sections

$ grep -nE '^## Risks|^### Evidence required' docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md
144:## Risks
161:### Evidence required before acceptance
[exit code: 0]

$ grep -cE '^\| R-[0-9]' docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md
10
[exit code: 0]

### V-07: Part 2 phases and authorisation column

$ awk -F'|' '/^\| P[0-6] /{print "phase" $2 "| authorised by P001-001?" $6}' docs/evidence/pilot-001/P001-001/04-DELIVERY-PLAN.md
phase P0 | authorised by P001-001? Review only 
phase P1 | authorised by P001-001? No 
phase P2 | authorised by P001-001? No 
phase P3 | authorised by P001-001? No 
phase P4 | authorised by P001-001? No 
phase P5 | authorised by P001-001? No 
phase P6 | authorised by P001-001? No. AWS access, credentials and services are not authorised 
[exit code: 0]

### V-08: gate rows in the review record

$ grep -nE '^\| G[0-4] ' docs/evidence/pilot-001/P001-001/06-REVIEW-RECORD.md
9:| G0 | Frame: brief and R1 classification | Product sponsor, delivery lead | Approved | Vitalii Sinkevych | 2026-12-03 | Given in chat and recorded by the A0 agent. See `01-BRIEF.md` |
10:| G1 | Specify: scope approved | Product sponsor | Approved | Vitalii Sinkevych | 2026-12-03 | Given by the sponsor in chat and recorded by the A0 agent. Covers assumptions 1 and 2 and sponsor decisions SD-1 to SD-3 of `02-SPECIFICATION.md`. Verbatim statement in the disposition log below |
11:| G2 | Design: draft ADR reviewed | Architecture reviewer | Approved, as a provisional planning direction only | Vitalii Sinkevych | 2026-12-03 | Given by the architecture reviewer in chat and recorded by the A0 agent. The ADR is not accepted. No implementation, AWS use, credentials or validation spike is authorised. Verbatim decision in the disposition log below |
12:| G3 | Plan: plan and checklist approved | Delivery lead (independent reviewer first, if available) | Approved, plan only | Vitalii Sinkevych | 2026-12-03 | Given by the delivery lead in chat and recorded by the A0 agent. Approves the plan only. No implementation, credentials, AWS access, validation spike or merge is authorised. No independent reviewer reviewed the plan first (see Independence). Verbatim statement in the disposition log below |
13:| G4 | Final: item accepted, evidence index complete | Delivery lead | Approved, documentation work item only | Vitalii Sinkevych | 2026-12-03 | Given by the delivery lead in chat and recorded by the A0 agent. The ADR remains Proposed. No implementation, AWS use, credentials, validation spike, commit or merge is authorised. Verbatim statement in the disposition log below |
[exit code: 0]

### V-09: evidence-index entry

$ grep -nE '^\| P001-001' docs/evidence/pilot-001/INDEX.md
11:| P001-001 | R1 | Not used. The sponsor accepted this on 2026-12-03 (SD-3 in `02-SPECIFICATION.md`): this evidence-only item stays on `pilot-001/setup` with no `specs/NNN-*` directory or additional branch | `docs/evidence/pilot-001/P001-001/` (`01-BRIEF.md` to `06-REVIEW-RECORD.md`, plus retained check output in `07-MECHANICAL-CHECK-OUTPUT.md`) | Claude Code 2.1.335 (Claude desktop app) / Anthropic / `claude-sonnet-5-5`. Autonomy A0. Spec Kit 1.4.7 `claude` integration configured but no Spec Kit command run | Classified R1 by the delivery lead on 2026-12-03. Approved: brief and classification (G0, Vitalii Sinkevych, 2026-12-03). Sponsor decisions recorded 2026-12-03, not gate approvals: local hosting with a feasible later AWS migration and no AWS access (SD-1), scale unknown (SD-2), Spec Kit not used (SD-3). Approved: specification (G1, Vitalii Sinkevych, 2026-12-03). Approved: design review (G2, Vitalii Sinkevych, 2026-12-03), as a provisional planning direction only; the ADR is not accepted. Approved: plan (G3, Vitalii Sinkevych, 2026-12-03), plan only, with no implementation, credentials, AWS access, validation spike or merge authorised. Approved: final acceptance (G4, Vitalii Sinkevych, 2026-12-03), documentation work item only; the ADR remains Proposed, and no implementation, AWS use, credentials, validation spike, commit or merge is authorised | Accepted documentation evidence (G4, 2026-12-03). Final human diff review complete (H-06, Vitalii Sinkevych, 2026-12-03). Committed as `6bb4704` on `pilot-001/setup`. Not merged. Merge decision outstanding |
[exit code: 0]

### V-10: start record blank cells and attestation lines

$ grep -nE '\|\s*\|\s*$|\|\s*\|\s*\|' docs/evidence/pilot-001/START-RECORD.md
[exit code: 1]

$ grep -nE 'Delivery lead name|^\*\*Date' docs/evidence/pilot-001/START-RECORD.md
43:**Delivery lead name:** Vitalii Sinkevych (entered by the A0 agent on the delivery lead's instruction in chat)  
44:**Date:** 2026-12-03
[exit code: 0]

### V-11: AWS and local-deployability lines (read by a human)

$ grep -rniE --exclude=07-MECHANICAL-CHECK-OUTPUT.md 'AWS|local(ly)? deploy|locally|local-first|local operation' docs/evidence | cut -c1-260
docs/evidence/pilot-001/INDEX.md:11:| P001-001 | R1 | Not used. The sponsor accepted this on 2026-12-03 (SD-3 in `02-SPECIFICATION.md`): this evidence-only item stays on `pilot-001/setup` with no `specs/NNN-*` directory or additional branch | `docs/evidence/pi
docs/evidence/pilot-001/P001-001/01-BRIEF.md:28:- **Hosting:** the future control plane must be deployable and operable locally. A later migration to AWS must stay feasible. AWS is not a current requirement, and this work item does not authorise AWS access, cr
docs/evidence/pilot-001/P001-001/01-BRIEF.md:56:- No AWS access, credentials or services are authorised or used. AWS appears only as a possible future migration target.
docs/evidence/pilot-001/P001-001/02-SPECIFICATION.md:29:4. **Given** the sponsor's hosting constraint (SD-1), **when** the reviewer reads the options, **then** each option is assessed for local deployability and for feasibility of a later AWS migration, and no
docs/evidence/pilot-001/P001-001/02-SPECIFICATION.md:44:- If an option or plan step would need AWS access, credentials or services, it is recorded as not authorised and as a separate future work item.
docs/evidence/pilot-001/P001-001/02-SPECIFICATION.md:62:- **FR-013:** The draft ADR and delivery plan MUST treat local deployability and operability as a constraint, keep a later AWS migration feasible, and state that AWS access, credentials and services are n
docs/evidence/pilot-001/P001-001/02-SPECIFICATION.md:77:- **SD-1: hosting.** The future control plane must be deployable and operable locally. A later migration to AWS must remain feasible. AWS is not a current deployment requirement, and this work item does n
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:5:> **G2 outcome (2026-12-03):** the architecture reviewer approved Option A only as a provisional planning direction. This does not accept the ADR. It does not authorise implementation, AWS use, c
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:19:**Sponsor decisions (2026-12-03, recorded in `02-SPECIFICATION.md` as SD-1 and SD-2).** The control plane must be deployable and operable locally. A later migration to AWS must remain feasible, 
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:34:| D10 | The delivery team can build and operate the result (skill fit, toolchain count). **Recorded by the decider at G2 (2026-12-03):** capability for C# and Python is sufficient, and operating
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:35:| D11 | Deployable and operable locally | Sponsor decision SD-1 |
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:36:| D12 | A later AWS migration stays feasible: no design element depends on AWS-specific services, and state, secrets and identity are handled behind replaceable interfaces | Sponsor decision SD-
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:60:| Local deployability and operability (D11): number of runtimes and systems to install and run on one machine | 0 (two runtimes) | + (one runtime) | 0 | 0 (two runtimes) | − (extra system to r
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:61:| Feasibility of a later AWS migration without AWS-specific coupling (D12) | + (process and contract boundaries map to separately deployed units) | 0 | 0 | + | ? (depends on the engine) | 0 |
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:69:**Re-rating at G2 (architecture reviewer, 2026-12-03).** Option A's "skill fit of the delivery team" moves from **?** to **+**. Rationale given by the reviewer: team capability for C# and Python
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:85:### Local deployment and AWS portability
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:87:The local-first constraint makes Option A's two runtimes the main cost to examine: a developer or operator must be able to install and run the C# core and the Python adapters together on one mac
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:95:- Team capability for C# and Python is sufficient, and operating two runtimes locally is acceptable.
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:98:- This does **not** accept the ADR, and it does not authorise implementation, AWS use, credentials or the validation spike. Each needs its own authorisation.
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:108:6. **Local-first, portable by design.** The control plane and its workers must run on a single local machine without any cloud account. State storage, secret handling and identity sit behind re
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:113:- Any AWS service, account or hosting design, and expected scale or capacity (unknown, SD-2).
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:131:- Running two runtimes locally means packaging and documenting both, which Option B would avoid.
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:133:- Keeping state, secrets and identity behind replaceable interfaces costs some design effort now to keep an AWS migration feasible later.
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:139:- Local operation must be documented and repeatable. Local credential and secret handling still depends on the open identity model.
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:142:- None now: no code exists. A later move to AWS would be its own work item, with its own risk class, and would need identity and evidence-retention decisions first. The cost of changing directi
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:156:| R-9 | A local-first design hides problems that appear only when moving to AWS (state, secrets, identity, networking) | Medium | Medium | Replaceable interfaces (decision 6). Paper portability
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:177:- **E-2:** supplied as a reviewer statement (capability sufficient, two runtimes locally acceptable). It is not independently evidenced.
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:189:4. **Portability review (paper).** For state storage, secret handling, identity and networking, list the local assumption and what would have to change to run elsewhere. Confirm that no design 
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:190:5. **Validation spike (separate authorisation).** It runs locally, in a non-production sandbox with no real credentials and no AWS access. It shows that: a gate request round-trips between a C#
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:194:Revisit this ADR when any of the following happens: the PILOT-001 completion review reports (2026-12-31); the identity and least-privilege model is decided; the platform-form decision changes t
docs/evidence/pilot-001/P001-001/04-DELIVERY-PLAN.md:4:**Status:** Approved at gate G3 by the delivery lead (Vitalii Sinkevych) on 2026-12-03, plan only. This does not authorise implementation, credentials, AWS access, the validation spike or a merge. See `06-
docs/evidence/pilot-001/P001-001/04-DELIVERY-PLAN.md:33:| P1 | Prerequisite decisions: identity and least-privilege model (security owner), contract format and transport criteria, evidence system of record beyond the pilot, local deployment and operation model
docs/evidence/pilot-001/P001-001/04-DELIVERY-PLAN.md:35:| P3 | Validation spike run locally in a non-production sandbox with no real credentials and no AWS access: the scenarios in the ADR's verification approach, with Option B as a baseline | P1, P2, a code-a
docs/evidence/pilot-001/P001-001/04-DELIVERY-PLAN.md:36:| P4 | Walking skeleton of the control plane and one adapter, deployable and runnable locally | P3 accepted | To be classified at framing. Likely above A0 | No | Defined at framing |
docs/evidence/pilot-001/P001-001/04-DELIVERY-PLAN.md:38:| P6 | Optional: migrate to AWS, only if the sponsor later decides to | P4 or P5, identity and evidence-retention decisions, and a separate authorisation for AWS access | To be classified at framing. Like
docs/evidence/pilot-001/P001-001/04-DELIVERY-PLAN.md:42:- Sponsor decisions of 2026-12-03 (SD-1 to SD-3 in `02-SPECIFICATION.md`): local deployability is a constraint on every phase and a later AWS migration must stay feasible. Scale is unknown, so a scale sta
docs/evidence/pilot-001/P001-001/04-DELIVERY-PLAN.md:43:- No Part 1 task and no phase P0 to P5 needs AWS access, a cloud account or credentials.
docs/evidence/pilot-001/P001-001/04-DELIVERY-PLAN.md:57:| A local-first design hides AWS migration problems | Costly rework in P6 | Paper portability review in P1. Replaceable interfaces for state, secrets and identity. |
docs/evidence/pilot-001/P001-001/05-VERIFICATION-CHECKLIST.md:19:| V-11 | FR-013 | Local-deployability and AWS-migration constraint is recorded, and every AWS mention says no AWS access, credentials or services are authorised or is a future-migration reference
docs/evidence/pilot-001/P001-001/05-VERIFICATION-CHECKLIST.md:30:| H-04 | Security and privacy | Delivery lead confirms the documented check in `06-REVIEW-RECORD.md` | Delivery lead | Passed. Confirmed on 2026-12-03 (Vitalii Sinkevych): no secrets, personal da
docs/evidence/pilot-001/P001-001/05-VERIFICATION-CHECKLIST.md:32:| H-06 | FR-009 | Branch diff reviewed by a human before any merge | Delivery lead | Passed. Final human diff review completed on 2026-12-03 (Vitalii Sinkevych). Statement, verbatim: "As delivery
docs/evidence/pilot-001/P001-001/06-REVIEW-RECORD.md:11:| G2 | Design: draft ADR reviewed | Architecture reviewer | Approved, as a provisional planning direction only | Vitalii Sinkevych | 2026-12-03 | Given by the architecture reviewer in chat and recorded by
docs/evidence/pilot-001/P001-001/06-REVIEW-RECORD.md:12:| G3 | Plan: plan and checklist approved | Delivery lead (independent reviewer first, if available) | Approved, plan only | Vitalii Sinkevych | 2026-12-03 | Given by the delivery lead in chat and recorded
docs/evidence/pilot-001/P001-001/06-REVIEW-RECORD.md:13:| G4 | Final: item accepted, evidence index complete | Delivery lead | Approved, documentation work item only | Vitalii Sinkevych | 2026-12-03 | Given by the delivery lead in chat and recorded by the A0 a
docs/evidence/pilot-001/P001-001/06-REVIEW-RECORD.md:26:| AWS and cloud use | None. No AWS access, credentials or services are authorised or used. AWS is only a possible later migration target (SD-1) | Confirmed 2026-12-03 (statement below) |
docs/evidence/pilot-001/P001-001/06-REVIEW-RECORD.md:31:> "As delivery lead, I confirm the P001-001 security and privacy check. The artefacts contain no secrets, personal data, or production credentials; AWS was not accessed or authorised; and any code, creden
docs/evidence/pilot-001/P001-001/06-REVIEW-RECORD.md:48:| 2026-12-03 | Vitalii Sinkevych (architecture reviewer) | `03-DRAFT-ADR-CONTROL-PLANE.md` (gate G2) | Approved, as a provisional planning direction only | "I accept Option A: a .NET/C# control plane with
docs/evidence/pilot-001/P001-001/06-REVIEW-RECORD.md:49:| 2026-12-03 | Vitalii Sinkevych (delivery lead) | `04-DELIVERY-PLAN.md` (gate G3) | Approved, plan only | "As delivery lead, I confirm the P001-001 delivery plan is complete and appropriately bounded. I 
docs/evidence/pilot-001/P001-001/06-REVIEW-RECORD.md:50:| 2026-12-03 | Vitalii Sinkevych (delivery lead) | Security and privacy check (check H-04) | Confirmed | "As delivery lead, I confirm the P001-001 security and privacy check. The artefacts contain no secr
docs/evidence/pilot-001/P001-001/06-REVIEW-RECORD.md:52:| 2026-12-03 | Vitalii Sinkevych (delivery lead) | P001-001 work item and evidence index (gate G4) | Approved, documentation work item only | "As delivery lead, I confirm that P001-001 has its required ar
docs/evidence/pilot-001/P001-001/06-REVIEW-RECORD.md:53:| 2026-12-03 | Vitalii Sinkevych (delivery lead) | Final change set of `pilot-001/setup` (check H-06) | Reviewed. Merge decision outstanding | "As delivery lead, I reviewed the final pilot-001/setup chang
[exit code: 0]

### V-12: scale, capacity, throughput and concurrency lines (read by a human)

$ grep -rniE --exclude=07-MECHANICAL-CHECK-OUTPUT.md 'scale|capacity|throughput|concurren' docs/evidence | cut -c1-260
docs/evidence/pilot-001/INDEX.md:11:| P001-001 | R1 | Not used. The sponsor accepted this on 2026-12-03 (SD-3 in `02-SPECIFICATION.md`): this evidence-only item stays on `pilot-001/setup` with no `specs/NNN-*` directory or additional branch | `docs/evidence/pi
docs/evidence/pilot-001/P001-001/01-BRIEF.md:29:- **Scale:** unknown for now. No numeric targets are set.
docs/evidence/pilot-001/P001-001/02-SPECIFICATION.md:45:- If a statement needs a capacity or scale figure, it is recorded as unknown (SD-2). No figure is assumed.
docs/evidence/pilot-001/P001-001/02-SPECIFICATION.md:63:- **FR-014:** No artefact may state a numeric scale, capacity or performance target. Scale is recorded as unknown until the sponsor supplies it (SD-2).
docs/evidence/pilot-001/P001-001/02-SPECIFICATION.md:78:- **SD-2: scale.** Expected scale (repositories, concurrent work items, agents) is unknown for now. No numeric targets are set or assumed. Any later figure comes from the sponsor.
docs/evidence/pilot-001/P001-001/02-SPECIFICATION.md:89:- Scale remains unknown (SD-2). The ADR records evidence E-3 as the place a scale statement will be supplied.
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:19:**Sponsor decisions (2026-12-03, recorded in `02-SPECIFICATION.md` as SD-1 and SD-2).** The control plane must be deployable and operable locally. A later migration to AWS must remain feasible, 
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:67:The matrix does not name a clear winner. The main discriminators are the enforced authority boundary and the neutrality of contracts (favouring A and D), against toolchain simplicity and local o
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:113:- Any AWS service, account or hosting design, and expected scale or capacity (unknown, SD-2).
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:132:- Because scale is unknown, the direction is not validated for capacity. Suitability at any particular load is unknown.
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:148:| R-1 | Team skills do not match C# plus Python (D10) | Reduced by the reviewer's G2 statement that capability is sufficient. Not independently evidenced | High | Statement recorded (E-2). Revi
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:157:| R-10 | Scale is unknown, so a choice may fail at real load | Unknown | Unknown | Record scale as unknown. The sponsor supplies a scale statement (E-3) before any spike. The spike reports what
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:166:| E-2 | Recorded statement of team skill fit and operating capacity (D10) | Decider |
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:167:| E-3 | A scale statement from the sponsor. Today it is recorded as unknown (SD-2) and no figure is assumed. The hosting constraint is already recorded (SD-1) | Product sponsor |
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:178:- **E-3:** outstanding. Scale is recorded as unknown.
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:190:5. **Validation spike (separate authorisation).** It runs locally, in a non-production sandbox with no real credentials and no AWS access. It shows that: a gate request round-trips between a C#
docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md:194:Revisit this ADR when any of the following happens: the PILOT-001 completion review reports (2026-12-31); the identity and least-privilege model is decided; the platform-form decision changes t
docs/evidence/pilot-001/P001-001/04-DELIVERY-PLAN.md:35:| P3 | Validation spike run locally in a non-production sandbox with no real credentials and no AWS access: the scenarios in the ADR's verification approach, with Option B as a baseline | P1, P2, a code-a
docs/evidence/pilot-001/P001-001/04-DELIVERY-PLAN.md:42:- Sponsor decisions of 2026-12-03 (SD-1 to SD-3 in `02-SPECIFICATION.md`): local deployability is a constraint on every phase and a later AWS migration must stay feasible. Scale is unknown, so a scale sta
docs/evidence/pilot-001/P001-001/04-DELIVERY-PLAN.md:56:| Scale is unknown | Capacity of any option stays unvalidated | Record "unknown". Obtain the sponsor's statement before P3. Do not extrapolate from the spike. |
docs/evidence/pilot-001/P001-001/05-VERIFICATION-CHECKLIST.md:20:| V-12 | FR-014 | No numeric scale, capacity or performance target; scale is recorded as unknown | List every line mentioning scale, capacity, throughput or concurrency and read them | PASS: line
docs/evidence/pilot-001/P001-001/05-VERIFICATION-CHECKLIST.md:38:- Team skill fit and operating capacity (ADR risk R-1).
[exit code: 0]

$ grep -rnE --exclude=07-MECHANICAL-CHECK-OUTPUT.md '[0-9]+ ?(req|requests|users|repos|repositories|agents|tps|rps)' docs/evidence | cut -c1-200
[exit code: 0]

### V-13: sponsor-decision references per file

$ for f in docs/evidence/pilot-001/P001-001/01-BRIEF.md docs/evidence/pilot-001/P001-001/02-SPECIFICATION.md docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md docs/evidence/pilot-001/P001-001/04-DELIVERY-PLAN.md docs/evidence/pilot-001/P001-001/06-REVIEW-RECORD.md docs/evidence/pilot-001/INDEX.md; do echo "$(grep -c 'SD-[123]' $f) $f"; done
1 docs/evidence/pilot-001/P001-001/01-BRIEF.md
10 docs/evidence/pilot-001/P001-001/02-SPECIFICATION.md
6 docs/evidence/pilot-001/P001-001/03-DRAFT-ADR-CONTROL-PLANE.md
2 docs/evidence/pilot-001/P001-001/04-DELIVERY-PLAN.md
3 docs/evidence/pilot-001/P001-001/06-REVIEW-RECORD.md
1 docs/evidence/pilot-001/INDEX.md
[exit code: 0]
~~~~
