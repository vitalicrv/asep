# P001-001 Verification Checklist

Checks that the artefacts meet `02-SPECIFICATION.md`. "Agent" checks were run by the A0 verification agent on 2026-12-03. The retained evidence for them is the dated, unedited output of the final run in [07-MECHANICAL-CHECK-OUTPUT.md](07-MECHANICAL-CHECK-OUTPUT.md), which carries the run date and SHA-256 hashes of every other evidence file. That record explains what it covers and what it does not. The Result column below summarises it. "Human" checks wait for the named reviewer. An agent result is evidence of a mechanical fact, not an approval.

## Mechanical checks (agent)

| ID | Spec | Check | Method | Result |
| --- | --- | --- | --- | --- |
| V-01 | FR-009, SC-003 | Diff against `main` touches only `docs/evidence/pilot-001/` | `git status --short` and `git diff --name-only main` | PASS: every change relative to `main` is limited to `docs/evidence/pilot-001/` (0 files outside it), and the only commit ahead of `main` is `6bb4704`. The uncommitted correction on top of that commit touches `INDEX.md`, `07-MECHANICAL-CHECK-OUTPUT.md` and this result text |
| V-02 | FR-009 | No code or non-Markdown files added | File listing under `docs/evidence/pilot-001/` | PASS: final set of 9 files, all Markdown, including `07-MECHANICAL-CHECK-OUTPUT.md` |
| V-03 | FR-011 | No secret-like strings or email addresses in the artefacts | Pattern search for key, token, password, `AKIA`, private-key and email patterns | PASS: the only match is the checklist row that describes this check. Only the output section of `07-MECHANICAL-CHECK-OUTPUT.md` is excluded, because it quotes the patterns; its header is scanned |
| V-04 | FR-005 | Draft ADR has the template sections, status "Proposed", no ADR number, and is outside `docs/adr/` | Heading search and path check | PASS: all template sections present (Evidence and review as a parent heading), status Proposed, no number, outside `docs/adr/` |
| V-05 | FR-002 | Draft ADR lists at least three alternatives including a deferral option | Read option table (A to F, F is deferral) | PASS: options A to F, F is deferral |
| V-06 | FR-004 | Draft ADR has a risk register and an evidence-required section | Heading search | PASS: `Risks` and `Evidence required before acceptance` present |
| V-07 | FR-007 | Every plan phase involving code, credentials or external systems is marked not authorised | Read the Part 2 table | PASS: P1 to P6 not authorised; P0 is review only |
| V-08 | FR-012 | No artefact records an approval made by an agent; every approval entry names a human and a date | Read `06-REVIEW-RECORD.md` | PASS: G0 to G4 are approved, each by Vitalii Sinkevych with a date, and each records a human approval. The G1 to G4 statements are quoted verbatim in the disposition log. G2 is approved as a provisional planning direction only, G3 approves the plan only, and G4 accepts the documentation work item only |
| V-09 | FR-010 | Evidence-index entry for `P001-001` has all columns filled | Read `../INDEX.md` | PASS: all seven columns filled |
| V-10 | PILOT-001 | Start record has no blank role, date or attestation field | Read `../START-RECORD.md` | PASS: no blank cells |
| V-11 | FR-013 | Local-deployability and AWS-migration constraint is recorded, and every AWS mention says no AWS access, credentials or services are authorised or is a future-migration reference | List every line mentioning AWS or local deployability and read them | PASS: lines listed in the output for human reading; none authorises AWS use |
| V-12 | FR-014 | No numeric scale, capacity or performance target; scale is recorded as unknown | List every line mentioning scale, capacity, throughput or concurrency and read them | PASS: lines listed in the output; scale is recorded as unknown and no figure appears |
| V-13 | SC-005 | Sponsor decisions SD-1 to SD-3 appear in the brief, specification, ADR, plan, review record and index | Count `SD-` references per file | PASS: every file has at least one reference |

## Human checks

| ID | Spec | Check | Reviewer | Result |
| --- | --- | --- | --- | --- |
| H-01 | SC-001 to SC-002 | Specification maps to the brief and the open points are answered | Product sponsor | Passed. Sponsor-reviewed on 2026-12-03 (Vitalii Sinkevych): the sponsor confirmed assumptions 1 and 2 and approved the specification at G1 (see `06-REVIEW-RECORD.md`) |
| H-02 | Story 2 | Matrix ratings are re-rated and the direction is accepted, amended or rejected | Architecture reviewer | Passed, with limits. Reviewed on 2026-12-03 (Vitalii Sinkevych): Option A accepted as a provisional planning direction only, and only Option A's skill-fit rating was re-rated (? to +). All other ratings remain unvalidated and the ADR is not accepted. See `06-REVIEW-RECORD.md` (G2) |
| H-03 | Story 3 | Plan has ordered tasks, dependencies, risks and verification, and passes the Plan gate | Delivery lead | Passed. Reviewed on 2026-12-03 (Vitalii Sinkevych): the delivery lead confirmed the plan is complete and appropriately bounded and approved G3. This approves the plan only. See `06-REVIEW-RECORD.md` (G3) |
| H-04 | Security and privacy | Delivery lead confirms the documented check in `06-REVIEW-RECORD.md` | Delivery lead | Passed. Confirmed on 2026-12-03 (Vitalii Sinkevych): no secrets, personal data or production credentials in the artefacts; AWS not accessed or authorised; any code, credential use, external call or sensitive data requires reclassification. An additional statement confirmed that data sent to the approved Anthropic account was limited to ASEP repository documents and the P001-001 brief with no sensitive material, and that no security-relevant implementation decision was made (identity and credential isolation remain open security-owner decisions). H-04 passes in full: all five rows of the security and privacy table are confirmed. Both statements are quoted verbatim in `06-REVIEW-RECORD.md` |
| H-05 | SC-004 | Every gate has a recorded disposition | Delivery lead | Passed. Confirmed on 2026-12-03 (Vitalii Sinkevych): every gate G0 to G4 has a recorded disposition in `06-REVIEW-RECORD.md`, and the delivery lead accepted P001-001 at G4 as a documentation work item only |
| H-06 | FR-009 | Branch diff reviewed by a human before any merge | Delivery lead | Passed. Final human diff review completed on 2026-12-03 (Vitalii Sinkevych). Statement, verbatim: "As delivery lead, I reviewed the final pilot-001/setup change set. It is limited to the nine Markdown evidence files under docs/evidence/pilot-001/, with no code, baseline-policy, credential, AWS, or unrelated changes. H-06 passes on 2026-12-03. This review does not itself authorise a commit or merge." Also recorded in `06-REVIEW-RECORD.md` |
| H-07 | SD-1 to SD-3 | Recorded sponsor decisions match what the sponsor decided, and the V-11 and V-12 lines read correctly | Product sponsor | Passed. Sponsor-reviewed on 2026-12-03 (Vitalii Sinkevych), recorded by the A0 agent. Statement: "As product sponsor, I confirm that the V-11 and V-12 listings accurately reflect SD-1 to SD-3. H-07 passes on 2026-12-03." SD-1 to SD-3 were also confirmed at G1 (see `06-REVIEW-RECORD.md`) |

## Not verified by this checklist

- The correctness of the technical assessment. Nothing was prototyped or measured, and no third-party technology was researched.
- Team skill fit and operating capacity (ADR risk R-1).
