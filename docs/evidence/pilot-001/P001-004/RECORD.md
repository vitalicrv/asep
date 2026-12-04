# P001-004 Combined Exception Request: record

> **Status: exception approved on 2026-12-04 for E1 and E2, expires 2026-12-31. Not independent. This record records the exception only.** The A0 agent drafted `EXCEPTION-REQUEST.md` and this record on 2026-12-04. Requests and approvals are recorded in section 5, against the SHA-256 of `EXCEPTION-REQUEST.md` given there. The exception takes effect only from the approval date, 2026-12-04. It applies to new material only. Nothing here changes baseline wording or approves a gate. One person holds every human role, so nothing in this item is independently reviewed.

## 1. Scope and classification

- **What this item does.** It drafts one exception request, `EXCEPTION-REQUEST.md`, for the delivery lead to request and for the ASEP project owner and the security owner to approve or reject. It covers two baseline conflicts as two separately decidable controls: E1 (the personal-data statements) and E2 (the combined-roles rule). It records the outcome in section 5. It changes no baseline text.
- **What it does not do.** It edits no P001-001, P001-002 or P001-003 file, no baseline file (`docs/adr`, `docs/engineering`, the constitution, top-level docs), no retained check output and no 2026-12-04 record. The unsigned draft `P001-002/08-DRAFT-EXCEPTION-REQUEST.md` stays unchanged. Only the two files in this folder and edits to the P001-004 row and the P001-002 pointer sentence in `INDEX.md` are added.
- **Class and autonomy.** R1, A0, documentation only. Proposed by the advisory session and adopted by the delivery lead on 2026-12-04 (statement S1 and the reply in section 4). Reasoning, paraphrased from the advisory session's instructions: the subject is security, privacy and role separation, so R0 is not available. The exception is time-bounded and reversible, is documentation only, is non-production, and stays inside the repository boundary. The uncertainty about R1 versus higher was considered. R1 was proposed because the exception is limited to R0/R1 work and expires.
- **Tool / provider / model.** Claude Code (Claude desktop app) / Anthropic / `claude-sonnet-5-5`. Autonomy A0. The agent did not record the Claude Code version for this item. Spec Kit 1.4.7 `claude` integration is configured, and no Spec Kit command was run (Spec Kit path "Not used").
- **Combined roles.** One person holds every human role that the start record lists, including ASEP project owner, product sponsor, delivery lead and security owner. Nothing here is independently reviewed.
- **Identifier.** The id P001-004 was not used earlier for any other item. A later specification item takes the next free id.

## 2. What changed from the 08 draft

| Element | Handling | Why |
| --- | --- | --- |
| Controls | Changed: one request with two controls, E1 and E2, each decidable alone. 08 covered only the personal-data conflict | The role catalogue's combined-roles rule needs a documented exception too (`ROLE_CATALOGUE.md` lines 36 and 37), and none exists (T018 entry) |
| E1 control statements | Changed: adds `START-RECORD.md` line 36 (data sent to the provider) to the two baseline statements | That line forbids personal data going to the provider, which reads the named records |
| E1 scope | Kept: name, role, date, under `docs/evidence/pilot-001/`. Changed: adds the name in commit name fields and GitHub-generated merge text naming an account handle. Changed: out-of-scope account handles no longer have the 08 carve-out ("except where an approval cannot otherwise be identified") | The 2026-12-04 decisions and the history rewrite made 08's Part B boundary stale. Account handles in documents stay out of scope without exception |
| Part B (existing exposure, counts, options) | Dropped. Replaced by one statement that existing files, history and visibility are neither covered nor decided | The counts describe history before the rewrite. The request must not rule out or authorise any action on existing material |
| Publication-gate control (08 A6.4) | Dropped. Replaced by a statement of the security owner's recorded plan to keep the repository public, and that no visibility change is requested | The gate assumed an open visibility decision |
| Owner, expiry, data minimisation, visibility of use, honest checks, provider data, stop rule, review at expiry, independent reviewer | Kept, with wording updated | Still apply |
| New compensating controls | Added: formal-approval labelling, drafted-wording labelling, limits of E2, independent-reviewer rule not waived | They answer the same-person risk and the E2 extension |
| Same-person section | Changed: now covers both controls and says the approvals are a record of a decision, not independent challenge | E2 makes the same-person fact part of the request itself |
| Approval fields table | Dropped. Replaced by one line pointing to this record | The request text must be hash-bound and carry no status that changes after approval |
| D12 | Not decided. The request records nothing about D12 as decided | Answer (3) in S8 states that approving this exception settles no part of D12 |

