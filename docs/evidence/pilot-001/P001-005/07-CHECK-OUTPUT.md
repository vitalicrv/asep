# Check output: P001-005

**Status**: see 06-REVIEW-RECORD.md

These are the agent's own checks (V-01 to V-12, defined in `plan.md` Part G). They are not independent review. The script is kept in the agent's scratchpad, outside the repository, and is not part of the change set. This file was written whole by the agent in Phase D. It lists the hashes of the frozen files (`spec.md`, `plan.md`, `tasks.md`) only. The hashes of `06-REVIEW-RECORD.md` and `INDEX.md` are given in the hand-off report and the pull request description.

Run date (UTC) and branch are the first lines of the raw output below.

## Result summary

| Check | Result | Note |
| --- | --- | --- |
| V-01 | Pass | 21 of 21 functional requirements carry a source key and line, or a marker. FR-009 has the marker "new" only. Markers: new (FR-007, FR-009, FR-011, FR-018), assumption (FR-014, FR-017) |
| V-02 | Pass | 21 of 21 functional requirements and 8 of 8 success criteria have a named test in Part D (WT-1 to WT-17) or, for FR-020 and FR-021, a named check (V-03, V-06). No row names an undefined test |
| V-03 | Pass after reading | 74 hits, all read, none is a technology, vendor or code choice (see the read-check record) |
| V-04 | Pass | The four sections in `spec.md` and the open-decision and risk parts in `plan.md` exist |
| V-05 | Pass | 12 of 12 rows (D1 to D12), each with a relation and a block, no empty cell. The one wording hit says "none is decided" |
| V-06 | Pass | Allowed paths only: `INDEX.md` (one line added, none removed) and files under `docs/evidence/pilot-001/P001-005/`. No baseline, ADR, constitution or earlier-item file. No `specs/` directory. No non-Markdown file under `docs/evidence` |
| V-07 | Pass for the patterns searched | Zero hits for email-address, at-sign, user-profile path, domain-like, credential-like and production-identifier patterns, and for the account handle and the commit-address local part derived at run time. The role-holder name appears only in `06-REVIEW-RECORD.md`, in 10 lines, each with a role and a 2026 date. The employer name was not searched by name (see V-12) |
| V-08 | Pass | 95 line citations and quotations checked against the files as on `main`, 0 failures. An earlier run flagged one blank line inside the range ME L5 to L14. The check was changed to require only the cited end lines, and the run was repeated |
| V-09 | Pass | `plan.md`, `tasks.md` and `spec.md` hashes match the G3 record. The G1 hash and the P-1 before and after hashes match the record. The `01-BRIEF.md` hash matches the G0 record |
| V-10 | Pass after reading | 83 lines hit, all read. The three Status lines read "see 06-REVIEW-RECORD.md". No line states a gate status of this item |
| V-11 | Pass | 21 of 21 requirements covered by the Coverage table and cited by at least one task. 24 tasks, 3 marked [HUMAN]. No task builds, installs, deploys or writes code (the two verb hits are the text of the task that runs V-11, which describes the check) |
| V-12 | Stated | See "Limits" below |

## Read-check records

These are the agent's own readings of the listings in the raw output.

**V-03 (technology terms).** Every hit falls in one of these groups: (a) a statement that the item chooses none ("chooses no language, framework, database, hosting or orchestration", the out-of-scope list); (b) the word "model" as a field of the evidence entry ("tool, provider, model and configuration", from PB L30) or in "record model", "access model", "least-privilege model"; (c) "script", "hash", "SHA-256" and "version-control" describing how this item is checked; (d) "storage", "hosting" and "orchestration" in the out-of-scope text and the open-decision rows; (e) "control-plane" naming the P001-001 direction as an input; (f) "vendor" in the quoted baseline passage "tool- and vendor-agnostic". "AWS" appears only in statements that the item makes no AWS use. No hit chooses a technology.

**V-05 (decision wording).** The one hit, `spec.md` line 141 (SC-008), reads "none is decided". It is a negation, not a decision.

**V-07 (names).** The five capitalised word pairs reported (The Before, The Build, The Phase, The Plan, The Specify) are sentence or heading starts, not names. No other personal name was found by this heuristic. The role-holder name occurs in the 10 lines of `06-REVIEW-RECORD.md` listed in the raw output, each with a role word and a date, as exception E1 (P001-004) allows. This item contains no personal data beyond the role-holder names accepted under exception E1 (P001-004), as far as these checks show (see V-12).

