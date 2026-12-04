# P001-003 Records Correction

> **Status: drafted by the A0 agent on 2026-12-04. Adopted by the delivery lead on 2026-12-04 as evidence for a records correction (see the adoption line in section 5).** This is a non-binding record. It decides nothing, approves no gate, is not an exception and changes no baseline wording. Sections 1 to 4 and 6 record facts. Section 5 is the clarification text the delivery lead adopted. One person holds every human role, so nothing in this item is independently reviewed.

## 1. Scope and classification

- **What this item does.** It corrects and completes records for P001-001 and P001-002: the merge record, the record of the 2026-12-04 history rewrite, a map from old to new commit SHAs, and a draft of dated clarifications for statements that the artefacts contain no personal data. It changes no policy.
- **What it does not do.** It edits no P001-001 or P001-002 file, no baseline file (`docs/adr`, `docs/engineering`, the constitution, top-level docs) and no retained check output. It changes no SHA citation in those files. Only this file and one new row and two pointer sentences in `INDEX.md` are added.
- **Class and autonomy.** R1, A0, documentation only.
- **Tool / provider / model.** Claude Code (Claude desktop app) / Anthropic / `claude-sonnet-5-5`. Autonomy A0. The agent did not record the Claude Code version for this item. Spec Kit 1.4.7 `claude` integration is configured, and no Spec Kit command was run (Spec Kit path "Not used").
- **Combined roles.** One person (Vitalii Sinkevych) holds every human role, including ASEP project owner, product sponsor, delivery lead and security owner. Nothing here is independently reviewed.
- **Identifier.** The id P001-003 was earlier used in conversation for a planned ASEP v1 specification item that was never started and has no evidence record. Its branch and worktree were removed on 2026-12-04. This item uses the id. A later specification item takes the next free id.

### Classification provenance

The wording below was presented to the user by the advisory session. It was not typed by the user. Only the replies are the user's own words.

1. Wording presented to the user by the advisory session: "Do you classify this as R0 or R1 and run it with a short record, or give it a full brief, spec and plan like P001-001 and P001-002? I'd say R0 with a short record." The user's reply, verbatim: "R0 with a short record".
2. Correction presented by the advisory session: this item records an irreversible rewrite and corrects personal-data statements, and the P001-002 brief held that R0 is not available when the subject is security, privacy or data governance; so classify R1 with the same short record. The rewrite wording presented by the advisory session is quoted in section 3. The question presented was: "Do you adopt R1 for both, using the wording above?" The user's reply, verbatim: "Yes, R1 for both".

The item is therefore R1. The second reply supersedes the first ("R0 with a short record"). The rewrite is classified R1 after the fact (section 3).

## 2. Merge record

Read from `git log --merges` on `main` at `bc76c0e` on 2026-12-04. The merge messages name a GitHub account handle, which is not reproduced here.

| PR | Merge commit on `main` | Merged (UTC) | Note |
| --- | --- | --- | --- |
| PR 1 (P001-001 setup) | `53cb4ba81fc635b0aaa51a9017dba1cced02f0cf` | 2026-12-03 | Old SHA before the rewrite: `108610be92671bcc6361734d1191f9f597ffc59d` |
| PR 2 (P001-001 merge record) | `eda94d52816fb04cef792addf9909d937b7d49b8` | 2026-12-03 | Old SHA before the rewrite: `a227aacc588045f7504322cba8ee1c23d3021c13` |
| PR 3 (P001-002 evidence policy) | `bc76c0e44279f577aeb8c00663ff983e5ae50691` | 2026-12-04 | Created after the rewrite, so it has no old SHA |

P001-002 was merged into `main` on 2026-12-04 as `bc76c0e` (PR 3). `INDEX.md` still describes the P001-002 branch as "nothing committed". That text is left as it was, and this record is the correction.

## 3. History rewrite record

Facts, from the user's account in chat on 2026-12-04 and from the map file named in section 4.

- **Date.** 2026-12-04, separately from P001-002.
- **What was replaced.** Two email addresses in the author and committer fields of the 8 commits that then made up `main`, replaced with GitHub's no-reply address. No address is reproduced here.
- **What was not changed.** File trees, commit messages, dates and names (8 of 8 trees identical). Role-holder names remain in files and in commit name fields. The two merge-commit messages that name an account handle were not changed. Later commits (`4c0b5da` and `bc76c0e`) were made after the rewrite.
- **Who decided.** The user, in chat, as delivery lead, project owner and security owner. One person holding every role. Not independently reviewed.
- **How it was verified.** A map file pairs each old and new commit and records four comparison results per pair (tree, message, names/dates/subject, parents). All four are true for 8 of 8 pairs. The agent for this item relied on that map and did not re-run the comparison.
- **Backup.** A backup was taken before the rewrite and is kept outside the repository. Its path is deliberately not recorded.
- **Force-push.** `main` was force-pushed. No other branch or GitHub setting is recorded as changed here.
- **Limits.**
  - Pull-request refs still reach old commits. `git ls-remote origin` on 2026-12-04 shows `refs/pull/1/head` at `3be0030` and `refs/pull/2/head` at `628d042`, both old SHAs in the map, and their ancestors are old commits (an inference from the history, not separately fetched). Whether GitHub serves other old SHAs by hash was not checked.
  - Clones, forks and caches made while the repository was public cannot be counted. At the last recorded check (P001-002 `09-DECISION-NOTE.md`) there were no forks, stars or watchers, after about one day of public life. That lowers the likelihood of copies and does not prove there are none.
  - Role-holder names remain in the repository and are accepted (see section 5 and the P001-002 review record).