## 3. Open decisions for the user: answered

The six questions below were open when the request was drafted. The delivery lead answered them in statement S8 (section 4).

1. Should E2 be a separate approval from E1, as drafted, or be combined into one approval?
2. Should the commit name fields and GitHub-generated merge text stay in E1's scope?
3. Should approving this exception settle the documented-exception part of D12?
4. Is 2026-12-31 the right expiry?
5. Is a location other than `docs/evidence/pilot-001/P001-004/` wanted? The baseline has no exception register or template, so this location is a drafting choice.
6. Does the delivery lead adopt R1, A0 as the classification of this item (section 1)?

## 4. Decisions log

Provenance. The wording of S1 and S8 below was presented to the user by the advisory session and was not typed by the user. The reply is the user's own words, typed by the user. Date: 2026-12-04 (system date).

An earlier Phase C message of 2026-12-04 held an unfilled placeholder where the reply belongs. The agent stopped and recorded nothing on it. The reply below was given in a later message.

The user's reply, verbatim: "Yes to S1 to S8. Go ahead with Part 3." It was given with the quoted SHA-256 `58dd2816b0f131cb2339f4f144c507c79bef797b649fe113c31f3e5acc5fd64e`, which matched `EXCEPTION-REQUEST.md` on disk before anything was recorded. The reply is taken as a "Yes" to each of S1 to S8. "Go ahead with Part 3" is an instruction to the agent and not a statement.

| Date | Role | Statement (verbatim; wording presented by the advisory session, not typed by the user) | Disposition |
| --- | --- | --- | --- |
| 2026-12-04 | Delivery lead (classification), S1 | "As delivery lead, I classify work item P001-004 as R1, A0, documentation only. This was decided by one person holding every role and was not independently reviewed." | Given. Reply (own words), verbatim: "Yes to S1 to S8. Go ahead with Part 3." R1 and A0 adopted |
| 2026-12-04 | Delivery lead (answers to the section 3 questions), S8 | "(1) E1 and E2 stay separate approvals. (2) The commit name fields and GitHub-generated merge text stay in E1's scope. (3) Approving this exception does not settle any part of D12, which stays open. (4) The expiry is 2026-12-31. (5) The location stays docs/evidence/pilot-001/P001-004/. (6) R1 and A0 are adopted, as in S1." | Given. Reply (own words), verbatim: "Yes to S1 to S8. Go ahead with Part 3." |

## 5. Requests and approvals

Each entry below is bound to `docs/evidence/pilot-001/P001-004/EXCEPTION-REQUEST.md` with SHA-256 `58dd2816b0f131cb2339f4f144c507c79bef797b649fe113c31f3e5acc5fd64e`, which each statement also quotes. Any later edit to that file voids these entries. Date of every entry: 2026-12-04 (system date). Statement S3 was presented as "the same as S2, with control E2 in place of control E1", so its text below is S2 with that substitution. Each statement was presented by the advisory session and was not typed by the user. The user's reply to each, in their own words, verbatim: "Yes to S1 to S8. Go ahead with Part 3."

