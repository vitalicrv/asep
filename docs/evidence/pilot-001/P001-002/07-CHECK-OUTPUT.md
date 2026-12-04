# P001-002 Check Output: one complete run of V-01 to V-12

**What this is.** The latest complete run of the mechanical and read checks V-01 to V-12 defined in `plan.md` (approved at G3). It was taken after the revision of `proposal.md` that applies the security owner's review dispositions of 2026-12-04 (task T019). It holds only this run, rewritten whole, as the plan requires. It replaces the run taken after the first draft (tasks T015 and T016). V-13 (human review) is not part of this file.

**Who ran it.** The A0 agent. These checks are the agent's own and are **not independent review**. They produce evidence and approve nothing.

**Limits, as the plan and the spec require.**
- A pattern search can show only that the listed patterns are absent. It cannot show that no secret or personal data is present. V-04 does not test for names or other personal data (beyond its email-address pattern) or for production identifiers.
- The read checks cover only what the reader sees. They do not show that personal data is absent. V-07 cannot establish that the alternatives are exhaustive or that the trade-offs are correct, which is for the security owner's review.
- V-05 reports each place a named person appears as a finding. It is not a pass. Role-holder names are accepted for this item under the 2026-12-04 entries in `06-REVIEW-RECORD.md`. That decision is not an exception, changes no baseline wording and leaves the open issue in `plan.md` unresolved.

**How to read the Output section.** The mechanical output below is quoted as the commands produced it. In the command lines, `<role-holder-name>` and `<account-handle>` stand for the strings that were searched, so that the lines do not repeat them. The Output section quotes the search patterns, so it is excluded from the V-04 scan. This header is scanned separately with the same patterns.

**Hashes.** The final block of the Output section gives the SHA-256 of every evidence file except this one, including the final `INDEX.md` and `01-BRIEF.md`, as they were at the time of the run. `spec.md`, `plan.md` and `tasks.md` are the G3-approved versions and must not change. This file changes no later file, so its own hash is reported separately in the hand-off.

## Output

Run date (UTC): 2026-12-04 13:44:09
Branch: pilot-001/p001-002-evidence-policy
HEAD: eda94d5   main: eda94d5

### V-01: diff boundary
$ git status --short
 M docs/evidence/pilot-001/INDEX.md
?? docs/evidence/pilot-001/P001-002/

$ git diff --name-only HEAD
docs/evidence/pilot-001/INDEX.md

$ git ls-files --others --exclude-standard
docs/evidence/pilot-001/P001-002/01-BRIEF.md
docs/evidence/pilot-001/P001-002/06-REVIEW-RECORD.md
docs/evidence/pilot-001/P001-002/07-CHECK-OUTPUT.md
docs/evidence/pilot-001/P001-002/08-DRAFT-EXCEPTION-REQUEST.md
docs/evidence/pilot-001/P001-002/09-DECISION-NOTE.md
docs/evidence/pilot-001/P001-002/checklists/requirements.md
docs/evidence/pilot-001/P001-002/plan.md
docs/evidence/pilot-001/P001-002/proposal.md
docs/evidence/pilot-001/P001-002/spec.md
docs/evidence/pilot-001/P001-002/tasks.md

$ paths in the change set NOT under docs/evidence/pilot-001/ (expect none)
(no output)

### V-02: no baseline change
$ git diff --name-only main -- docs/adr .specify/memory docs/engineering AGENTS.md CLAUDE.md
(no output)