### Classification of the rewrite

Wording presented by the advisory session (not typed by the user): "As delivery lead, I classify the 2026-12-04 history rewrite, after the fact, as R1. It replaced two email addresses in commit author and committer fields of 8 commits. File contents, messages, dates and names were unchanged, a verified backup was taken first, and the repository had been public for about a day with no forks, stars or watchers. I note that ADR-005 lists irreversible changes under R3, that I considered that, and that I judged the actual impact limited. The old commits remain reachable through pull-request references 1 and 2. This was decided outside P001-002 by one person holding every role and was not independently reviewed."

The user's reply, verbatim: "Yes, R1 for both".

This is a delivery-lead classification made after the fact. It is not an exception and does not change ADR-005.

## 4. Old-to-new SHA map

Source: the 8-line map file produced with the rewrite. SHAs only.

| # | Old SHA | New SHA |
| --- | --- | --- |
| 1 | `50be8e83b113875efb89457ca8afde921ad57ead` | `dddc2e35056a0cc31f93cb317a2066479446cdc5` |
| 2 | `4c9eeefa18b32c20f8a703842f84215a12aaebac` | `bb1dd7e133cf239e8e3de9ebfa493243f595445e` |
| 3 | `aaea7acf9b28e4c980d5c79481d309805a766d71` | `59977ef02fc748a1319150be74c2a137ef2733e2` |
| 4 | `6bb47048cdc9db5857eb1f4bacaf31f1b024d7ce` | `2a6a48294136e7414aa2ac68174ed060ec061537` |
| 5 | `3be0030532ab951284f0843815de516d30cf27a7` | `990a12e05de5ad3fb7e858286ad44da632894254` |
| 6 | `108610be92671bcc6361734d1191f9f597ffc59d` | `53cb4ba81fc635b0aaa51a9017dba1cced02f0cf` |
| 7 | `628d0424f2bb2900edfd28e89f2ffe3edfc9d0da` | `2392f4a46c01a3440020fe2fc3294f684da90300` |
| 8 | `a227aacc588045f7504322cba8ee1c23d3021c13` | `eda94d52816fb04cef792addf9909d937b7d49b8` |

### Tracked citations of old SHAs

Method: `git grep` on `main` (`bc76c0e`) for the first 7 characters of each old SHA, which also matches any longer form. Line numbers are as at `bc76c0e`.

| File | Line | Old SHA cited | New SHA |
| --- | --- | --- | --- |
| `docs/evidence/pilot-001/INDEX.md` | 11 | `6bb4704` | `2a6a482` |
| `docs/evidence/pilot-001/INDEX.md` | 11 | `3be0030` | `990a12e` |
| `docs/evidence/pilot-001/INDEX.md` | 11 | `108610b` | `53cb4ba` |
| `docs/evidence/pilot-001/P001-001/05-VERIFICATION-CHECKLIST.md` | 9 | `6bb4704` | `2a6a482` |
| `docs/evidence/pilot-001/P001-001/07-MECHANICAL-CHECK-OUTPUT.md` | 14, 15, 24, 38, 195 | `6bb4704` | `2a6a482` |

No tracked file on `main` cites the other five old SHAs (`50be8e8`, `4c9eeef`, `aaea7ac`, `628d042`, `a227aac`). The citing files are left as they were, and this table is the correction. `07-MECHANICAL-CHECK-OUTPUT.md` is retained output and stays untouched.

## 5. Clarifications: adopted by the delivery lead

The clarification text and the table below were drafted by the A0 agent. Only the delivery lead can adopt them. The agent drafts no restated confirmation of the P001-001 H-04 check, because only the delivery lead can restate their own confirmation, and none is recorded here.