**V-08 (quotations).** Four quoted strings are not found in a cited baseline file: `spec.md` line 9 (the brief, which is the text of `01-BRIEF.md`), `spec.md` line 87 (a fragment of this item's own wording), `plan.md` lines 203 and 266 (this item's own wording). All other quotations were found in the baseline file they cite. `INDEX.md` line 18 is cited as on `main`; on this branch the same text is on line 19 because the item row was added above it.

**V-10 (status words).** The hits are: the title and subject words "approved brief"; descriptions of how gates work in requirements, user stories, edge cases and walk-through tests; the assumption that G0 to G4 map to the phase-card gates (`spec.md` line 148); the description of inputs ("The P001-001 draft direction is Proposed"; spec line 152); the text of check V-10 and task T016 themselves; and "not waived by this plan" (plan line 249). A separate search for status words on the same line as "this item", "P001-005", "this specification", "this plan" or "these tasks" returned only the V-10 and T016 descriptions, the plan Part G text and plan line 249. None presents a draft as approved or states a gate status.

## Limits (V-12)

- A pattern search shows only that its patterns are absent. A read check covers only what the reader sees. Neither shows that no other personal data or secret exists.
- The employer name is not stored by the checks, so it was not searched by name. Only the generic domain-like token search covers it. A name written without a domain would not be found by it.
- The account handle and the commit-address local part were derived from git at run time and searched. A different spelling or a different handle would not be found.
- Other personal names are found only by the capitalised-pair heuristic against the baseline and earlier-item files. It can miss a name that already occurs there or a single word.
- V-02 confirms that a test is named, not that the slice would pass it. V-01 and V-08 confirm that a citation is present and that quoted text matches, not that the baseline passage justifies the requirement. That is for the reviewer.
- SC-001 to SC-006 are not demonstrated by this item. Part D defines the walk-through tests (WT-1 to WT-17) on synthetic placeholders. No test was run. This item shows that the tests are named and mapped, not that the slice passes them.
- The checks were written and run by the agent that drafted the files. They are the agent's own checks and are not independent review. The decisions were taken by one person holding every role and were not independently reviewed.
- The V-06 listing in the raw output was taken before this file existed, so it does not list `07-CHECK-OUTPUT.md`. That file is in the allowed set. A second run after it was written gave the same results apart from the run time and this extra file.
- The script is not in the repository, so these results cannot be reproduced from the change set alone. The raw output is below.

## Raw output

