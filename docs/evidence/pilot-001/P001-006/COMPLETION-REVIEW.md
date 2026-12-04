# PILOT-001 Completion Review (draft)

> **Draft by the A0 agent, 2026-12-04. This file contains no gate status, no approvals and no conclusion.** It reports what the repository records. It decides nothing, adopts no policy and approves no exception. The project owner's conclusion is recorded only in `06-REVIEW-RECORD.md`, in the owner's own words. Every decision this file quotes was made by one person holding every role and was not independently reviewed.

## 1. Scope and sources

**What this is.** The completion review record that `ENG/PILOT-001-brief-to-approved-plan.md:60-62` calls for. It follows the brief in `01-BRIEF.md` (frozen at G0) and its Method section.

**Sources.** Repository files and local git history only. The base is `main` at commit `0bccd2b`. No other system, service or person is a source. The one network call so far is `git fetch origin` (see `06-REVIEW-RECORD.md`, section "External calls").

**Path shortcuts used in citations.**

| Shortcut | Means |
| --- | --- |
| `EV/` | `docs/evidence/pilot-001/` |
| `ENG/` | `docs/engineering/` |
| `ADR/` | `docs/adr/` |
| `DOCS/` | `docs/` |

A citation such as `EV/INDEX.md:11` means that file, that line, in the working tree of this branch. A citation such as `git:53cb4ba` means a commit in the local history.

**How to read the values.** A value is what the records show. Where the record has no data, this file says "missing". It does not estimate. Where a number depends on a reading of a baseline word, the reading is stated as the agent's reading, with the sources it rests on.

## 2. Item inventory

Built from `EV/INDEX.md:11-16`. Dates come from the review and record files. Merge times come from `git log --merges` in the local history (UTC).

| Item | Risk | Evidence path | Dates in the records | Merge commit in local history | Final status as recorded in the index |
| --- | --- | --- | --- | --- | --- |
| P001-001 | R1 | `EV/P001-001/` | G0 to G4: 2026-12-03 (`EV/P001-001/06-REVIEW-RECORD.md:9-13`) | `git:53cb4ba` 2026-12-03T17:08:29Z, then `git:eda94d5` 2026-12-03T17:11:27Z (merge record) | Accepted documentation evidence at G4, merged (`EV/INDEX.md:11`) |
| P001-002 | R1 | `EV/P001-002/` | G0: 2026-12-03. G1 to G4: 2026-12-04 (`EV/P001-002/06-REVIEW-RECORD.md:9-13`) | `git:bc76c0e` 2026-12-04T14:02:41Z | Accepted at G4 as evidence, not as policy (`EV/INDEX.md:12`) |
| P001-003 | R1 | `EV/P001-003/` | Classified and accepted as evidence: 2026-12-04. No gate rows (`EV/INDEX.md:13`) | `git:8704368` 2026-12-04T14:44:55Z | Accepted as evidence; records a correction, not a policy (`EV/INDEX.md:13`) |
| P001-004 | R1 | `EV/P001-004/` | Exception approved: 2026-12-04. No gate rows (`EV/INDEX.md:14`) | `git:32f16d6` 2026-12-04T15:00:38Z | Exception approved, expires 2026-12-31; records the exception only (`EV/INDEX.md:14`) |
| P001-005 | R1 | `EV/P001-005/` | G0 to G4: 2026-12-04 (`EV/P001-005/06-REVIEW-RECORD.md:9-13`) | `git:0bccd2b` 2026-12-04T16:54:04Z | Accepted at G4 as evidence, not as policy (`EV/INDEX.md:15`) |
| P001-006 | R1 | `EV/P001-006/` | In progress. G0 to G3 recorded 2026-12-04 in `EV/P001-006/06-REVIEW-RECORD.md`; G4 pending | None | In progress (`EV/INDEX.md:16`) |

Counts, recomputed in `07-CHECK-OUTPUT.md`: 6 items listed. 5 have a concluded final status. 1 is in progress. 3 (P001-001, P001-002, P001-005) have a brief, specification, plan and a G0 to G4 record. 2 (P001-003, P001-004) are short records with no gate rows.

The pilot started on 2026-12-03 (`EV/START-RECORD.md:10`). The latest dated record is 2026-12-04. The baseline sets a maximum duration of four weeks (`ENG/PILOT-001-brief-to-approved-plan.md:6`). Four weeks from 2026-12-03 is 2026-12-31, which is also the completion-review target date (`EV/START-RECORD.md:29`).

## 3. Success measures

The six measures are in `ENG/PILOT-001-brief-to-approved-plan.md:49-56`. P001-006 is excluded from the values below, because it is in progress and its own plan is a review method, not a delivery plan.

### Definitions used (the agent's reading)