Adoption line (delivery lead, 2026-12-04, the user's reply in chat, verbatim): "Adopted: the standard clarification for rows 1 to 15 as drafted, with rows 8, 11 and 12 left untouched, and the rest of the record as drafted." The reply as received ended with a stray closing quotation mark, which is treated as a quoting artefact and not reproduced. The wording of the clarification and of the record was presented to the user as drafted by the agent. Only this reply is the user's own wording. This adoption is not an exception, not a policy and not an independent review, and it changes no baseline wording.

Standard clarification, applied to each row: "The artefacts name the delivery lead and approvers, as the role catalogue requires, so this statement was incomplete as written. On 2026-12-04 the delivery lead and security owner roles accepted role-holder names in this public repository (P001-002 review record). That is not an exception and changes no baseline wording."

Found by searching tracked files on `main` for "personal data" and related terms. Line numbers are as at `bc76c0e`. Every file below stays as it is. The clarification above stands for each row and this table is the record. Rows 8, 11 and 12 (retained check output and the two baseline files) are left untouched, as adopted.

| # | File | Line | What it said | Handling note |
| --- | --- | --- | --- | --- |
| 1 | `docs/evidence/pilot-001/P001-001/06-REVIEW-RECORD.md` | 23 | Data row: "No personal data, secrets or credentials" | |
| 2 | same | 31 | Quoted H-04 confirmation: "contain no secrets, personal data, or production credentials" | Quote left verbatim |
| 3 | same | 50 | Same confirmation in the disposition log | Quote left verbatim |
| 4 | `docs/evidence/pilot-001/P001-001/05-VERIFICATION-CHECKLIST.md` | 30 | H-04 result: "no secrets, personal data or production credentials in the artefacts" | Result stands |
| 5 | `docs/evidence/pilot-001/P001-001/01-BRIEF.md` | 22 | Constraint: "No secrets, personal data or production credentials" | |
| 6 | same | 54 | "It contains no personal data and no credentials" | |
| 7 | `docs/evidence/pilot-001/P001-001/02-SPECIFICATION.md` | 60 | FR-011: "No artefact may contain secrets, personal data or production credentials" | |
| 8 | `docs/evidence/pilot-001/P001-001/07-MECHANICAL-CHECK-OUTPUT.md` | 256 | Retained output quoting the line 31 confirmation | Retained output, untouched |
| 9 | `docs/evidence/pilot-001/START-RECORD.md` | 36 | "No secrets, personal data, production credentials or other sensitive material may be sent to the model provider" | Records are read by the model provider in these sessions. Its own rule (line 5) says only the delivery lead changes entries |
| 10 | same | 41 | Attestation: "pilot evidence will contain no secrets, personal data or production credentials" | Same |
| 11 | `docs/engineering/PILOT-001-START-RECORD.md` | 33 | Same attestation sentence | Baseline file, untouched |
| 12 | `docs/engineering/PILOT-001-brief-to-approved-plan.md` | 30 | "must not place secrets, personal data or production credentials in evidence" | Baseline file, untouched |
| 13 | `docs/evidence/pilot-001/P001-002/01-BRIEF.md` | 22 | Constraint: "No secrets, personal data or production credentials" | |
| 14 | same | 48 | Reclassification trigger: "real secrets, personal data or production credentials" | A trigger, not a statement. Engaged and recorded on 2026-12-04 (P001-002 review record). Not reworded |
| 15 | `docs/evidence/pilot-001/P001-002/spec.md` | 64 | Edge case: "Evidence contains personal data or other sensitive material despite the pilot attestation" | G1-approved. The sponsor left it unchanged on 2026-12-04 |

Already accurate and not listed as rows: `P001-002/01-BRIEF.md` line 78, `P001-002/06-REVIEW-RECORD.md` line 23, `P001-002/plan.md` lines 29 and 43, and `P001-002/spec.md` lines 48, 57 and 112 (revised by P-1 to P-4). `P001-002/08-DRAFT-EXCEPTION-REQUEST.md`, `09-DECISION-NOTE.md`, `proposal.md` and `07-CHECK-OUTPUT.md` describe the rule or the conflict and do not assert that the artefacts have no personal data.

Baseline wording (rows 11 and 12, and any change to the attestation) stays undecided. It needs its own workflow, as stated in `P001-002/plan.md` and `09-DECISION-NOTE.md`.

## 6. Verification

Run on 2026-12-04 by the agent against the working tree of branch `pilot-001/p001-003-records-correction`, cut from `main` at `bc76c0e`.

- `main` was at `bc76c0e` after `git fetch`, and the working tree was clean before the branch was cut.
- `INDEX.md` listed only P001-001 and P001-002, so P001-003 was the next free id.
- The changed files are `docs/evidence/pilot-001/INDEX.md` and `docs/evidence/pilot-001/P001-003/RECORD.md`, both under `docs/evidence/pilot-001/`. No baseline, ADR, constitution, P001-001 or P001-002 file changed.
- A pattern search of the two changed files found no email-address pattern, no employer name or domain, and no account handle.
- The SHA-256 of each changed file is given in the handoff report and the pull request description, because a file cannot contain its own hash. A later edit changes the hash.
- After the adoption entry was added, the pattern search, the changed-file check and the SHA check were run again on the final files with the same results.
- Section 4 old SHAs and the map were read from the map file. Section 2 SHAs were read from `git log`. Section 3 reachability was read from `git ls-remote origin`.

Limits: a pattern search shows only that those patterns are absent. It does not show that no other personal data is present, and names remain by acceptance. Section 3's rewrite facts rest on the user's account and the map file, and were not re-derived by the agent. This item was not independently reviewed.
