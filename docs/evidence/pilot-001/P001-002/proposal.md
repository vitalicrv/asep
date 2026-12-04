# P001-002 Proposal: ASEP evidence retention, classification, access and secret-redaction policy

> **Non-binding draft. Not approved. Not policy.** Drafted by the A0 agent for the security owner to accept, amend or reject. It adopts no policy, decides no retention, classification, access or redaction choice, changes no baseline document and approves no gate or exception. R1 applies to this drafting work only. Any later adoption is classified by its actual scope and impact under ADR-005 at that time (section 9). Candidate wording in section 10 is a candidate and is applied to no file.

**How claims are cited.** Each substantive claim ends with a source key in square brackets (register in section 12), a location where useful, or a label: `[J]` is the agent's judgement, `[AS-n]` is an assumption listed in section 12. A recommendation is allowed only where it is headed "agent's non-binding recommendation" (section 8.2).

**Shape of the topic sections (2 to 5).** Each has the same five parts: (1) current position, (2) decision dimensions, (3) alternatives besides the current position, (4) trade-offs and risks, (5) the decision the security owner must make.

---

## 1. Status, purpose, scope and sources

| Item | Statement |
| --- | --- |
| Status | Non-binding draft under `docs/evidence/pilot-001/P001-002/`. Spec approved at G1 (scope only) and revised after G1 by P-1 to P-4; G2 waived; plan and tasks approved at G3, all by the delivery lead or sponsor on 2026-12-04, as one person holding every role and not independently reviewed [RR]. On 2026-12-04 the security owner recorded review dispositions on the first draft (accept, with amendments applied in this revision). They are not decisions on D1 to D12, not a policy adoption and not an exception, and were made by one person holding every role without independent review [RR] |
| Purpose | Give the security owner something reviewable to decide on, because the backlog lists the retention, classification and secret-redaction policy as having only an interim rule, due before expansion beyond PILOT-001 [BL row "Define evidence retention, classification and secret-redaction policy"; SR assignments table] |
| Scope | Four topics: retention, classification, access and secret redaction. "Access" means who may read, write and approve evidence documents only. The identity and least-privilege model is a separate security-owner decision, referenced here and not defined [BR clause 2; BL; SR] |
| Left to the security owner | Every decision in section 8. Nothing in this document decides any of them [SP FR-001, FR-008] |
| Not in scope | Code, scanners, hooks, CI, deletion or archiving of existing evidence, credential use, and any action on the repository or its history [SP FR-012; BR clause 4]. The one history rewrite mentioned (section 5) was done in separate work outside this item and is cited only as a worked example |
| Names | Records cited here name people who hold ASEP roles. Role-holder names are accepted for this item under the delivery lead's and security owner's 2026-12-04 entries [RR]. This proposal uses roles, not names, and adds no other personal information |
| Sources | Section 12 lists every source. Baseline: the constitution, ADR-003, ADR-004, ADR-005, the role catalogue, the phase cards, the autonomy model, the glossary, the Spec Kit mapping, the decision backlog and the PILOT-001 brief-to-plan and start record. Evidence: the P001-001 and P001-002 records |

---

## 2. Retention

### 2.1 Current position