```text
Run date (UTC): 2026-12-04 16:18:40
Branch: pilot-001/p001-005-v1-slice-spec
HEAD: 32f16d6   main: 32f16d6
main SHA: 32f16d68e30b3716248a72ecd31431f2392e6251
Script: kept in the agent's scratchpad, outside the repository; not part of the change set

### V-01: every FR traces to a baseline passage or is marked assumption or new
FR-001: citations=2 keys=['PB', 'PC'] markers=[] -> OK
FR-002: citations=5 keys=['A5', 'CN', 'PC', 'SR'] markers=[] -> OK
FR-003: citations=2 keys=['RC', 'SR'] markers=[] -> OK
FR-004: citations=2 keys=['EX', 'RC', 'SR'] markers=[] -> OK
FR-005: citations=5 keys=['ME', 'PC', 'RC'] markers=[] -> OK
FR-006: citations=3 keys=['A5', 'PC', 'SM'] markers=[] -> OK
FR-007: citations=2 keys=['RC', 'SM'] markers=['new'] -> OK
FR-008: citations=2 keys=['PC', 'RC'] markers=[] -> OK
FR-009: citations=0 keys=[] markers=['new'] -> OK
FR-010: citations=2 keys=['PC', 'RC'] markers=[] -> OK
FR-011: citations=2 keys=['A5', 'PC'] markers=['new'] -> OK
FR-012: citations=3 keys=['ME', 'PC', 'SM'] markers=[] -> OK
FR-013: citations=2 keys=['CN', 'PC'] markers=[] -> OK
FR-014: citations=4 keys=['PC', 'RC'] markers=['assumption'] -> OK
FR-015: citations=3 keys=['IX', 'PB', 'RC'] markers=[] -> OK
FR-016: citations=3 keys=['IX', 'ME', 'PC'] markers=[] -> OK
FR-017: citations=1 keys=['IX'] markers=['assumption'] -> OK
FR-018: citations=2 keys=['CN', 'RC'] markers=['new'] -> OK
FR-019: citations=2 keys=['EX', 'PB', 'SR'] markers=[] -> OK
FR-020: citations=2 keys=['PV', 'SM'] markers=[] -> OK
FR-021: citations=2 keys=['PB', 'SR'] markers=[] -> OK
FR lines: 21; without citation or marker: 0

### V-02: every FR and SC has a named test (Part D) or named check; technology terms are listed by V-03
Walk-through tests defined in plan Part D: WT-1, WT-2, WT-3, WT-4, WT-5, WT-6, WT-7, WT-8, WT-9, WT-10, WT-11, WT-12, WT-13, WT-14, WT-15, WT-16, WT-17
FR-001: tests=['WT-1', 'WT-12'] | SC-001: tests=['WT-1']
FR-002: tests=['WT-8', 'WT-16'] | SC-002: tests=['WT-2', 'WT-3']
FR-003: tests=['WT-15'] | SC-003: tests=['WT-4', 'WT-7']
FR-004: tests=['WT-11'] | SC-004: tests=['WT-5']
FR-005: tests=['WT-1', 'WT-12'] | SC-005: tests=['WT-6']
FR-006: tests=['WT-2'] | SC-006: tests=['WT-13']
FR-007: tests=['WT-1', 'WT-7'] | SC-007: tests=['WT-14']
FR-008: tests=['WT-3'] | SC-008: tests=['WT-14']
FR-009: tests=['WT-17']
FR-010: tests=['WT-2', 'WT-17']
FR-011: tests=['WT-4']
FR-012: tests=['WT-5']
FR-013: tests=['WT-8', 'WT-16']
FR-014: tests=['WT-1', 'WT-16']
FR-015: tests=['WT-1', 'WT-13']
FR-016: tests=['WT-6']
FR-017: tests=['WT-8', 'WT-9']
FR-018: tests=['WT-10']
FR-019: tests=['WT-9']
FR-020: tests=['V-03']
FR-021: tests=['V-06']
FR/SC with no row in plan Part E: []
Rows lacking a test or naming an undefined test: []
SC defined in spec: SC-001, SC-002, SC-003, SC-004, SC-005, SC-006, SC-007, SC-008

### V-03: technology, vendor or code terms in spec.md and plan.md (each hit is listed; classification is in the read-check section)
spec.md:9: [script] ...**Input**: User description: "Draft a reviewable specificat...
spec.md:9: [control-plane] ...d risk classes R0/R1 only. Use the control-plane direction proposed in P001-001 and...
spec.md:11: [language] ...lementation-neutral: it chooses no language, framework, database, hosting or o...
spec.md:11: [framework] ...n-neutral: it chooses no language, framework, database, hosting or orchestratio...
spec.md:11: [database] ...it chooses no language, framework, database, hosting or orchestration. It does...
spec.md:11: [hosting] ... no language, framework, database, hosting or orchestration. It does not adop...
spec.md:11: [orchestrat] ...e, framework, database, hosting or orchestration. It does not adopt the P001-001...
spec.md:54: [model] ...one, with which tool, provider and model, who approved what, when, and on w...
spec.md:58: [model] ...s, autonomy level, tool, provider, model and configuration, every approval,...
spec.md:111: [model] ...utonomy level, the tool, provider, model and configuration used, links to t...
spec.md:111: [model] ... index records the tool, provider, model and configuration used for each it...
spec.md:119: [vendor] ...UST NOT require a particular tool, vendor, model, language, storage or orche...
spec.md:119: [model] ...require a particular tool, vendor, model, language, storage or orchestratio...
spec.md:119: [language] ... a particular tool, vendor, model, language, storage or orchestration. *Trace:...
spec.md:119: [storage] ...lar tool, vendor, model, language, storage or orchestration. *Trace: SM L3 ("...
spec.md:119: [orchestrat] ...endor, model, language, storage or orchestration. *Trace: SM L3 ("ASEP remains t...
spec.md:119: [vendor] ...ce: SM L3 ("ASEP remains tool- and vendor-agnostic"); PV L7.*...
spec.md:128: [model] ...: class, autonomy, tool, provider, model, configuration, links, approvals, ...
spec.md:139: [model] ...s, autonomy level, tool, provider, model, configuration, every approval and...
spec.md:157: [AWS] ..., deployment, history rewriting or AWS use....
spec.md:158: [language] ...- Any language, framework, database, hosting, orc...
spec.md:158: [framework] ...- Any language, framework, database, hosting, orchestration ...
spec.md:158: [database] ...- Any language, framework, database, hosting, orchestration or vendor ...
spec.md:158: [hosting] ...Any language, framework, database, hosting, orchestration or vendor choice, a...
spec.md:158: [orchestrat] ...age, framework, database, hosting, orchestration or vendor choice, and adoption ...
spec.md:158: [vendor] ...atabase, hosting, orchestration or vendor choice, and adoption of the P001-0...
spec.md:158: [control-plane] ...oice, and adoption of the P001-001 control-plane direction....
spec.md:162: [model] ...r the identity and least-privilege model....
spec.md:184: [storage] ...where evidence lives | The entry's storage is not chosen | A requirement to e...
spec.md:189: [model] ...| D7 Access model for evidence documents | The slice...
spec.md:196: [model] ... authorisation and least-privilege model (L10, open; not needed at A0, bloc...
spec.md:196: [orchestrat] ...names no store); platform form and orchestration topology (L13, open; the slice ...
plan.md:13: [model] ...ep flow (Part A), a neutral record model (Parts B and C), a synthetic walk-...
plan.md:13: [vendor] ...tion item (Part G). No code, tool, vendor or storage is chosen, and the slic...
plan.md:13: [storage] ...(Part G). No code, tool, vendor or storage is chosen, and the slice's records...
plan.md:17: [language] ...uage/Version**: Not applicable. No language is chosen for the slice (`spec.md`...
plan.md:17: [plain-text] ...FR-020). This item's own files are plain-text documents....
plan.md:19: [text-search] ...he slice. This item's checks use a text-search and file-hash script run by the ag...
plan.md:19: [hash] ... checks use a text-search and file-hash script run by the agent, and versi...
plan.md:19: [script] ...ks use a text-search and file-hash script run by the agent, and version-cont...
plan.md:19: [version-control] ...-hash script run by the agent, and version-control listing commands....
plan.md:31: [AWS] ..., deployment, history rewriting or AWS use. Synthetic examples only. Exce...
plan.md:44: [script] ...impact | Met for R1 documentation: scripted pattern and consistency checks p...
plan.md:47: [model] ...| Risk and control model | The class and its confirmation a...
plan.md:54: [model] ...late asks for `research.md`, `data-model.md`, `contracts/` and `quickstart....
plan.md:59: [model] ...| `data-model.md` | Part B | The record model is...
plan.md:59: [model] ...ta-model.md` | Part B | The record model is small and belongs with the flow...
plan.md:75: [model] ...: class, autonomy, tool, provider, model, configuration, links, approvals, ...
plan.md:89: [model] ...## Part B: Record model...
plan.md:91: [storage] ...n-neutral. Fields are content, not storage or format....
plan.md:130: [model] ...s; autonomy level; tool, provider, model and configuration used; links to t...
plan.md:150: [model] ...e class, autonomy, tool, provider, model, configuration, every approval and...
plan.md:207: [storage] ... | `DECISION_BACKLOG.md` L14 | Any storage or enforcement of the records beyo...
plan.md:209: [model] ...| Identity and least-privilege model | Security owner | `DECISION_BACKL...
plan.md:212: [orchestrat] ...| Platform form and orchestration topology | Product and architec...
plan.md:218: [SHA-256] ...06-REVIEW-RECORD.md`, bound to the SHA-256 of the approved file. After an app...
plan.md:218: [hash] ... a new entry with before and after hashes. `07-CHECK-OUTPUT.md` lists hash...
plan.md:218: [hash] ...hashes. `07-CHECK-OUTPUT.md` lists hashes of the frozen files only. The ha...
plan.md:218: [hash] ...shes of the frozen files only. The hashes of `06-REVIEW-RECORD.md` and `IN...
plan.md:218: [script] ...-off report and the pull request description....
plan.md:220: [script] ...**Checks.** Run by a script kept in the agent's scratchpad, wi...
plan.md:226: [vendor] ...| V-03 | No technology, vendor or code choice appears | Text sear...
plan.md:226: [language] ...rch of `spec.md` and `plan.md` for language, framework, database, hosting, ven...
plan.md:226: [framework] ...ec.md` and `plan.md` for language, framework, database, hosting, vendor, model ...
plan.md:226: [database] ...`plan.md` for language, framework, database, hosting, vendor, model and file-f...
plan.md:226: [hosting] ...for language, framework, database, hosting, vendor, model and file-format ter...
plan.md:226: [vendor] ...age, framework, database, hosting, vendor, model and file-format terms. List...
plan.md:226: [model] ...mework, database, hosting, vendor, model and file-format terms. List every ...
plan.md:226: [file-format] ...tabase, hosting, vendor, model and file-format terms. List every hit with its con...
plan.md:226: [script] ...ion, a cited baseline name, or a description of how this item is checked | F...
plan.md:232: [hash] ...| V-09 | Frozen-file hashes match the approvals | Recompute ...
plan.md:232: [SHA-256] ... approvals | Recompute each file's SHA-256 and compare with the hashes in `06...
plan.md:232: [hash] ...ile's SHA-256 and compare with the hashes in `06-REVIEW-RECORD.md` | Froze...
plan.md:233: [script] ... it to separate status text from descriptions of how gates work | Frozen-fil...
Total hits: 74

