# P001-006 Check Output (the agent's own checks, not independent review)

> **These are the A0 agent's own checks, run by a script that is kept outside the repository. They are not independent review and they approve nothing.** The script is not committed (brief, narrowing clause 1). The raw output below is the output of one run at 2026-12-04T17:35:57Z, started after `COMPLETION-REVIEW.md` and the agent-draft cells of `06-REVIEW-RECORD.md` were written. A file cannot hold the result of scanning itself, so V-1, V-2, V-5, V-7 and V-8 were run once more after this file was written. That result is in the hand-off report and is not part of this file.

## Results

Counts are assertions that passed and failed in the run. Failed assertions in the whole run: **0**.

| Check | Assertions passed | Assertions failed |
| --- | --- | --- |
| V-1 | 4 | 0 |
| V-2 | 10 | 0 |
| V-3 | 10 | 0 |
| V-4 | 21 | 0 |
| V-5 | 2 | 0 |
| V-6 | 5 | 0 |
| V-7 | 13 | 0 |
| V-8 | 3 | 0 |

| Id | What was checked | Result and notes |
| --- | --- | --- |
| V-1 | The change set is only the INDEX row plus Markdown under `P001-006/` | Passed. The change set is `INDEX.md` (one line added, none removed) and Markdown files under `docs/evidence/pilot-001/P001-006/`. No other path |
| V-2 | Identity and secret scan of the new files and the new index row | Passed. Zero hits for email-like, at-sign, user-profile path, domain-like (listed top-level domains) and credential-like patterns. The account handle and the commit-address local part were searched for, values not printed, zero hits. The role-holder name occurs only in `06-REVIEW-RECORD.md`, each line with a role and a date (exception E1). The employer name is not searched by name. The scan shows only that the patterns are absent |
| V-3 | Every cited file and line exists and says what is claimed | Passed for every `file:line` citation in `COMPLETION-REVIEW.md`: the file exists, the line is in range and not empty, and a keyword assertion for that line passed. The cited lines are printed below for human reading. Cited commits exist and their committer times match the times in the review. The old SHAs in section 8 (S1) are not resolvable by design and are checked only as text in `EV/P001-003/RECORD.md` lines 80 to 82. A keyword shows that a line mentions a subject. It does not show that the reading in the review is right, so a human reading of the cited lines remains the real check |
| V-4 | Every number in the review recomputed from the sources | Passed. The figures recomputed include the 6 index rows, 5 concluded, 3 full-flow items, G0-to-G3 days 0, 1 and 0 (median 0), the 2026-12-31 date, 27 days to expiry, the merge gaps and their median, the revision counts 0, 2 and 3 (1 of 3, 33.3%), the evidence-cell counts (strict 2 of 5, lenient 5 of 5), and the row counts of the review's tables (8, 16, 10, 12). The effort and cost search found 40 wording hits and one number-with-unit hit, a removed review target in `EV/P001-002/checklists/requirements.md` line 39. No per-item effort or agent cost value is recorded, so the review reports it as missing. The authorisation search is a pattern search over files. It supports "not located in the files" and does not show that no authorisation was given in chat |
| V-5 | No wording that decides, adopts or approves | Passed with a manual classification. The script counts hits on approve, adopt, decide, accept, recommend, conclude, should, must, waive and authorise words. Lines that cite a record are descriptions of that record. Lines with a negation are limiting statements. The six lines of `COMPLETION-REVIEW.md` that have no citation and no automatic class were read by hand: line 3 (banner: "decides nothing"), line 37 (counts of concluded items), line 68 (the agent does not say whether any candidate is a bypass), line 234 ("concluded items", a count), line 236 (limits: no option is recommended) and line 237 (the review decides and approves nothing). None decides, adopts or approves. No first-person wording. In `06-REVIEW-RECORD.md` and `01-BRIEF.md` the approval words occur in the gate table, the quoted gate statement and the method plan, which are the approvals the user gave on 2026-12-04 and descriptions of them |
| V-6 | D1 to D12 all listed, none decided | Passed. 12 of 12 rows, all "Open", ids equal to `EV/P001-005/spec.md` lines 183 to 194. The three pilot decisions are listed with "Not held" or "Not decided" |
| V-7 | Hashes of frozen files recorded and matching | Passed. `01-BRIEF.md` equals the G0 to G3 hash. `COMPLETION-REVIEW.md` equals the hash logged in `06-REVIEW-RECORD.md`. Eleven hashes recorded in earlier records (P001-002, P001-004 and P001-005 files) match the files on disk |
| V-8 | No earlier file changed | Passed. `git diff` against `main` outside `INDEX.md` and `P001-006/` is empty. `INDEX.md` without the P001-006 row is identical to `main` |

## Limits of these checks

- The agent wrote the checks and ran them. A different reader could pick different assertions.
- Pattern scans show absence of the searched patterns only.
- V-3 keyword assertions are chosen by the agent. A keyword match does not prove the claim in the review.
- The hash of this file and of `06-REVIEW-RECORD.md` cannot be inside them. They are given in the hand-off report.

## Raw output of the run

~~~~text
Branch: pilot-001/p001-006-completion-review | HEAD: 0bccd2b0f24738c2a5545cf6af09e9a6b212be50
Run (UTC): 2026-12-04T17:35:57Z
New files: ['docs/evidence/pilot-001/P001-006/01-BRIEF.md', 'docs/evidence/pilot-001/P001-006/06-REVIEW-RECORD.md', 'docs/evidence/pilot-001/P001-006/07-CHECK-OUTPUT.md', 'docs/evidence/pilot-001/P001-006/COMPLETION-REVIEW.md']

=== V-1 / V-8 change set vs main ===
  status:  M docs/evidence/pilot-001/INDEX.md
  status: ?? docs/evidence/pilot-001/P001-006/01-BRIEF.md
  status: ?? docs/evidence/pilot-001/P001-006/06-REVIEW-RECORD.md
  status: ?? docs/evidence/pilot-001/P001-006/07-CHECK-OUTPUT.md
  status: ?? docs/evidence/pilot-001/P001-006/COMPLETION-REVIEW.md
  diff main: M	docs/evidence/pilot-001/INDEX.md
PASS V-1: change set = 5 paths; outside allowed set: []
PASS V-1: every changed path is Markdown
PASS V-1: tracked diff vs main touches only INDEX.md
PASS V-1: INDEX.md diff: 1 line(s) added, 0 removed; added line starts with a P001-006 row
PASS V-8: INDEX.md without the P001-006 row is identical to main (all other rows and text unchanged)
PASS V-8: git diff vs main outside INDEX.md and P001-006/ is empty
PASS V-8: untracked files listed in V-1 status above

=== V-2 identity and secret scan (new files + INDEX added row) ===
PASS V-2: email-like: 0 hit(s) []
PASS V-2: at-sign: 0 hit(s) []
PASS V-2: user-profile path: 0 hit(s) []
PASS V-2: domain-like (com|net|org|io|dev|co|uk|app|cloud|ai|gov|edu|info|biz|us|eu|de|fr|nl): 0 hit(s) []
PASS V-2: credential-like: 0 hit(s) []
PASS V-2: account handle (read from local git log; value not printed): searched=yes; 0 hit(s)
PASS V-2: commit-address local part (value not printed): searched=yes; 0 hit(s)
PASS V-2: long hex strings: 19; lengths [40, 64]; 64 = SHA-256 hashes of repository files, 40 = git commit ids that exist in this repository (checked with git cat-file); unclassified: []
  role-holder name in docs/evidence/pilot-001/P001-006/06-REVIEW-RECORD.md: 8 line(s), all with role+date: True
PASS V-2: role-holder name occurs on 8 line(s); each has a role and a date: True
PASS V-2: name appears only in: ['docs/evidence/pilot-001/P001-006/06-REVIEW-RECORD.md']
  not searched by name: the employer name (not stored by the checks); only the domain-like search above covers it

=== V-3 citations ===
PASS V-3: 166 distinct file:line citations; missing file or empty/out-of-range line: []
PASS V-3: citations with no keyword assertion: []
PASS V-3: keyword assertion failed: []
  (keyword assertions passed for 166 of 166 citations)
