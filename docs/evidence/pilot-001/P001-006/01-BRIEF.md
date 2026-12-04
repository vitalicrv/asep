# P001-006 Brief

**Work item:** P001-006  
**Phase:** Frame  
**Risk class:** R1 (proposed by the advisory session; adopted only at G0, see `06-REVIEW-RECORD.md`)  
**Autonomy:** A0  
**Status:** see `06-REVIEW-RECORD.md`. This file carries no gate status. Approvals are recorded only in the review record. This file is frozen after G0. Any later change is a numbered proposal P-n, accepted in the user's own words and logged with before and after hashes.

## Brief

> Draft a completion review record for PILOT-001. It reports, from the repository's own evidence only: (a) each success measure in docs/engineering/PILOT-001-brief-to-approved-plan.md against the INDEX and review records, with the actual sample size, and with data that was not recorded (for example effort and agent cost per item) reported as missing rather than estimated; (b) any governance bypass candidates, listed with their evidence and not judged by the agent (the 2026-12-04 history rewrite classified after the fact is one to list); (c) exceptions E1 and E2 and their expiry; (d) failure modes and qualitative observations found in the review records; (e) the status of D1 to D12 and the three pilot decisions; (f) the stale INDEX rows to correct. It then sets out the options for the project owner (stop, extend the pilot, or open an expansion proposal) with the conditions each needs. (g) The options for operating as a sole maintainer after PILOT-001 ends: a documented exception for combined roles at R0/R1, a baseline amendment, or finding an independent reviewer. For each option the review sets out what it permits, what it does not permit (R2/R3, or anything touching production, customer or sensitive data), the compensating controls available to a solo maintainer (hash-bound approvals, automated checks as the independent element, a recorded delay between drafting and approval), and who approves it. It decides none of them. It must not create application code, adopt policy, approve an exception or decide any open decision, and the project owner's conclusion is recorded only in their own words.

The text above is the brief, reproduced without change.

## Brief provenance

The wording was presented by the advisory session. It was not typed by the user. It was adopted by the user's reply "Adopt as drafted" on 2026-12-04. This is the brief adoption. It is not a gate approval. G0 is separate and is recorded only in `06-REVIEW-RECORD.md`. Decided by one person holding every role, not independently reviewed.

## Narrowing clauses

1. **Record-only item.** The item produces a review record. It creates no application code, no script in the repository and no non-Markdown file.
2. **No Spec Kit command run.** The item follows the short-record path used in P001-003 and P001-004. No `specs/NNN-*` directory is created.
3. **Sources are repository files and git history only.** No other system, service or person is a source. External calls are limited to the git and GitHub calls of Phase E, recorded in the review record before they are made.
4. **Derive, do not invent.** Every factual claim cites a file and line, or a commit and path, that was checked.
5. **Open decisions stay open.** D1 to D12, the three pilot decisions and any exception are listed with the status the records give. None is decided here.
6. **No estimates of unrecorded data.** Data that was not recorded is reported as missing.
7. **Synthetic examples only, and only if needed.**

## Classification

R1, autonomy A0, documentation only. **Proposed by the advisory session. Adopted only at G0.** Until G0 is recorded in `06-REVIEW-RECORD.md`, this classification is a proposal.

Reasoning (drafted by the agent for the delivery lead to adopt or change): the work is a set of documents on a review branch, inside the repository boundary, with no code, no production access and no sensitive data. It is reversible. R0 is not proposed because the subject is governance evidence, the exceptions and the role arrangement, which are security-adjacent controls. Uncertain scope defaults upward (`docs/adr/ADR-005-risk-classification-and-gates.md`), so any trigger below stops the item.

## Method

This method is the plan that the delivery lead is asked to approve at G3.

1. Build the item inventory from `docs/evidence/pilot-001/INDEX.md`.
2. For each success measure in `docs/engineering/PILOT-001-brief-to-approved-plan.md`, compute the value from the records. State the definition used as the agent's reading, with the sources it rests on.
3. List governance-bypass candidates with evidence. Do not judge them.
4. List the exceptions, their expiry and what lapses at expiry.
5. List the failure modes and qualitative observations that the review records themselves record, each with file and line.
6. Tabulate D1 to D12 (the list is taken from `docs/evidence/pilot-001/P001-005/spec.md`, dependency table) and the three pilot decisions in `docs/evidence/pilot-001/START-RECORD.md`, with the status as recorded.
7. List stale or inconsistent text in INDEX rows and other records. Correct none of it.
8. Set out the options for the project owner, including section (g) of the brief.
9. Run checks V-1 to V-8 and keep the script output in `07-CHECK-OUTPUT.md`. Scripts stay in the scratchpad and are not committed.

Time is measured from git commit and merge-commit timestamps in the local history only, as a labelled proxy; no GitHub call is made to get pull request times. Definitions used for "review revision", "governance bypass" and "brief-to-approved-plan time" are stated as the agent's reading, with their sources.

## Checks

| Id | Check |
| --- | --- |
| V-1 | The change set is only the INDEX row plus Markdown files under `docs/evidence/pilot-001/P001-006/` |
| V-2 | Identity and secret scan of the new files (email-like, at-sign, user-profile path, handle, domain-like, credential-like): zero hits, except an exception E1 role-holder name with a role and a date |
| V-3 | Every cited file and line exists and says what is claimed (script-checked where possible) |
| V-4 | Every number in the review is recomputed by script from the sources |
| V-5 | No wording that decides, adopts or approves (hits are searched and classified) |
| V-6 | D1 to D12 are all listed and none is decided |
| V-7 | Hashes of the frozen files are recorded and match |
| V-8 | No earlier file changed (`git diff` against `main` shows only the allowed paths) |

## Reclassification triggers

Any of the following stops the item for the delivery lead:

- a secret, or personal data beyond the exception E1 role-holder names;
- a need to change a baseline file or an earlier record;
- wording that presents a draft as approved;
- autonomy above A0, or a class above R1.

Exceptions E1 and E2 are in force from 2026-12-04 to 2026-12-31 (`../P001-004/RECORD.md`). If the date passes 2026-12-31 before this item is finished, the item stops and is reported.

## Inputs

- Baseline: `docs/engineering/PILOT-001-brief-to-approved-plan.md`, `docs/evidence/pilot-001/START-RECORD.md`, `docs/evidence/pilot-001/INDEX.md`, `docs/engineering/ROLE_CATALOGUE.md`, `docs/adr/ADR-005-risk-classification-and-gates.md`, `.specify/memory/constitution.md`.
- Earlier evidence, read only: everything under `docs/evidence/pilot-001/P001-001/` to `P001-005/`.
- Git history of `main`, read only.

## Designated A0 draft artefacts

| Artefact | File |
| --- | --- |
| Brief | `01-BRIEF.md` |
| Review and gate record | `06-REVIEW-RECORD.md` |
| Completion review (draft) | `COMPLETION-REVIEW.md` |
| Check output (the agent's own checks, not independent review) | `07-CHECK-OUTPUT.md` |
| Evidence-index entry | `../INDEX.md` |

The listing of a file is not an approval of it.

## Security and privacy consideration

Drafted by the agent for the delivery lead's confirmation (see `06-REVIEW-RECORD.md`):

- The item uses only repository files and git history. It contains no credentials and no personal data beyond the role-holder names accepted under exception E1.
- Content sent to the model provider is limited to those repository files, to the account approved for this pilot.
- No AWS access, credentials or services are used.
- The item decides no security-relevant choice. D1 to D12 stay open.