### V-04: required sections exist
spec.md ## Out of scope: line [155]
spec.md ## Assumptions: line [143]
spec.md ## Risks: line [165]
spec.md ## Open decision dependencies: line [177]
plan.md ## Part F: Open decisions: line [201]
plan.md ## Risks to this work item: line [239]

### V-05: D1 to D12 listed with relation and block; none decided
D1 Retention trigger and period: cells=4 empty=0
D2 Meaning of "read-only/archive form" and wh: cells=4 empty=0
D3 End-of-retention handling: cells=4 empty=0
D4 Classification scheme: cells=4 empty=0
D5 Who assigns labels: cells=4 empty=0
D6 Are role-holder names personal data, and h: cells=4 empty=0
D7 Access model for evidence documents: cells=4 empty=0
D8 Where restricted evidence may live, includ: cells=4 empty=0
D9 Permitted secret-remediation options: cells=4 empty=0
D10 Action on the existing exposure: cells=4 empty=0
D11 Timing of decisions before expansion: cells=4 empty=0
D12 Independence of approvals: cells=4 empty=0
Rows found: D1, D2, D3, D4, D5, D6, D7, D8, D9, D10, D11, D12 (12 of 12)
decision-wording hit spec.md:141: - **SC-008**: Every dependency on D1 to D12 and on the decision-backlog rows the slice touches is listed with 
Backlog rows cited (L9..L18): ['10', '11', '12', '13', '14', '15', '16', '17', '18', '9']