| Term | Reading used | Sources it rests on |
| --- | --- | --- |
| Completed work item | An item whose index row carries a concluded final status (accepted, merged, or exception approved). The sample is reported two ways: all 5 concluded items, and the 3 that went through the full brief-to-plan flow | `ENG/PILOT-001-brief-to-approved-plan.md:51`, `EV/INDEX.md:11-15` |
| Review revision | A dated, recorded revision of a plan-bearing file (plan, tasks or delivery plan) after it was drafted and before the plan gate G3 accepted it. Counted from the file's own status line or from the review record's disposition log. The baseline does not define the term | `ENG/PILOT-001-brief-to-approved-plan.md:53`, `EV/P001-002/plan.md:7`, `EV/P001-002/tasks.md:5`, `EV/P001-005/06-REVIEW-RECORD.md:101-103` |
| Governance bypass | A case where a record shows a control in the baseline or pilot documents was not met when the work happened, or a required index field is missing with no recorded exception. This is wider than a finding of wrongdoing. The agent lists candidates and does not judge them | `ENG/PILOT-001-brief-to-approved-plan.md:52`, `EV/INDEX.md:20` |
| Brief-to-approved-plan time | The time from the brief's G0 date to the plan's G3 date, at date resolution, because the records carry dates and not times. Commit and merge-commit times are a labelled proxy only | `ENG/PILOT-001-brief-to-approved-plan.md:55`, `EV/P001-001/06-REVIEW-RECORD.md:9-12`, `01-BRIEF.md` Method |
| Required evidence present | The five checks in the index's "Required check": initial classification, required artefacts, review disposition, provenance, and a link to the evidence path | `EV/INDEX.md:20` |

### Values

| Measure | Target | Value from the records | Data source | Gaps |
| --- | --- | --- | --- | --- |
| Completed work items | Up to 10 within four weeks; report the actual size | **5 concluded** of 6 listed. **3** went through the full flow. 2 calendar days of the four weeks have records (2026-12-03 and 2026-12-04) | `EV/INDEX.md:11-16`, `EV/START-RECORD.md:10` | Whether P001-003 and P001-004 count as "representative briefs" is not stated in the baseline. They are a records correction and an exception request |
| Governance bypasses | 0, found by the index check and final review | **Not judged by the agent.** 8 candidates are listed in section 4 | Section 4 | The index check is run by the delivery lead at final review (`EV/INDEX.md:20`). No record of that check for the whole index was found |
| Plans accepted with at most one review revision | At least 70% | Plans: 3 (P001-001, P001-002, P001-005). Recorded revisions before G3: **0, 2 and 3**. At most one: **1 of 3, which is 33.3%** | `EV/P001-002/plan.md:7`, `EV/P001-002/tasks.md:5`, `EV/P001-005/06-REVIEW-RECORD.md:101-103` | P001-001 has no revision record for its plan, but `EV/P001-001/07-MECHANICAL-CHECK-OUTPUT.md:8` says earlier check runs were made on earlier versions of the artefacts, so "0" means "none recorded", not "none made". Sample is 3, so one item moves the value by 33 points. If spec changes after G1 are also counted, the result is also 1 of 3 |
| Required evidence present at final review | 100% | Strict reading (all five checks, with the tool version counted as provenance): **2 of 5, which is 40%** (P001-001, P001-005). Lenient reading (provenance means tool, provider and model; artefacts means whatever record the item defines): **5 of 5, which is 100%**. Cell detail: classification 5 of 5, evidence path exists 5 of 5, review disposition 5 of 5, brief, spec, plan and review-record files present 3 of 5, Claude Code version in the index row 2 of 5 | `EV/INDEX.md:11-15`, `EV/P001-003/RECORD.md:10`, `EV/P001-004/RECORD.md:10` | The agent does not choose between the readings. The version is missing for P001-002, P001-003 and P001-004 |
| Median brief-to-approved-plan time | Recorded for baseline comparison | Date resolution: P001-001 0 days, P001-002 1 day, P001-005 0 days. **Median 0 days** (sample 3). Proxy, not the measure: gaps between consecutive merge commits are 20h51m (P001-002), 42m (P001-003), 15m (P001-004) and 1h53m (P001-005). Median of the proxy 1h17m (sample 4) | `EV/P001-001/06-REVIEW-RECORD.md:9-12`, `EV/P001-002/06-REVIEW-RECORD.md:9-12`, `EV/P001-005/06-REVIEW-RECORD.md:9-12`, `git:bc76c0e`, `git:8704368`, `git:32f16d6`, `git:0bccd2b` | The records carry no gate times. The proxy includes idle time and covers items with no plan (P001-003, P001-004). It is not brief-to-plan time. P001-001 has no earlier item to measure from |
| Human review effort and agent cost | Recorded per item | **Missing for all 6 items.** No file records effort, time spent or agent cost for any item | Searched all files under `EV/` (see `07-CHECK-OUTPUT.md`, V-4). `EV/P001-002/proposal.md:417` states that cost, effort and time were not estimated because no data exists | Cannot be rebuilt from the repository. Not estimated here |

## 4. Governance-bypass candidates (unjudged)

These are listed with their evidence. The agent does not say whether any is a bypass, whether any is acceptable, or whether any was handled well. "What the records say" repeats the records.