| Point | Position |
| --- | --- |
| Interim rule | "Evidence is retained in read-only/archive form after the completion review until the security owner approves a durable retention, classification and disposition policy; it must not be deleted by default." [PB, "Interim evidence, provenance and record rules"] |
| Where evidence lives | Under `docs/evidence/pilot-001/`, linked to its work item through `INDEX.md`, reviewed through the repository's normal branch and pull-request process. The ASEP repository is the pilot's system of record [PB; BL system-of-record row] |
| Baseline driver | Evidence is a delivery artifact, so evidence is linked to the change it supports, and teams must maintain practical evidence retention and access controls [A3] |
| Who decides | The security owner, before expansion beyond PILOT-001 [BL; SR assignments table] |
| What the sources do not say | No retention period, no retention trigger beyond "after the completion review" and no meaning of "read-only/archive form" [J, from reading PB, SR, BL, A3]. The repository has no CODEOWNERS file and no `.github` directory, so no repository control makes evidence read-only [J, from the agent's directory check on 2026-12-04] |
| Durability | Git history keeps earlier versions of a file after the file is edited or removed, so "not deleted by default" is also what the tooling does by default [J] |
| Owner's stated plan (context) | The security owner stated on 2026-12-04 that the plan is to keep the repository public and to fork it to a private repository if ASEP is deployed to an organisation AWS account [RR T018 entry; AS-7]. It is context, not a decision. It bears on D2 (where evidence lives) and D8 (where restricted evidence may live) |

### 2.2 Decision dimensions

| Dimension | What the security owner would choose |
| --- | --- |
| Trigger | What starts the retention period: pilot completion review (current), work-item acceptance, release, or a later event [PB for the current trigger; J for the others] |
| Period | How long: until a policy exists (current), a fixed term, a term by evidence category, or indefinitely [J] |
| Form | How evidence is kept: in the working repository, as a read-only tagged snapshot, in a separate archive, or in an exported bundle [J] |
| End-of-retention handling | What happens when the period ends: keep, archive, dispose, or review case by case. The spec calls this "disposition" [SP FR-002] |
| Holds and law | How legal or organisational obligations interrupt or override a period. Applicable law and platform policy take precedence over ASEP rules [CN Governance]. This proposal gives no legal advice [AS-5] |

### 2.3 Alternatives (besides the current position)

| Option | Description |
| --- | --- |
| R-A. Keep everything in the repository, indefinitely | Make the interim "not deleted by default" rule permanent: no period, no disposal, evidence stays in the repository [J, from PB] |
| R-B. Periods by evidence category | A retention period for each classification label (topic 3): for example longer for gate approvals and decisions, shorter for working drafts. At the end of a period, evidence is archived or disposed of under a stated rule [J] |
| R-C. Tiered storage | Active evidence stays in the repository. After acceptance it is moved to a read-only archive (a tagged snapshot or a separate store). Disposal, if any, happens at the archive tier, not in the working history [J] |

### 2.4 Trade-offs and risks

| Option | Fits | Costs and risks |
| --- | --- | --- |
| Current position (interim rule) | Simple, traceable, and consistent with ADR-003's linking of evidence to changes [A3; PB] | No period, no meaning of "archive form", no route for disposal or for removing a record that should not have been kept [J]. It is explicitly temporary [PB] |
| R-A | Maximum traceability and the least work [J]. Matches Git's default behaviour [J] | Records that are wrong, over-sensitive or no longer lawful to hold cannot leave. This raises the tension with secret remediation and personal data (topic 5) and with law [J, CN Governance]. The repository grows without bound [J] |
| R-B | Proportionate: controls follow the sensitivity and value of the record, in line with ADR-005's proportionate controls and principle 4 [A5; CN Principles] | Needs a classification scheme first (topic 3). Disposal inside Git history needs either history rewriting or a second storage tier, so it depends on topics 3 and 5 [J]. More rules for one person to apply [J] |
| R-C | Separates the working record from the durable one, and allows disposal without changing main history [J] | Introduces a second place for evidence, so it depends on the open system-of-record decision [BL]. Archives can drift from the repository and need their own access control (topic 4) [J]. Cost and effort are unestimated [AS-1] |

Risks across options: a period shorter than a legal or audit need loses evidence that cannot be recreated; a period longer than a data-protection obligation keeps data that should be gone [J, AS-5]. Under the single-person arrangement the same person sets, applies and audits the rule, so no option gives independent oversight until another qualified person is available [RC assignment rules; ER accepted risk].

### 2.5 Decision required of the security owner

Decide (a) the retention trigger and period, or confirm the interim rule stays for a stated time; (b) what "read-only/archive form" means and where evidence lives; (c) what happens at the end of a period; (d) how law and holds interact with the period. These are decisions D1 to D3 in section 8. Dependencies: classification (topic 3), remediation (topic 5), system of record [BL].

---

## 3. Classification of evidence

Labels here describe how sensitive an evidence record is and how it is handled. They are separate from the R0 to R3 risk classes, which describe the impact and reversibility of a change [A5; BR clause 3; SP FR-003]. To keep the two apart, the illustrative labels below are words, not letters or numbers. The security owner would choose the real names [J].

### 3.1 Current position

| Point | Position |
| --- | --- |
| Interim classification scheme | **None exists.** The interim rule defers "a durable retention, classification and disposition policy" to the security owner [PB]. The glossary has no evidence-classification term [GL] |
| Effective baseline positions | (1) The pilot may contain only R0/R1 material and must not place secrets, personal data or production credentials in evidence [PB; SR attestation]. (2) ADR-005 classifies changes, and includes sensitive-data impact among the R3 conditions [A5]. (3) The glossary defines "sensitive data" as data whose exposure, alteration or loss requires heightened protection under applicable policy or law [GL] |
| Who owns it | The security owner is accountable for "evidence classification" [RC governance roles] |
| Worked case: names of approvers | The role catalogue says human approvals identify the approving role and person in the work item's evidence [RC assignment rules]. The phase cards say a gate is satisfied only by recorded evidence and the required human approval [PC gate rules]. The Spec Kit mapping says no gate is accepted as enforceable until it records approver identity, evidence and outcome [SM adapter constraints]. The pilot attestation says evidence will contain no personal data [SR; PB]. The baseline does not define "personal data" [GL, J from search]. On 2026-12-04 the delivery lead and the security owner role recorded that role-holder names are accepted in this public repository for this item. That is not an exception, changes no baseline wording and does not resolve the conflict [RR] |

This proposal treats the approver-name question as a worked case and does not resolve it. Section 8 (D6) lists it as a decision and section 10 records it as a conflict.

### 3.2 Decision dimensions

| Dimension | What the security owner would choose |
| --- | --- |
| What is labelled | Each document, each work item, or each category of content within a document [J] |
| Number of labels | Two, three, or a set of content tags [J] |
| Who assigns | The author proposes, the delivery lead confirms, the security owner assigns the restricted label. An A0 agent may propose a label and never assigns one, because agents cannot approve gates or decide [RC; PC gate rules; AM] [J for the split] |
| When | At creation, at each gate, or at acceptance [J] |
| What changes with a label | Retention (topic 2), where the record may live and who may read it (topic 4), and how exposure is handled (topic 5) [J] |
| Relation to R0 to R3 | State that the two are independent, with a stated expectation about how they co-occur [J] |

### 3.3 Alternatives (besides the current position)

| Option | Description |
| --- | --- |
| C-A. Two labels | "Shareable" (may sit in a public repository) and "Restricted" (secrets, personal data beyond accepted role-holder identity, production identifiers, or anything the security owner designates). Restricted material is kept out of the working repository [J, building on PB's binary prohibition] |
| C-B. Three labels | "Shareable", "Internal" (not for public view but not sensitive) and "Restricted". The Internal label matters if the repository's visibility or location differs by label [J] |
| C-C. Content tags | No levels. Each record carries tags such as "names role holders", "contains production identifier", "contains credential", and handling follows from the tags [J] |

### 3.4 Trade-offs and risks

| Option | Fits | Costs and risks |
| --- | --- | --- |
| Current position | Needs no new rule. Matches the pilot's R0/R1, no-sensitive-data ceiling [PB] | Treats role-holder names and an exposed credential in the same prohibited bucket, while the records already name role holders [PB; RC; RR]. Gives no handling for material found despite the attestation [J] |
| C-A | Simple, close to the existing prohibition, easy to review [J] | Coarse. Everything not shareable is "restricted", so the label gives little guidance on handling [J] |
| C-B | A clearer link between label and location or visibility [J] | Three levels need three rules and more judgement calls [J] |
| C-C | Precise, and maps well onto remediation options, because each tag implies a handling [J] | More complex to apply and to review. Consistent use needs tooling, which is out of scope for this item [J; BR clause 4] |

Risks across options: a label applied inconsistently gives false confidence [J]; a label assigned by the same person who wrote the record gives no independent check [RC; ER]; label names that resemble R0 to R3 would be confused with the risk class [BR clause 3].

### 3.4a What each option would require next if sensitive material is found despite the attestation

This states what follows, not a remediation procedure.

| Option | What would be required next |
| --- | --- |
| Current position | The prohibition is breached. No rule says what happens next. The security owner would decide case by case, using the options in topic 5 [J] |
| C-A | The record becomes "Restricted" and must be handled under the Restricted rules (location, access, retention). Handling of the exposure follows topic 5 [J] |
| C-B | Same as C-A, with a decision whether it was "Internal" or "Restricted" [J] |
| C-C | The relevant tag is added to the record. The handling attached to that tag applies [J] |

### 3.5 Decision required of the security owner

Decide (a) which scheme, if any, and its names; (b) who assigns labels and when; (c) what each label changes; (d) whether names and roles of people who hold ASEP roles are personal data for ASEP purposes, and how they are handled (the worked case). These are D4 to D6 in section 8. Dependencies: the access model (topic 4), the retention rules (topic 2) and the baseline wording of the pilot attestation (section 10).

---

## 4. Access to evidence documents

"Access" means who may read, write and approve evidence documents. The identity and least-privilege model (how people and agents are authenticated and authorised) is a separate security-owner decision, needed before any agent execution beyond A0. It is referenced here and not defined [BR clause 2; BL; SR assignments table].

### 4.1 Current position

| Point | Position |
| --- | --- |
| Interim access rule | **None exists** for evidence documents. The sources give no statement of who may read, write or approve them beyond the points below [J, from reading PB, SR, BL, RC] |
| Effective baseline positions | (1) Pilot evidence is reviewed through the repository's normal branch and pull-request process [PB]. (2) Teams must maintain practical evidence retention and access controls [A3]. (3) Human approvals identify the approving role and person [RC assignment rules]. (4) Agents may draft artefacts but cannot approve gates, and A0 draft writing does not authorise merges, external calls, credential use or approval of a gate [PC gate rules; AM] |
| Who may approve what | The phase cards name a primary owner or approver for each phase [PC]. The delivery lead may not delegate a required human gate to an agent [RC] |
| Roles in this pilot | One person holds every human role, including security owner. The delivery lead accepted this as a documented risk for A0, R0/R1, documentation-only work, and it does not extend to R2 or R3 work [ER accepted risk; RC assignment rules] |
| Visibility | The ASEP repository is public as of 2026-12-04 and the owner has decided it stays public for now [PL open issue; DN status update]. Anyone can therefore read the evidence in it. Who may write depends on repository permissions, which the sources do not record [J] |
| Owner's stated plan (context) | The security owner stated on 2026-12-04 that the plan is to keep the repository public and to fork it to a private repository if ASEP is deployed to an organisation AWS account [RR T018 entry; AS-7]. It is context, not a decision. It bears on D2 and D8 |
| Depends on | The identity and least-privilege model (open, security owner) and the system of record (interim Git rule, architecture owner) [BL] |

### 4.2 Decision dimensions

| Dimension | What the security owner would choose |
| --- | --- |
| Actions controlled | Read, create or edit, approve, merge or publish, archive, and delete [J] |
| Who may do each | By role from the role catalogue, by label (topic 3), or by named person [J] |
| Boundary | Whether any evidence may be public, and where restricted evidence lives (repository, private repository, separate store) [J] |
| Enforcement | Written rule enforced by review only, or enforced by repository controls. Enforcement tooling is outside this item [J; BR clause 4] |
| Independence | Whether the approver of an evidence record must differ from its author, and what happens when one person holds every role [RC; ER] |

### 4.3 Alternatives (besides the current position)

| Option | Description |
| --- | --- |
| A-A. Role-based matrix | A table of the five actions against the existing roles (author, delivery lead, security owner, project owner, reviewer). It reuses the role catalogue and needs no new identity system. It is enforced by review [J, building on RC] |
| A-B. Label-driven access | Access follows the classification label: for example shareable records readable by anyone, restricted records only by named readers and kept outside the public repository. It depends on topic 3 and on a place to keep restricted evidence [J] |
| A-C. Controls enforced by the repository | Required reviews, protected branches and owner files make the matrix enforceable. It needs the identity and least-privilege model and tooling decisions, which this item may not make [J; BL; BR clause 4] |

### 4.4 Trade-offs and risks

| Option | Fits | Costs and risks |
| --- | --- | --- |
| Current position | No new rule. Review through pull requests already exists [PB] | Nothing says who may read or approve evidence, and the repository is public, so reading is unrestricted [J; PL] |
| A-A | Cheap, readable, and consistent with the role catalogue [RC] | Review-only enforcement can be bypassed. Under one person holding all roles every approval is formal [J; ER] |
| A-B | Matches handling to sensitivity (ADR-005's proportionate controls) [A5; J] | Needs a second location and so touches the system-of-record decision. A mislabelled record ends up in the wrong place [J; BL] |
| A-C | Enforcement is more reliable than convention [J; A5: a prompt alone is not a gate] | Needs the identity model first, plus tooling work outside the pilot boundary. Adds operating effort [J; BL; BR clause 4] |

**Where separation of duties would not hold while one person holds every role.** Every rule of the form "the approver differs from the author", "the security owner co-approves" or "an independent reviewer approves" would be formal only. This includes the co-approval needed for an exception [CN Governance; RC assignment rules]. A-A, A-B and A-C all contain at least one such rule, so none gives independent control until another qualified person is available. The role catalogue's combined-roles allowance is stated for the product sponsor and delivery lead and for PILOT-001 only, and it is not allowed for R2 or R3 work [RC assignment rules]. The role catalogue also says that conflicting roles or inadequate separation of duties outside that pilot rule require a documented exception [RC assignment rules]. The security owner stated on 2026-12-04 that no such exception exists [RR T018 entry]. Whether to document one is an option under D12. An exception needs the project owner's approval and, for security or privacy matters, the security owner's co-approval [RC; CN Governance]. Held by one person, it would be approved by that same person and so would be formal only [J].

### 4.5 Decision required of the security owner

Decide (a) which actions are controlled and by whom (D7); (b) whether any evidence may be public and where restricted evidence lives (D8, with visibility); (c) whether author and approver must differ and how that applies while roles are combined (D12). Dependencies: the identity and least-privilege model, the system of record, topic 3 [BL].

---

## 5. Secret redaction and remediation

A secret here means a credential or similar value that must not be exposed. "Remediation" is how an exposure is handled once found. Examples in this document are synthetic placeholders and are labelled as such. The sample placeholder `EXAMPLE-ONLY-NOT-A-REAL-CREDENTIAL` is not a credential in any format [SP FR-012].

### 5.1 Current position

| Point | Position |
| --- | --- |
| Interim remediation rule | **None exists** [J, from reading PB, SR, BL, A3, CN] |
| Effective baseline positions | (1) The pilot must not place secrets or production credentials in evidence [PB; SR attestation]. (2) No secrets, personal data or production credentials may be sent to the model provider [ER accepted risk]. (3) A0 agents do not use credentials [AM]. (4) Evidence must not be deleted by default [PB]. (5) A repository may not weaken a baseline control without an approved, documented and time-bounded exception [A4] |
| Gap | The sources do not say what to do when a secret is found, who decides, or what counts as an acceptable departure from "not deleted by default". That default is a default, not a prohibition [J] |

### 5.2 Decision dimensions

| Dimension | What the security owner would choose |
| --- | --- |
| Per-case factors | Is it a credential that can be revoked? Is it personal data or another value that cannot be revoked? How long and how widely was it exposed? Is the repository public? Do other records cite the affected commits? [J] |
| Who decides per case | Delivery lead, security owner, or both [J; RC] |
| Departing from the default | What record is needed when evidence is changed or removed despite "not deleted by default" [J; PB] |
| Prevention | Which prevention steps are expected, bearing in mind that scanners and hooks are outside this item [BR clause 4] |

### 5.3 Options (the alternatives to the current position)

These seven are available responses. They are not ranked and none is required in every case. Options 1 to 6 are the six categories in the spec. Option 7 is additional [SP FR-005]. Several are usually combined [J].

| # | Option | When it applies | Trade-offs | Tension with "not deleted by default" |
| --- | --- | --- | --- | --- |
| 1 | **Prevention at source**: synthetic placeholders only, review before commit, agreed patterns checked by a person | Always useful, and the only option that avoids the exposure [J] | Does not help an exposure that has already happened. Automated prevention (scanners, hooks) needs a separate, classified workflow [J; BR clause 4] | None |
| 2 | **Credential revocation or rotation** | A real credential was exposed and its owner can revoke it [J] | Makes the exposed value useless wherever it is copied. Needs the credential's owner and, in future, the identity model [J; BL]. Does nothing for personal data or other non-revocable values [J] | None. The record stays |
| 3 | **Forward redaction with an annotation**: a new commit replaces the value with a marker and a note | The value is revoked or low-risk, or removal from history is disproportionate [J] | Simple and reversible. Keeps an audit trail. Earlier versions in history still show the value [J] | Low. The earlier version is kept |
| 4 | **History rewriting**: remove the value from every commit and replace the branch | Exposure persists after revocation, or the value cannot be revoked and is harmful to leave readable, and the cost is accepted [J] | Changes the identifiers of commits from the first change on, so records that cite commit SHAs or file hashes become stale. Coordination is needed. It does not reach existing clones, forks, caches or pull-request references. Once old objects are pruned it cannot be undone. It is outside this work item's scope [BR clause 4], so it would be separately framed and classified by its actual impact. The agent judges it above R1 because of irreversibility [J; A5; PC gate rules] | **Direct.** It deletes the old version. Not required in every case |
| 5 | **Restricted quarantine or archive**: move the record to a restricted place and leave a pointer | The record must be kept but not shown to everyone [J] | Keeps the evidence and limits readers. Needs a second location (system of record) and a decision on access (topic 4). History still holds the value unless combined with option 4 [J; BL] | Moderate. The record is kept but moved |
| 6 | **Record the exposure without changing the record**: an incident note beside it | Low risk, already revoked, or the "secret" is synthetic [J] | No change to history, so no broken references. The value stays visible. Needs the security owner to accept the risk on the record [J] | None |
| 7 | **Contain by changing visibility** (additional, outside the spec's six): make the repository private, or limit who can see it | A public repository is exposing material while a longer decision is pending [J] | Fast and reversible. Stops new public reads only. Copies already made stay out of reach. It changes where the record is read, not the record [J] | None |

### 5.4 Worked example of option 4, history rewriting (labelled; a fact, with no identifying values)

On 2026-12-04, separately from this work item and at the project owner's decision, the public ASEP repository's commit history was rewritten to replace two email addresses in the author and committer fields of its 8 commits. The agent's account of that work, which is chat-based and summarised in `09-DECISION-NOTE.md` and `plan.md` but not otherwise recorded, is: a verified backup was made first; file contents were checked as unchanged for every commit; commit identifiers changed for all 8; the repository stayed public; pull-request references on the hosting service continued to reach the old commits; and evidence files that cite old commit identifiers became stale, with the update left open [DN status update; PL open issue; RR G3 entry; J for the details from the session]. The rewrite did not touch names, the name fields of commits, or two merge-commit messages that name an account handle [DN status update]. The security owner confirmed on 2026-12-04 that this account is accurate [RR T018 entry]. The example shows the option's costs. It is not a recommendation to rewrite in any case.

### 5.5 Risks across options

An exposure treated only by option 6 or 3 leaves a value visible in a public repository [J]. A rewrite done without backup risks losing evidence [J]. Combining revocation (2) with the cheaper options is common because it removes the harm independent of where copies exist [J]. Under the single-person arrangement the same person finds, decides and approves, with no independent challenge [ER accepted risk].

### 5.6 Decision required of the security owner

Decide (a) which options are permitted and under what conditions, and who decides per case (D9); (b) what record is needed to depart from "not deleted by default" (D3 and D9); (c) whether any further action is taken on the existing public exposure of names, commit-name fields, merge messages and the old commits still reachable through pull-request references (D10); (d) whether and when citations of old commit identifiers are updated (D10). Dependencies: topics 2, 3 and 4, the identity model for credential revocation, and the system of record for archive options [BL].

---

## 6. Risk assessment

Likelihood and impact are qualitative (low, medium, high) and are the agent's judgement [J]. They describe the risk of the current position or of adopting a policy badly, not of this drafting work. The risks of this work item itself are in `plan.md` [PL, "Risks to this work item"].

| Topic | Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- | --- |
| Retention | Interim rule stays indefinitely and becomes the de facto policy without a decision | Medium | Medium | Set a decision date and owner (SR assignments table sets "before expansion beyond PILOT-001"); review at the pilot completion review [SR] |
| Retention | A period conflicts with a legal or audit obligation | Low | High | State that law and platform policy take precedence [CN]; the security owner obtains a legal view outside ASEP [AS-5] |
| Retention | Disposal is attempted inside Git history and breaks citations | Medium | Medium | Prefer a tier that allows disposal without changing history (R-C), or treat disposal as option 4 of topic 5 [J] |
| Classification | A label is missing or inconsistent, giving false confidence | Medium | Medium | Fixed assignment point and an owner for each label; sample review [J] |
| Classification | Labels are confused with R0 to R3 | Medium | Low | Distinct words and a stated relationship [BR clause 3] |
| Classification | The approver-name question stays unresolved and each work item decides it differently | High | Medium | Decide D6 once; until then follow the 2026-12-04 decisions for this item only [RR] |
| Access | Evidence is readable by anyone because the repository is public | High (current state) | Medium to high, depending on the evidence | Decide D8 (location and visibility); classify before publishing [PL; DN] |
| Access | Every approval is formal because one person holds every role | High (current state) | Medium | Name the independent reviewer to use when one is available; do not extend the arrangement to R2 or R3 [RC; ER] |
| Access | Rules are written that need an identity model that does not exist | Medium | Medium | Keep rules to documents; reference the model as a dependency [BR clause 2; BL] |
| Secret redaction | A real credential is exposed and stays live | Low (current evidence uses placeholders) | High | Revoke first (option 2); prevention at source (option 1) [J] |
| Secret redaction | History rewriting is used where a cheaper option would do, breaking citations and hiding the audit trail | Medium | Medium | Do not make option 4 the default; require a recorded decision [J; PB] |
| Secret redaction | An exposure is left visible in a public repository | Medium | Medium to high | Consider containment (option 7) while deciding [J] |
| Secret redaction | A remediation is done without a backup and evidence is lost | Low | High | Require a verified backup before any rewrite, as in the worked example [J; section 5.4] |
| Cross-topic | The decisions are taken in the wrong order (for example a rewrite before the classification is chosen) | Medium | Medium | Follow the sequence in section 9, and see the agent's recommendation in 8.2 [J] |
| Cross-topic | This proposal is read as policy | Low | High | Banner, non-binding wording and no baseline file touched [SP FR-010, FR-011] |

---

## 7. Verification approach

### 7.1 How a reviewer can check this proposal

The checks are run as one complete set after drafting and again after the last revision, and their unedited output is in `07-CHECK-OUTPUT.md` [PL, Verification approach]. They cover: diff boundary and no baseline change (V-01, V-02); no `specs/` directory and no non-Markdown evidence files (V-03); credential-pattern search (V-04); read check for placeholders, production identifiers and other identifying strings (V-05); traceability (V-06); topic completeness (V-07); decision-list completeness (V-08); a fixed claim-citation sample (V-09); baseline alignment (V-10); adoption wording (V-11); and `.specify/feature.json` handling (V-12). Human review (V-13) is the security owner's disposition per topic, the delivery lead's security and privacy check, and the final diff review [PL].

What the checks cannot establish: a pattern search shows only that the listed patterns are absent, and it cannot show that no secret or personal data is present [SP SC-006]. The read checks cover only what the reader sees and do not show that personal data is absent [SP SC-006]. They cannot show that the alternatives are exhaustive or the trade-offs correct, which is for the security owner [SP SC-002]. The checks are the agent's own and are not independent review [J; RC verification agent role].

### 7.2 How a future adopted policy could be verified (described, not executed)

Nothing below is run for a future policy. It describes how verification could be designed once the security owner has decided and a policy is adopted by a separately classified workflow [SP FR-007].

| Policy area | Verification idea | Evidence it would produce | Limits |
| --- | --- | --- | --- |
| Retention | Sample evidence records against the adopted period and form; confirm end-of-retention handling has a recorded decision for each record past its period | Sample list, outcome per record, exceptions | Sampling cannot show every record complies [J] |
| Classification | Check that every indexed work item's evidence carries a label and that the label matches content on a sample | Label presence report, sample review | Needs a person to judge content; a label can be wrong and still present [J] |
| Access | Compare actual permissions and approvers recorded in gate entries with the adopted matrix | Permission listing, approver check | Needs the identity model to be reliable; combined roles give no independent check [BL; ER] |
| Secret redaction | A drill with a synthetic placeholder: find, choose an option, record the decision and confirm the record afterwards | Drill record | A drill does not test a real exposure [J] |
| Overall | Evidence-index check at review that each item has classification, artefacts, disposition, provenance and a link [IDX] | Index review record | Detects missing entries, not their accuracy [IDX] |

Automated scanners, hooks and CI would strengthen this, but they are tooling and need their own classified workflow [BR clause 4; J].

---

## 8. Required security-owner decisions

### 8.1 Decision list

Each decision names the options, the consequence of deferring, what it blocks and its dependencies. The security owner may accept, amend or reject each one. Nothing here is decided [SP FR-008].

| ID | Decision | Options | If deferred | Blocks | Depends on |
| --- | --- | --- | --- | --- | --- |
| D1 | Retention trigger and period | Keep the interim rule for a stated time; R-A; R-B; R-C (section 2) | The interim rule continues without a period or end date [PB] | Expansion beyond PILOT-001 [BL] | D4 (for R-B), D3 |
| D2 | Meaning of "read-only/archive form" and where evidence lives | Working repository only; read-only tagged snapshot; separate archive; exported bundle (section 2) | "Archive form" stays undefined and untested [J] | A reliable retention rule | System of record [BL], D7 |
| D3 | End-of-retention handling, and what record is needed to depart from "not deleted by default" | Keep; archive then dispose; case-by-case with a recorded decision | No route to remove a record that should not be kept; departures are ad hoc [J; PB] | Any disposal or remediation by removal | D1, D9 |
| D4 | Classification scheme | C-A; C-B; C-C; none (current) (section 3) | Evidence is judged only against the prohibition list [PB] | R-B, A-B, label-driven handling | D6 |
| D5 | Who assigns labels, and when | Author then delivery lead; security owner for restricted; at creation or at gates | Labels, if used, are inconsistent [J] | D4's usefulness | D4, D12 |
| D6 | Are the names and roles of people who hold ASEP roles personal data for ASEP, and how are they handled? | Option 1 in `plan.md`: clarify the baseline wording. Option 2: approved time-bounded exception. Option 3: change how future evidence identifies approvers. Option 4: record it as a decision and leave the wording unchanged (the open issue in `plan.md`) | The conflict between the "no personal data" wording and the approver-identity rule stays. This item and later items rely on the 2026-12-04 decisions only [PL; RR] | A consistent pilot attestation; D4 | Baseline change process [CN Governance] |
| D7 | Access model for evidence documents | Current position; A-A; A-B; A-C (section 4) | Nothing states who may read, write or approve; the repository is public [J; PL] | D8; enforcement of any rule | Identity and least-privilege model [BL] |
| D8 | Where restricted evidence may live, including repository visibility | Public repository only; private repository; separate store; label-dependent (sections 4, 5) | Restricted material has no defined home; the current visibility stays [DN] | A-B; option 5 and 7 of topic 5 | D4, system of record |
| D9 | Which secret-remediation options are permitted, under what conditions, and who decides each case | Options 1 to 7 (section 5.3), singly or combined | An exposure is handled ad hoc, with no recorded departure rule [J] | Any consistent response to an exposure | D3, D8, identity model for option 2 |
| D10 | Action on the existing exposure | Leave as it is; change visibility; correct current files; further history rewriting; replacement repository; update citations of old commit identifiers only; combinations (see `09-DECISION-NOTE.md` section 2) | The exposure described in `plan.md` and `09-DECISION-NOTE.md` continues unchanged. Citations of old commit identifiers stay stale [PL; DN; RR] | Closing the open issue | D6, D8, D9 |
| D11 | Timing: which decisions come before expansion beyond PILOT-001 and in what order | Follow section 9; decide D6, D8 and D10 first; decide all together | The security owner's backlog date arrives with the decisions unmade [BL; SR] | Expansion beyond PILOT-001 | All of the above |
| D12 | Independence of the security-owner decision and of approvals | Continue the combined-roles arrangement for R0/R1 with a named independent reviewer when available; require independence earlier; document an exception for conflicting roles beyond the sponsor and delivery-lead pilot rule (the role catalogue requires one for such roles and none exists [RC; RR T018 entry]; it would be approved by the same person, so formal only [J]) | Every decision keeps being approved by the person who drafted and requested it [RC; ER]. No documented exception exists for conflicting roles beyond the pilot rule [RR T018 entry] | Any R2 or R3 use (not permitted under the arrangement) [RC] | Identity model; availability of a qualified reviewer |

### 8.2 Agent's non-binding recommendation

This part is labelled as the agent's recommendation. It is not a decision, it is kept apart from the list above, and the security owner may ignore it.

- **Sequence.** Decide D6 (is a role-holder name personal data for ASEP?) and D8 (where restricted evidence lives) before D1, D4 and D7, because they bear on what may safely be written into evidence and where. Decide D10 (existing exposure) once D6 and D8 are known [J].
- **Remediation default.** Do not adopt a default that requires history rewriting (option 4) for every exposure. Where a credential is exposed, consider revoking it first (option 2), because that removes the harm wherever copies exist [J; section 5.3].
- **Separation of duties.** Name the independent qualified reviewer for the pilot completion review, and state in each decision record that it was taken by one person holding every role [J; RC; ER].
- **Boundaries.** Treat any adoption as separately classified work. Do not assume this item's R1 applies to it [SP FR-011].

---

## 9. Delivery plan for decision and later adoption

This is a description of a future workflow. It performs or authorises no step. Nothing in it sets the risk class or the approvals for adoption [SP FR-009, FR-011].

**Classification of adoption.** Any later adoption of a policy is classified under ADR-005 by its actual scope and impact at that time, and the approvals and evidence follow from that class. For example, scope that changes baseline text, adds tooling, or affects sensitive data would be assessed on those facts. The R1 classification of this drafting work does not carry over [A5; SP FR-011; BR classification]. Uncertain classification defaults to the higher plausible class [A5].

| Stage | Accountable role | Gate and evidence | Exit condition | How to stop or reverse |
| --- | --- | --- | --- | --- |
| S1. Review this proposal | Security owner | Review disposition per topic recorded in the disposition log of `06-REVIEW-RECORD.md`; delivery lead's security and privacy check [RR; PL stages] | A disposition (accept, amend or reject) is recorded for each of the four topics | Rejection returns to the smallest responsible stage; valid upstream work is kept [PC gate rules] |
| S2. Decide the open decisions | Security owner | Decision records for D1 to D12 as the security owner chooses [section 8] | Each decision is recorded or explicitly deferred with a reason | A decision can be revisited by a new record. Nothing is applied yet |
| S3. Frame adoption as its own work item | Delivery lead (classification); product sponsor (brief) | A brief and an ADR-005 classification based on actual scope and impact; a reclassification pause if scope changes [A5; PC] | A recorded class and the controls and approvals that follow from it | Return to Frame; no adoption has happened |
| S4. Specify and design | Product sponsor; architecture reviewer where required | Specification; design note or ADR for consequential choices; a waiver only where permitted for the class [PC Specify and Design rows] | Sponsor approves scope. Design accepted or waived as permitted | Revise design or specification [PC rejection path] |
| S5. Plan the adoption | Delivery lead | Ordered tasks, dependencies, risks, verification; plan approval and any further approvals as the class requires [PC Plan row; A5] | Plan approved | Revise design or plan |
| S6. Build and apply | Implementation under the autonomy level assigned for that work; baseline amendments follow the constitution's amendment process where text changes [AM; CN Governance] | Change record and execution log; no work beyond A0 without the identity model [PC Build row; BL] | Change applied within the approved plan | Revert the change; retained evidence is unaffected [J] |
| S7. Verify | Delivery lead and verification agent | Checks as described in section 7.2; results reviewed [PC Verify row] | Acceptance criteria and required checks pass | Return to the narrowest correcting phase [PC] |
| S8. Adopt and learn | Release approver where the class requires it; delivery lead | Approval and adoption record; retrospective and improvement decision [PC Release and Learn rows] | Policy recorded as adopted, or the work item closed without adoption | Withdraw the adoption by the same amendment route; review at the next review point [J] |

**Separation of duties.** With one person in every role, none of the approvals in S1 to S8 is independent. The combined-roles allowance applies to PILOT-001 R0/R1 work only. If adoption is classified R2 or R3 the allowance does not apply, and different people would be needed in the roles the class requires [RC assignment rules; ER accepted risk]. The record of each approval should say that it was taken by one person holding every role [J]. The role catalogue requires a documented exception for conflicting roles outside the pilot rule, none exists, and whether to document one is a D12 decision (sections 4.4 and 8) [RC assignment rules; RR T018 entry].

**Dependencies on other decisions.** The identity and least-privilege model is needed before any agent execution beyond A0, and the evidence retention, classification and disposition policy before expansion beyond PILOT-001 [SR assignments table; BL]. The pilot completion review has a target of 2026-12-31 [ER assignments table].

---

## 10. Alignment check: conflicts, gaps and candidate wording

Compared against ADR-003, ADR-005, the constitution, the interim rule in `PILOT-001-brief-to-approved-plan.md` and the decision-backlog rows [SP FR-010]. Applicable law and platform policy take precedence over all of them, and the stricter control prevails where controls conflict [CN Governance; A4]. This is the agent's reading and is not independent review [J].

| ID | Source | Finding | Kind | Status |
| --- | --- | --- | --- | --- |
| X1 | SR attestation; PB interim rules; ER (data sent to provider, attestation) versus RC assignment rules; PC gate rules; SM adapter constraints | Evidence must contain no personal data, and also human approvals must identify the approving person in the evidence. The baseline does not define "personal data". The pilot's records already name role holders, and the model provider reads them in these sessions, which the provider-data line in the start record forbids for personal data | **Conflict** (or at least unreconciled) | Open. On 2026-12-04 role-holder names were accepted for this item by the delivery lead and the security owner role. That is not an exception, changes no baseline wording and does not resolve it [RR; PL]. Decision D6 |
| X2 | A3 | Practical evidence retention and access controls are required, but no baseline document defines either | **Gap** | Open. Decisions D1, D2, D7 |
| X3 | PB | "Read-only/archive form" has no definition, and the repository has no control that enforces it (no owner file, no `.github` directory) | **Gap** | Open. Decision D2 |
| X4 | A5; RC | ADR-005 classifies changes by risk. The role catalogue makes the security owner accountable for evidence classification, but no scheme exists | **Gap** | Open. Decisions D4, D5 |
| X5 | PB ("must not be deleted by default") versus secret remediation and personal-data handling | The default is not a prohibition, but no rule says what record permits departing from it | **Tension** | Open. Decisions D3, D9 |
| X6 | SR; PB; PL findings | The attestation assumed evidence free of personal data and the repository is public. No rule covers existing exposure | **Gap** | Open. Decision D10 |
| X7 | RC assignment rules; CN Governance; ER | The combined-roles allowance is stated for the product sponsor and delivery lead and for PILOT-001 only. The role catalogue requires a documented exception for conflicting roles or inadequate separation of duties outside that pilot rule [RC assignment rules]. The security owner stated on 2026-12-04 that none exists [RR T018 entry]. An exception needs the project owner's approval and the security owner's co-approval. Here these are one person, so no approval is independent | **Gap** (accepted pilot risk) | Accepted for R0/R1 only. Whether to document an exception is a D12 decision |
| X8 | A5 (a gate must be enforced by the delivery mechanism in use; a prompt alone is not a gate) | PILOT-001 gates are recorded in Markdown after approval in chat. Whether that meets "enforced by the delivery mechanism" is not settled in the sources | **Gap** (agent judgement) | Open. Related to D7 and the system of record [J] |
| X9 | BL (system of record: interim Git rule) | Archive options (R-C, A-B, option 5) need a second place for evidence, which the system-of-record decision does not yet cover | **Dependency** | Open. Section 11 |
| X10 | RR; INDEX; P001-001 records | Evidence files cite commit identifiers that changed in the 2026-12-04 history rewrite, and the update of those citations is open | **Gap** (records) | Open. Decision D10 |
| X11 | A5; CN Risk and control model | A change classified above R1 pauses and returns to the earliest newly required gate. Adoption of this policy is not classified by this item | **Alignment** | Met in this draft: section 9 sets no class [A5; CN] |
| X12 | A4; CN | A repository may not weaken an applicable baseline control without an approved, documented, time-bounded exception. Any adoption that relaxes the "no personal data" attestation or the "not deleted by default" rule would be a baseline change or an exception | **Alignment** | Candidate wording below is not applied |

No conflict was found between the proposal's options and ADR-003, ADR-005 or the constitution beyond the points above [J].

### Candidate baseline wording (candidates only)

**CANDIDATE. Not approved. Not applied to any baseline file or ADR. Agent-drafted for the security owner's consideration.**

- **C-1, attestation (for D6, Option 1 in `plan.md`).** "Pilot evidence will contain no secrets or production credentials, and no personal data other than the names and roles of the people who hold ASEP roles or approve gates, recorded as the role catalogue requires, and only where the people named have agreed to it."
  Condition "only where the people named have agreed to it" added on the security owner's disposition of 2026-12-04 [RR T018 entry]. C-1 is still a candidate and is applied to no file.
- **C-2, departure from the default (for D3 and D9).** "Evidence is not deleted or rewritten by default. It may be changed or removed only on a recorded security-owner decision that names the record, the reason, the option used and the backup taken."

---

## 11. Dependencies and boundaries with other open decisions

This proposal depends on or borders the decisions below. It does not decide any of them [SP FR-015].

| Decision | State and owner | How this proposal relates | What this proposal does not do |
| --- | --- | --- | --- |
| Identity, authorisation and least-privilege model | Open. Security owner. Needed before any agent execution beyond A0 [BL; SR] | Access options A-A to A-C and credential revocation depend on it | Does not define identities, credentials or least-privilege rules |
| System of record for specifications, approvals and evidence | Interim rule in place (Git repository). Architecture owner. Needed before expansion beyond PILOT-001 [BL] | Archive and restricted-location options (R-C, A-B, remediation option 5) need a second place for evidence | Does not choose a system of record or a second store |
| Cross-repository change and release governance | Open. Architecture owner. Needed before a multi-repository pilot [BL] | An adopted policy would need a way to apply across repositories | Does not address cross-repository governance, which is out of scope [SP FR-015] |
| Baseline distribution, versioning and drift detection | Open. Platform owner. Needed before multi-repository adoption [BL] | Candidate wording in section 10 would need this route to be applied across repositories | Does not propose a distribution mechanism |

Boundaries held by this item: documentation only, no tooling or enforcement, no credential use, no change to baseline policy or ADRs, no action on the repository's history or visibility [SP FR-012; BR].

---

## 12. Source and assumption register, and traceability

### 12.1 Source keys

| Key | Source |
| --- | --- |
| CN | `.specify/memory/constitution.md` (v1.1.0): Principles, Risk and control model, Governance |
| A3 | `docs/adr/ADR-003-evidence-as-a-delivery-artifact.md` |
| A4 | `docs/adr/ADR-004-repository-local-governance.md` |
| A5 | `docs/adr/ADR-005-risk-classification-and-gates.md` |
| RC | `docs/engineering/ROLE_CATALOGUE.md` |
| PC | `docs/engineering/METHODOLOGY_V1_PHASE_CARDS.md` |
| SM | `docs/engineering/SPECKIT_MAPPING.md` |
| AM | `docs/AUTONOMY_MODEL.md` |
| GL | `docs/GLOSSARY.md` |
| BL | `docs/DECISION_BACKLOG.md` |
| PB | `docs/engineering/PILOT-001-brief-to-approved-plan.md` (interim evidence, provenance and record rules) |
| SR | `docs/engineering/PILOT-001-START-RECORD.md` (assignments, attestation) |
| ER | `docs/evidence/pilot-001/START-RECORD.md` (completed start record: roles, accepted risk, data sent to provider) |
| IDX | `docs/evidence/pilot-001/INDEX.md` ("Required check") |
| BR | `docs/evidence/pilot-001/P001-002/01-BRIEF.md` (approved brief, narrowing clauses, triggers) |
| SP | `docs/evidence/pilot-001/P001-002/spec.md` (SHA-256 `96d26c46c60fd8d4c91a757e9688f3af8c64b3ce63022ec8b44af9cec338a399`) |
| PL | `docs/evidence/pilot-001/P001-002/plan.md` (approved at G3) |
| RR | `docs/evidence/pilot-001/P001-002/06-REVIEW-RECORD.md` (gates and 2026-12-04 entries) |
| DN | `docs/evidence/pilot-001/P001-002/09-DECISION-NOTE.md` (decides nothing; status update of 2026-12-04) |
| P1 | `docs/evidence/pilot-001/P001-001/` records (what pilot evidence contains: brief, specification, draft ADR, delivery plan, checklist, review record, check output) |
| J | The agent's judgement. Not a sourced fact |

### 12.2 Assumptions

| ID | Assumption |
| --- | --- |
| AS-1 | Cost, effort and time of the options are not estimated. No data exists in the sources |
| AS-2 | The proposal serves the repository-based evidence model of PILOT-001. Cross-repository evidence, other organisations' records and customer data are out of scope [SP Assumptions] |
| AS-3 | The labels C-A, C-B and C-C and their words are illustrative. They are not proposed names |
| AS-4 | Facts about the repository (public, 8 commits, the worked example) are as recorded on 2026-12-04 and have not been re-checked for this document; the agent made no external call. The security owner confirmed the worked example in 5.4 as accurate on 2026-12-04 [RR T018 entry] |
| AS-5 | Applicable law and platform policy take precedence over ASEP rules. This proposal gives no legal advice [SP Assumptions; CN Governance] |
| AS-6 | A decision-list entry names a likely owner only where a source does, or where the role catalogue makes the security owner accountable [BL; RC] |
| AS-7 | The security owner's stated plan of 2026-12-04, as recorded in the T018 entry of `06-REVIEW-RECORD.md`, is to keep the repository public and to fork it to a private repository if ASEP is deployed to an organisation AWS account. It is the owner's statement, not a decision on D2 or D8, and it is treated as an assumption here [RR] |

### 12.3 Traceability: requirements to sections or records

| Requirement | Where it is met |
| --- | --- |
| FR-001 purpose, scope, status, sources, what is left to the security owner | Section 1, section 12.1, section 8 |
| FR-002 retention | Section 2 |
| FR-003 classification | Section 3 |
| FR-004 access | Section 4 |
| FR-005 secret redaction and remediation | Section 5 (seven options, none required in every case) |
| FR-006 risk assessment | Section 6 |
| FR-007 verification approach | Section 7 |
| FR-008 security-owner decisions | Section 8 |
| FR-009 delivery plan | Section 9 |
| FR-010 alignment and candidate wording | Section 10 |
| FR-011 classification of later adoption | Sections 9 and 1 (banner) |
| FR-012 no code, tooling, real secrets | Every section. Checked by V-03, V-04, V-05 in `07-CHECK-OUTPUT.md` |
| FR-013 claims cited or labelled | Every section. Checked by V-09 |
| FR-014 index entry, review record, no agent approvals | Records: `INDEX.md`, `06-REVIEW-RECORD.md` |
| FR-015 other open decisions | Section 11 |
| FR-016 tracked changes versus ignored `.specify/feature.json` | Records: `01-BRIEF.md` (feature.json record) and V-12 in `07-CHECK-OUTPUT.md` |
| SC-001 a disposition per topic | Sections 2 to 5, each with a decision part; human disposition in `06-REVIEW-RECORD.md` after review |
| SC-002 current position plus at least two alternatives | Sections 2.1 and 2.3, 3.1 and 3.3, 4.1 and 4.3, 5.1 and 5.3 |
| SC-003 at least six remediation options, none mandatory | Section 5.3 |
| SC-004 decision list complete | Section 8.1 |
| SC-005 claims cited or labelled | Section 12.1 and 12.2. Sample check V-09 |
| SC-006 pattern search and read check | `07-CHECK-OUTPUT.md` (V-04, V-05). Named persons are reported as findings and not as a pass |
| SC-007 change set boundary | `07-CHECK-OUTPUT.md` (V-01, V-02, V-12) |