PASS V-3: git:0bccd2b exists=True committer time UTC=2026-12-04T16:54:04Z expected=2026-12-04T16:54:04Z
PASS V-3: git:32f16d6 exists=True committer time UTC=2026-12-04T15:00:38Z expected=2026-12-04T15:00:38Z
PASS V-3: git:53cb4ba exists=True committer time UTC=2026-12-03T17:08:29Z expected=2026-12-03T17:08:29Z
PASS V-3: git:8704368 exists=True committer time UTC=2026-12-04T14:44:55Z expected=2026-12-04T14:44:55Z
PASS V-3: git:990a12e exists=True committer time UTC=2026-12-03T17:03:12Z expected=2026-12-03T17:03:12Z
PASS V-3: git:bc76c0e exists=True committer time UTC=2026-12-04T14:02:41Z expected=2026-12-04T14:02:41Z
PASS V-3: git:eda94d5 exists=True committer time UTC=2026-12-03T17:11:27Z expected=2026-12-03T17:11:27Z
  cited line text (first 100 chars), for human reading:
    .specify/memory/constitution.md:26 :: An approved exception is a specific, bounded waiver to a named baseline control, not a general prece
    .specify/memory/constitution.md:28 :: Amendments require a documented proposal, impact assessment and approval by the ASEP project owner. 
    ADR/ADR-005-risk-classification-and-gates.md:19-20 :: | R2 | Production impact, or customer, operational, financial, legal or security impact with an appr
    ADR/ADR-005-risk-classification-and-gates.md:20 :: | R3 | Irreversible, production-wide, sensitive-data, regulated, safety-critical or high-security im
    DOCS/DECISION_BACKLOG.md:9 :: | In assignment | 1 | Select pilot team | Project owner | Pilot start; workflow and measures are in 
    DOCS/DECISION_BACKLOG.md:10 :: | Open | 1 | Define identity, authorisation and least-privilege credential model | Security owner | 
    DOCS/DECISION_BACKLOG.md:11 :: | Interim rule in place | 1 | Define evidence retention, classification and secret-redaction policy 
    DOCS/PROJECT_STATUS.md:14 :: 1. Assign a team for PILOT-001 and complete its start record in the ASEP repository.
    ENG/PILOT-001-brief-to-approved-plan.md:1-62 :: # PILOT-001: Brief to Approved Delivery Plan
    ENG/PILOT-001-brief-to-approved-plan.md:3 :: **Status:** Ready for team assignment
    ENG/PILOT-001-brief-to-approved-plan.md:4-5 :: **Autonomy level:** A0 — Assist only
    ENG/PILOT-001-brief-to-approved-plan.md:6 :: **Pilot duration:** Maximum four weeks; aim for ten representative work items
    ENG/PILOT-001-brief-to-approved-plan.md:22 :: - Code generation, code modification, deployment or production access.
    ENG/PILOT-001-brief-to-approved-plan.md:22-23 :: - Code generation, code modification, deployment or production access.
    ENG/PILOT-001-brief-to-approved-plan.md:23 :: - Sensitive data and work classified above R1.
    ENG/PILOT-001-brief-to-approved-plan.md:30 :: The pilot may contain only R0/R1 material and must not place secrets, personal data or production cr
    ENG/PILOT-001-brief-to-approved-plan.md:45 :: The delivery lead accepts the plan only when the specification, tasks, dependencies, risks, verifica
    ENG/PILOT-001-brief-to-approved-plan.md:49-56 :: | Measure | Target |
    ENG/PILOT-001-brief-to-approved-plan.md:51 :: | Completed work items | Up to 10 representative briefs completed within four weeks; report the actu
    ENG/PILOT-001-brief-to-approved-plan.md:52 :: | Governance bypasses | 0; detect through the evidence-index check and final review against the phas
    ENG/PILOT-001-brief-to-approved-plan.md:53 :: | Plans accepted with at most one review revision | At least 70% |
    ENG/PILOT-001-brief-to-approved-plan.md:55 :: | Median brief-to-approved-plan time | Recorded for baseline comparison, not pre-optimised |
    ENG/PILOT-001-brief-to-approved-plan.md:60-62 :: ## Completion review
    ENG/PILOT-001-brief-to-approved-plan.md:62 :: The project owner reviews the metrics, qualitative feedback, exceptions and failure modes. Expansion
    ENG/ROLE_CATALOGUE.md:16 :: Named people holding these roles are recorded in the applicable pilot start record, ADR or exception
    ENG/ROLE_CATALOGUE.md:23 :: | Security reviewer | Human | Security, privacy and sensitive-data controls for R2/R3 work | Waive b
    ENG/ROLE_CATALOGUE.md:35 :: - The delivery lead may request, but not approve, a baseline exception. The project owner approves i
    ENG/ROLE_CATALOGUE.md:36 :: - For PILOT-001 only, product sponsor and delivery lead may be the same person as an accepted, docum
    ENG/ROLE_CATALOGUE.md:36-37 :: - For PILOT-001 only, product sponsor and delivery lead may be the same person as an accepted, docum
    ENG/ROLE_CATALOGUE.md:37 :: - Conflicting roles or inadequate separation of duties outside that pilot rule require a documented 
    ENG/ROLE_CATALOGUE.md:38 :: - Every work item includes a proportionate security and privacy consideration. R0/R1 use the deliver
    EV/INDEX.md:9 :: | Work item | Risk | Spec Kit path | Evidence path | Tool / provider / model | Classification and ap
    EV/INDEX.md:11 :: | P001-001 | R1 | Not used. The sponsor accepted this on 2026-12-03 (SD-3 in `02-SPECIFICATION.md`):
    EV/INDEX.md:11-15 :: | P001-001 | R1 | Not used. The sponsor accepted this on 2026-12-03 (SD-3 in `02-SPECIFICATION.md`):
    EV/INDEX.md:11-16 :: | P001-001 | R1 | Not used. The sponsor accepted this on 2026-12-03 (SD-3 in `02-SPECIFICATION.md`):
    EV/INDEX.md:12 :: | P001-002 | R1 | `docs/evidence/pilot-001/P001-002/` is the Spec Kit feature directory (`SPECIFY_FE
    EV/INDEX.md:12-15 :: | P001-002 | R1 | `docs/evidence/pilot-001/P001-002/` is the Spec Kit feature directory (`SPECIFY_FE
    EV/INDEX.md:13 :: | P001-003 | R1 | Not used. Short record only, no `specs/NNN-*` directory and no Spec Kit command ru
    EV/INDEX.md:14 :: | P001-004 | R1 | Not used. Short record and request text only, no `specs/NNN-*` directory and no Sp
    EV/INDEX.md:15 :: | P001-005 | R1 | `docs/evidence/pilot-001/P001-005/` is the Spec Kit feature directory (`SPECIFY_FE
    EV/INDEX.md:16 :: | P001-006 | R1 | Not used. Short record only, no `specs/NNN-*` directory and no Spec Kit command ru
    EV/INDEX.md:20 :: At final review, the delivery lead confirms that every listed item has an initial classification, re
    EV/P001-001/04-DELIVERY-PLAN.md:7 :: This plan has two parts. Part 1 completes the work item. Part 2 is the proposed path for validating 
    EV/P001-001/05-VERIFICATION-CHECKLIST.md:9 :: | V-01 | FR-009, SC-003 | Diff against `main` touches only `docs/evidence/pilot-001/` | `git status 
    EV/P001-001/06-REVIEW-RECORD.md:9-12 :: | G0 | Frame: brief and R1 classification | Product sponsor, delivery lead | Approved | [role-holder name] Sink
    EV/P001-001/06-REVIEW-RECORD.md:9-13 :: | G0 | Frame: brief and R1 classification | Product sponsor, delivery lead | Approved | [role-holder name] Sink
    EV/P001-001/06-REVIEW-RECORD.md:11 :: | G2 | Design: draft ADR reviewed | Architecture reviewer | Approved, as a provisional planning dire
    EV/P001-001/06-REVIEW-RECORD.md:13 :: | G4 | Final: item accepted, evidence index complete | Delivery lead | Approved, documentation work 
    EV/P001-001/06-REVIEW-RECORD.md:53 :: | 2026-12-03 | [role-holder name] (delivery lead) | Final change set of `pilot-001/setup` (check H-06
    EV/P001-001/07-MECHANICAL-CHECK-OUTPUT.md:8 :: - **Earlier runs.** Fifteen earlier runs on 2026-12-03 passed against earlier versions of the artefa
    EV/P001-001/07-MECHANICAL-CHECK-OUTPUT.md:14 :: - **V-01 note.** The files are now tracked on `pilot-001/setup` after commit `6bb4704`. `git diff --
    EV/P001-001/07-MECHANICAL-CHECK-OUTPUT.md:15 :: - **Commit and this correction.** The previous run (16:54 UTC) was made before commit `6bb4704`, whi
    EV/P001-002/06-REVIEW-RECORD.md:9-12 :: | G0 | Frame: brief and R1 classification | Product sponsor, delivery lead | Approved | [role-holder name] Sink
    EV/P001-002/06-REVIEW-RECORD.md:9-13 :: | G0 | Frame: brief and R1 classification | Product sponsor, delivery lead | Approved | [role-holder name] Sink
    EV/P001-002/06-REVIEW-RECORD.md:38 :: | 2026-12-04 | [role-holder name] (delivery lead) | `01-BRIEF.md` reclassification trigger "real secr
    EV/P001-002/06-REVIEW-RECORD.md:41 :: | 2026-12-04 | [role-holder name] (security owner) | Role-holder names in this public repository (dec
    EV/P001-002/06-REVIEW-RECORD.md:42 :: | 2026-12-04 | [role-holder name] (delivery lead) | `plan.md` and `tasks.md` (gate G3) | Approved | "
    EV/P001-002/06-REVIEW-RECORD.md:43 :: | 2026-12-04 | [role-holder name] (security owner) | `proposal.md` (task T018), SHA-256 before revisi
    EV/P001-002/06-REVIEW-RECORD.md:44 :: | 2026-12-04 | [role-holder name] (delivery lead) | Security and privacy check (task T020) | Confirme
    EV/P001-002/06-REVIEW-RECORD.md:45 :: | 2026-12-04 | [role-holder name] (delivery lead) | Final change set (task T021) | Accepted as eviden
    EV/P001-002/06-REVIEW-RECORD.md:46 :: | 2026-12-04 | [role-holder name] (delivery lead) | Work item P001-002 (gate G4), accepted `proposal.
    EV/P001-002/06-REVIEW-RECORD.md:47 :: | 2026-12-04 | [role-holder name] (delivery lead) | Work item P001-002 (gate G4): provenance of the G
    EV/P001-002/09-DECISION-NOTE.md:3 :: > **Draft for the delivery lead and security owner. It decides nothing.** It approves no gate or exc
    EV/P001-002/09-DECISION-NOTE.md:5 :: **Status update, 2026-12-04 (after this note was written).** The delivery lead recorded the section 
    EV/P001-002/plan.md:7 :: **Status**: Draft plan (A0). Not reviewed. G2 is waived (delivery lead, 2026-12-04). G3 is not passe
    EV/P001-002/plan.md:143 :: | Plan | This plan, then `tasks.md` (generated by `/speckit-tasks`, draft) | **G3 is pending.** The 
    EV/P001-002/proposal.md:288 :: Each decision names the options, the consequence of deferring, what it blocks and its dependencies. 
    EV/P001-002/proposal.md:292 :: | D1 | Retention trigger and period | Keep the interim rule for a stated time; R-A; R-B; R-C (sectio
    EV/P001-002/proposal.md:292-303 :: | D1 | Retention trigger and period | Keep the interim rule for a stated time; R-A; R-B; R-C (sectio
    EV/P001-002/proposal.md:293 :: | D2 | Meaning of "read-only/archive form" and where evidence lives | Working repository only; read-
    EV/P001-002/proposal.md:294 :: | D3 | End-of-retention handling, and what record is needed to depart from "not deleted by default" 
    EV/P001-002/proposal.md:295 :: | D4 | Classification scheme | C-A; C-B; C-C; none (current) (section 3) | Evidence is judged only a
    EV/P001-002/proposal.md:296 :: | D5 | Who assigns labels, and when | Author then delivery lead; security owner for restricted; at c
    EV/P001-002/proposal.md:297 :: | D6 | Are the names and roles of people who hold ASEP roles personal data for ASEP, and how are the
    EV/P001-002/proposal.md:298 :: | D7 | Access model for evidence documents | Current position; A-A; A-B; A-C (section 4) | Nothing s
    EV/P001-002/proposal.md:299 :: | D8 | Where restricted evidence may live, including repository visibility | Public repository only;
    EV/P001-002/proposal.md:300 :: | D9 | Which secret-remediation options are permitted, under what conditions, and who decides each c
    EV/P001-002/proposal.md:301 :: | D10 | Action on the existing exposure | Leave as it is; change visibility; correct current files; 
    EV/P001-002/proposal.md:302 :: | D11 | Timing: which decisions come before expansion beyond PILOT-001 and in what order | Follow se
    EV/P001-002/proposal.md:303 :: | D12 | Independence of the security-owner decision and of approvals | Continue the combined-roles a
    EV/P001-002/proposal.md:417 :: | AS-1 | Cost, effort and time of the options are not estimated. No data exists in the sources |
    EV/P001-002/tasks.md:5 :: **Status**: Draft task list (A0). Not reviewed. G3 is not passed. Nothing here approves a gate. Revi
    EV/P001-003/RECORD.md:10 :: - **Tool / provider / model.** Claude Code (Claude desktop app) / Anthropic / `claude-sonnet-5-5`. A
    EV/P001-003/RECORD.md:12 :: - **Identifier.** The id P001-003 was earlier used in conversation for a planned ASEP v1 specificati
    EV/P001-003/RECORD.md:18 :: 1. Wording presented to the user by the advisory session: "Do you classify this as R0 or R1 and run 
    EV/P001-003/RECORD.md:18-19 :: 1. Wording presented to the user by the advisory session: "Do you classify this as R0 or R1 and run 
    EV/P001-003/RECORD.md:19 :: 2. Correction presented by the advisory session: this item records an irreversible rewrite and corre
    EV/P001-003/RECORD.md:21 :: The item is therefore R1. The second reply supersedes the first ("R0 with a short record"). The rewr
    EV/P001-003/RECORD.md:33 :: P001-002 was merged into `main` on 2026-12-04 as `bc76c0e` (PR 3). `INDEX.md` still describes the P0
    EV/P001-003/RECORD.md:35-57 :: ## 3. History rewrite record
    EV/P001-003/RECORD.md:41 :: - **What was not changed.** File trees, commit messages, dates and names (8 of 8 trees identical). R
    EV/P001-003/RECORD.md:42 :: - **Who decided.** The user, in chat, as delivery lead, project owner and security owner. One person
    EV/P001-003/RECORD.md:43 :: - **How it was verified.** A map file pairs each old and new commit and records four comparison resu
    EV/P001-003/RECORD.md:47 :: - Pull-request refs still reach old commits. `git ls-remote origin` on 2026-12-04 shows `refs/pull/1
    EV/P001-003/RECORD.md:48 :: - Clones, forks and caches made while the repository was public cannot be counted. At the last recor
    EV/P001-003/RECORD.md:53 :: Wording presented by the advisory session (not typed by the user): "As delivery lead, I classify the
    EV/P001-003/RECORD.md:80-82 :: | `docs/evidence/pilot-001/INDEX.md` | 11 | `6bb4704` | `2a6a482` |
    EV/P001-003/RECORD.md:86 :: No tracked file on `main` cites the other five old SHAs (`50be8e8`, `4c9eeef`, `aaea7ac`, `628d042`,
    EV/P001-003/RECORD.md:92 :: Adoption line (delivery lead, 2026-12-04, the user's reply in chat, verbatim): "Adopted: the standar
    EV/P001-003/RECORD.md:94 :: Standard clarification, applied to each row: "The artefacts name the delivery lead and approvers, as
    EV/P001-003/RECORD.md:96 :: Found by searching tracked files on `main` for "personal data" and related terms. Line numbers are a
    EV/P001-003/RECORD.md:100-114 :: | 1 | `docs/evidence/pilot-001/P001-001/06-REVIEW-RECORD.md` | 23 | Data row: "No personal data, sec
    EV/P001-004/EXCEPTION-REQUEST.md:15-19 :: The statements that pilot evidence contains no personal data, and that none is sent to the model pro
    EV/P001-004/EXCEPTION-REQUEST.md:25 :: The combined-roles rule in `docs/engineering/ROLE_CATALOGUE.md` line 36: "For PILOT-001 only, produc
    EV/P001-004/EXCEPTION-REQUEST.md:36 :: This includes the same person requesting an exception (delivery lead), approving it (ASEP project ow
    EV/P001-004/EXCEPTION-REQUEST.md:38 :: E2 covers PILOT-001 R0/R1 work and autonomy A0 only. It does not extend to R2/R3 work, to production
    EV/P001-004/EXCEPTION-REQUEST.md:46-48 :: | Role-holder full names, the role and the date, in evidence documents under `docs/evidence/pilot-00
    EV/P001-004/EXCEPTION-REQUEST.md:52 :: Existing files, existing history and repository visibility are not covered by this request and are n
    EV/P001-004/EXCEPTION-REQUEST.md:58-60 :: | The six roles listed in section 1 held by one person | R2/R3 work |
    EV/P001-004/EXCEPTION-REQUEST.md:90 :: 2026-12-31, the PILOT-001 completion review target (START-RECORD.md line 29). The exception owner ma
    EV/P001-004/EXCEPTION-REQUEST.md:92-105 :: ## 6. Compensating controls
    EV/P001-004/EXCEPTION-REQUEST.md:99 :: 6. **Public repository, as recorded.** The security owner's T018 entry records a plan to keep the re
    EV/P001-004/EXCEPTION-REQUEST.md:101 :: 8. **Drafted wording labelled.** Wording drafted by the advisory session or by an agent is labelled 
    EV/P001-004/EXCEPTION-REQUEST.md:103 :: 10. **Independent reviewer not waived.** The rule that a different qualified reviewer approves the f
    EV/P001-004/EXCEPTION-REQUEST.md:109 :: The delivery lead who requests, the ASEP project owner who approves and the security owner who co-ap
    EV/P001-004/EXCEPTION-REQUEST.md:114 :: - It does not adopt the P001-002 proposal and decides none of D1 to D12. The T018 entry says that wh
    EV/P001-004/RECORD.md:3 :: > **Status: exception approved on 2026-12-04 for E1 and E2, expires 2026-12-31. Not independent. Thi
    EV/P001-004/RECORD.md:10 :: - **Tool / provider / model.** Claude Code (Claude desktop app) / Anthropic / `claude-sonnet-5-5`. A
    EV/P001-004/RECORD.md:44 :: An earlier Phase C message of 2026-12-04 held an unfilled placeholder where the reply belongs. The a
    EV/P001-004/RECORD.md:50-64 :: | 2026-12-04 | Delivery lead (classification), S1 | "As delivery lead, I classify work item P001-004
    EV/P001-004/RECORD.md:51 :: | 2026-12-04 | Delivery lead (answers to the section 3 questions), S8 | "(1) E1 and E2 stay separate
    EV/P001-004/RECORD.md:55 :: Each entry below is bound to `docs/evidence/pilot-001/P001-004/EXCEPTION-REQUEST.md` with SHA-256 `5
    EV/P001-004/RECORD.md:59 :: | 2026-12-04 | Delivery lead (request, E1), S2 | "As delivery lead, I request control E1 of the exce
    EV/P001-004/RECORD.md:60 :: | 2026-12-04 | Delivery lead (request, E2), S3 | "As delivery lead, I request control E2 of the exce
    EV/P001-004/RECORD.md:61 :: | 2026-12-04 | ASEP project owner (approval, E1), S4 | "As ASEP project owner, I approve control E1 
    EV/P001-004/RECORD.md:62 :: | 2026-12-04 | ASEP project owner (approval, E2), S5 | "As ASEP project owner, I approve control E2 
    EV/P001-004/RECORD.md:63 :: | 2026-12-04 | Security owner (co-approval, E1), S6 | "As security owner, I co-approve control E1 of
    EV/P001-004/RECORD.md:64 :: | 2026-12-04 | Security owner (co-approval, E2), S7 | "As security owner, I co-approve control E2 of
    EV/P001-004/RECORD.md:66 :: Outcome. E1 and E2 each have a request, a project owner approval and a security owner co-approval. T
    EV/P001-005/01-BRIEF.md:106 :: | Observed at Phase 0 | The file was absent in this checkout on 2026-12-04, before any Spec Kit comm
    EV/P001-005/06-REVIEW-RECORD.md:9-12 :: | G0 | Frame: brief and R1 classification | Product sponsor (brief), delivery lead (classification) 
    EV/P001-005/06-REVIEW-RECORD.md:9-13 :: | G0 | Frame: brief and R1 classification | Product sponsor (brief), delivery lead (classification) 
    EV/P001-005/06-REVIEW-RECORD.md:36 :: > Q1: A, with FR-001's first sentence limited to R1 work items, and for R0 only the recorded request
    EV/P001-005/06-REVIEW-RECORD.md:60 :: The analysis found no constitution conflict, no wording that presents a draft as approved or binding
    EV/P001-005/06-REVIEW-RECORD.md:82 :: - Made before this record, in the first Phase E command, read-only: `git ls-remote --heads origin` (
    EV/P001-005/06-REVIEW-RECORD.md:92 :: | 2026-12-04 | The user, as product sponsor | `01-BRIEF.md` brief text (brief adoption; not a gate) 
    EV/P001-005/06-REVIEW-RECORD.md:93 :: | 2026-12-04 | [role-holder name] (product sponsor) | `01-BRIEF.md` SHA-256 `78d0d1783590949906bb4b7f
    EV/P001-005/06-REVIEW-RECORD.md:101-103 :: | 2026-12-04 | A0 agent (revision; not an approval) | `plan.md` and `tasks.md`, fixes for analyze fi
    EV/P001-005/06-REVIEW-RECORD.md:105 :: | 2026-12-04 | [role-holder name] (product sponsor) | `spec.md` after G1: proposed change P-1 (FR-005
    EV/P001-005/06-REVIEW-RECORD.md:106 :: | 2026-12-04 | [role-holder name] (delivery lead) | `plan.md` SHA-256 `5cf3babf66512fad5e0c5a5ea8a0c4
    EV/P001-005/06-REVIEW-RECORD.md:110 :: | 2026-12-04 | [role-holder name] (delivery lead) | The P001-005 work item (gate G4): `spec.md` `0bf1
    EV/P001-005/06-REVIEW-RECORD.md:111 :: | 2026-12-04 | [role-holder name] (delivery lead) | Phase E: one commit, a push without force, and a 
    EV/P001-005/spec.md:114 :: - **FR-018**: The slice MUST record each exception an approval relies on, with its scope and expiry 
    EV/P001-005/spec.md:183 :: | D1 Retention trigger and period | Evidence is kept under the interim rule (FR-019) | A retention r
    EV/P001-005/spec.md:183-194 :: | D1 Retention trigger and period | Evidence is kept under the interim rule (FR-019) | A retention r
    EV/P001-005/spec.md:184 :: | D2 Meaning of "read-only/archive form" and where evidence lives | The entry's storage is not chose
    EV/P001-005/spec.md:185 :: | D3 End-of-retention handling | No disposal step in the slice | Any removal of evidence from the fl
    EV/P001-005/spec.md:186 :: | D4 Classification scheme | The slice carries the R0 to R3 class only, not an evidence label | Labe
    EV/P001-005/spec.md:187 :: | D5 Who assigns labels | Same as D4 | Same as D4 | Not addressed |
    EV/P001-005/spec.md:188 :: | D6 Are role-holder names personal data, and how handled | FR-004 and FR-007 record named people, r
    EV/P001-005/spec.md:189 :: | D7 Access model for evidence documents | The slice names who may approve, not who may read or writ
    EV/P001-005/spec.md:190 :: | D8 Where restricted evidence may live, including visibility | Restricted evidence is outside the s
    EV/P001-005/spec.md:191 :: | D9 Permitted secret-remediation options | A found secret stops the work item (edge case) | Any rem
    EV/P001-005/spec.md:192 :: | D10 Action on the existing exposure | Not touched | Closing the open issue | Not addressed |
    EV/P001-005/spec.md:193 :: | D11 Timing of decisions before expansion | Not addressed | Expansion beyond PILOT-001 | Not addres
    EV/P001-005/spec.md:194 :: | D12 Independence of approvals | FR-004 records combined roles and no independence | Use of the sli
    EV/START-RECORD.md:5 :: > **Status: complete as of 2026-12-03.** The A0 agent drafted this record from repository and tool f
    EV/START-RECORD.md:10 :: | Start date | 2026-12-03 |
    EV/START-RECORD.md:11-16 :: | ASEP project owner | [role-holder name] |
    EV/START-RECORD.md:29 :: | Pilot completion review | [role-holder name] (ASEP project owner) | 2026-12-31 |
    EV/START-RECORD.md:29-31 :: | Pilot completion review | [role-holder name] (ASEP project owner) | 2026-12-31 |
    EV/START-RECORD.md:30 :: | Evidence retention, classification and disposition policy | Security owner | Before expansion beyo
    EV/START-RECORD.md:31 :: | Identity and least-privilege model | Security owner | Before any work beyond A0 |
    EV/START-RECORD.md:35 :: - **Combined roles.** One person holds every human role, including product sponsor and delivery lead
    EV/START-RECORD.md:36 :: - **Data sent to the provider.** No secrets, personal data, production credentials or other sensitiv
    EV/START-RECORD.md:41 :: The delivery lead confirms that pilot evidence will contain no secrets, personal data or production 

=== V-4 numbers recomputed from the sources ===
PASS V-4: INDEX rows = 6 (expected 6): ['P001-001', 'P001-002', 'P001-003', 'P001-004', 'P001-005', 'P001-006']
PASS V-4: concluded items = 5 (expected 5): ['P001-001', 'P001-002', 'P001-003', 'P001-004', 'P001-005']; in progress = ['P001-006']
PASS V-4: items with brief+spec+plan+review record = 3: ['P001-001', 'P001-002', 'P001-005']
PASS V-4: concluded items whose INDEX row says 'No gate approvals recorded' = ['P001-003', 'P001-004']; items outside the full flow = ['P001-003', 'P001-004']
PASS V-4: short-record concluded items = P001-003, P001-004 (2)
  P001-001: G0=2026-12-03 G3=2026-12-03 G4=2026-12-03 -> 0 day(s)
  P001-002: G0=2026-12-03 G3=2026-12-04 G4=2026-12-04 -> 1 day(s)
  P001-005: G0=2026-12-04 G3=2026-12-04 G4=2026-12-04 -> 0 day(s)
PASS V-4: G0-to-G3 days {'P001-001': 0, 'P001-002': 1, 'P001-005': 0}; median = 0 (expected 0)
PASS V-4: start 2026-12-03 + 28 days = 2026-12-31 (expected 2026-12-31)
PASS V-4: 2026-12-04 to 2026-12-31 = 27 days (expected 27)
  merge gaps (proxy): ['20h51m14s', '0h42m14s', '0h15m43s', '1h53m26s']
PASS V-4: gaps = ['20h51m14s', '0h42m14s', '0h15m43s', '1h53m26s']
PASS V-4: median of gaps = 1h17m50s (review text says 1h17m)
PASS V-4: P001-002 plan.md:7 revised-count = 2, tasks.md:5 revised-count = 2 (expected 2 and 2; recorded revisions = 2)
  P001-005 plan/tasks revision rows before the G3 row (line numbers): [101, 102, 103] | G3 row line: 106
PASS V-4: P001-005 recorded plan/tasks revisions before G3 = 3 at lines [101, 102, 103] (expected 3)
  P001-001 04-DELIVERY-PLAN.md 'revis' hits: [(17, '| T-05 | Architecture reviewer reviews the draft ADR and re-rates the matrix (E-1) | Architecture reviewer | T-04 | R1 | Disposition and revised ratings recorded | **G2** |')] | 06 record lines with plan+revis: []
PASS V-4: P001-001 plan 'revis' hits are all about matrix ratings (not plan revisions): recorded plan revisions = 0
PASS V-4: plans with <=1 recorded revision = 1 of 3 = 33.3% (expected 1 of 3, 33.3%)
  P001-001: {'classification': True, 'path': True, 'disposition': True, 'provenance': True, 'version': True, 'artefacts': True}
  P001-002: {'classification': True, 'path': True, 'disposition': True, 'provenance': True, 'version': False, 'artefacts': True}
  P001-003: {'classification': True, 'path': True, 'disposition': True, 'provenance': True, 'version': False, 'artefacts': False}
  P001-004: {'classification': True, 'path': True, 'disposition': True, 'provenance': True, 'version': False, 'artefacts': False}
  P001-005: {'classification': True, 'path': True, 'disposition': True, 'provenance': True, 'version': True, 'artefacts': True}
PASS V-4: cells present: classification 5/5, path 5/5, disposition 5/5, artefacts 3/5, version 2/5, provenance(tool+provider+model) 5/5
PASS V-4: strict = 2/5 (40%) ['P001-001', 'P001-005']; lenient = 5/5 (100%)
  effort/cost search over 29 files under EV (excluding P001-006): 40 hit(s). Hits (file:line, term, context):
     ('P001-001/03-DRAFT-ADR-CONTROL-PLANE.md', 69, 'cost', 'umber of runtimes is unchanged, and the cost is accepted.')
     ('P001-001/03-DRAFT-ADR-CONTROL-PLANE.md', 73, 'Costs', 'or added, including in other languages. Costs: two toolchains to build, scan and release; code ')
     ('P001-001/03-DRAFT-ADR-CONTROL-PLANE.md', 75, 'Costs', 'spike and the closest to agent tooling. Costs: nothing structurally prevents workers from reach')
     ('P001-001/03-DRAFT-ADR-CONTROL-PLANE.md', 77, 'Costs', 'uture interface; JSON Schema is native. Costs: similar boundary questions to A, with its own ru')
     ('P001-001/03-DRAFT-ADR-CONTROL-PLANE.md', 79, 'Costs', 'irst RPC and small deployable services. Costs: two runtimes as in A; less expressive modelling ')
     ('P001-001/03-DRAFT-ADR-CONTROL-PLANE.md', 81, 'Costs', 'ffloads durability, retries and timers. Costs: the gate, approver-identity and evidence semanti')
     ('P001-001/03-DRAFT-ADR-CONTROL-PLANE.md', 83, 'Costs', 'ance and avoids a premature commitment. Costs: delays contract thinking and gives the next phas')
     ('P001-001/03-DRAFT-ADR-CONTROL-PLANE.md', 87, 'cost', " makes Option A's two runtimes the main cost to examine: a developer or operator must be able ")
     ('P001-001/03-DRAFT-ADR-CONTROL-PLANE.md', 118, 'cost', 'pology, release governance, budgets and cost enforcement.')
     ('P001-001/03-DRAFT-ADR-CONTROL-PLANE.md', 130, 'effort', 'act-first approach adds up-front design effort before any visible feature.')
     ('P001-001/03-DRAFT-ADR-CONTROL-PLANE.md', 133, 'costs', ' identity behind replaceable interfaces costs some design effort now to keep an AWS migration f')
     ('P001-001/03-DRAFT-ADR-CONTROL-PLANE.md', 133, 'effort', 'eplaceable interfaces costs some design effort now to keep an AWS migration feasible later.')
     ('P001-001/03-DRAFT-ADR-CONTROL-PLANE.md', 134, 'cost', 't version management becomes a standing cost.')
     ('P001-001/03-DRAFT-ADR-CONTROL-PLANE.md', 142, 'cost', 'evidence-retention decisions first. The cost of changing direction is lowest before the first ')
     ('P001-001/03-DRAFT-ADR-CONTROL-PLANE.md', 150, 'cost', ' R-3 | Two toolchains inflate operating cost | Medium | Medium | Keep adapters thin. Compare a')
     ('P001-001/03-DRAFT-ADR-CONTROL-PLANE.md', 190, 'effort', 'provider and model. It also records the effort to install and run both runtimes locally (D11). T')
     ('P001-001/03-DRAFT-ADR-CONTROL-PLANE.md', 194, 'cost', ' AWS; spike evidence shows the polyglot cost outweighs the boundary benefit; or the delivery t')
     ('P001-001/04-DELIVERY-PLAN.md', 46, 'cost', 'ross-repository governance, budgets and cost enforcement.')
     ('P001-001/07-MECHANICAL-CHECK-OUTPUT.md', 172, '$2', ' awk -F\'|\' \'/^\\| P[0-6] /{print "phase" $2 "| authorised by P001-001?" $6}\' docs/evidence/pi')
     ('P001-001/07-MECHANICAL-CHECK-OUTPUT.md', 172, '$6', ' "phase" $2 "| authorised by P001-001?" $6}\' docs/evidence/pilot-001/P001-001/04-DELIVERY-PL')
     ('P001-001/07-MECHANICAL-CHECK-OUTPUT.md', 227, 'cost', " makes Option A's two runtimes the main cost to examine: a developer or operator must be able ")
     ('P001-001/07-MECHANICAL-CHECK-OUTPUT.md', 233, 'costs', ' identity behind replaceable interfaces costs some design effort now to keep an AWS migration f')
     ('P001-001/07-MECHANICAL-CHECK-OUTPUT.md', 233, 'effort', 'eplaceable interfaces costs some design effort now to keep an AWS migration feasible later.')
     ('P001-001/07-MECHANICAL-CHECK-OUTPUT.md', 235, 'cost', 'evidence-retention decisions first. The cost of changing directi')
     ('P001-002/07-CHECK-OUTPUT.md', 165, 'cost', 'd is harmful to leave readable, and the cost is accepted [J] |')
     ('P001-002/07-CHECK-OUTPUT.md', 192, 'cost', 'd is harmful to leave readable, and the cost is accepted [J] | Changes t')
     ('P001-002/09-DECISION-NOTE.md', 51, 'cost', 'ublic and change nothing | Nothing | No cost and no disruption. Leaves the exposure and gives ')
     ('P001-002/09-DECISION-NOTE.md', 96, 'costs', 'afting starts only after G3. So a pause costs nothing now. Keeping the item stopped until the d')
     ('P001-002/proposal.md', 59, 'Costs', '| Option | Fits | Costs and risks |')
     ('P001-002/proposal.md', 64, 'Cost', 'their own access control (topic 4) [J]. Cost and effort are unestimated [AS-1] |')
     ('P001-002/proposal.md', 64, 'effort', ' access control (topic 4) [J]. Cost and effort are unestimated [AS-1] |')
     ('P001-002/proposal.md', 110, 'Costs', '| Option | Fits | Costs and risks |')
     ('P001-002/proposal.md', 172, 'Costs', '| Option | Fits | Costs and risks |')
     ('P001-002/proposal.md', 177, 'effort', 'side the pilot boundary. Adds operating effort [J; BL; BR clause 4] |')
     ('P001-002/proposal.md', 217, 'cost', 'd is harmful to leave readable, and the cost is accepted [J] | Changes the identifiers of comm')
     ('P001-002/proposal.md', 224, 'costs', " entry]. The example shows the option's costs. It is not a recommendation to rewrite in any cas")
     ('P001-002/proposal.md', 417, 'Cost', '| AS-1 | Cost, effort and time of the options are not estimated')
     ('P001-002/proposal.md', 417, 'effort', '| AS-1 | Cost, effort and time of the options are not estimated. No dat')
     ('P001-005/spec.md', 161, 'cost', ', Release and Learn phases, budgets and cost enforcement, and learn-loop change control.')
     ('P001-002/checklists/requirements.md', 39, 'minute', '6-12-04, before G1: the agent-chosen 90-minute review target (former SC-008) was removed. FR-011')
  hits that carry a number with a time or money unit (outside awk field names in retained check output): [('P001-002/checklists/requirements.md', 39, 'minute', '6-12-04, before G1: the agent-chosen 90-minute review target (former SC-008) was removed. FR-011')]
PASS V-4: effort/cost: the only number-with-unit hit is a removed 90-minute review target in P001-002/checklists/requirements.md (a deleted target, not a recorded effort); all other hits are design-trade-off wording in the draft ADR and proposal, check-pattern text, or awk field names. No per-item effort or agent cost value is recorded
  commit/merge/push authorisation phrase hits by file: {'INDEX.md': [11], 'P001-001/04-DELIVERY-PLAN.md': [4], 'P001-001/05-VERIFICATION-CHECKLIST.md': [32], 'P001-001/06-REVIEW-RECORD.md': [12, 13, 49, 52, 53], 'P001-001/07-MECHANICAL-CHECK-OUTPUT.md': [188, 189, 195, 241], 'P001-002/08-DRAFT-EXCEPTION-REQUEST.md': [98], 'P001-002/proposal.md': [145], 'P001-005/06-REVIEW-RECORD.md': [30, 80, 109, 111], 'P001-005/tasks.md': [78, 80]}
PASS V-4: no commit/merge authorisation phrase in the P001-002, P001-003, P001-004 records; P001-005 review record has one; P001-001 hits are statements that G3/G4/H-06 do not authorise a commit or merge
PASS V-4: rows in review: B=8 (text says 8 candidates), F=16, S=10, D=12
PASS V-4: review text 'the 8 candidates' matches B row count
PASS V-4: P001-004 RECORD.md lines 59-64 hold the six exception entries S2 to S7 (E1 and E2: request, approval, co-approval)

=== V-5 wording that decides, adopts or approves ===
  01-BRIEF.md: describes cited record / quoted statement = 7; negated or limiting = 11; needs manual read = 0
  06-REVIEW-RECORD.md: describes cited record / quoted statement = 1; negated or limiting = 22; needs manual read = 0
  07-CHECK-OUTPUT.md: describes cited record / quoted statement = 4; negated or limiting = 29; needs manual read = 57
  COMPLETION-REVIEW.md: describes cited record / quoted statement = 60; negated or limiting = 5; needs manual read = 1
  lines needing manual read:
     ('07-CHECK-OUTPUT.md', 91, 'DOCS/DECISION_BACKLOG.md:10 :: | Open | 1 | Define identity, authorisation and least-privilege credential model | Security owner |')
     ('07-CHECK-OUTPUT.md', 94, 'ENG/PILOT-001-brief-to-approved-plan.md:1-62 :: # PILOT-001: Brief to Approved Delivery Plan')
     ('07-CHECK-OUTPUT.md', 95, 'ENG/PILOT-001-brief-to-approved-plan.md:3 :: **Status:** Ready for team assignment')
     ('07-CHECK-OUTPUT.md', 96, 'ENG/PILOT-001-brief-to-approved-plan.md:4-5 :: **Autonomy level:** A0 — Assist only')
     ('07-CHECK-OUTPUT.md', 97, 'ENG/PILOT-001-brief-to-approved-plan.md:6 :: **Pilot duration:** Maximum four weeks; aim for ten representative work items')
     ('07-CHECK-OUTPUT.md', 98, 'ENG/PILOT-001-brief-to-approved-plan.md:22 :: - Code generation, code modification, deployment or production access.')
     ('07-CHECK-OUTPUT.md', 99, 'ENG/PILOT-001-brief-to-approved-plan.md:22-23 :: - Code generation, code modification, deployment or production access.')
     ('07-CHECK-OUTPUT.md', 100, 'ENG/PILOT-001-brief-to-approved-plan.md:23 :: - Sensitive data and work classified above R1.')
     ('07-CHECK-OUTPUT.md', 102, 'ENG/PILOT-001-brief-to-approved-plan.md:45 :: The delivery lead accepts the plan only when the specification, tasks, dependencies, risks, verifica')
     ('07-CHECK-OUTPUT.md', 103, 'ENG/PILOT-001-brief-to-approved-plan.md:49-56 :: | Measure | Target |')
     ('07-CHECK-OUTPUT.md', 104, 'ENG/PILOT-001-brief-to-approved-plan.md:51 :: | Completed work items | Up to 10 representative briefs completed within four weeks; report the actu')
     ('07-CHECK-OUTPUT.md', 105, 'ENG/PILOT-001-brief-to-approved-plan.md:52 :: | Governance bypasses | 0; detect through the evidence-index check and final review against the phas')
     ('07-CHECK-OUTPUT.md', 106, 'ENG/PILOT-001-brief-to-approved-plan.md:53 :: | Plans accepted with at most one review revision | At least 70% |')
     ('07-CHECK-OUTPUT.md', 108, 'ENG/PILOT-001-brief-to-approved-plan.md:60-62 :: ## Completion review')
     ('07-CHECK-OUTPUT.md', 109, 'ENG/PILOT-001-brief-to-approved-plan.md:62 :: The project owner reviews the metrics, qualitative feedback, exceptions and failure modes. Expansion')
     ('07-CHECK-OUTPUT.md', 111, 'ENG/ROLE_CATALOGUE.md:23 :: | Security reviewer | Human | Security, privacy and sensitive-data controls for R2/R3 work | Waive b')
     ('07-CHECK-OUTPUT.md', 113, 'ENG/ROLE_CATALOGUE.md:36 :: - For PILOT-001 only, product sponsor and delivery lead may be the same person as an accepted, docum')
     ('07-CHECK-OUTPUT.md', 114, 'ENG/ROLE_CATALOGUE.md:36-37 :: - For PILOT-001 only, product sponsor and delivery lead may be the same person as an accepted, docum')
     ('07-CHECK-OUTPUT.md', 130, 'EV/P001-001/06-REVIEW-RECORD.md:9-12 :: | G0 | Frame: brief and R1 classification | Product sponsor, delivery lead | Approved | [role-holder name] Sink')
     ('07-CHECK-OUTPUT.md', 131, 'EV/P001-001/06-REVIEW-RECORD.md:9-13 :: | G0 | Frame: brief and R1 classification | Product sponsor, delivery lead | Approved | [role-holder name] Sink')
     ('07-CHECK-OUTPUT.md', 132, 'EV/P001-001/06-REVIEW-RECORD.md:11 :: | G2 | Design: draft ADR reviewed | Architecture reviewer | Approved, as a provisional planning dire')
     ('07-CHECK-OUTPUT.md', 133, 'EV/P001-001/06-REVIEW-RECORD.md:13 :: | G4 | Final: item accepted, evidence index complete | Delivery lead | Approved, documentation work')
     ('07-CHECK-OUTPUT.md', 138, 'EV/P001-002/06-REVIEW-RECORD.md:9-12 :: | G0 | Frame: brief and R1 classification | Product sponsor, delivery lead | Approved | [role-holder name] Sink')
     ('07-CHECK-OUTPUT.md', 139, 'EV/P001-002/06-REVIEW-RECORD.md:9-13 :: | G0 | Frame: brief and R1 classification | Product sponsor, delivery lead | Approved | [role-holder name] Sink')
     ('07-CHECK-OUTPUT.md', 142, 'EV/P001-002/06-REVIEW-RECORD.md:42 :: | 2026-12-04 | [role-holder name] (delivery lead) | `plan.md` and `tasks.md` (gate G3) | Approved | "')
     ('07-CHECK-OUTPUT.md', 145, 'EV/P001-002/06-REVIEW-RECORD.md:45 :: | 2026-12-04 | [role-holder name] (delivery lead) | Final change set (task T021) | Accepted as eviden')
     ('07-CHECK-OUTPUT.md', 146, 'EV/P001-002/06-REVIEW-RECORD.md:46 :: | 2026-12-04 | [role-holder name] (delivery lead) | Work item P001-002 (gate G4), accepted `proposal.')
     ('07-CHECK-OUTPUT.md', 162, 'EV/P001-002/proposal.md:300 :: | D9 | Which secret-remediation options are permitted, under what conditions, and who decides each c')
     ('07-CHECK-OUTPUT.md', 165, 'EV/P001-002/proposal.md:303 :: | D12 | Independence of the security-owner decision and of approvals | Continue the combined-roles a')
     ('07-CHECK-OUTPUT.md', 177, 'EV/P001-003/RECORD.md:42 :: - **Who decided.** The user, in chat, as delivery lead, project owner and security owner. One person')
     ('07-CHECK-OUTPUT.md', 184, 'EV/P001-003/RECORD.md:92 :: Adoption line (delivery lead, 2026-12-04, the user\'s reply in chat, verbatim): "Adopted: the standar')
     ('07-CHECK-OUTPUT.md', 185, 'EV/P001-003/RECORD.md:94 :: Standard clarification, applied to each row: "The artefacts name the delivery lead and approvers, as')
     ('07-CHECK-OUTPUT.md', 190, 'EV/P001-004/EXCEPTION-REQUEST.md:36 :: This includes the same person requesting an exception (delivery lead), approving it (ASEP project ow')
     ('07-CHECK-OUTPUT.md', 200, 'EV/P001-004/EXCEPTION-REQUEST.md:109 :: The delivery lead who requests, the ASEP project owner who approves and the security owner who co-ap')
     ('07-CHECK-OUTPUT.md', 210, 'EV/P001-004/RECORD.md:61 :: | 2026-12-04 | ASEP project owner (approval, E1), S4 | "As ASEP project owner, I approve control E1')
     ('07-CHECK-OUTPUT.md', 211, 'EV/P001-004/RECORD.md:62 :: | 2026-12-04 | ASEP project owner (approval, E2), S5 | "As ASEP project owner, I approve control E2')
     ('07-CHECK-OUTPUT.md', 212, 'EV/P001-004/RECORD.md:63 :: | 2026-12-04 | Security owner (co-approval, E1), S6 | "As security owner, I co-approve control E1 of')
     ('07-CHECK-OUTPUT.md', 213, 'EV/P001-004/RECORD.md:64 :: | 2026-12-04 | Security owner (co-approval, E2), S7 | "As security owner, I co-approve control E2 of')
     ('07-CHECK-OUTPUT.md', 214, 'EV/P001-004/RECORD.md:66 :: Outcome. E1 and E2 each have a request, a project owner approval and a security owner co-approval. T')
     ('07-CHECK-OUTPUT.md', 228, 'EV/P001-005/spec.md:114 :: - **FR-018**: The slice MUST record each exception an approval relies on, with its scope and expiry')
     ('07-CHECK-OUTPUT.md', 255, "PASS V-4: concluded items = 5 (expected 5): ['P001-001', 'P001-002', 'P001-003', 'P001-004', 'P001-005']; in progress = ['P001-006']")
     ('07-CHECK-OUTPUT.md', 258, 'PASS V-4: short-record concluded items = P001-003, P001-004 (2)')
     ('07-CHECK-OUTPUT.md', 282, "('P001-001/03-DRAFT-ADR-CONTROL-PLANE.md', 69, 'cost', 'umber of runtimes is unchanged, and the cost is accepted.')")
     ('07-CHECK-OUTPUT.md', 287, "('P001-001/03-DRAFT-ADR-CONTROL-PLANE.md', 81, 'Costs', 'ffloads durability, retries and timers. Costs: the gate, approver-identity and evidence semanti')")
     ('07-CHECK-OUTPUT.md', 289, '(\'P001-001/03-DRAFT-ADR-CONTROL-PLANE.md\', 87, \'cost\', " makes Option A\'s two runtimes the main cost to examine: a developer or operator must be able ")')
     ('07-CHECK-OUTPUT.md', 300, '(\'P001-001/07-MECHANICAL-CHECK-OUTPUT.md\', 172, \'$2\', \' awk -F\\\'|\\\' \\\'/^\\\\| P[0-6] /{print "phase" $2 "| authorised by P001-001?" $6}\\\' docs/evidence/pi\')')
     ('07-CHECK-OUTPUT.md', 301, '(\'P001-001/07-MECHANICAL-CHECK-OUTPUT.md\', 172, \'$6\', \' "phase" $2 "| authorised by P001-001?" $6}\\\' docs/evidence/pilot-001/P001-001/04-DELIVERY-PL\')')
     ('07-CHECK-OUTPUT.md', 302, '(\'P001-001/07-MECHANICAL-CHECK-OUTPUT.md\', 227, \'cost\', " makes Option A\'s two runtimes the main cost to examine: a developer or operator must be able ")')
     ('07-CHECK-OUTPUT.md', 306, "('P001-002/07-CHECK-OUTPUT.md', 165, 'cost', 'd is harmful to leave readable, and the cost is accepted [J] |')")
     ('07-CHECK-OUTPUT.md', 307, "('P001-002/07-CHECK-OUTPUT.md', 192, 'cost', 'd is harmful to leave readable, and the cost is accepted [J] | Changes t')")
     ('07-CHECK-OUTPUT.md', 316, "('P001-002/proposal.md', 217, 'cost', 'd is harmful to leave readable, and the cost is accepted [J] | Changes the identifiers of comm')")
     ('07-CHECK-OUTPUT.md', 324, "commit/merge/push authorisation phrase hits by file: {'INDEX.md': [11], 'P001-001/04-DELIVERY-PLAN.md': [4], 'P001-001/05-VERIFICATION-CHECKLIST.md': [32], 'P00")
     ('07-CHECK-OUTPUT.md', 328, 'PASS V-4: P001-004 RECORD.md lines 59-64 hold the six exception entries S2 to S7 (E1 and E2: request, approval, co-approval)')
     ('07-CHECK-OUTPUT.md', 330, '=== V-5 wording that decides, adopts or approves ===')
     ('07-CHECK-OUTPUT.md', 335, "('COMPLETION-REVIEW.md', 234, '- **Small samples.** 3 plans, 5 concluded items. One item changes a percentage by 20 to 33 points.')")
     ('07-CHECK-OUTPUT.md', 338, 'line 37: Counts, recomputed in `07-CHECK-OUTPUT.md`: 6 items listed. 5 have a concluded final status. 1 is in progress. 3 (P001-001, P001-002, P001-005) have a ')
     ('07-CHECK-OUTPUT.md', 340, 'line 234: - **Small samples.** 3 plans, 5 concluded items. One item changes a percentage by 20 to 33 points.')
     ('COMPLETION-REVIEW.md', 234, '- **Small samples.** 3 plans, 5 concluded items. One item changes a percentage by 20 to 33 points.')
  all hit lines in COMPLETION-REVIEW.md that carry no citation (for manual reading):
     line 3: > **Draft by the A0 agent, 2026-12-04. This file contains no gate status, no approvals and no conclusion.** It reports what the repository records. It decides nothing, ad
     line 37: Counts, recomputed in `07-CHECK-OUTPUT.md`: 6 items listed. 5 have a concluded final status. 1 is in progress. 3 (P001-001, P001-002, P001-005) have a brief, specificatio
     line 68: These are listed with their evidence. The agent does not say whether any is a bypass, whether any is acceptable, or whether any was handled well. "What the records say" r
     line 234: - **Small samples.** 3 plans, 5 concluded items. One item changes a percentage by 20 to 33 points.
     line 236: - **No judgment.** The candidates in section 4 and the observations in section 6 are listed and not judged. No option in sections 9 and 10 is recommended.
     line 237: - **Nothing here approves or decides anything.** The review decides none of D1 to D12 and the three pilot decisions. It approves no exception and adopts no policy. It rec
PASS V-5: first-person wording in COMPLETION-REVIEW.md: 0 line(s) []
PASS V-5: hits classified by script as descriptive or negated; residual lines listed above are read manually in 07-CHECK-OUTPUT.md

=== V-6 D1 to D12 listed, none decided ===
PASS V-6: review lists 12 D rows in order: ['D1', 'D2', 'D3', 'D4', 'D5', 'D6', 'D7', 'D8', 'D9', 'D10', 'D11', 'D12']
PASS V-6: every D row status begins 'Open'
PASS V-6: no D row status says decided, approved, accepted or adopted
PASS V-6: D ids in the review equal the D ids in EV/P001-005/spec.md:183-194
PASS V-6: three pilot decisions listed = 3; each status begins 'Not' (not held / not decided)

=== V-7 hashes of frozen files ===
PASS V-7: 01-BRIEF.md sha256 = a0dfcf4d9e223e2f66d19bbdf637a22c776cff7daa46ad1ba69ec286ef70e33b; equals the G0 to G3 hash and appears in 06-REVIEW-RECORD.md
PASS V-7: COMPLETION-REVIEW.md sha256 = 2cac1aa848375ade6bbf8aeb6aa13a1f1e6a843cba33068ca6151cee838d29d9; the same hash is logged in 06-REVIEW-RECORD.md
PASS V-7: P001-005/spec.md: on disk 0bf186db71ccbe90... recorded 0bf186db71ccbe90... (match)
PASS V-7: P001-005/plan.md: on disk 5cf3babf66512fad... recorded 5cf3babf66512fad... (match)
PASS V-7: P001-005/tasks.md: on disk e259215af3461218... recorded e259215af3461218... (match)
PASS V-7: P001-005/01-BRIEF.md: on disk 78d0d17835909499... recorded 78d0d17835909499... (match)
PASS V-7: P001-005/07-CHECK-OUTPUT.md: on disk 781833631621566c... recorded 781833631621566c... (match)
PASS V-7: P001-005/checklists/requirements.md: on disk 03154efae8cd12a5... recorded 03154efae8cd12a5... (match)
PASS V-7: P001-002/plan.md: on disk b6e0aa47f1ecaefc... recorded b6e0aa47f1ecaefc... (match)
PASS V-7: P001-002/tasks.md: on disk 73ed01f13017337c... recorded 73ed01f13017337c... (match)
PASS V-7: P001-002/spec.md: on disk 96d26c46c60fd8d4... recorded 96d26c46c60fd8d4... (match)
PASS V-7: P001-002/proposal.md: on disk 08987b0ec95bb505... recorded 08987b0ec95bb505... (match)
PASS V-7: P001-004/EXCEPTION-REQUEST.md: on disk 58dd2816b0f131cb... recorded 58dd2816b0f131cb... (match)

=== SHA-256 of files in the change set at the time of this run ===
  a0dfcf4d9e223e2f66d19bbdf637a22c776cff7daa46ad1ba69ec286ef70e33b  docs/evidence/pilot-001/P001-006/01-BRIEF.md
  c4746d5b9fc72034952b461dc190db2572549830faa73631d23cb66a5ac06612  docs/evidence/pilot-001/P001-006/06-REVIEW-RECORD.md
  c34de747b2a2c191d505eabc46ac4b507306243c5bc283b7807755e54474c2c2  docs/evidence/pilot-001/P001-006/07-CHECK-OUTPUT.md
  2cac1aa848375ade6bbf8aeb6aa13a1f1e6a843cba33068ca6151cee838d29d9  docs/evidence/pilot-001/P001-006/COMPLETION-REVIEW.md
  b117b8ca0b39ca42f0d1fd0182c61ae7c6c333e80d78c400dca4fc90b025c6d6  docs/evidence/pilot-001/INDEX.md

=== Summary ===
  V-1: 4 passed, 0 failed
  V-2: 10 passed, 0 failed
  V-3: 10 passed, 0 failed
  V-4: 21 passed, 0 failed
  V-5: 2 passed, 0 failed
  V-6: 5 passed, 0 failed
  V-7: 13 passed, 0 failed
  V-8: 3 passed, 0 failed
~~~~