| ID | Candidate | Evidence | What the records say about it |
| --- | --- | --- | --- |
| B1 | The 2026-12-04 history rewrite. Two email addresses in the author and committer fields of 8 commits were replaced, and `main` was force-pushed. It is classified R1 after the fact | `EV/P001-003/RECORD.md:35-57`, `ADR/ADR-005-risk-classification-and-gates.md:20` | Decided in chat by one person holding every role (`EV/P001-003/RECORD.md:42`). Trees, messages, dates and names were unchanged (`EV/P001-003/RECORD.md:41`). The verification relied on a map file and the agent did not re-run it (`EV/P001-003/RECORD.md:43`). The classification wording notes that ADR-005 lists irreversible changes under R3 and that the impact was judged limited (`EV/P001-003/RECORD.md:53`). Pull-request refs still reach old commits (`EV/P001-003/RECORD.md:47`). Clones and forks cannot be counted (`EV/P001-003/RECORD.md:48`) |
| B2 | Two items have no gate approvals recorded and no separate brief, specification, plan or review-record file (P001-003 and P001-004) | `EV/INDEX.md:13`, `EV/INDEX.md:14`, `ENG/PILOT-001-brief-to-approved-plan.md:45` | Both rows say "short record only". P001-003 records a classification reply and an adoption reply (`EV/P001-003/RECORD.md:18-19`, `EV/P001-003/RECORD.md:92`). P001-004 records a classification and six exception entries (`EV/P001-004/RECORD.md:50-64`) |
| B3 | The Claude Code version is missing from the index row of P001-002, P001-003 and P001-004, and from the row of this item (P001-006) | `EV/INDEX.md:12`, `EV/INDEX.md:13`, `EV/INDEX.md:14`, `EV/INDEX.md:16`, `EV/P001-003/RECORD.md:10`, `EV/P001-004/RECORD.md:10`, `EV/INDEX.md:20`, `ENG/PILOT-001-brief-to-approved-plan.md:30` | The index rule says missing data is a bypass unless a recorded exception applies (`EV/INDEX.md:20`). The pilot document says the index records the tool, provider, model and configuration (`ENG/PILOT-001-brief-to-approved-plan.md:30`). Two records say the agent did not record the version. No exception covers it |
| B4 | Role-holder names were written into evidence while the baseline and start-record statements say evidence contains no personal data and none is sent to the provider. Exception E1 covers new material from 2026-12-04 and does not cover existing files or history | `EV/START-RECORD.md:36`, `EV/START-RECORD.md:41`, `ENG/PILOT-001-brief-to-approved-plan.md:30`, `EV/P001-004/EXCEPTION-REQUEST.md:52`, `EV/P001-004/RECORD.md:61`, `EV/P001-004/RECORD.md:66` | The earlier statements were clarified as incomplete as written (`EV/P001-003/RECORD.md:94`, 15 rows at `EV/P001-003/RECORD.md:100-114`). The delivery lead and security owner roles accepted names in the public repository on 2026-12-04, and said this was not an exception (`EV/P001-002/06-REVIEW-RECORD.md:38`, `EV/P001-002/06-REVIEW-RECORD.md:41`). The delivery lead recorded that this conflicts with the start record's provider-data line and accepted that for P001-002 (`EV/P001-002/06-REVIEW-RECORD.md:44`) |
| B5 | One person held the sponsor, delivery lead, architecture reviewer and security owner roles before exception E2 existed. The role catalogue allows the combined arrangement only for the sponsor and delivery lead, and requires a documented exception for other conflicts | `ENG/ROLE_CATALOGUE.md:36`, `ENG/ROLE_CATALOGUE.md:37`, `EV/START-RECORD.md:11-16`, `EV/P001-001/06-REVIEW-RECORD.md:11`, `EV/P001-002/06-REVIEW-RECORD.md:43`, `EV/P001-004/RECORD.md:62` | The start record accepts the combined roles as a documented risk (`EV/START-RECORD.md:35`). The security owner role stated on 2026-12-04 that no exception for roles beyond the pilot rule existed (`EV/P001-002/06-REVIEW-RECORD.md:43`). E2 takes effect from 2026-12-04 (`EV/P001-004/RECORD.md:66`) |
| B6 | No record of an authorisation to commit, push or merge was found for P001-001, P001-002, P001-003 or P001-004. The P001-001 records say that G4 and the final diff review do not authorise a commit or merge. The index records the commit and the merge. Such an authorisation is recorded for P001-005 | `EV/P001-001/06-REVIEW-RECORD.md:13`, `EV/P001-001/06-REVIEW-RECORD.md:53`, `EV/INDEX.md:11`, `EV/P001-005/06-REVIEW-RECORD.md:111` | A pattern search over all files under `EV/` found no earlier authorisation record (`07-CHECK-OUTPUT.md`, V-4). Absence from the files does not show that none was given in chat |
| B7 | The first G4 entry for P001-002 quoted the advisory session's wording as the delivery lead's own statement. A later entry corrects the provenance and leaves the first entry unchanged | `EV/P001-002/06-REVIEW-RECORD.md:46`, `EV/P001-002/06-REVIEW-RECORD.md:47` | The correction says the wording was presented by the advisory session and that the user's own words are the reply "Yes, accept at G4" (`EV/P001-002/06-REVIEW-RECORD.md:47`) |
| B8 | Files of P001-001 were corrected after the check runs and after the first commit. The record gives no time for the final diff review (H-06), so the order of H-06 and the correction cannot be set from the files | `EV/P001-001/06-REVIEW-RECORD.md:53`, `EV/P001-001/05-VERIFICATION-CHECKLIST.md:9`, `EV/P001-001/07-MECHANICAL-CHECK-OUTPUT.md:14`, `EV/P001-001/07-MECHANICAL-CHECK-OUTPUT.md:15`, `EV/INDEX.md:11`, `git:990a12e` | The index names the correction as a second commit (`EV/INDEX.md:11`). The correction commit is timed 2026-12-03T17:03:12Z. H-06 is dated 2026-12-03 with no time |