| Date | Role | Statement (verbatim; presented by the advisory session) | Disposition |
| --- | --- | --- | --- |
| 2026-12-04 | Delivery lead (request, E1), S2 | "As delivery lead, I request control E1 of the exception request in docs/evidence/pilot-001/P001-004/EXCEPTION-REQUEST.md, SHA-256 58dd2816b0f131cb2339f4f144c507c79bef797b649fe113c31f3e5acc5fd64e. I confirm myself as exception owner and 2026-12-31 as the expiry. This was decided by one person holding every role and was not independently reviewed." | Requested. Reply "Yes to S1 to S8. Go ahead with Part 3." |
| 2026-12-04 | Delivery lead (request, E2), S3 | "As delivery lead, I request control E2 of the exception request in docs/evidence/pilot-001/P001-004/EXCEPTION-REQUEST.md, SHA-256 58dd2816b0f131cb2339f4f144c507c79bef797b649fe113c31f3e5acc5fd64e. I confirm myself as exception owner and 2026-12-31 as the expiry. This was decided by one person holding every role and was not independently reviewed." | Requested. Reply "Yes to S1 to S8. Go ahead with Part 3." |
| 2026-12-04 | ASEP project owner (approval, E1), S4 | "As ASEP project owner, I approve control E1 of the exception request in docs/evidence/pilot-001/P001-004/EXCEPTION-REQUEST.md, SHA-256 58dd2816b0f131cb2339f4f144c507c79bef797b649fe113c31f3e5acc5fd64e, as scoped in section 2 of that file. It is a bounded waiver of the three named personal-data statements for role-holder names, roles and dates in new material, with the commit name fields and GitHub-generated merge text, until 2026-12-31 or an earlier dated end by the exception owner. It is not a baseline change. It does not cover existing files, history or repository visibility, and it decides none of D1 to D12. The approval is formal and is not independent challenge. This was decided by one person holding every role and was not independently reviewed." | Approved. Reply "Yes to S1 to S8. Go ahead with Part 3." |
| 2026-12-04 | ASEP project owner (approval, E2), S5 | "As ASEP project owner, I approve control E2 of the exception request in docs/evidence/pilot-001/P001-004/EXCEPTION-REQUEST.md, SHA-256 58dd2816b0f131cb2339f4f144c507c79bef797b649fe113c31f3e5acc5fd64e, as scoped in section 2 of that file. It extends the combined-roles arrangement to the six roles listed in the request, for PILOT-001 R0/R1 work at A0, until 2026-12-31 or an earlier dated end by the exception owner. It does not extend to R2/R3 work, production, credentials or any later phase. It does not waive the rule that a different qualified reviewer approves the final plan whenever one is available. My approval of E2 cannot make itself independent. It is not a baseline change and decides none of D1 to D12. This was decided by one person holding every role and was not independently reviewed." | Approved. Reply "Yes to S1 to S8. Go ahead with Part 3." |
| 2026-12-04 | Security owner (co-approval, E1), S6 | "As security owner, I co-approve control E1 of the exception request in docs/evidence/pilot-001/P001-004/EXCEPTION-REQUEST.md, SHA-256 58dd2816b0f131cb2339f4f144c507c79bef797b649fe113c31f3e5acc5fd64e, on the terms in my statement S4 above, because it involves privacy, data and identity. This was decided by one person holding every role and was not independently reviewed." | Co-approved. Reply "Yes to S1 to S8. Go ahead with Part 3." |
| 2026-12-04 | Security owner (co-approval, E2), S7 | "As security owner, I co-approve control E2 of the exception request in docs/evidence/pilot-001/P001-004/EXCEPTION-REQUEST.md, SHA-256 58dd2816b0f131cb2339f4f144c507c79bef797b649fe113c31f3e5acc5fd64e, on the terms in my statement S5 above, because it involves security and role separation. This was decided by one person holding every role and was not independently reviewed." | Co-approved. Reply "Yes to S1 to S8. Go ahead with Part 3." |

Outcome. E1 and E2 each have a request, a project owner approval and a security owner co-approval. The exception takes effect only from 2026-12-04 and expires 2026-12-31 (or an earlier dated end by the exception owner). It covers new material only. It changes no baseline text, does not cover existing files, history or repository visibility, approves no gate and settles no part of D12. All entries were made by one person holding every role and are not independently reviewed. S2 to S7 confirm the exception owner as the delivery lead.

## 6. Verification

Run on 2026-12-04 by the agent against the working tree of branch `pilot-001/p001-004-exception-request`, cut from `main` at `87043680a29b8e73e38db3b017dacd8ac37a9984`. Re-run before the commit.

- `main` was at that SHA after `git fetch`, and the working tree was clean before the branch was cut.
- `INDEX.md` listed P001-001 to P001-003, so P001-004 was the next free id.
- The SHA-256 of `EXCEPTION-REQUEST.md` on disk matched the hash quoted in the user's message before anything was recorded.
- The changed files are `docs/evidence/pilot-001/INDEX.md`, `docs/evidence/pilot-001/P001-004/EXCEPTION-REQUEST.md` and `docs/evidence/pilot-001/P001-004/RECORD.md`. No baseline, ADR, constitution, P001-001, P001-002 or P001-003 file changed (`git diff --name-status main`).
- A pattern search of the changed files found no email-address pattern, no at-sign token, no employer name or domain, no account handle and no user-profile path.
- The passages quoted from baseline files were compared with the files on disk and match.
- `EXCEPTION-REQUEST.md` contains no approval wording, no empty signature field and no date of approval. Its only dates are 2026-12-04, cited for existing records, and the 2026-12-31 expiry.
- The SHA-256 of each committed file is given in the handoff report and the pull request description, because a file cannot contain its own hash. A later edit to `EXCEPTION-REQUEST.md` voids the approvals above.

Limits: a pattern search shows only that those patterns are absent. It does not show that no other personal data is present, and role-holder names remain by acceptance. The agent did not re-derive the 2026-12-04 records and relied on the files as read. The statements were presented by the advisory session and the reply was taken as given in the user's message. This item was not independently reviewed.