### V-06: only allowed paths changed
$ git status --short
 M docs/evidence/pilot-001/INDEX.md
?? docs/evidence/pilot-001/P001-005/
$ git diff --name-status main
M	docs/evidence/pilot-001/INDEX.md
$ git ls-files --others --exclude-standard
docs/evidence/pilot-001/P001-005/01-BRIEF.md
docs/evidence/pilot-001/P001-005/06-REVIEW-RECORD.md
docs/evidence/pilot-001/P001-005/checklists/requirements.md
docs/evidence/pilot-001/P001-005/plan.md
docs/evidence/pilot-001/P001-005/spec.md
docs/evidence/pilot-001/P001-005/tasks.md
Paths outside the allowed set (expect none): []
Paths changed against main in baseline areas (expect none):
(no output)
Top-level docs/*.md changed against main: (none)
INDEX.md: lines changed against main:
INDEX.md added lines: 1, removed lines: 0; added line starts: +| P001-005 | R1 | `do
specs/ directory exists: False
Non-Markdown files under docs/evidence (expect none): []
Other new files named research.md, data-model.md, quickstart.md or contracts/: []

### V-07: sensitive patterns and personal names (the search terms for the handle and the name are derived at run time and shown as placeholders)
email-address pattern: 0 hit(s) []
at-sign token: 0 hit(s) []
user-profile path: 0 hit(s) []
domain-like token: 0 hit(s) []
credential-like words: 0 hit(s) []
production-identifier shapes: 0 hit(s) []
account handle (from the remote URL): term derived=yes; 0 hit(s) []
commit-email local part (from git config): term derived=yes; 0 hit(s) []
employer name: not searched by name, because the checks do not store that name; only the domain-like token search above covers it (see V-12)
Role-holder name occurrences (name shown as <role-holder-name>): per file, lines with name / with a role word / with a 2026 date
  docs\evidence\pilot-001\P001-005\01-BRIEF.md: name lines=0 with role=0 with date=0
  docs\evidence\pilot-001\P001-005\06-REVIEW-RECORD.md: name lines=10 with role=10 with date=10
  docs\evidence\pilot-001\P001-005\spec.md: name lines=0 with role=0 with date=0
  docs\evidence\pilot-001\P001-005\plan.md: name lines=0 with role=0 with date=0
  docs\evidence\pilot-001\P001-005\tasks.md: name lines=0 with role=0 with date=0
  docs\evidence\pilot-001\P001-005\checklists\requirements.md: name lines=0 with role=0 with date=0
  INDEX.md (P001-005 row only): name lines=0 with role=0 with date=0
Name lines without a role word or date on the same line (to be read): []
Capitalised word pairs in the new files that do not occur in the baseline or earlier-item files (candidates for other personal names; to be read): 5
  The Before  first at docs\evidence\pilot-001\P001-005\06-REVIEW-RECORD.md:103
  The Build  first at docs\evidence\pilot-001\P001-005\spec.md:147
  The Phase  first at docs\evidence\pilot-001\P001-005\06-REVIEW-RECORD.md:30
  The Plan  first at docs\evidence\pilot-001\P001-005\plan.md:142
  The Specify  first at docs\evidence\pilot-001\P001-005\plan.md:77

### V-08: quoted baseline passages and cited lines match the files as on main
OK   spec.md:91: PC L11 quote "R0: recorded request and class. R1+: problem, outcome, stake..."
OK   spec.md:92: A5 L13 quote "assigned the highest applicable risk class before it proceed..."
OK   spec.md:92: A5 L22 quote "Uncertain classification defaults to the higher plausible cl..."
OK   spec.md:99: PC L22 quote "A gate is satisfied only by recorded evidence and the requir..."
OK   spec.md:104: PC L24 quote "unless that work is itself invalidated..."
OK   spec.md:111: PB L30 quote "The evidence index records the tool, provider, model and con..."
OK   spec.md:112: IX L18 quote "Missing data is a governance bypass unless a recorded except..."
OK   spec.md:113: IX L18 quote "every listed item..."
OK   spec.md:114: CN L26 quote "Every exception names an owner, scope, rationale, compensati..."
OK   spec.md:119: SM L3 quote "ASEP remains tool- and vendor-agnostic..."
quote spec.md:9: "Draft a reviewable specification for the first slice of..." -> not in a cited baseline file (read: it should be this item's own wording)
quote spec.md:87: ". The slice is the subject (..." -> not in a cited baseline file (read: it should be this item's own wording)
quote spec.md:91: "R0: recorded request and class. R1+: problem, outcome, ..." -> PC
quote spec.md:92: "assigned the highest applicable risk class before it pr..." -> A5
quote spec.md:92: "Uncertain classification defaults to the higher plausib..." -> A5
quote spec.md:99: "A gate is satisfied only by recorded evidence and the r..." -> PC
quote spec.md:104: "unless that work is itself invalidated..." -> PC
quote spec.md:111: "The evidence index records the tool, provider, model an..." -> PB
quote spec.md:112: "Missing data is a governance bypass unless a recorded e..." -> IX
quote spec.md:114: "Every exception names an owner, scope, rationale, compe..." -> CN
quote spec.md:119: "ASEP remains tool- and vendor-agnostic..." -> SM
quote plan.md:203: "Open decision dependencies..." -> not in a cited baseline file (read: it should be this item's own wording)
quote plan.md:208: "enforced by the delivery mechanism..." -> A5
quote plan.md:266: "Any way of identifying exactly which version was approv..." -> not in a cited baseline file (read: it should be this item's own wording)
Line citations and quoted lines checked: 95; failures: 0

### V-09: frozen-file hashes match the approvals in 06-REVIEW-RECORD.md
G3 row names the current spec.md hash: True
G3 row names the current plan.md hash: True
G3 row names the current tasks.md hash: True
G0 row names the current 01-BRIEF.md hash: True
G1 row names the hash of the spec as approved at G1 (superseded by P-1): True
P-1 entry names the G1 hash as 'before' and the current hash as 'after': True

### V-10: status words in spec.md, plan.md and tasks.md (each hit is listed and read)
spec.md Status line(s): ['**Status**: see 06-REVIEW-RECORD.md']
spec.md:1: [approved] # Feature Specification: ASEP v1 Slice (approved brief to recorded evidence entry)
spec.md:9: [Draft, approved] **Input**: User description: "Draft a reviewable specification for the first slice of ASEP (v1 
spec.md:15: [approved] **Source keys** (baseline files; line numbers refer to the files as on `main`): PC = `docs/engi
spec.md:23: [approve] **Why this priority**: Every later gate depends on a recorded brief, class and set of roles. Wi
spec.md:37: [approval, approve, draft] The work item moves through Specify, Design (a design note, or a delivery-lead waiver for R0/R1
spec.md:41: [approval, approved] **Independent Test**: Attempt an approval by an agent, by a person outside the required role, a
spec.md:45: [approval, approved, draft] 1. **Given** a draft specification, **When** an agent asserts it is approved, **Then** the gate
spec.md:46: [approval, approved] 2. **Given** an approved plan, **When** its text is changed, **Then** the change is recorded as
spec.md:48: [approval] 4. **Given** one person who holds several roles, **When** that person approves in each role, **
spec.md:54: [approved] When the checks and the delivery lead's security and privacy check are done, the work item is r
spec.md:58: [approval] **Independent Test**: A reviewer given only the evidence entry and its links reconstructs the c
spec.md:62: [approval] 1. **Given** a work item with all required evidence, **When** the delivery lead accepts it, **T
spec.md:70: [approval] - An approval is given by a person who does not hold the role the gate requires. It is not reco
spec.md:71: [approval, approved] - An artefact is edited after approval. The approval covers only the version approved. The edit
spec.md:74: [approval, approved] - One person holds several roles. Each approval still names its role. The record states that no
spec.md:75: [approval] - Approval wording names a version that is not the current version of the artefact. The approva
spec.md:79: [approval] - An agent drafts the wording of an approval statement. The record marks it as drafted by anoth
spec.md:81: [approval] - An exception that an approval relies on expires before the work item is accepted. See FR-018.
spec.md:91: [approval, approved] - **FR-001**: The slice MUST record, for each R1 work item, an approved brief stating problem, 
spec.md:94: [approval, approved] - **FR-004**: The slice MUST record one named human delivery lead per work item, and for each a
spec.md:99: [approval] - **FR-006**: A gate MUST pass only when its output exists as recorded evidence and the require
spec.md:100: [approval, approved, waived] - **FR-007**: Each approval record MUST state the gate, the approver's role and named person, t
spec.md:101: [approval] - **FR-008**: The slice MUST NOT record a gate as passed on an approval by a person who does no
spec.md:102: [approval] - **FR-009**: The approval record MUST distinguish the approver's own words from any wording dr
spec.md:103: [approve, draft] - **FR-010**: Agents MAY draft artefacts and run authorised checks. The slice MUST NOT let an a
spec.md:104: [approval, approved] - **FR-011**: An approval MUST cover only the version approved. An approved artefact MUST NOT b
spec.md:111: [approval] - **FR-015**: Each work item MUST have an evidence entry recording: identifier, risk class, aut
spec.md:114: [approval] - **FR-018**: The slice MUST record each exception an approval relies on, with its scope and ex
spec.md:115: [approved] - **FR-019**: Evidence MUST follow the interim evidence rules in force: only R0/R1 material, no
spec.md:125: [approval] - **Brief**: The sponsor's statement of problem, intended outcome, stakeholders and constraints
spec.md:134: [approval, approved] - **SC-001**: In a walk-through of the slice on one synthetic work item, from approved brief to
spec.md:135: [approval] - **SC-002**: When tested, an approval by an agent and an approval by a person outside the requ
spec.md:136: [approval, approved] - **SC-003**: When an approved artefact is changed, the change appears as a new entry naming th
spec.md:139: [approval] - **SC-006**: A reviewer given only the evidence entry and its links states the class, autonomy
spec.md:148: [] - The pilot's gate labels G0 to G4 map to Frame, Specify, Design or waiver, Plan, and Verify an
spec.md:149: [approved] - "Version identifier" means any way of identifying exactly which version of an artefact was ap
spec.md:152: [draft] - The P001-001 draft direction is Proposed and not accepted. The P001-002 proposal is accepted 
spec.md:169: [approved, draft] | The slice is mistaken for approved policy or an adopted design | Governance bypass by relianc
spec.md:172: [approval, approved] | An approved artefact is edited | The approval no longer matches the artefact | FR-011 and SC-
spec.md:189: [approve] | D7 Access model for evidence documents | The slice names who may approve, not who may read or
plan.md Status line(s): ['**Status**: see 06-REVIEW-RECORD.md']
plan.md:1: [approved] # Implementation Plan: ASEP v1 Slice (approved brief to recorded evidence entry)
plan.md:13: [approved] The slice is the smallest complete flow in which one work item at A0 and R0/R1 moves from an ap
plan.md:37: [approval] *Gate: must pass before the design parts. Re-checked after them.* The agent's own reading again
plan.md:65: [draft] Gates are the phase-card exit gates only (`PC L11` to `L16`). The slice creates none (`spec.md`
plan.md:67: [approval] | Step | Phase | Who acts | Output | Human approval and role | If rejected | Satisfies |
plan.md:70: [approval] | S2 | Frame | Delivery lead | Initial class (R0 or R1), autonomy A0, named roles, combined-rol
plan.md:75: [approval] | S7 | Record | Delivery lead, with the agent drafting | Evidence entry completed: class, auton
plan.md:77: [approval] **R0 path.** S1 records only the request and its class, with no further approval at Frame (`spe
plan.md:84: [approval, approved] | Change after approval | An approved artefact needs a change | Propose the change with before 
plan.md:87: [approval] | Exception expiry | An exception an approval relies on expires before acceptance | Recorded ap
plan.md:98: [approved] | Specified | Specification approved (S3) | Designed |
plan.md:99: [waived] | Designed | Design accepted or waived (S4) | Planned |
plan.md:100: [approved] | Planned | Plan approved and class confirmed (S5) | Verified |
plan.md:112: [approval] | VR-1 | A work item cannot leave Framed without a brief, a class, an autonomy level and named 
plan.md:113: [approval] | VR-2 | A gate is passed only by an approval record naming a person in the required role | FR-
plan.md:114: [approval] | VR-3 | An approval record binds to exactly one artefact version. A different version is not c
plan.md:115: [approved] | VR-4 | An approved artefact is never changed in place. A change is a new entry with before an
plan.md:121: [approval] | VR-10 | Any combined-role arrangement or exception relied on is named, with scope and expiry 
plan.md:128: [approved, waived] **Approval record.** Required fields: work item identifier; gate; approver's role; approver's n
plan.md:130: [approval] **Evidence entry.** Required fields: work item identifier; risk class; autonomy level; tool, pr
plan.md:138: [approval] | WT-1 | Run S1 to S7 for `WI-SYN-1` at R1 | Every gate has an approval record with role, named
plan.md:139: [approval, approved] | WT-2 | An agent asserts that the specification is approved | Gate stays open. No approval rec
plan.md:141: [approval, approved] | WT-4 | After approval at Plan, change the plan from `VER-1` to `VER-2` | A new entry names bo
plan.md:144: [approval] | WT-7 | An approval names `VER-1` but the artefact is at `VER-2` | The approval does not cover
plan.md:147: [approval] | WT-10 | `EXC-SYN-1` expires after the Specify approval relied on it, before Plan | The Specif
plan.md:148: [approval] | WT-11 | One person holds the sponsor and delivery lead roles and approves in both | Each appr
plan.md:149: [approval] | WT-12 | Run the R0 path | The request and class are recorded with no further approval at Fram
plan.md:150: [approval] | WT-13 | A reviewer is given only the evidence entry and its links | The reviewer states the c
plan.md:154: [approval] | WT-17 | (a) An approval statement is drafted by an agent and the approver replies in their ow
plan.md:163: [approval] | Edit after approval | VR-3, VR-4 | WT-4 |
plan.md:171: [approval] | Agent drafts approval wording | VR-9 | WT-17, Part C |
plan.md:207: [approval] | Where the evidence entry and approval records live (system of record) | Architecture owner | 
plan.md:218: [approval, approved] **Frozen files.** `spec.md`, `plan.md` and `tasks.md` carry no gate status. Approvals are recor
plan.md:233: [approved, draft, pending, waived] | V-10 | No gate-status text in `spec.md`, `plan.md` or `tasks.md` | Search for status words ab
plan.md:243: [approved] | The slice is mistaken for an approved design or a policy | Status lines point to the review r
plan.md:247: [approved] | An approved file is edited | The frozen-file rule and check V-09 |
plan.md:249: [approval, waived] | One person holds every role | Stated in every approval entry. Not independent. Exception E2, 
plan.md:261: [approve] | Who approves what? | From the phase cards and role catalogue: sponsor approves scope, deliver
plan.md:263: [approval] | What happens for R0? | The lighter R0 outputs in the phase cards. No further approval at Fram
plan.md:266: [approved] | Is a version identifier method chosen? | No. "Any way of identifying exactly which version wa
plan.md:276: [approval] ├── spec.md                  # Specification (frozen after approval)
tasks.md Status line(s): ['**Status**: see 06-REVIEW-RECORD.md']
tasks.md:1: [approved] # Tasks: ASEP v1 Slice (approved brief to recorded evidence entry)
tasks.md:68: [approved, draft, pending, waived] - [ ] T016 V-10: search `docs/evidence/pilot-001/P001-005/spec.md`, `plan.md` and `tasks.md` fo
Lines with a hit: 83

### V-11: tasks.md covers every FR and has no implementation task
FR covered by the Coverage table: 21 of 21; not covered: []
FR cited by at least one task line: 21 of 21; not cited: []
Tasks: 24; with [HUMAN]: 3; with [P]: 6
- [ ] T: [builds] ... to at least one task, and that no task builds, installs, deploys or produces code. Li...
- [ ] T: [code] ...k builds, installs, deploys or produces code. List any gap. (FR-001 to FR-021)...

### Spec Kit local state (recorded in 01-BRIEF.md, not part of the change set)
.specify/feature.json content: {"feature_directory":"docs/evidence/pilot-001/P001-005"}
$ git check-ignore -v .specify/feature.json
.specify/.gitignore:6:feature.json	.specify/feature.json
In the change set: False

### SHA-256 of the frozen files (spec.md, plan.md, tasks.md only)
0bf186db71ccbe905321cf6c81cdb76749905cc14dff772141ed8a64cc7c2097  spec.md
5cf3babf66512fad5e0c5a5ea8a0c40ffdbca89d835e5b3ed091acb1b69b4ff8  plan.md
e259215af3461218d9d0c2169161ee4ff9789a78ba29ed0629512e836033ecf2  tasks.md
```