## 5. Exceptions

Source: `EV/P001-004/EXCEPTION-REQUEST.md` (the request) and `EV/P001-004/RECORD.md` (the entries). The request text is bound to SHA-256 `58dd2816b0f131cb2339f4f144c507c79bef797b649fe113c31f3e5acc5fd64e` (`EV/P001-004/RECORD.md:55`).

| Field | E1 | E2 |
| --- | --- | --- |
| Control waived | Three statements that evidence contains no personal data and that none goes to the provider (`EV/P001-004/EXCEPTION-REQUEST.md:15-19`) | The combined-roles rule in the role catalogue (`EV/P001-004/EXCEPTION-REQUEST.md:25`) |
| Scope | Role-holder full name, role and date in new material under `EV/`, the name in commit name fields, and GitHub-generated merge text that names an account handle (`EV/P001-004/EXCEPTION-REQUEST.md:46-48`) | The six listed roles held by one person, for R0/R1 work at A0 only (`EV/P001-004/EXCEPTION-REQUEST.md:58-60`) |
| Not covered | Existing files, history and repository visibility (`EV/P001-004/EXCEPTION-REQUEST.md:52`) | R2/R3 work, production, credentials, any later phase (`EV/P001-004/EXCEPTION-REQUEST.md:38`) |
| Entries | Request S2, approval S4, co-approval S6, all 2026-12-04 (`EV/P001-004/RECORD.md:59`, `EV/P001-004/RECORD.md:61`, `EV/P001-004/RECORD.md:63`) | Request S3, approval S5, co-approval S7, all 2026-12-04 (`EV/P001-004/RECORD.md:60`, `EV/P001-004/RECORD.md:62`, `EV/P001-004/RECORD.md:64`) |
| Expiry | 2026-12-31, or an earlier dated end by the exception owner (`EV/P001-004/EXCEPTION-REQUEST.md:90`) | Same |
| Independence | Formal only. One person requests, approves and co-approves (`EV/P001-004/EXCEPTION-REQUEST.md:36`, `EV/P001-004/EXCEPTION-REQUEST.md:109`) | Same. The rule that a different qualified reviewer approves the final plan whenever one is available is not waived (`EV/P001-004/EXCEPTION-REQUEST.md:103`) |
| Decision on D12 | Approving the exception settles no part of D12 (`EV/P001-004/RECORD.md:51`) | Same |

**Expiry on 2026-12-31.** The request says the exception "lapses at expiry without renewal", and that a renewal is a new request (`EV/P001-004/EXCEPTION-REQUEST.md:90`). The review date is 2026-12-04, 27 days before expiry.

**What lapses.** The permission to put role-holder names into new material, and to rely on the combined roles beyond the sponsor and delivery lead. After expiry the three baseline statements and the role catalogue rule apply to new material again (`EV/P001-004/EXCEPTION-REQUEST.md:90`, `ENG/ROLE_CATALOGUE.md:36`).