$ git diff --name-only main -- docs ":(exclude)docs/evidence" ":(exclude)docs/adr" ":(exclude)docs/engineering"  (top-level docs/*.md)
(no output)

$ git ls-files --others --exclude-standard -- docs/adr .specify/memory docs/engineering AGENTS.md CLAUDE.md :(glob)docs/*.md
(no output)

### V-03: no specs/ directory; no non-Markdown files under the evidence area
$ Test-Path specs
False

$ Get-ChildItem docs/evidence -Recurse -File | Where Extension -ne .md  (expect none)
(no output)

$ Test-Path .github ; Test-Path CODEOWNERS  (supports the proposal statement that the repository has neither; True means present)
False
False

### V-04: credential-pattern search
Pattern list (case-insensitive, Select-String): AKIA|BEGIN [A-Z ]*PRIVATE|api[_-]?key|secret[_ ]?key|password\s*[:=]|token\s*[:=]|[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[a-z]{2,}
Source: the V-03 pattern search quoted in docs/evidence/pilot-001/P001-001/07-MECHANICAL-CHECK-OUTPUT.md. No pattern added or changed.
$ Select-String -Pattern <pattern list> over P001-002/**/*.md (except 07-CHECK-OUTPUT.md) and INDEX.md
docs\evidence\pilot-001\P001-002\plan.md:122: | V-04 | Credential-pattern search over the P001-002 files and `INDEX.md` | The same pattern search used earlier in this item, as defined by the V-03 check in `docs/evidence/pilot-001/P001-001/07-MECH

$ Select-String -Pattern <pattern list> over the header of 07-CHECK-OUTPUT.md (the output section is excluded because it quotes the patterns)
(no output)

### V-05: identifier read check (mechanical aids; the read itself is recorded in the read-check section)
$ Select-String -Pattern '\b\d{12}\b|arn:aws|amazonaws\.com|\b(?:\d{1,3}\.){3}\d{1,3}\b|\bi-0[0-9a-f]{8,}\b|\bsk-[A-Za-z0-9]{20,}|ghp_|gho_|github_pat_|xox[bp]-' (production-identifier shapes) over the same files
(no output)

$ Select-String -Pattern 'C:\\Users\\|/Users/|/home/[a-z]|\(\d{3}\)\s?\d{3}[- ]\d{4}|\b\d{3}[- ]\d{3}[- ]\d{4}\b|\+\d{1,3}[ -]\d' (profile paths, phone-like) over the same files
(no output)

$ count of lines naming the role-holder name, per file (<role-holder-name>; line text not printed)
docs\evidence\pilot-001\P001-002\01-BRIEF.md: 3
docs\evidence\pilot-001\P001-002\06-REVIEW-RECORD.md: 13
docs\evidence\pilot-001\P001-002\spec.md: 1
docs\evidence\pilot-001\INDEX.md: 2
docs\evidence\pilot-001\START-RECORD.md: 9
proposal.md: 0

$ lines naming the role-holder name, text shortened, name shown as <role-holder-name>
docs\evidence\pilot-001\P001-002\01-BRIEF.md:7: **Status:** Brief approved and classified by the product sponsor and delivery lead in chat, 2026-12-03. Both roles are held by <role-holder-name>.
docs\evidence\pilot-001\P001-002\01-BRIEF.md:21: | Stakeholders | Product sponsor, delivery lead, security owner, architecture reviewer, ASEP project owner (all <role-holder-name> for this pilot). |
docs\evidence\pilot-001\P001-002\01-BRIEF.md:26: Given by the product sponsor and delivery lead (<role-holder-name>) in chat. The approved brief text above is unchanged.
docs\evidence\pilot-001\P001-002\06-REVIEW-RECORD.md:9: | G0 | Frame: brief and R1 classification | Product sponsor, delivery lead | Approved | <role-holder-name> | 2026-12-03 | Given in chat and recorded b
docs\evidence\pilot-001\P001-002\06-REVIEW-RECORD.md:10: | G1 | Specify: scope approved | Product sponsor | Approved, scope only | <role-holder-name> | 2026-12-04 | Given in chat and recorded by the A0 agent
docs\evidence\pilot-001\P001-002\06-REVIEW-RECORD.md:11: | G2 | Design: design note, or delivery-lead design waiver for R0/R1 | Architecture reviewer; delivery lead for a waiver | Waived (no separate design 
docs\evidence\pilot-001\P001-002\06-REVIEW-RECORD.md:12: | G3 | Plan: plan and tasks approved | Delivery lead | Approved (plan and tasks, for drafting a non-binding proposal) | <role-holder-name> | 2026-12-0
docs\evidence\pilot-001\P001-002\06-REVIEW-RECORD.md:36: | 2026-12-03 | <role-holder-name> (product sponsor, delivery lead) | `01-BRIEF.md` (gate G0) | Approved | "As product sponsor, I approve the proposed 
docs\evidence\pilot-001\P001-002\06-REVIEW-RECORD.md:37: | 2026-12-04 | <role-holder-name> (product sponsor) | `spec.md` (gate G1) | Approved, scope only | "As product sponsor, I approve the P001-002 specifi
docs\evidence\pilot-001\P001-002\06-REVIEW-RECORD.md:38: | 2026-12-04 | <role-holder-name> (delivery lead) | Design phase (gate G2) | Design note waived | "As delivery lead, I waive a separate design note fo
docs\evidence\pilot-001\P001-002\06-REVIEW-RECORD.md:39: | 2026-12-04 | <role-holder-name> (delivery lead) | `01-BRIEF.md` reclassification trigger "real secrets, personal data or production credentials" (ou
docs\evidence\pilot-001\P001-002\06-REVIEW-RECORD.md:40: | 2026-12-04 | <role-holder-name> (product sponsor) | `spec.md` after G1: proposed changes P-1 (SC-002), P-2 (SC-006) and P-3 (User Story 3, Acceptanc
docs\evidence\pilot-001\P001-002\06-REVIEW-RECORD.md:41: | 2026-12-04 | <role-holder-name> (product sponsor) | `spec.md` after G1: proposed change P-4 (User Story 3 introduction, and User Story 3 Independent
docs\evidence\pilot-001\P001-002\06-REVIEW-RECORD.md:42: | 2026-12-04 | <role-holder-name> (security owner) | Role-holder names in this public repository (decision recorded in the security owner role; not a 
docs\evidence\pilot-001\P001-002\06-REVIEW-RECORD.md:43: | 2026-12-04 | <role-holder-name> (delivery lead) | `plan.md` and `tasks.md` (gate G3) | Approved | "As delivery lead, I approve the P001-002 plan and
docs\evidence\pilot-001\P001-002\06-REVIEW-RECORD.md:44: | 2026-12-04 | <role-holder-name> (security owner) | `proposal.md` (task T018), SHA-256 before revision `fcc555e8706a8738f2eba0c88b951a7f47ad146889f31
docs\evidence\pilot-001\P001-002\spec.md:117: - The product sponsor, delivery lead, security owner and project owner are all <role-holder-name> for this pilot, as recorded in `../START-RECORD.md`.
docs\evidence\pilot-001\INDEX.md:11: | P001-001 | R1 | Not used. The sponsor accepted this on 2026-12-03 (SD-3 in `02-SPECIFICATION.md`): this evidence-only item stays on `pilot-001/setup
docs\evidence\pilot-001\INDEX.md:12: | P001-002 | R1 | `docs/evidence/pilot-001/P001-002/` is the Spec Kit feature directory (`SPECIFY_FEATURE_DIRECTORY` set explicitly; no `specs/NNN-*` 
docs\evidence\pilot-001\START-RECORD.md:5: > **Status: complete as of 2026-12-03.** The A0 agent drafted this record from repository and tool facts. The role assignments, the confirmations and 
docs\evidence\pilot-001\START-RECORD.md:11: | ASEP project owner | <role-holder-name> |
docs\evidence\pilot-001\START-RECORD.md:12: | Methodology owner | <role-holder-name> |
docs\evidence\pilot-001\START-RECORD.md:13: | Product sponsor | <role-holder-name> |
docs\evidence\pilot-001\START-RECORD.md:14: | Delivery lead | <role-holder-name> |
docs\evidence\pilot-001\START-RECORD.md:15: | Architecture reviewer | <role-holder-name> |
docs\evidence\pilot-001\START-RECORD.md:16: | Security owner | <role-holder-name> |
docs\evidence\pilot-001\START-RECORD.md:29: | Pilot completion review | <role-holder-name> (ASEP project owner) | 2026-12-31 |
docs\evidence\pilot-001\START-RECORD.md:43: **Delivery lead name:** <role-holder-name> (entered by the A0 agent on the delivery lead's instruction in chat)

$ count of lines naming the account handle, per file (<account-handle>; line text not printed)
proposal.md: 0

$ Select-String -Pattern 'EXAMPLE-ONLY|placeholder' proposal.md
proposal.md:189: A secret here means a credential or similar value that must not be exposed. "Remediation" is how an exposure is handled once found. Examples in this document are syntheti
proposal.md:214: | 1 | **Prevention at source**: synthetic placeholders only, review before commit, agreed patterns checked by a person | Always useful, and the only option that avoids th
proposal.md:251: | Secret redaction | A real credential is exposed and stays live | Low (current evidence uses placeholders) | High | Revoke first (option 2); prevention at source (option
proposal.md:264: The checks are run as one complete set after drafting and again after the last revision, and their unedited output is in `07-CHECK-OUTPUT.md` [PL, Verification approach].
proposal.md:277: | Secret redaction | A drill with a synthetic placeholder: find, choose an option, record the decision and confirm the record afterwards | Drill record | A drill does not

### V-06: traceability table present for FR-001..FR-016 and SC-001..SC-007
$ rows beginning '| FR-0nn' or '| SC-00n' in proposal.md
FR-001 : row at line 429
FR-002 : row at line 430
FR-003 : row at line 431
FR-004 : row at line 432
FR-005 : row at line 433
FR-006 : row at line 434
FR-007 : row at line 435
FR-008 : row at line 436
FR-009 : row at line 437
FR-010 : row at line 438
FR-011 : row at line 439
FR-012 : row at line 440
FR-013 : row at line 441
FR-014 : row at line 442
FR-015 : row at line 443
FR-016 : row at line 444
SC-001 : row at line 445
SC-002 : row at line 446
SC-003 : row at line 447
SC-004 : row at line 448
SC-005 : row at line 449
SC-006 : row at line 450
SC-007 : row at line 451

### V-07: topic completeness
$ per topic (sections 2 to 5): required sub-parts, alternatives and options counted from the tables
Section 2. Retention :: Current position=True, Decision dimensions=True, Alternatives=True, Trade-offs=True, Decision required=True :: alternatives(rows beginning R-/C-/A-)=3 :: numbered remediation options=0
Section 3. Classification of evidence :: Current position=True, Decision dimensions=True, Alternatives=True, Trade-offs=True, Decision required=True :: alternatives(rows beginning R-/C-/A-)=3 :: numbered remediation options=0
Section 4. Access to evidence documents :: Current position=True, Decision dimensions=True, Alternatives=True, Trade-offs=True, Decision required=True :: alternatives(rows beginning R-/C-/A-)=3 :: numbered remediation options=0
Section 5. Secret redaction and remediation :: Current position=True, Decision dimensions=True, Alternatives=True, Trade-offs=True, Decision required=True :: alternatives(rows beginning R-/C-/A-)=0 :: numbered remediation options=7

$ Select-String -Pattern 'always required|required in every case|in every case|must always|always rewrite|always be rewritten' -CaseSensitive:$false proposal.md
proposal.md:210: These seven are available responses. They are not ranked and none is required in every case. Options 1 to 6 are the six categories in the spec. Option 7 is additional [SP FR-005]. Several are usually combined [J].
proposal.md:217: | 4 | **History rewriting**: remove the value from every commit and replace the branch | Exposure persists after revocation, or the value cannot be revoked and is harmful to leave readable, and the cost is accepted [J] |
proposal.md:433: | FR-005 secret redaction and remediation | Section 5 (seven options, none required in every case) |

### V-08: decision list completeness (each of D1..D12: options, if deferred, blocks, depends on)
$ parse the table rows beginning "| Dn |" in proposal.md and count empty cells
D1: cells=6 empty=0
D2: cells=6 empty=0
D3: cells=6 empty=0
D4: cells=6 empty=0
D5: cells=6 empty=0
D6: cells=6 empty=0
D7: cells=6 empty=0
D8: cells=6 empty=0
D9: cells=6 empty=0
D10: cells=6 empty=0
D11: cells=6 empty=0
D12: cells=6 empty=0

### V-11 aid: lines in proposal.md that mention the R1 class or the class and approvals of adoption
$ Select-String -Pattern 'R1|class.*adoption|adoption.*class|approvals' proposal.md
proposal.md:3: > **Non-binding draft. Not approved. Not policy.** Drafted by the A0 agent for the security owner to accept, amend or reject. It adopts no policy, decides no retention, classification, access or redaction choice, changes no baseli
proposal.md:54: | R-B. Periods by evidence category | A retention period for each classification label (topic 3): for example longer for gate approvals and decisions, shorter for working drafts. At the end of a period, evidence is archived or dis
proposal.md:83: | Effective baseline positions | (1) The pilot may contain only R0/R1 material and must not place secrets, personal data or production credentials in evidence [PB; SR attestation]. (2) ADR-005 classifies changes, and includes sens
proposal.md:85: | Worked case: names of approvers | The role catalogue says human approvals identify the approving role and person in the work item's evidence [RC assignment rules]. The phase cards say a gate is satisfied only by recorded evidenc
proposal.md:112: | Current position | Needs no new rule. Matches the pilot's R0/R1, no-sensitive-data ceiling [PB] | Treats role-holder names and an exposed credential in the same prohibited bucket, while the records already name role holders [PB;
proposal.md:145: | Effective baseline positions | (1) Pilot evidence is reviewed through the repository's normal branch and pull-request process [PB]. (2) Teams must maintain practical evidence retention and access controls [A3]. (3) Human approva
proposal.md:147: | Roles in this pilot | One person holds every human role, including security owner. The delivery lead accepted this as a documented risk for A0, R0/R1, documentation-only work, and it does not extend to R2 or R3 work [ER accepted
proposal.md:217: | 4 | **History rewriting**: remove the value from every commit and replace the branch | Exposure persists after revocation, or the value cannot be revoked and is harmful to leave readable, and the cost is accepted [J] | Changes t
proposal.md:303: | D12 | Independence of the security-owner decision and of approvals | Continue the combined-roles arrangement for R0/R1 with a named independent reviewer when available; require independence earlier; document an exception for con
proposal.md:312: - **Boundaries.** Treat any adoption as separately classified work. Do not assume this item's R1 applies to it [SP FR-011].
proposal.md:318: This is a description of a future workflow. It performs or authorises no step. Nothing in it sets the risk class or the approvals for adoption [SP FR-009, FR-011].
proposal.md:320: **Classification of adoption.** Any later adoption of a policy is classified under ADR-005 by its actual scope and impact at that time, and the approvals and evidence follow from that class. For example, scope that changes baselin
proposal.md:326: | S3. Frame adoption as its own work item | Delivery lead (classification); product sponsor (brief) | A brief and an ADR-005 classification based on actual scope and impact; a reclassification pause if scope changes [A5; PC] | A r
proposal.md:328: | S5. Plan the adoption | Delivery lead | Ordered tasks, dependencies, risks, verification; plan approval and any further approvals as the class requires [PC Plan row; A5] | Plan approved | Revise design or plan |
proposal.md:331: | S8. Adopt and learn | Release approver where the class requires it; delivery lead | Approval and adoption record; retrospective and improvement decision [PC Release and Learn rows] | Policy recorded as adopted, or the work item 
proposal.md:333: **Separation of duties.** With one person in every role, none of the approvals in S1 to S8 is independent. The combined-roles allowance applies to PILOT-001 R0/R1 work only. If adoption is classified R2 or R3 the allowance does no
proposal.md:345: | X1 | SR attestation; PB interim rules; ER (data sent to provider, attestation) versus RC assignment rules; PC gate rules; SM adapter constraints | Evidence must contain no personal data, and also human approvals must identify th
proposal.md:351: | X7 | RC assignment rules; CN Governance; ER | The combined-roles allowance is stated for the product sponsor and delivery lead and for PILOT-001 only. The role catalogue requires a documented exception for conflicting roles or i
proposal.md:355: | X11 | A5; CN Risk and control model | A change classified above R1 pauses and returns to the earliest newly required gate. Adoption of this policy is not classified by this item | **Alignment** | Met in this draft: section 9 set
proposal.md:377: | System of record for specifications, approvals and evidence | Interim rule in place (Git repository). Architecture owner. Needed before expansion beyond PILOT-001 [BL] | Archive and restricted-location options (R-C, A-B, remedia
proposal.md:439: | FR-011 classification of later adoption | Sections 9 and 1 (banner) |
proposal.md:442: | FR-014 index entry, review record, no agent approvals | Records: `INDEX.md`, `06-REVIEW-RECORD.md` |

### V-12: .specify/feature.json handling
$ Select-String -Pattern 'feature.json' 01-BRIEF.md (count of lines)
4

$ git check-ignore -v .specify/feature.json
.specify/.gitignore:6:feature.json	.specify/feature.json

$ is .specify/feature.json in the change set? (expect False)
False

### SHA-256 of each evidence file (state at the time of this run; 07-CHECK-OUTPUT.md itself is not included)
$ Get-FileHash -Algorithm SHA256 for every file under docs/evidence/pilot-001 except 07-CHECK-OUTPUT.md
ce338e0f808b727a4f006cf2cdb51af9b2f03d019152caf3bd8bf0e255d15ae7  INDEX.md
f2b60541afc392f6dc8139d5513f5cc4acdd90c6e83bf18a87a7253bafa80e77  P001-001/01-BRIEF.md
cb59e0e5c9c3590d18b7e6ae938556064e127902bc11aef144dcabd606b96520  P001-001/02-SPECIFICATION.md
b4bb963651c91adcdbcf9532db049fa04bb823abd0186f7b5238dca754dd0d73  P001-001/03-DRAFT-ADR-CONTROL-PLANE.md
845b912bd9c9244d4793dabcbac5c30e8fda35476551ceed52a28e5a74dce141  P001-001/04-DELIVERY-PLAN.md
2d167bb50ed206b3b873ed20e114fad76bf9bdb30d432acc18d26e2ac2b47741  P001-001/05-VERIFICATION-CHECKLIST.md
c16a1d541eeb03e614eefafa3a055eed933a28e70f698bb3bc86383a3e191738  P001-001/06-REVIEW-RECORD.md
8a4652c606ef51c36bb02e3a37342df8a6a93b4bb5c92d5ce4dd30f1d8b012b8  P001-001/07-MECHANICAL-CHECK-OUTPUT.md
946bf6b4370b2c8a9d50b45f65cf12bc78b3b08bfb0269cb8a8b7bb6fe2b71cd  P001-002/01-BRIEF.md
e50e14f6da662993f3dc5ebd87ab3e1c42c92ca61967b327fba880c97c44dcd0  P001-002/06-REVIEW-RECORD.md
f4ad7c98383fb9c809798726eae166e8e6d2f5488dc724b2fd3a842c60daa14f  P001-002/08-DRAFT-EXCEPTION-REQUEST.md
a8fd95f9625281c48538a53917037c35f96158805014800f01fac78af35ee8c4  P001-002/09-DECISION-NOTE.md
3b2307c7a60de581761b4b64f00f5c2bc20a22502176f70fbfa3479cad6c22e9  P001-002/checklists/requirements.md
b6e0aa47f1ecaefc6f06c6722021f290ecb86dd8db46cb108f90f767cd3ae162  P001-002/plan.md
08987b0ec95bb5056d7826607558f071a81c6600c88e5bd4320d827ad9eb66c5  P001-002/proposal.md
96d26c46c60fd8d4c91a757e9688f3af8c64b3ce63022ec8b44af9cec338a399  P001-002/spec.md
73ed01f13017337c5362e371e0aa09c6496d28d60259e26daeec5f3e19182971  P001-002/tasks.md
ebf9c9878e6f694165513a954eeca003bb3d3626cd9ba744ff4bdc0a619c7006  START-RECORD.md

---

## Read-check records (V-05, V-09, V-10, V-11) and result summary

This part is the agent's record of what it read and found. It is not tool output. The mechanical output above is unedited.

**What changed since the previous run (first draft, 2026-12-04, `proposal.md` SHA-256 `fcc555e8…1575`).** Task T018 added one entry to the disposition log of `06-REVIEW-RECORD.md` (security owner's review dispositions, verbatim). Task T019 revised `proposal.md` on those dispositions only: the status row in section 1; context rows in sections 2.1 and 4.1 (owner's stated plan, new assumption AS-7); section 4.4, D12, X7 and the section 9 separation-of-duties paragraph (role catalogue exception rule, none exists, option under D12); candidate C-1 (agreement condition, still a candidate); the 5.4 and AS-4 confirmation that the worked example is accurate. The P001-002 row of `INDEX.md` records only that dispositions were given and revisions applied. `spec.md`, `plan.md` and `tasks.md` are unchanged and match the G3 hashes.

### Result summary

| Check | Result | Notes |
| --- | --- | --- |
| V-01 diff boundary | Pass | The change set is `INDEX.md` (modified) and the untracked `P001-002/` files. Every path is under `docs/evidence/pilot-001/` |
| V-02 no baseline change | Pass | No difference from `main` in `docs/adr`, `.specify/memory`, `docs/engineering`, top-level `docs/*.md`, `AGENTS.md` or `CLAUDE.md`. `main` and `HEAD` are the same commit |
| V-03 no `specs/`, no non-Markdown files | Pass | `specs/` is absent. No non-`.md` file under `docs/evidence`. The repository has no `.github` directory and no `CODEOWNERS` file |
| V-04 credential-pattern search | Pass, with one match explained (agent's judgement) | One match, in `plan.md` line 122, in the text that describes the V-04 check and names a pattern. It is not a credential and it is not a labelled placeholder. The approved `plan.md` is not edited. The P001-001 run had the same kind of match, in its checklist row, and treated it the same way. This is a judgement call and the delivery lead may read it differently. No match in `proposal.md`. No match in this file's header. The search does not test for names or other personal data (beyond its email-address pattern) or for production identifiers |
| V-05 identifier read check | Findings, not a pass | See below |
| V-06 traceability | Pass | All of FR-001 to FR-016 and SC-001 to SC-007 have a row in section 12.3 of `proposal.md` |
| V-07 topic completeness | Pass | Sections 2 to 5 each have the five parts. Sections 2, 3 and 4 have three alternatives each. Section 5 has seven numbered options. The only search hits for "in every case" are statements that no option is required in every case, and the description of option 4. No wording makes history rewriting always required. This is a read check. It cannot establish that the alternatives are exhaustive or that the trade-offs are correct |
| V-08 decision list completeness | Pass | D1 to D12 each have options, consequence of deferring, what it blocks and dependencies, with no empty cell |
| V-09 citation sample | Pass for the sample | 50 of 50 sampled claims are cited or labelled, and each cited source was opened. See below |
| V-10 baseline alignment | Findings, not a pass | See below |
| V-11 adoption wording | Pass | See below |
| V-12 `feature.json` handling | Pass | `01-BRIEF.md` has 4 lines about it. It is ignored by `.specify/.gitignore:6`. It is not in the change set |

### V-05: findings

**Example secrets.** The only example credential-like string in `proposal.md` is `EXAMPLE-ONLY-NOT-A-REAL-CREDENTIAL` in section 5, labelled as a synthetic placeholder. No other example appears in the P001-002 files. Lines read: all of `proposal.md` while drafting, the passages changed in the T019 revision after editing, and the lines listed by the placeholder search above.

**Production identifiers.** The shape search found none (12-digit account numbers, ARNs, hosting domains, IP addresses, instance identifiers, token prefixes). Reading the P001-002 files found none. Observation: `INDEX.md` cites short commit identifiers of the repository's own history. They identify repository commits, not production systems, and they are stale after the 2026-12-04 history rewrite (open, proposal section 10 item X10).

**Other identifying strings.** No email address, account handle, user-profile path or phone-like number was found in the P001-002 files or `INDEX.md`.

**Named persons.** Each place is a finding. Each is a role holder or approver named in that role, so each is "accepted under the 2026-12-04 decision". No person who is not a role holder or approver was found.

| File | Lines naming the role holder | Context read |
| --- | --- | --- |
| `P001-002/01-BRIEF.md` | 3 | Status line, stakeholders row, clarifications heading |
| `P001-002/06-REVIEW-RECORD.md` | 13 | Gate table approver cells and disposition-log reviewer cells (one more than the previous run: the T018 entry) |
| `P001-002/spec.md` | 1 | Assumptions line on who holds the roles |
| `INDEX.md` | 2 | Approver cells for P001-001 and P001-002 |
| `START-RECORD.md` (evidence area) | 9 | Role assignments, pilot completion review owner, delivery lead name |
| `P001-002/proposal.md`, `plan.md`, `tasks.md`, `08-DRAFT-EXCEPTION-REQUEST.md`, `09-DECISION-NOTE.md`, `checklists/requirements.md` | 0 | The proposal and the other drafts use roles, not names |

This run covered the P001-002 files, `INDEX.md` and `START-RECORD.md`. It did not scan the P001-001 files, which also name role holders and are already on `main`. The delivery lead's and the security owner's 2026-12-04 decisions on names are an acceptance for this item. They are not an exception, they change no baseline wording and they do not resolve the open issue in `plan.md`. A pattern search and a read check cannot show that personal data is absent.

### V-09: claim-review sample

The sample is the first five substantive claims in document order for each of sections 2 to 11, per `plan.md`. "Source opened" means the cited source was read in this session. Every cited baseline document was read in full this session (constitution, ADR-003, ADR-004, ADR-005, role catalogue, phase cards, Spec Kit mapping, autonomy model, glossary, backlog, pilot brief-to-plan, start records, index, spec, plan, review record, decision note). Outcome: the cited source says what is claimed (OK), or the claim is labelled the agent's judgement or an assumption (Labelled).

| Section | # | Claim (shortened) | Citation or label | Source opened | Outcome |
| --- | --- | --- | --- | --- | --- |
| 2 | 1 | The interim rule, quoted | PB | Yes | OK (verbatim) |
| 2 | 2 | Evidence under `docs/evidence/pilot-001/`, indexed, reviewed by pull request; the repository is the pilot's system of record | PB; BL | Yes | OK |
| 2 | 3 | Evidence is linked to the change; teams must maintain practical retention and access controls | A3 | Yes | OK |
| 2 | 4 | The security owner decides, before expansion beyond PILOT-001 | BL; SR | Yes | OK |
| 2 | 5 | The sources give no period, no trigger beyond the completion review, and no meaning of "read-only/archive form" | J | Yes | Labelled |
| 3 | 1 | Labels describe sensitivity and are separate from the R0 to R3 classes | A5; BR; SP | Yes | OK |
| 3 | 2 | Illustrative labels are words, not letters | J | Yes | Labelled |
| 3 | 3 | No interim classification scheme exists; the glossary has no such term | PB; GL | Yes | OK |
| 3 | 4 | Effective baseline positions: pilot prohibition, ADR-005 classifies changes and names sensitive data under R3, glossary definition | PB; SR; A5; GL | Yes | OK |
| 3 | 5 | The security owner is accountable for evidence classification | RC | Yes | OK |
| 4 | 1 | "Access" is documents only; the identity model is separate and needed before agent execution beyond A0 | BR; BL; SR | Yes | OK |
| 4 | 2 | No interim access rule exists | J | Yes | Labelled |
| 4 | 3 | Review by pull request; access controls required; approvals identify the person; agents cannot approve gates | PB; A3; RC; PC; AM | Yes | OK |
| 4 | 4 | The delivery lead may not delegate a required human gate to an agent | PC; RC | Yes | OK |
| 4 | 5 | One person holds every role, accepted as a documented risk for A0 R0/R1 and not for R2/R3 | ER; RC | Yes | OK |
| 5 | 1 | Examples must be synthetic, labelled placeholders | SP FR-012 | Yes | OK |
| 5 | 2 | No interim remediation rule exists | J | Yes | Labelled |
| 5 | 3 | Effective baseline: no secrets in evidence; none to the provider; A0 uses no credentials; not deleted by default; no weakening without an exception | PB; SR; ER; AM; A4 | Yes | OK |
| 5 | 4 | The sources do not say what to do when a secret is found; "not deleted by default" is a default | J | Yes | Labelled |
| 5 | 5 | Options 1 to 6 are the six categories in the spec | SP FR-005 | Yes | OK |
| 6 | 1 | The risks of the work item itself are in the plan | PL | Yes | OK |
| 6 | 2 | Retention: the interim rule becomes the de facto policy; mitigation uses the start record's due date | SR; J | Yes | OK |
| 6 | 3 | Retention: a period conflicts with law; law takes precedence | CN; AS-5 | Yes | OK |
| 6 | 4 | Retention: disposal inside Git history breaks citations | J | Yes | Labelled |
| 6 | 5 | Classification: inconsistent labels give false confidence | J | Yes | Labelled |
| 7 | 1 | Checks run as one complete set after drafting and after the last revision, output in `07-CHECK-OUTPUT.md` | PL | Yes | OK |
| 7 | 2 | The checks V-01 to V-12 cover the listed areas | PL | Yes | OK |
| 7 | 3 | V-13 is human review | PL | Yes | OK |
| 7 | 4 | A pattern search shows only that the listed patterns are absent | SP SC-006 | Yes | OK |
| 7 | 5 | The read checks cover only what the reader sees | SP SC-006 | Yes | OK |
| 8 | 1 | Each decision names options, consequence, blocks and dependencies; nothing is decided | SP FR-008 | Yes | OK |
| 8 | 2 | D1: if deferred, the interim rule continues; blocks expansion beyond PILOT-001 | PB; BL | Yes | OK |
| 8 | 3 | D2: "archive form" stays undefined | J | Yes | Labelled |
| 8 | 4 | D3: no route to remove a record that should not be kept | J; PB | Yes | Labelled |
| 8 | 5 | D4: evidence is judged only against the prohibition list | PB | Yes | OK |
| 9 | 1 | The plan performs or authorises no step and sets no class or approvals | SP FR-009, FR-011 | Yes | OK |
| 9 | 2 | Adoption is classified by actual scope and impact under ADR-005; R1 does not carry over; uncertain classification defaults higher | A5; SP; BR | Yes | OK |
| 9 | 3 | S1: review disposition recorded in the review record; delivery lead's security and privacy check | RR; PL | Yes | OK |
| 9 | 4 | S2: decisions D1 to D12 recorded by the security owner | section 8 | Yes | OK |
| 9 | 5 | S3: classification pause if scope changes | A5; PC | Yes | OK |
| 10 | 1 | Law takes precedence and the stricter control prevails | CN; A4 | Yes | OK |
| 10 | 2 | X1: the no-personal-data rules conflict with the approver-identity rules; the term is undefined | SR; PB; ER; RC; PC; SM | Yes | OK |
| 10 | 3 | X2: practical retention and access controls are required but not defined | A3 | Yes | OK |
| 10 | 4 | X3: "read-only/archive form" is undefined and nothing enforces it | PB; V-03 output | Yes | OK |
| 10 | 5 | X4: ADR-005 classifies changes; the security owner owns evidence classification; no scheme exists | A5; RC | Yes | OK |
| 11 | 1 | The proposal depends on or borders the listed decisions and decides none | SP FR-015 | Yes | OK |
| 11 | 2 | Identity model: open, security owner, before agent execution beyond A0 | BL; SR | Yes | OK |
| 11 | 3 | System of record: interim Git rule, architecture owner | BL | Yes | OK |
| 11 | 4 | Cross-repository governance: open, architecture owner, before a multi-repository pilot | BL | Yes | OK |
| 11 | 5 | Baseline distribution: open, platform owner, before multi-repository adoption | BL | Yes | OK |

The T019 revision added claims later in each section than the first five, so this sample is unchanged by it. The revision's new claims were therefore read separately:

| Where | Claim (shortened) | Citation or label | Source opened | Outcome |
| --- | --- | --- | --- | --- |
| Section 1, status row | The security owner recorded review dispositions on 2026-12-04; they are not D1 to D12 decisions, adoption or an exception | RR | Yes (T018 entry) | OK |
| 2.1 and 4.1, owner's stated plan | Public now, private fork if ASEP is deployed to an organisation AWS account; context only; bears on D2 and D8 | RR T018 entry; AS-7 | Yes | OK |
| 4.4 and section 9 | Conflicting roles outside the pilot rule require a documented exception | RC assignment rules (`ROLE_CATALOGUE.md` line 37) | Yes | OK (read in full) |
| 4.4, D12 and X7 | None exists | RR T018 entry (the owner's statement) | Yes | OK. The agent did not verify this independently beyond finding no such document in the evidence area |
| 4.4 | An exception needs the project owner's approval and, for security or privacy matters, the security owner's co-approval | RC; CN Governance | Yes | OK |
| 4.4 | Held by one person, it would be approved by the same person and so formal only | J | Yes | Labelled |
| Section 10, C-1 | Condition that the people named have agreed to it; still a candidate, applied to no file | RR T018 entry | Yes | OK |
| 5.4 and AS-4 | The security owner confirmed the worked example as accurate | RR T018 entry | Yes | OK. The confirmation is the owner's. The agent did not re-check the facts of the rewrite |

No sampled claim was unlabelled or uncited, so no section needed a full review. This is a sample, not a full check of every claim. It confirms citations exist and that the sampled sources say what is claimed.

### V-10: baseline alignment

Compared `proposal.md` with ADR-003, ADR-005, the constitution, the interim rule in `PILOT-001-brief-to-approved-plan.md` and the decision-backlog rows. Result: section 10 lists 12 items: 1 conflict (X1), 7 gaps (X2, X3, X4, X6, X7, X8, X10), 1 tension (X5), 1 dependency (X9) and 2 alignment points (X11, X12). X7 was revised in T019 to cite the role catalogue's documented-exception rule and the owner's statement that none exists; its kind and the item count are unchanged. No further conflict was found between the proposal's options and the compared sources. Candidate baseline wording (C-1, C-2) is marked as a candidate and applied to no file (V-02 confirms no baseline change). The delivery lead and security owner have not reviewed these findings.

### V-11: adoption wording

Lines read: the banner, section 8.2, section 9 and its table, and the other lines listed by the V-11 aid above. No line sets the risk class or the approvals for adoption. The mentions of R1 are the pilot's ceiling, a statement that this item's R1 does not carry over, or the combined-roles allowance. The mention of R2 or R3 is conditional ("if adoption is classified R2 or R3"). Section 9, stage S5, says "plan approval and any further approvals as the class requires". The T019 additions (D12 exception option, X7, section 4.4, section 9 separation-of-duties sentence) name no class and no approvals for adoption. The D12 mention of R0/R1 restates the pilot rule.