**What does not lapse.** Expiry "stops the future permission only. It does not change anything that already exists" (`EV/P001-004/EXCEPTION-REQUEST.md:90`). Approvals already recorded stay valid, and no new approval may rely on an expired exception. A gate that needs the expired exception stays open until a renewed or new exception, or a baseline change, exists (the project owner's answer to a clarification, `EV/P001-005/06-REVIEW-RECORD.md:36`, applied in `EV/P001-005/spec.md:114`). Evidence is kept and not deleted by default (`ENG/PILOT-001-brief-to-approved-plan.md:30`). Repository visibility is unchanged and no change was requested (`EV/P001-004/EXCEPTION-REQUEST.md:99`). D1 to D12 stay open (section 7).

## 6. Failure modes and observations recorded in the records

Each line is a point the records themselves record. Nothing here is the agent's own finding.

| ID | What the record says | Source |
| --- | --- | --- |
| F1 | An approval statement was recorded with the wrong provenance, then corrected by a later entry | `EV/P001-002/06-REVIEW-RECORD.md:46`, `EV/P001-002/06-REVIEW-RECORD.md:47` |
| F2 | An earlier message held an unfilled placeholder where the user's reply belongs. The agent stopped and recorded nothing | `EV/P001-004/RECORD.md:44` |
| F3 | The agent recorded a brief adoption from the task instruction and "did not see the reply in the original exchange" | `EV/P001-005/06-REVIEW-RECORD.md:92` |
| F4 | An external call (`git ls-remote`) was made before the record that lists it, so it was "recorded here late" | `EV/P001-005/06-REVIEW-RECORD.md:82` |
| F5 | A brief was corrected once before G0, so the approval is bound to the corrected hash | `EV/P001-005/06-REVIEW-RECORD.md:93` |
| F6 | The read-only analysis of P001-005 found 10 issues (6 medium, 4 low). Plan and tasks were revised three times before G3, and the spec was changed after G1 by P-1 | `EV/P001-005/06-REVIEW-RECORD.md:60`, `EV/P001-005/06-REVIEW-RECORD.md:101-103`, `EV/P001-005/06-REVIEW-RECORD.md:105` |
| F7 | P001-002's plan and tasks were revised twice before G3 and still describe G3 as pending, left unedited so that the approved hashes stay valid | `EV/P001-002/plan.md:7`, `EV/P001-002/tasks.md:5`, `EV/P001-002/06-REVIEW-RECORD.md:42` |
| F8 | P001-002's retained check output lists a hash of the review record that is earlier than the final version, and the index says so | `EV/INDEX.md:12`, `EV/P001-002/06-REVIEW-RECORD.md:45` |
| F9 | P001-001's check was run fifteen times before the final run. The fourteenth run, the one in the committed file, was made before the commit and needed a correction | `EV/P001-001/07-MECHANICAL-CHECK-OUTPUT.md:8`, `EV/P001-001/07-MECHANICAL-CHECK-OUTPUT.md:15` |
| F10 | The identifier P001-003 was used earlier in conversation for a planned item that was never started. It was reused for the records correction | `EV/P001-003/RECORD.md:12` |
| F11 | P001-003 was first classified R0 on the advisory session's suggestion. The advisory session then corrected this to R1, because the subject is security, privacy and data governance | `EV/P001-003/RECORD.md:18`, `EV/P001-003/RECORD.md:19`, `EV/P001-003/RECORD.md:21` |
| F12 | Fifteen passages across the records were listed as stating or relying on "no personal data". The standard clarification was adopted for them, with three left untouched as retained output or baseline files | `EV/P001-003/RECORD.md:94`, `EV/P001-003/RECORD.md:96` |
| F13 | A read-only external call was made with an authenticated GitHub account in P001-002. The delivery lead recorded that as the "external call" trigger having occurred, and confirmed R1 and A0 stood | `EV/P001-002/06-REVIEW-RECORD.md:44` |
| F14 | P001-005's own limits: all checks are agent-run and not independent, the check script is not in the repository, SC-001 to SC-006 are not demonstrated, and the requirements checklist was not re-read against P-1 | `EV/P001-005/06-REVIEW-RECORD.md:111` |
| F15 | A local, gitignored file that the task instruction expected to exist was absent at the start of P001-005. The difference was recorded and not acted on | `EV/P001-005/01-BRIEF.md:106` |
| F16 | Every approval in the records is a reply to wording drafted by the advisory session, and every record says it was not independently reviewed. P001-005's G4 reply differs from the presented wording and the record keeps the user's words | `EV/P001-005/06-REVIEW-RECORD.md:110`, `EV/P001-004/RECORD.md:3` |

**Qualitative feedback.** The baseline asks the project owner to review "qualitative feedback" (`ENG/PILOT-001-brief-to-approved-plan.md:62`). No separate feedback record from a user, reviewer or team was found in the files read. The only qualitative statements are those in the table above.

## 7. Open decisions

### D1 to D12

The list is the dependency table of `EV/P001-005/spec.md:183-194`. The decision text, options and "blocks" column are in `EV/P001-002/proposal.md:292-303`. That proposal states "Nothing here is decided" (`EV/P001-002/proposal.md:288`). The P001-002 and P001-004 records say D1 to D12 are open (`EV/P001-002/06-REVIEW-RECORD.md:46`, `EV/P001-004/RECORD.md:51`). The status below is as recorded: open, none decided, in all 12 cases.

| ID | Decision | Status as recorded | What it blocks (as recorded) | Source |
| --- | --- | --- | --- | --- |
| D1 | Retention trigger and period | Open. Interim rule only, no period set | Expansion beyond PILOT-001 | `EV/P001-002/proposal.md:292`, `EV/P001-005/spec.md:183` |
| D2 | Meaning of "read-only/archive form" and where evidence lives | Open. Storage unspecified | A reliable retention rule | `EV/P001-002/proposal.md:293`, `EV/P001-005/spec.md:184` |
| D3 | End-of-retention handling | Open. No disposal defined | Any disposal or remediation by removal | `EV/P001-002/proposal.md:294`, `EV/P001-005/spec.md:185` |
| D4 | Classification scheme | Open. No evidence labels | Evidence labels, label-driven handling | `EV/P001-002/proposal.md:295`, `EV/P001-005/spec.md:186` |
| D5 | Who assigns labels, and when | Open. Not addressed | The usefulness of D4 | `EV/P001-002/proposal.md:296`, `EV/P001-005/spec.md:187` |
| D6 | Are role-holder names personal data for ASEP, and how are they handled | Open. E1 is relied on for new material until 2026-12-31 | A consistent pilot attestation; D4 | `EV/P001-002/proposal.md:297`, `EV/P001-005/spec.md:188` |
| D7 | Access model for evidence documents | Open. Approval authority only | D8; enforcement of any rule | `EV/P001-002/proposal.md:298`, `EV/P001-005/spec.md:189` |
| D8 | Where restricted evidence may live, including visibility | Open. Restricted items stop the work item | Handling of restricted evidence | `EV/P001-002/proposal.md:299`, `EV/P001-005/spec.md:190` |
| D9 | Permitted secret-remediation options | Open. A found secret stops the work item | Any consistent response to an exposure | `EV/P001-002/proposal.md:300`, `EV/P001-005/spec.md:191` |
| D10 | Action on the existing exposure | Open. Not touched | Closing the open issue | `EV/P001-002/proposal.md:301`, `EV/P001-005/spec.md:192` |
| D11 | Timing of decisions before expansion | Open. Not addressed | Expansion beyond PILOT-001 | `EV/P001-002/proposal.md:302`, `EV/P001-005/spec.md:193` |
| D12 | Independence of the security-owner decision and of approvals | Open. Recorded, not enforced. E2 settles no part of it | Any R2 or R3 use | `EV/P001-002/proposal.md:303`, `EV/P001-005/spec.md:194`, `EV/P001-004/RECORD.md:51` |

### The three pilot decisions

From the start record's assignments table (`EV/START-RECORD.md:29-31`).

| Decision or activity | Accountable role | Target | Status as recorded | Source |
| --- | --- | --- | --- | --- |
| Pilot completion review | ASEP project owner | 2026-12-31 | Not held. This review is an input to it. The owner's conclusion is not recorded | `EV/START-RECORD.md:29` |
| Evidence retention, classification and disposition policy | Security owner | Before expansion beyond PILOT-001 | Not decided. The backlog shows "Interim rule in place". D1 to D5 and D9 relate to it | `EV/START-RECORD.md:30`, `DOCS/DECISION_BACKLOG.md:11` |
| Identity and least-privilege model | Security owner | Before any work beyond A0 | Not decided. The backlog shows "Open" | `EV/START-RECORD.md:31`, `DOCS/DECISION_BACKLOG.md:10` |

## 8. Stale or inconsistent text found

None of these is corrected here. Each is listed with its location, what it says and what is missing.

| ID | Location | What it says | What is missing or inconsistent |
| --- | --- | --- | --- |
| S1 | `EV/INDEX.md:11` | Cites commits `6bb4704`, `3be0030` and `108610b` | These are old SHAs from before the 2026-12-04 rewrite. The map gives `2a6a482`, `990a12e` and `53cb4ba` (`EV/P001-003/RECORD.md:80-82`). The citing files were left as they were by design (`EV/P001-003/RECORD.md:86`) |
| S2 | `EV/INDEX.md:12` | Says the P001-002 branch has "nothing committed" and lists items as still open (the exception draft, the clarifications, the old-SHA citations, the rewrite record) | P001-002 was merged as `bc76c0e` (`EV/P001-003/RECORD.md:33`). The same row points to P001-003 and P001-004, which handle those items, so the row holds both the open list and its answer |
| S3 | `EV/INDEX.md:12`, `EV/INDEX.md:13`, `EV/INDEX.md:14`, `EV/INDEX.md:16` | Tool column names Claude Code with no version | The version is missing (see B3) |
| S4 | `EV/INDEX.md:12-15` | Rows for P001-002 to P001-005 | No merge commit or pull-request number is recorded in rows 12 to 15, though row 11 records one. The merges are in local history only (section 2) |
| S5 | `EV/INDEX.md:15` | Approvals column says no gate approval is recorded in the row until the review record shows it | The same row's final status says accepted at G4, and the review record shows G0 to G4. The approvals column carries no gate dates |
| S6 | `ENG/PILOT-001-brief-to-approved-plan.md:3` | "Status: Ready for team assignment" | The start record says complete as of 2026-12-03 (`EV/START-RECORD.md:5`) |
| S7 | `DOCS/DECISION_BACKLOG.md:9` | "In assignment", "Select pilot team" | The pilot team and roles are recorded (`EV/START-RECORD.md:11-16`) |
| S8 | `DOCS/PROJECT_STATUS.md:14` | "Assign a team for PILOT-001 and complete its start record" as a next step | The start record is complete (`EV/START-RECORD.md:5`) |
| S9 | `EV/P001-002/plan.md:7`, `EV/P001-002/plan.md:143`, `EV/P001-002/tasks.md:5` | "G3 is not passed" and "G3 is pending" | G3 was approved on 2026-12-04 (`EV/P001-002/06-REVIEW-RECORD.md:42`). The files are left unedited so that the approved hashes stay valid |
| S10 | `EV/P001-002/09-DECISION-NOTE.md:3` | "G3 stays pending. P001-003 stays paused." | A status update in the same file says later events were not folded in (`EV/P001-002/09-DECISION-NOTE.md:5`). G3 passed (`EV/P001-002/06-REVIEW-RECORD.md:42`) |

## 9. Options for the project owner

The agent does not recommend one. For each option it states what the baseline and the records say is needed. The project owner reviews the completion review (`ENG/PILOT-001-brief-to-approved-plan.md:62`), and the project owner's conclusion is recorded only in `06-REVIEW-RECORD.md`.

### Option 1: stop the pilot

- **What it needs.** A recorded conclusion from the project owner. The pilot document sets no stop procedure (`ENG/PILOT-001-brief-to-approved-plan.md:1-62` read; none found).
- **What follows from the records.** E1 and E2 lapse on 2026-12-31 or earlier and are not renewed (`EV/P001-004/EXCEPTION-REQUEST.md:90`). Evidence stays and is not deleted by default (`ENG/PILOT-001-brief-to-approved-plan.md:30`). What "read-only/archive form" means is open (D2, `EV/P001-002/proposal.md:293`). D1 to D12 stay open. The repository stays public unless a separate decision changes it (`EV/P001-004/EXCEPTION-REQUEST.md:99`).

### Option 2: extend the pilot

- **Duration.** The baseline sets a maximum of four weeks (`ENG/PILOT-001-brief-to-approved-plan.md:6`) and has no extension rule. The agent's reading is that a longer duration changes a baseline file. Amendments need a documented proposal, an impact assessment and project owner approval (`.specify/memory/constitution.md:28`).
- **Exceptions.** E1 and E2 lapse at expiry. A renewal is a new request (`EV/P001-004/EXCEPTION-REQUEST.md:90`). The delivery lead requests, the project owner approves, and the security owner co-approves any exception involving security, privacy, data or identity (`.specify/memory/constitution.md:26`, `ENG/ROLE_CATALOGUE.md:35`).
- **Ceilings.** Risk class R1 and autonomy A0 are the pilot's limits (`ENG/PILOT-001-brief-to-approved-plan.md:4-5`).
- **While a gate waits for a lapsed exception.** The gate stays open (`EV/P001-005/06-REVIEW-RECORD.md:36`).

### Option 3: open an expansion proposal

The completion-review condition: "Expansion to code changes requires a separate proposal, identity and evidence-retention decisions, and an updated risk assessment" (`ENG/PILOT-001-brief-to-approved-plan.md:62`).

| Condition | Where the records stand |
| --- | --- |
| A separate proposal | None exists. P001-001's later phases are proposals only and are not authorised (`EV/P001-001/04-DELIVERY-PLAN.md:7`) |
| Identity decision | Open, due before any work beyond A0 (`EV/START-RECORD.md:31`, `DOCS/DECISION_BACKLOG.md:10`) |
| Evidence-retention decision | Interim rule only, due before expansion (`EV/START-RECORD.md:30`, `DOCS/DECISION_BACKLOG.md:11`). D1 blocks expansion (`EV/P001-002/proposal.md:292`) |
| Timing of decisions | D11 is open (`EV/P001-002/proposal.md:302`) |
| Updated risk assessment | Code generation, deployment and anything above R1 are out of scope today (`ENG/PILOT-001-brief-to-approved-plan.md:22-23`). R2 needs human approval of plan and release. R3 needs a named accountable human and enhanced evidence (`ADR/ADR-005-risk-classification-and-gates.md:19-20`) |
| Role separation | D12 blocks any R2 or R3 use (`EV/P001-002/proposal.md:303`). The role catalogue does not allow the combined arrangement for R2/R3 work (`ENG/ROLE_CATALOGUE.md:36`) and adds a security reviewer for R2/R3 (`ENG/ROLE_CATALOGUE.md:23`, `ENG/ROLE_CATALOGUE.md:38`) |

## 10. Options for operating as a sole maintainer after PILOT-001 ends

This answers part (g) of the brief. It decides none of the options. All three options apply to R0/R1 work. None reaches R2/R3, production, customer or sensitive data. The role catalogue bars the combined arrangement for R2/R3 work (`ENG/ROLE_CATALOGUE.md:36`).

### The three options

| | A. Documented exception for combined roles at R0/R1 | B. Baseline amendment | C. Find an independent reviewer |
| --- | --- | --- | --- |
| **What it permits** | One person holds the roles listed, for R0/R1 work, until a stated expiry. E2 is the existing model (`EV/P001-004/EXCEPTION-REQUEST.md:58-60`). The role catalogue calls for a documented exception for conflicting roles (`ENG/ROLE_CATALOGUE.md:37`) | Whatever the amendment text says, for example a standing rule for a sole maintainer at R0/R1, with no expiry. It would change a baseline file, which sets the rule in `ENG/ROLE_CATALOGUE.md:36-37` | The normal rule: a different qualified reviewer approves the final plan whenever one is available (`ENG/ROLE_CATALOGUE.md:36`). Work then needs no exception for that approval |
| **What it does not permit** | R2/R3 work, production, credentials, any later phase, autonomy above A0 (`EV/P001-004/EXCEPTION-REQUEST.md:38`). No customer or sensitive data (`ENG/PILOT-001-brief-to-approved-plan.md:23`). It does not make an approval independent (`EV/P001-004/EXCEPTION-REQUEST.md:109`) | R2/R3 controls stay: human approval of plan and release for R2, a named accountable human and enhanced evidence for R3 (`ADR/ADR-005-risk-classification-and-gates.md:19-20`), and the security reviewer role (`ENG/ROLE_CATALOGUE.md:23`, `ENG/ROLE_CATALOGUE.md:38`) unless the amendment itself changed them. Production, customer and sensitive data fall in R2/R3 or in R3's sensitive-data limit (`ADR/ADR-005-risk-classification-and-gates.md:19-20`) | R2/R3 controls still apply in full. One reviewer does not by itself supply the security reviewer role for R2/R3 (`ENG/ROLE_CATALOGUE.md:23`). Production, customer and sensitive data stay outside R0/R1 |
| **Compensating controls available to a solo maintainer** | The twelve controls named in the E2 request, including labels on every approval and the rule that an independent reviewer is not waived (`EV/P001-004/EXCEPTION-REQUEST.md:92-105`). The three below | The same three below, written into the amended text if the owner chooses | Not needed for the sole-maintainer gap while the reviewer is available. The three below still apply when the reviewer is not |
| **Who approves it** | Requested by the delivery lead, approved by the ASEP project owner, co-approved by the security owner for security, privacy, data, identity or credentials (`.specify/memory/constitution.md:26`, `ENG/ROLE_CATALOGUE.md:35`). For a sole maintainer these are one person, so the approval is formal only (`EV/P001-004/EXCEPTION-REQUEST.md:36`). Whether to document it is a D12 decision (`EV/P001-004/EXCEPTION-REQUEST.md:114`) | A documented proposal, an impact assessment and approval by the ASEP project owner. A material amendment raises the minor version (`.specify/memory/constitution.md:28`) | The reviewer is named in the applicable record (`ENG/ROLE_CATALOGUE.md:16`). The start record provides for such a reviewer "if" one becomes available (`EV/START-RECORD.md:35`). The baseline does not say who names them |

### The compensating controls named in the brief

| Control | What exists in the records now | What it would need |
| --- | --- | --- |
| Hash-bound approvals | In use. Exception entries quote the SHA-256 of the request (`EV/P001-004/RECORD.md:55`). P001-005's G3 binds three hashes (`EV/P001-005/06-REVIEW-RECORD.md:106`). P001-006's G0 to G3 bind the brief hash (`EV/P001-006/06-REVIEW-RECORD.md`) | Nothing checks a hash at approval time except the agent. A check outside the agent would need tooling, which is outside the pilot's boundary (`ENG/PILOT-001-brief-to-approved-plan.md:22`) |
| Automated checks as the independent element | Not present. Every check so far is run by the agent that drafted the work, and the check scripts are not in the repository (`EV/P001-005/06-REVIEW-RECORD.md:111`). The records treat them as not independent | A check that the drafting agent does not write or run. That is code or CI, and code is out of scope for the pilot (`ENG/PILOT-001-brief-to-approved-plan.md:22`). It would be part of an expansion proposal |
| A recorded delay between drafting and approval | Not present. Records carry dates and not times, and several drafts were approved on the day they were written (section 3, brief-to-plan time) | A rule that sets the delay, and a field that records draft time and approval time. Neither exists in the index or the review-record format (`EV/INDEX.md:9`) |

### Related facts from the records

- The advisory session proposes wording and reads results, and the records still say nothing is independently reviewed (`EV/P001-004/RECORD.md:3`, `EV/P001-004/EXCEPTION-REQUEST.md:101`). The records do not treat it as an independent reviewer.
- E2 lapses on 2026-12-31 (section 5). Without option A, B or C in place by then, the combined arrangement is allowed only for the sponsor and delivery lead and only for PILOT-001 (`ENG/ROLE_CATALOGUE.md:36`).

## 11. Limits of this review

- **Agent-run, not independent.** The agent drafted this review and ran every check on it. The checks are in `07-CHECK-OUTPUT.md`. The script that ran them is in the scratchpad and is not in the repository.
- **Repository evidence only.** Chat exchanges that were not recorded in a file are not sources. An absence from the files is not proof that nothing happened. B6 and the missing effort and cost data are of this kind.
- **Readings.** The definitions in section 3 are the agent's reading. A different reading changes the values for revisions, required evidence and brief-to-plan time. The strict and lenient values are both shown.
- **Small samples.** 3 plans, 5 concluded items. One item changes a percentage by 20 to 33 points.
- **Time.** The records carry dates and no times. Commit and merge times are a proxy and are not the measure.
- **No judgment.** The candidates in section 4 and the observations in section 6 are listed and not judged. No option in sections 9 and 10 is recommended.
- **Nothing here approves or decides anything.** The review decides none of D1 to D12 and the three pilot decisions. It approves no exception and adopts no policy. It records no conclusion. Every decision it quotes was made by one person holding every role and was not independently reviewed.
- **Pattern checks.** The identity and secret scan shows only that the searched patterns are absent. It does not show that no other personal data is present.
- **Files not changed.** Stale text listed in section 8 is not corrected here. The index rows of other items are not edited.
