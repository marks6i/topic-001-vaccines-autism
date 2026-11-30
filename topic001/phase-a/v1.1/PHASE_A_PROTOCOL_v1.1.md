> **REVIEW CANDIDATE — NOT APPROVED OR FROZEN.** Phase A Protocol v1.1 candidate incorporating approved decisions D40–D52. Historical v1.0 status statements and decision-history references are retained for reconciliation before successor approval. This file is not the registered protocol.

# Topic 001 — Phase A Prespecified WHO Audit and Evidence-Update Protocol

**Version:** v1.1 — REVIEW CANDIDATE; NOT APPROVED OR FROZEN
**Baseline prepared:** 2026-11-14 (historical v1.0 preparation; consolidated from v0.3). **v1.1 candidate amendment initiated:** 2026-11-19 (D40/D41); D42 source-handling clarification approved 2026-11-20.
**Status:** v1.1 successor candidate incorporating D40–D52; this complete successor package has not been approved or frozen. Phase A v1.0 was approved on 2026-11-14 and frozen at `phase-a-v1.0-freeze` (`05665741b49b45514a8143b01189e01229473b96`). OSF registration has not been submitted; substantive research has not begun.
**Authority:** Approved `CHARTER.md` v0.3 (2026-10-30) and D01–D52 in `DECISION_REGISTER.md`. D32–D38 were retrospectively recorded at commit `791c80d`; the original approval dates remain unestablished. Individual approvals do not approve this complete successor.
**Successor amendment authority:** D39 approved the historical v1.0 protocol; its repository freeze was a separate subsequent action. D40 (C2; 2026-11-19) amended the exposure-question GRADE starting point; D41 (C1; 2026-11-19) clarified implementation; D42 (C1; 2026-11-20) governs source preservation and hash verification. D43 governs review-level appraisal; D44–D48 govern GRADE compatibility, nested case-control applicability and methodological provenance. D49–D52 add approved GRADE compatibility, FI-001 closure, release classification and evidence-exposure/provenance safeguards. None approves or freezes v1.1, submits OSF registration, or authorizes substantive research.
**Scope:** A0 preparation; A1 WHO methodological audit; A2 independent assessment of potentially omitted and updated evidence.
**Not in scope:** The separately registered Phase B focused MMR–ASD systematic review and any claim of completed evidence synthesis.

> **Readiness convention:** Methodological decisions approved in Steps 119–129 are operative in the relevant sections. Operational implementation and synthetic validation are execution-gate obligations, not registration prerequisites. This candidate does not authorize substantive research.

## Registration-facing administrative metadata — investigator-confirmed

- **Review author / guarantor:** Mark Solinski, Independent Researcher (no institutional affiliation). Correspondence through OSF profile/registration where supported; no public correspondence email designated. OSF communication functionality must be confirmed before describing it as a direct messaging channel.
- **Contributions:** Single-investigator design, methodological decisions, evidence verification, analysis, and reporting; AI assistance and its limitations are disclosed in `DISCLOSURE_AND_INDEPENDENCE.md`. Investigator reconfirmed sole-investigator status, independence, self-funding, no relevant conflicts or prior advocacy position, and currency of the existing disclosure in Step 347 (2026-11-25 Arizona). Reconfirm current disclosures at subsequent applicable gates; preserve documented human, AI-assisted and automated exposure and uncertainty about methodological influence; do not assert complete blinding.
- **Funding:** Investigator self-funded; no external financial support, as stated in approved `DISCLOSURE_AND_INDEPENDENCE.md` v1.0 (2026-10-30). Confirmed by investigator on 2026-11-14.
- **Sponsor:** No organizational sponsor or sponsoring institution, per the approved disclosure. **Sponsor role:** Not applicable; investigator controls design, conduct, interpretation and publication. Confirmed by investigator on 2026-11-14.
- **Registration:** OSF planned; no registration identifier exists yet. Add stable identifier only after registration succeeds.
- **Protocol amendments:** Follow approved R10 change-control categories, dated Git history and OSF amendment record; the v0.3–v0.5 working drafts are preregistration development history, not registered protocols.
- **Meta-bias:** Assess selective reporting using available protocols, registrations, outcomes and missing results; examine small-study effects or funnel-plot approaches only when adequate numbers of sufficiently comparable studies make them interpretable. Record when evaluation is not feasible and avoid interpreting non-detection as absence of bias. See R07.3 and R08.

## 1. Purpose, questions, and boundaries

The project independently evaluates the transparency, methodological defensibility, and reproducibility of the September 2026 WHO evidence review concerning childhood vaccination exposures and autism spectrum disorder (ASD). Phase A comprises two linked but distinct workstreams:

- **A1 — WHO audit:** Determine whether the WHO review's questions, search, eligibility, study inventory, appraisal, synthesis, numerical claims, and interpretations can be traced to evidence and justified under prespecified review criteria.
- **A2 — Omitted and updated evidence:** Independently identify and assess potentially eligible evidence omitted from the WHO review or becoming available after its *actual* search cutoff, distinguishing justified exclusions, delayed discovery/indexing, corrections, and genuinely new evidence.

Phase A covers **all vaccination exposures within the WHO review's stated scope**, preserving exposure-specific comparisons. ASD is the primary outcome for independent A2 eligibility; other neurodevelopmental outcomes are catalogued separately. No cross-exposure pooling is permitted merely for convenience. The subsequent focused MMR–ASD causal-evidence review belongs to B0–B2, with its own protocol and OSF registration. [D01, D02, D08, D11, D15, D16; Charter §§2–4]

**A1 audit questions:** (1) Are WHO methods and decisions reproducible? (2) Are study/report counts, exclusions, judgments, and major claims traceable? (3) Are contrary evidence and different vaccine exposures handled consistently? (4) Are statistical and causal interpretations appropriately qualified? (5) What potentially eligible evidence is absent or newer, and why? (6) What numerical checks are feasible? [Charter §4]

## 2. Review objects, source versions, and preparatory work

The primary audit object is the authenticated WHO report identified by ISBN 9789240123533 (issued 2026-09-02 according to the verified parent IRIS item; edition designation not established), with its actual appendices, references, corrections, and any identified registration or protocol. Related WHO **2025 technical material and December 2025 statement** are separate documentary sources, not interchangeable versions. Record bibliographic identifiers, URLs, retrieval dates, publication/version information, source-file hashes, and relationships in `02_sources/SOURCE_REGISTER.csv`. Archive source documents locally where legally permissible; do not assume all documents may be redistributed. [D12–D14, D22]

A0 may include source identification, source-version reconciliation, method development, and clearly marked pilots. Record any exposure to published results before registration. Preparatory activity must not be represented as a completed audit, systematic search, screening, or synthesis. [Charter §8; D23]

**A1 verification target (not a registration blocker):** Verify the precise WHO publication versions, available appendices, underlying protocol, stated search cutoff(s), and exact denominator definitions for the reported study categories. D13 requires auditing the reported **31 primary studies, five meta-analyses, and 21 narrative reviews**; these are audit targets, not independently verified counts.

## 3. A1 — WHO methodological and documentary audit

Assess the WHO review at the **review level** using ROBIS as the primary risk-of-bias instrument, PRISMA 2020 reporting criteria, and a prespecified reproducibility/traceability checklist. AMSTAR 2 is not applied in the main Phase A etiological WHO audit under the investigator-approved Step 311 Option C decision. Keep reporting completeness, review-level risk of bias, and primary-study risk of bias separate. [D12 historical; P311-3 and P311-4 Option C supersede AMSTAR 2 application]

For each consequential WHO claim or evidence table, create a traceable link among claim, source location, underlying reports/studies, reported estimate or judgment, and verification outcome. Reconcile search databases and periods, eligibility rules, selection flow, study/report identities, risk-of-bias procedures, evidence tables, and stated conclusions. Preserve WHO's own judgments verbatim or faithfully transcribed alongside independent audit assessments; never overwrite them. Document missing or inaccessible supporting material as a limitation, not as confirmation. [D12–D14, D19, D20]

**Numerical verification:** Attempt documentary and arithmetic verification of each *principal* WHO numerical claim. Deeper work may range from aggregate reconstruction to original-data reruns or alternative-model reanalysis, conditional on data access and feasibility. Label each reproduction tier and distinguish it from independent replication. Prioritize deeper checks using prespecified criteria covering claim influence, statistical importance, methodological complexity, accessible data, study-design diversity, and discordant findings. [D14; original draft P7]

**Prespecified R02 procedure (Step 119):** Inventory all potentially consequential WHO analyses; assess importance before feasibility using influence on conclusions, analytical complexity, methodological diversity and discordance. Separately assess data feasibility. Target 3–5 feasible deeper V3 reproductions without treating that range as a hard minimum or maximum. Preserve important unreproducible candidates, record attempts and limitations, and document selections before seeing independently reproduced results. Operational checklists and logs are completed before use.

## 4. A2 — Evidence-update question, classifications, and eligibility

**Question:** Among human comparative epidemiological studies of childhood vaccination exposures within the WHO review's scope, what potentially eligible evidence bearing on ASD was omitted, excluded, delayed in discovery, corrected, updated, or published after the WHO review's actual cutoff, and how might it affect interpretation? [D15–D16]

Maintain mutually intelligible discovery categories: **potentially omitted at cutoff**, **justifiably excluded**, **newly available after cutoff**, **delayed indexing/discovery**, and **correction or updated analysis**. Classification requires recorded dates and evidence; do not assume that absence from WHO's inventory proves an omission. Record preprints, reviews, noncomparative reports, and other neurodevelopmental outcomes in distinct contextual inventories, not as interchangeable primary ASD effect estimates. [D15–D16]

Primary A2 eligibility is based on **human comparative epidemiological evidence**, a vaccination exposure within WHO scope, ASD outcome, and an interpretable exposure/comparator contrast. Eligibility must be independent of effect direction or statistical significance. Preserve differences in vaccination type, timing, comparator, design, ascertainment, and population. Distinguish records, publications/reports, underlying studies, and overlapping participant cohorts. Retractions and corrections must be documented explicitly. [D16, D18]

### R03 — Prespecified A2 eligibility and exclusion rules

**Population and exposure.** Eligible studies involve human populations
and vaccination exposures administered directly during childhood,
within the WHO review's stated scope. No geographic, sex, or
healthcare-system restrictions apply. There is no arbitrary upper
age limit for ASD diagnosis or ascertainment. Preexisting
developmental conditions do not automatically exclude a study.
Maternal vaccination during pregnancy is recorded separately as
contextual evidence, not included in the primary A2 evidence set.

**Eligible designs and comparators.** Eligible designs include
prospective and retrospective cohorts, case-control and nested
case-control studies, qualifying self-controlled designs, and
randomized trials where an appropriate comparison and ASD outcome
are available. Self-controlled designs must be capable of validly
addressing the vaccination–ASD relationship. Eligible contrasts
include vaccinated versus unvaccinated, vaccination timing or
schedules, cumulative exposure, and other interpretable vaccination
comparisons. Ecological studies, case reports, case series, and
systematic reviews/meta-analyses are retained in contextual
inventories rather than treated as primary comparative evidence.
Eligibility does not depend on the direction or statistical
significance of findings.

**ASD outcome.** Eligible ascertainment includes clinical diagnoses
using DSM or ICD criteria, medical-record diagnoses, validated
diagnostic assessments, healthcare or administrative registry
diagnoses, and parent-reported professional diagnoses. The last
category is flagged for potential misclassification. Autistic traits
or screening scores without diagnostic confirmation, and studies
reporting only other neurodevelopmental outcomes, are contextual
evidence rather than eligible primary ASD outcomes. A study with
multiple outcomes is eligible if it provides an identifiable ASD
outcome. No minimum follow-up duration is imposed; age at outcome
assessment and follow-up duration are recorded and evaluated for
adequacy during appraisal.

**Primary full-text exclusion codes.** Record one primary reason,
with secondary reasons when useful:

| Code | Reason |
|---|---|
| E01 | Nonhuman population |
| E02 | No eligible childhood vaccination exposure |
| E03 | No identifiable eligible ASD outcome |
| E04 | Ineligible comparative epidemiological design |
| E05 | No interpretable vaccination comparator |
| E06 | Duplicate report already represented in the inventory |
| E07 | Insufficient information to establish eligibility after reasonable retrieval attempts |
| E08 | Retracted report, excluded from primary evidence synthesis |
| E09 | Other prespecified reason, with explanation |

**Special handling.**

- Link multiple publications and analyses to their underlying
  studies and cohorts; avoid double-counting. A later report using
  the same cohort is not automatically a duplicate.
- Record preprints separately, link them to subsequent peer-reviewed
  versions, and document substantive changes. Prefer the
  peer-reviewed version for primary evidence assessment.
- Retain retraction and correction histories. Exclude retracted
  findings from primary synthesis and use corrected estimates
  where available, preserving original values for traceability.
- Do not exclude otherwise eligible studies solely because
  numerical information is insufficient for meta-analysis;
  retain them for structured narrative synthesis.
- Record inaccessible full texts and retrieval attempts. Use
  an unresolved status rather than automatically excluding them.
- Record relevant unpublished studies and registry entries
  separately, noting implications for publication bias and
  evidence completeness without treating unverified results
  as equivalent to fully documented primary studies.

**Eligibility status.** Apply the distinct workflow, eligibility, and exclusion-reason fields in R05.2 and §16.2. Use AWAITING_RETRIEVAL and AWAITING_CLARIFICATION for pending cases. An unretrieved report remains separate from full-text eligibility exclusions under R04.8. Apply E07 only when the approved documented-effort and eligibility criteria are met. Keep duplicate reports linked in the report-to-study inventory.

These criteria govern A2 independently. A1 separately reconstructs
and evaluates WHO's original eligibility rules.


## 5. Search sources, periods, and documentation

**R04 methodology approved under D24 and D25; incorporated into this successor candidate.** Use a **free-first** search strategy: PubMed/MEDLINE, Europe PMC, and WHO Global Index Medicus as core A2 sources. Supplement with systematic-review resources, registries, citation tracking, and relevant gray literature. Subscription databases (e.g., Embase or PsycINFO) are optional if legitimately accessible; document coverage gaps. Do not impose a priori language or study-design restrictions at retrieval. Distinguish A1 reconstruction of WHO methods from A2 independent discovery. [D05, D06, D15, D17, D23, D24]

### R04 — Search periods and update rules

- **WHO historical-comparison reconstruction:** January 1, 2010–August 31, 2025, matching the reported review period as closely as available information allows. This is a **reconstruction**, not an assertion that WHO's exact platform queries, execution dates, or date limits have been replicated.
- **Independent A2 evidence update:** January 1, 2025–the actual final formal search date. The January–August 2025 overlap is intentional to reduce missed records around the historical boundary.
- **Foundational-evidence check:** Supplementary searches without a pre-2010 lower date limit to identify potentially relevant earlier evidence.
- Distinguish **publication date** from **database indexing/entry date** and record each interface's date-field semantics. Do not silently equate these.
- **Formal search and final-update schedule (R04.6.2):** Conduct initial formal searches after Phase A OSF registration. Perform a final update of all core database searches within 30 calendar days before submission of the final Phase A report for publication. If submission is delayed beyond that interval, repeat the update. Refresh supplementary searches where feasible and document any limitations. The latest completed formal search date defines the evidence-search cutoff. Record actual execution dates, time zones, restrictions, results, and deviations.

### R04.7 — Translation escalation and verification

No publication is excluded solely because of its language.

1. **Initial screening:** Use translated titles and abstracts,
   including machine translation where necessary. Advance uncertain
   records rather than exclude them.

2. **Full-text assessment:** Use machine-assisted translation to
   assess eligibility and extract relevant information. Preserve
   the original text and relevant translated passages.

3. **Consequential verification:** Seek independent human translation
   or verification when ambiguity could materially affect eligibility,
   numerical findings, or conclusions. Document when such verification
   is unavailable.

Record the original language, translation method or tool, passages
translated, verification status, and unresolved uncertainties.

Machine translation alone must not justify excluding a potentially
eligible study when consequential ambiguity remains.

### R04.8 — Unavailable database exports and full texts

**Database exports and access**

1. When bulk export is unavailable, export records in batches or
   individually. Record the method, interface limits, and counts.
2. For incomplete or failed exports, retry using available formats
   or interfaces. Preserve the original query and document missing
   records and unresolved discrepancies.
3. When database access is unavailable, attempt legitimate
   alternative access and document resulting coverage limitations.
4. Preserve available identifiers and metadata. Record retrieval
   attempts, dates, sources, outcomes, and technical restrictions.

**Full-text retrieval**

1. Seek unavailable full texts through legitimate open-access
   repositories, institutional copies, and author-provided versions.
   Contact authors when practical.
2. Retain bibliographic records when full texts remain unavailable.
   Document retrieval attempts and classify these reports as
   awaiting retrieval or unavailable, not as eligibility exclusions.
3. Distinguish reports not retrieved from reports retrieved and
   subsequently excluded for prespecified eligibility reasons.
4. Do not invent missing study characteristics or numerical results,
   and do not use unauthorized access methods.

**Reporting and implications**

Report unavailable full texts separately in the PRISMA flow.
Identify potentially consequential missing evidence and discuss
its implications for selection bias, completeness, and uncertainty.
Preserve source provenance and document unresolved access limitations.

### R04 — Candidate database strategies and validation

The following are **pilot-validated candidate strategies**, to be transcribed and rechecked on the live interface when formal searches are executed. Pilot counts are snapshots, **not formal PRISMA identification totals**. Searches used no date restrictions for development. Record the eventual platform, exact syntax, field codes, date limits, and executed result counts independently.

#### 5.1 PubMed/MEDLINE — R04.2

**Pilot:** 1,275 results, unrestricted by date. Five of five selected known primary-study validation records retrieved. This positive-control check is not a statistical estimate of search sensitivity.

```text
(
  "Vaccination"[Mesh]
  OR "Vaccines"[Mesh]
  OR vaccin*[tiab]
  OR immuniz*[tiab]
  OR immunis*[tiab]
  OR MMR[tiab]
  OR "measles mumps rubella"[tiab]
  OR thiomersal[tiab]
  OR thimerosal[tiab]
)
AND
(
  "Autism Spectrum Disorder"[Mesh]
  OR autis*[tiab]
  OR "pervasive developmental disorder"[tiab]
  OR "pervasive developmental disorders"[tiab]
  OR Asperger*[tiab]
)
```

Validation probes: Hviid 2019 (PMID 30831578), Jain 2015 (25898051), DeStefano 2013 (23545349), Uno 2012 (22521285), Uno 2015 (25562790). These are retrieval probes, **not** inclusion decisions.

#### 5.2 Europe PMC — R04.3

**Pilot:** 1,212 results, unrestricted by date. Five of five selected primary-study validation records and seven of eight broader known records retrieved. A simpler free-text pilot yielded 1,067; a naive nested MeSH/title-abstract expression produced an anomalous 601,158 due to query parsing. The four-way OR-of-intersections expression below was selected after that validation issue.

```text
(
  MESH:"Vaccination" AND MESH:"Autism Spectrum Disorder"
)
OR
(
  MESH:"Vaccination"
  AND
  (
    TITLE_ABS:autis*
    OR TITLE_ABS:"pervasive developmental disorder"
    OR TITLE_ABS:"pervasive developmental disorders"
    OR TITLE_ABS:Asperger*
  )
)
OR
(
  (
    TITLE_ABS:vaccin*
    OR TITLE_ABS:immuniz*
    OR TITLE_ABS:immunis*
    OR TITLE_ABS:MMR
    OR TITLE_ABS:"measles mumps rubella"
    OR TITLE_ABS:thiomersal
    OR TITLE_ABS:thimerosal
  )
  AND MESH:"Autism Spectrum Disorder"
)
OR
(
  (
    TITLE_ABS:vaccin*
    OR TITLE_ABS:immuniz*
    OR TITLE_ABS:immunis*
    OR TITLE_ABS:MMR
    OR TITLE_ABS:"measles mumps rubella"
    OR TITLE_ABS:thiomersal
    OR TITLE_ABS:thimerosal
  )
  AND
  (
    TITLE_ABS:autis*
    OR TITLE_ABS:"pervasive developmental disorder"
    OR TITLE_ABS:"pervasive developmental disorders"
    OR TITLE_ABS:Asperger*
  )
)
```

Known record not retrieved: Barile 2012 (PMID 21785120); its eligibility as ASD primary evidence was not established. Gallagher & Goodman 2010 (PMID 21058170) was retrieved but subsequently retracted (retraction PMID 42166532); retracted reports are not eligible primary evidence under R03. A limited `MESH:"Vaccines"` check added no known validation records. These observations do not establish exhaustive recall.

#### 5.3 WHO Global Index Medicus — R04.4

**Pilot:** 45 results, unrestricted by date, **All indexes** and **All Information Sources**, with no additional filters. The expanded controlled-vocabulary terms did not increase the pilot count. One GIM-indexed positive control was Nam et al. (2010), *Prenatal, Perinatal and Infancy History of Autism Spectrum Disorder*, GIM ID `wpr-35054`; this is a coverage/retrieval control, not an eligibility determination. Hviid 2019 was not located in the tested GIM title/author searches, illustrating indexing/coverage limitations.

```text
(
  (
    vaccin*
    OR immuniz*
    OR immunis*
    OR MMR
    OR "measles mumps rubella"
    OR thiomersal
    OR thimerosal
    OR mh:"Vaccination"
    OR mh:"Vaccines"
    OR mh:"Immunization"
  )
  AND
  (
    autis*
    OR "pervasive developmental disorder"
    OR "pervasive developmental disorders"
    OR Asperger*
    OR mh:"Autism Spectrum Disorder"
    OR mh:"Autistic Disorder"
  )
)
```

### R04 — Supplementary discovery

#### 5.4 Backward and forward citation chasing — R04.5.1 / R04.5.3

Inspect reference lists and forward citations of relevant systematic reviews and eligible primary studies, including the WHO 2025 technical review, WHO 2026 review, other systematic reviews/meta-analyses, and public-health assessments. Conduct **up to two rounds**, stopping early if a round yields no new potentially eligible records. For each seed and round log seed identifier, direction, citation source/platform, date, retrieved counts, new candidate counts, and provenance. Distinguish A1 WHO-source tracing from A2 independent discovery. Do not count a review itself as eligible primary evidence merely because it serves as a discovery seed.

#### 5.5 Trial registries — R04.5.2

Search **ClinicalTrials.gov** and **WHO ICTRP** using initially unrestricted relevant terms. Preserve exact query, date, result count, registry identifier, status (including ongoing, completed, terminated, and unpublished), and linked publications. Reconcile registry entries and reports using registration identifiers and provenance. Registry-only findings must still satisfy eligibility and appraisal rules; they are not automatically pooled.

#### 5.6 Gray literature and unpublished findings — R04.5.4

Search accessible government/public-health reports, institutional theses/dissertations, preprints, and registry-linked unpublished findings. Apply the same substantive population/exposure/comparator/outcome/design eligibility standards. Track peer-review/publication status and overlapping versions; distinguish contextual sources from eligible primary evidence. Do not automatically combine unpublished findings quantitatively with published studies. Record source access, query/search route, date, counts where available, and limitations.

### R04 — Search execution records

For **each** formal database or supplementary search record:

1. Search execution identifier and classification (**pre-registration pilot** versus **post-registration formal**).
2. Database/resource, interface/platform, source version if available, date and time with time zone.
3. Exact executed query, field tags, controlled vocabulary, applied date ranges and all restrictions (including explicit absence of restrictions).
4. Returned hit count; export method, file name/format, exported record count, and any interface/export caps.
5. Technical limitations, inaccessible results, deviations, their dates, reasons, and potential implications.

A later rerun or amendment receives a new execution record. Preserve the difference between bibliographic discovery and successful full-text acquisition.

**R04 operational specifications approved:** Translation escalation (R04.7), unavailable database exports and full-text retrieval (R04.8), and the 30-day final search-update rule (R04.6.2) are specified above. Formal search execution dates, counts, and the final evidence cutoff will be recorded when searches actually occur. Validate live syntax and field behavior at execution; preserve and explain any changes. [D06, D17, D23, D24]

## 6. Import, deduplication, screening, and selection

### R04 — Export preservation, deduplication, and provenance

1. Preserve each original formal-search export **immutably**; record file name, resource, execution ID/date, record count, and **SHA-256**. Normalize and process only derived copies.
2. Create a consolidated **record** inventory retaining source-native identifiers, source/execution links, and the original record representation or reference.
3. Deduplicate in an auditable sequence: (a) exact persistent identifiers such as DOI/PMID; (b) normalized title, publication year, and first author; (c) other bibliographic comparisons; (d) manual adjudication for ambiguity. **Do not merge solely on title similarity.** Preserve reasons, matched fields, operator/decision, and dispositions. Leave unresolved ambiguous entries separate pending review.
4. Preserve **all source provenance** when one record is retrieved from several databases or executions.
5. Distinguish **record** (retrieved database entry), **report** (publication or document), and **study** (underlying investigation); map multiple reports to the same study only with documented justification. Maintain separate A1 and A2 inventories.
6. Retain an audit trail for matching, exclusions, reclassification, and corrections. Produce **PRISMA 2020** flow counts at the appropriate record/report/study levels, with source-specific identification counts where applicable.

Screening decisions, exclusion sampling, verification, and adjudication beyond deduplication follow approved R05 methodology (D26); no screening has been executed.

### R05 — Screening and study selection (methodology approved under D26)

**Scope and status.** The following R05.1–R05.4 procedures are approved
for the *working* Phase A protocol. They have not been executed. A1
reconstructs WHO's own eligibility/inventory decisions and assesses
their consistency; A2 independently screens against R03. Do not apply
A2 eligibility rules retroactively to WHO's A1 inventory. Review-level
WHO methodological judgments remain in the WHO audit framework.

**R05.1 — Normalized, auditable screening data.** Maintain seven curated
CSV relations: `import_batches.csv` (import batch ID, search execution
reference, source, export path and SHA-256, import timestamp),
`records.csv` (record ID, batch ID, source-native record identifier,
original-export locator, nullable canonical report ID, deduplication
status), `reports.csv` (report ID and conventional, optionally incomplete
bibliographic fields), `report_identifiers.csv` (report identifier ID,
report ID, identifier type and normalized value), `studies.csv` (study
ID and minimal descriptive fields), `report_study_links.csv` (report ID,
study ID, relationship type and confirmation status), and
`screening_events.csv` (append-only report-level assessment events).
Use permanent, never-reused project IDs for records (`REC-`), reports
(`REP-`), studies (`STU-`), imports (`IMP-`), and events (`EVT-`).
Keep original source exports immutable. Maintain at least third-normal-
form curated relations, avoiding repeated authoritative identifiers or
attributes retrievable through joins; do not over-decompose ordinary
bibliographic citations, author strings, or variable-precision dates.
Allow null or unknown fields where the source lacks information.
Use explicit report–study links to represent many-to-many relations;
do not force unknown study identity at initial screening. Preserve
source-record provenance, merge justifications, and A1/A2 inventory
membership without conflating records, reports, and studies.

**Shared event schema.** Each report-level event records its permanent
ID, report ID, `assessment_type` (A1 or A2), stage, decision, optional
reason, reviewer, UTC ISO-8601 timestamp, justification/evidence, event
purpose (initial, verification, adjudication, correction), and optional
prior event/amendment reference. A1 and A2 share the event table where
they share the same data structure; review-level WHO audit findings
remain in the existing audit framework. Derive current status from
events rather than overwriting decisions. Implement automated checks
for primary and foreign keys, permitted codes, identifier uniqueness
where warranted, dates, acyclic correction links, and reconciliation.
The schema is a prespecified design; do not report that populated
screening datasets or validation scripts already exist.

**R05.2 — Screening and edge cases.** After auditable deduplication,
screen canonical A2 reports at title/abstract stage using `ADVANCE`,
`EXCLUDE`, or `UNCERTAIN`; both `ADVANCE` and `UNCERTAIN` proceed to
full-text retrieval. Exclude at this stage only when ineligibility under
R03 is clear. Full-text decisions are `INCLUDE`, `EXCLUDE`,
`AWAITING_RETRIEVAL`, or `AWAITING_CLARIFICATION`; the latter two are
pending, not eligibility exclusions. Preserve a distinct unresolved
status where necessary. Record one primary full-text exclusion reason,
plus secondary reasons when useful, using R03's existing E01–E09
codes; do **not** introduce competing exclusion vocabularies. The
primary-reason priority hierarchy is approved under Steps 120–121: E01 → E02 → E03 → E04 → E05 → E09 for established substantive exclusions, with E07 only after reasonable documented efforts when no established exclusion reason applies. In particular,
E07 (eligibility cannot be established after reasonable attempts) must
not be assigned merely because full text is unavailable: R04.8 requires
unretrieved reports to remain separate from full-text eligibility
exclusions. Maintain the approved distinction among workflow state, eligibility determination, and exclusion reason. Treat unclear exposure, ASD ascertainment, comparator,
or design conservatively; document translation uncertainties and
retrieval attempts. Link multiple publications, versions, overlapping
cohorts, and multi-study reports appropriately; do not double-count.
Track conference abstracts, preprints, corrections, and retractions
under the approved R03/R04 rules.

**R05.3 — Exclusion verification.** From title/abstract exclusions,
select a reproducible random sample of 10%, with a minimum of 30 and
maximum of 100 (or all exclusions if fewer than 30); document the
sampling frame, deterministic selection algorithm, random seed, and
selected IDs. Separately target high-risk exclusions (ambiguous
vaccination/ASD terminology, language/translation, study design, and
other consequential uncertainty). Prefer independent human verification
where available; otherwise perform a delayed, documented within-reviewer
reassessment, ideally blinded to the initial exclusion reason. Do not
represent within-reviewer or AI-assisted checking as independent human
screening. An erroneous exclusion is one that should have advanced.
For one detected error, correct it and investigate similar exclusions;
for two or more, expand random verification to 20% of exclusions; if
the observed error rate exceeds 5%, reassess all exclusions in the
affected category. Record the actual expanded sampling and any overlap
with targeted checks. Reassess **100% of full-text exclusions** before
finalizing eligibility flow. Report sample counts, observed errors,
uncertainty/confidence intervals appropriate to the random design,
corrections, independent-reviewer involvement, and limitations. These
thresholds are operational quality-control triggers, not a guarantee
of screening sensitivity.

**R05.4 — Adjudication, corrections, and flow reconciliation.** Record
independent reviewer assessments separately when available. Resolve
disagreements by documented discussion and, where feasible, additional
independent adjudication. Unresolved title/abstract disagreements
advance; unresolved full-text disagreements remain pending and are
explicitly reported, not silently converted into consensus. Record
corrections as new append-only events referencing superseded events;
distinguish errors under unchanged rules from reclassification caused
by an approved protocol amendment, referencing that amendment in the
decision register. Preserve original judgments, reasons, evidence,
reviewer identity, and timestamps. Reconstruct PRISMA 2020 counts from
source imports through deduplication, screening, retrieval, eligibility,
and included studies; distinguish records, reports, and studies, avoid
counting multiple reports as multiple studies, and separately report
unretrieved and unresolved reports. Validate all count reconciliations
and disclose unresolved discrepancies rather than adjusting totals
without evidence. No substantive screening begins before Phase A
approval and OSF registration.

## 7. Data extraction and provenance

### R06 — Extraction methodology (R06.1–R06.4 approved under D27)

**Scope and status.** This is the approved methodological design for the
working Phase A protocol, not evidence that extraction has occurred. It
refines D19: A1 WHO-reported and A2 independently extracted observations
remain logically distinct, with separate provenance and assessment-type
labels, while using shared normalized tables rather than redundant
physical datasets. Do not conflate WHO's review-level judgments with
primary-study numerical observations. Retain immutable source materials
subject to copyright, access, and privacy restrictions.

**R06.1 — Architecture.** Extend R05's report/study identity system;
reuse its permanent report and study IDs and report–study links. Plan
normalized curated relations for `study_characteristics.csv`,
`study_populations.csv`, `exposure_comparisons.csv`,
`effect_estimates.csv`, and append-only `extraction_events.csv`, avoiding
new tables where an R05 relation already stores an authoritative fact.
Use stable identifiers and foreign keys for distinct populations,
comparisons, estimates, and extraction events. Include `assessment_type`
(A1 WHO-reported or A2 independently extracted) and explicit report,
page/table/figure/supplement provenance on each source-dependent
observation. Permit multiple reports, populations, comparisons, and
estimates per study without duplicating study identity. A1 and A2
observations may be linked for discrepancy analysis, but neither
silently overwrites the other. Final column-level dictionaries and
validation code remain implementation tasks before use.

**R06.2 — Extraction content and precision.** Capture as applicable:
study/report identifiers and design/publication status; country,
setting, recruitment, eligibility and cohort characteristics; numbers
enrolled/analyzed/exposed/unexposed and ASD cases; vaccine formulation,
doses, timing, schedule and exposure ascertainment; comparator; ASD
criteria, ascertainment, diagnosis age; follow-up and attrition;
statistical model, adjustment variables, matching/weighting/clustering;
effect-measure type, estimate, confidence interval, standard error and
p-value; source location; funding, conflicts, corrections and
retractions. Preserve source-reported numerical strings and their
precision separately from typed analytical values and derived results;
record transformations, assumptions, code and input references. Use
explicit missingness statuses `NOT_REPORTED`, `UNCLEAR`,
`NOT_APPLICABLE`, and `NOT_YET_EXTRACTED` in documented status fields,
not as pseudo-numeric values. Preserve all relevant unadjusted,
adjusted, subgroup and sensitivity estimates, as well as conflicting,
corrected and superseded source values. Do not fabricate inapplicable
study-design fields or silently resolve conflicting sources.

**R06.3 — Estimate selection and overlap.** Extract broadly first;
select an estimate for each prespecified comparison and analysis using
an ordered, documented hierarchy: (1) closest alignment with the
prespecified population/exposure/comparator/outcome/follow-up;
(2) most defensible confounding adjustment given the causal structure;
(3) appropriate model for study design; (4) most complete appropriate
population/follow-up; (5) investigators' designated primary analysis
when otherwise comparable. These are methodological considerations,
not a numerical score; document conflicts and justified departures.
More covariates, a larger sample, statistical significance, or a
particular effect direction do not automatically confer priority.
Where feasible, make selection without considering estimate direction
or significance; document prior exposure to results. Track cohort
identity, recruitment periods, possible participant overlap and
relationships among reports. Do not treat substantially overlapping
samples as independent in a synthesis; document unresolved overlap and
use an appropriate analysis strategy or omit redundant estimates from
that synthesis while retaining them in the extraction record. Preserve
corrections, follow-up updates, subgroups, preprint/published versions
and sensitivity analyses. Prefer a valid official correction; do not
automatically substitute extended follow-up or a subgroup. Apply R03
retraction rules. Keep estimate selection distinct from R07 risk-of-bias
assessment while recording methodological considerations affecting both.

**R06.4 — Verification, correction and audit.** Verify 100% of numerical
inputs and essential exposure/comparator/outcome definitions and source
locations used in primary synthesis (V1). Target consequential,
ambiguous, inconsistent, or eligibility/bias-relevant extractions (V2).
For remaining eligible extraction records, randomly verify 10%, minimum
10 and maximum 50, or all if fewer than 10 (V3); use a documented
integer rounding rule, reproducible seed, selection algorithm, sampling
frame and selected IDs. Define the unit of an eligible extraction record
in the operational dictionary before drawing the sample. Seek
independent human verification where feasible; otherwise use delayed,
documented within-investigator re-extraction, ideally blinded to the
initial value. Never call AI-assisted or within-investigator checks
independent human verification. Record reviewer, date, source, fields,
discrepancies and resolution. Distinguish transcription errors,
calculation discrepancies, source inconsistencies, interpretive
ambiguities and methodological disagreements. Preserve superseded
values as append-only extraction events with correction links and
justification; derive current analytical tables reproducibly and rerun
affected transformations. If two or more substantive errors are found,
expand verification to records sharing implicated fields, sources or
procedures; if a systematic issue is suspected, reassess all
potentially affected extractions. Report coverage by level, error
counts/types, corrections, unresolved discrepancies, independent versus
within-investigator checks, and limitations. These thresholds are
operational triggers, not proof of extraction accuracy.

**Pre-registration / execution boundary.** R06 methodology is approved,
but no populated extraction datasets, column-level dictionaries,
validators, or extraction/verification work are claimed here. Finalize
and test operational templates before use. Phase A v1.0 is investigator-approved and Git-frozen, but not OSF-registered; the v1.1 successor remains unapproved. No substantive extraction begins before
explicit successor-protocol approval, registration, and separate research-start authorization.

## 8. Appraisal of bias, review quality, and certainty

**Design assignment (Steps 126–128, as subsequently amended by Step 311):** Use ROBINS-E only for supported observational exposure designs; JBI Case-Control Checklist for conventional case-control and conditionally for nested case-control under D46–D47; project-specific, not externally validated SC1–SC8 for qualifying self-controlled designs; RoB 2 for randomized studies; ROBIS as the primary review-level risk-of-bias instrument; AMSTAR 2 is omitted from the main Phase A etiological WHO audit under Step 311 Option C. SC1–SC8 cover design suitability, exposure, ASD event date, timing, time-varying confounding, event-dependent processes, selection/missingness, and analysis. Record evidence-supported domain judgments without cross-tool score conversion. For nonrandomized evidence addressing exposure questions, apply the current exposure-specific GRADE high starting certainty and assess certainty by comparison/outcome body, not by instrument score; justify all subsequent domain-level judgments. Forms and synthetic tests are execution requirements.

**Nested case-control JBI applicability (P328-J1; D46; approved 2026-11-23, Step 334; v1.1 candidate, not frozen).** Use the version-identified, unmodified JBI Case-Control Checklist for a nested case-control study only after documenting whether its official questions can be applied without material reinterpretation. Document source-cohort membership, case ascertainment and control eligibility at each relevant index time as project-specific design considerations; assess group comparability (item 1), matching (item 2), and consistent case/control identification criteria (item 3), without representing those items as an explicit JBI risk-set-sampling checklist. Assess vaccination exposure validity and reliability (item 4), consistency of exposure measurement (item 5), identified confounders (item 6), confounding strategies (item 7), ASD outcome ascertainment (item 8), adequacy of the exposure period (item 9), and appropriateness of statistical analysis, including any matching or risk-set sampling (item 10). Assess exposure timing relative to index and outcome dates as a project-specific interpretation of temporality, not as the official wording of item 9. Preserve the official item wording and response categories; record item-level evidence, uncertainty, and any design features not fully covered. This project-specific interpretation is not an assertion that JBI has endorsed all nested case-control implementations. The selected 2020 DOCX was verified byte-identical to the current publisher download in Step 332B (SHA-256 57dc568ed410385d188f62d568ffc4753c9be005819b808f4ae87b33aac68378); reverify if the selected file changes. Authentication does not establish applicability to every nested design.

**JBI applicability exception (P328-J2; D47; approved 2026-11-23, Step 334; v1.1 candidate, not frozen).** If one or more consequential JBI Case-Control items cannot be applied meaningfully to a particular nested case-control design without material reinterpretation, document the design feature and item-level limitation, mark the appraisal `PENDING_METHOD_DECISION`, and pause appraisal. A proposed alternative instrument, material adaptation, or study-specific handling rule requires separate prospective investigator approval before use. Do not silently mark consequential items inapplicable, use the 24 March 2024 ROBINS-E follow-up tool outside its verified scope, or create a cross-instrument composite score. Approval of this escalation rule does not approve any fallback instrument.


### R07 — Risk of bias, GRADE, and WHO audit integration (R07.1–R07.4 approved under D28)

**Scope and status.** This section prespecifies methodology only. No
risk-of-bias, review-quality, or certainty assessment has been executed.
Separate A1 review-level appraisal, A2 primary-result risk of bias, and
A2 body-of-evidence certainty; agreement or disagreement with WHO's
conclusions is not itself evidence that WHO's methods were sound or flawed.

**R07.1 — Assessment tools.** Apply ROBINS-E to eligible nonrandomized
exposure designs within the tool’s authoritative scope, the version-identified, unmodified JBI Case-Control Checklist to conventional case-control and to nested case-control only when the official items apply meaningfully under D46–D47, and SC1–SC8 to qualifying self-controlled designs at the result/comparison level; Cochrane RoB 2 to
eligible randomized trials; when a consequential nested case-control item requires material reinterpretation, record PENDING_METHOD_DECISION and pause that appraisal under D47; ROBIS as the primary review-level risk-of-
bias assessment of WHO's systematic review. AMSTAR 2 is not applied to the main Phase A etiological WHO audit; do not create a combined review-level numerical quality score. For any other eligible design not covered by these assignments, obtain a separately approved appropriate appraisal method before assessing results, without changing R03 eligibility.
Preserve domain-level judgments, evidence, rationale, and source locations;
use official tool-specific categories and aggregation rules. Judge methods,
not effect direction or statistical significance. Document official tool versions, applicability, and licensing/access terms in the supporting methodological guidance register under binding D48 in the decision register; resolve any material mismatch before registration.

**R07.2 — Assessment, verification, and revisions.** Define each
result-specific causal question before assessment: population, exposure,
comparator, ASD outcome, timing, follow-up, effect of interest, and
plausible confounders; distinguish confounders from mediators/colliders.
Document any study-specific adaptation of a common causal framework.
For each assessment retain permanent ID, study/result references, tool
and version, domains, judgments, evidence/source locations, rationale,
assessor/date, and verification status. Reuse domain judgments only with
explicit applicability justification. Verify every consequential high-
risk/critical judgment and judgments materially affecting interpretation;
target ambiguous confounding, ascertainment, missingness, and selective
reporting. Verify a reproducible random 20% of remaining result-level
assessments (minimum 5, maximum 25; all if fewer than 5), preserving
sampling frame, rounding rule, seed, algorithm, and selected IDs. Prefer
independent human checking; otherwise delayed, documented within-
investigator reassessment, ideally blinded to the earlier judgment.
AI-assisted and self-checks are not independent human verification.
Preserve separate judgments and disagreements; document discussion,
adjudication when feasible, unresolved consequential uncertainty, and
reasons for any changed judgment. Use append-only assessment history
with evidence, timestamps, links to superseded events, and affected
analyses; changes to the assessment framework require an approved
protocol amendment. Verification fractions are operational safeguards,
not guarantees of assessment reliability.



**P289-B–E implementation safeguards (Step 289 decisions approved; exact wording approved in Step 290 and installed in Step 291; v1.1 successor protocol remains unapproved).**

**P296 implementation gate clarification (Step 296 dispositions approved; exact text approved in Step 297, installed in Step 299, and verified in Step 300; Phase A v1.1 successor protocol remains unapproved).** Before registration, verify and record authoritative GRADE guidance/version and ROBINS-E tool scope/version, and resolve any material incompatibility through investigator-approved change control. For each evidence body, record whether the causal question concerns an exposure effect or an intervention effect; retain D40/D41 high starting certainty only for coherent nonrandomized exposure-effect bodies. For nested case-control studies, document source-cohort selection, risk-set or incidence-density sampling where applicable, matching, exposure timing and confounding; use JBI only where its questions are adequately interpretable for the design, otherwise obtain a separately approved appraisal method without excluding the eligible design. ROBIS remains primary for WHO review-level risk of bias. The earlier AMSTAR 2 complementary-appraisal and 16-item crosswalk requirements are superseded for the main Phase A etiological WHO audit by the Step 311 Option C decision; ROBIS remains primary. Keep local source hashes, publisher authentication, methodological applicability and redistribution permissions separate. The three WHO archived representations remain private local inputs. Step 338 established publisher byte identity for the primary PDF only; authentication of the other representations and redistribution permission are not inferred. These provisions do not approve this successor protocol or authorize research. Before selecting a GRADE starting certainty for each coherent vaccination–ASD evidence body, document whether its causal question is an exposure effect or an intervention effect, with population, vaccination exposure or intervention, comparator, outcome, timing, causal estimand, and rationale. Do not classify solely from the label “vaccination”; resolve materially ambiguous classifications through documented investigator approval before assessment. For nonrandomized exposure-question bodies use the D40/D41 high starting point; intervention-effect questions follow their separately applicable authoritative guidance.

Use ROBINS-E only for designs within its verified scope; document why JBI Case-Control is applicable to any nested case-control design and assess self-controlled studies under the approved SC1–SC8 framework. Record study-level judgments as inputs to, not deterministic conversions into, GRADE domain or final-certainty judgments. Retain ROBIS as primary review-level risk-of-bias assessment. AMSTAR 2 is omitted from the main Phase A etiological WHO audit under Step 311 Option C; its former 16-item crosswalk is not an active registration or execution gate. Maintain separate records of methodological support, publisher/source authentication, local file fixity, and redistribution rights. Do not redistribute third-party guidance without verified permission; unresolved publisher checksums alone do not prove methodological invalidity.

**D41 / D40 implementation clarification (approved 2026-11-19; v1.1 candidate, not yet frozen).** For each coherent nonrandomized vaccination–ASD evidence body classified as an exposure question, start GRADE certainty at **high** under the exposure-specific framework approved by D40. Record the question classification, population, vaccine exposure, comparator, ASD outcome, follow-up, contributing evidence, starting certainty, domain judgments, adjustments, final certainty, and supporting rationale. Evaluate risk of bias, inconsistency, indirectness, imprecision, and dissemination/publication bias. Use study-level ROBINS-E, JBI Case-Control, or project-specific SC1–SC8 assessments only within their approved design assignments to inform, not mechanically determine, body-level GRADE judgments; do not transfer ROBINS-I-specific rules without justification or convert tool judgments into fixed certainty downgrades. Avoid double-counting overlapping limitations. Large effects, credible dose–response relationships, and plausible residual confounding opposing an observed association may inform inference or whether downgrading is warranted, but do **not** trigger automatic additive upgrading from the high starting point. Apply RR 1.10 as the primary reference threshold and RR 1.05 as the sensitivity reference threshold with approved scale-specific qualifications; nonsignificance alone does not establish absence of important increased risk. Classify materially different intervention-effect questions separately rather than silently extending the exposure-specific starting-point rule. This clarification changes no eligibility, design-specific appraisal assignment, synthesis method, or effect threshold.

**Design-aware GRADE compatibility (P328-G1; D44; approved 2026-11-23, Step 334; v1.1 candidate, not frozen).** For each coherent body of nonrandomized vaccination–ASD evidence prospectively classified as an exposure question, apply the D40/D41 exposure-specific GRADE starting-certainty framework only after documenting its applicability to the evidence body and risk-of-bias approach. Record population, exposure, comparator, ASD outcome, causal question, contributing study designs/results, selected appraisal instruments, starting certainty, and separate reasoned judgments for risk of bias, inconsistency, indirectness, imprecision, and publication/dissemination bias; document any factors that might otherwise support upgrading, but do not automatically add upgrades to an initial high-certainty rating; evaluate their bearing on risk-of-bias judgments under applicable authoritative exposure guidance. ROBINS-E, JBI Case-Control, and project-specific SC1–SC8 result-level assessments inform, but do not numerically or deterministically map to, evidence-body GRADE certainty. Document instrument coverage and limitations, avoid double-counting, and do not equate high starting certainty with high final certainty. Any unresolved material incompatibility invokes the prospective methodological decision gate rather than an improvised conversion. Current GRADE chapter authentication and version-specific operational guidance remained unresolved following Step 332B. Step 337B subsequently retrieved rendered chapter content with displayed revision dates; passage-level reconciliation was subsequently accepted in Steps 343 and 347 as recorded below. The design-specific compatibility and prospective exception gates remain operative.

**Unresolved GRADE incompatibility (P328-G2; D45; approved 2026-11-23, Step 334; v1.1 candidate, not frozen).** If a study design, selected appraisal instrument, or evidence body cannot be evaluated consistently with the verified exposure-specific GRADE framework, document the specific affected assumptions and source guidance; mark the certainty assessment `PENDING_METHOD_DECISION`; and do not issue a final GRADE certainty rating until the investigator approves a prospective resolution. A change to D40/D41, an initial-certainty rule, or an instrument assignment requires a separate methodological decision. Do not automatically substitute intervention-oriented GRADE conventions or convert checklist responses into certainty levels.

**R07.3 — GRADE certainty.** Assess coherent bodies of evidence for
specified population, vaccine exposure, comparator, ASD outcome, and
follow-up, keeping materially different questions separate. Evaluate
risk of bias, inconsistency, indirectness, imprecision, and publication
bias; document evidence, starting certainty, all rating adjustments,
and final high/moderate/low/very-low certainty. Use applicable current
GRADE guidance for randomized and nonrandomized evidence; do not assume
ROBINS-I guidance transfers unchanged to ROBINS-E. For nonrandomized evidence addressing exposure questions, apply the current exposure-specific GRADE high starting point, with domain-specific justification for any downgrading; do not mechanically map instrument judgments to GRADE downgrades or double-count limitations. Use the approved R08.4 RR 1.10 primary and RR 1.05 sensitivity reference thresholds, with scale-specific interpretation and documented absolute-risk context. If a new important-effect threshold is proposed, obtain prospective methodological approval before its use. Distinguish evidence supporting increased risk, evidence
sufficiently precise to exclude an important increase, and insufficient
evidence; nonsignificance is not proof of no effect. Evaluate publication
bias using protocols, missing results, unpublished evidence, and, only
where appropriate, small-study analyses. Allow structured GRADE
judgments for coherent evidence without quantitative pooling. Retain
contributing study/result IDs, evidence profiles, rationale, assessor,
verification, and revision provenance. Do not impose unsupported
certainty penalties solely for absent randomized trials or assume large
observational samples guarantee high certainty.

**R07.4 — WHO audit and reporting.** Reconstruct each consequential WHO
claim from its actual wording, source location, cited evidence, reported
eligibility decisions, review-level and study-level judgments, numerical
results, certainty statements if provided, and qualifications. Mark
unreported WHO judgments as unreported, not inferred. Compare WHO's
reported information with independent A1 consistency findings and A2
eligibility, extraction, bias, and GRADE assessments without conflating
their criteria. Classify comparisons as agreement, factual discrepancy,
methodological difference, interpretive disagreement, or unresolved;
record supporting evidence and uncertainty. Judge WHO's historical
review against its stated search period and available evidence; report
potentially omitted eligible evidence separately from studies published
after WHO's cutoff and distinguish identified-but-excluded studies.
Maintain traceability from WHO claims to reports, study results,
assessments, and conclusions. Produce consistent technical and public-
facing reports; explain association versus causation, significance
versus certainty, absence of detected effect versus evidence excluding
an important effect, and methodological limitation versus demonstrated
error. Preserve corrections, disagreements, and protocol amendments.

**Execution preparation (before substantive use).** Reconfirm official assessment tool versions and ROBINS-E/GRADE integration as applicable; this does not defer any stricter preapproval or preregistration verification gate; carry forward the approved R08.4 thresholds; implement/test assessment dictionaries and validation.
Phase A v1.0 is investigator-approved and Git-frozen but not OSF-registered; the v1.1 successor is unapproved, and no substantive
appraisal or synthesis begins before explicit approval and registration.


For **A1**, audit WHO's stated primary-study risk-of-bias tools, domain judgments, evidence, and consistency; keep those study-level judgments distinct from the independent ROBIS review-level assessment. For **A2**, assess eligible primary studies with prespecified design-appropriate tools; apply the approved design-specific assignments and applicability safeguards in R07.2 and D43–D49; do not substitute instruments without the required prospective approval. Apply the selected tools' own domain structures and guidance, without inventing a composite numerical quality score. [D12, D20]

Assess evidence certainty with **GRADE** at the appropriate exposure–outcome comparison level, considering risk of bias, inconsistency, indirectness, imprecision, publication bias, and any justified additional considerations. Record domain-level rationales and disagreements; preserve WHO-reported conclusions separately from independent judgments. Seek targeted independent human verification where feasible. [D20]

**Historical note (superseded):** Earlier tool-selection questions were resolved by Steps 126–128. Calibration, templates, and synthetic tests remain execution-gate tasks. Any GRADE assessment must reflect the actual evidentiary body and limitations, not assume quantitative pooling.

## 9. Numerical reproduction, synthesis, and interpretation

### R08 — Evidence synthesis, statistical analysis, and numerical verification (R08.1–R08.5 approved under D29)

**Scope and status.** These are prespecified methods, not executed analyses. A1
reproduces WHO's stated numerical methods and inputs when reconstructible; A2
independently synthesizes eligible evidence under this protocol. Do not
represent A2 reanalysis as A1 reproduction. No synthesis or numerical audit
has been performed. The v1.1 successor remains unapproved, unfrozen and unregistered; historical v1.0 was approved and frozen but never registered.

**R08.1 — Synthesis eligibility.** Group results by comparable population,
vaccine exposure/formulation/dose/timing, comparator, ASD definition and
ascertainment, follow-up, and study design. Require at least two independent
studies or nonoverlapping analytical populations to consider quantitative
pooling; this minimum does not establish that pooling is defensible. Assess
clinical and methodological compatibility before statistical heterogeneity.
Pool only coherent questions on defensibly compatible effect scales; keep
risk ratios (RR), odds ratios (OR), hazard ratios (HR), incidence-rate ratios
(IRR), and risk differences (RD) separate unless a justified conversion is
possible, with assumptions and uncertainty recorded. Prevent overlapping
cohorts or correlated estimates from being counted as independent. Otherwise
use structured narrative synthesis covering all eligible evidence, estimates,
uncertainty, methodological differences, risk of bias, and GRADE. Do not
vote-count statistical significance. Record synthesis IDs, included/excluded
result IDs, rationale, pooling decisions, and deviations.

**R08.2 — Primary models.** Analyze relative measures on their respective
natural-log scales with correct sampling variances, back-transforming for
reporting; analyze RD on its difference scale. Preserve adjusted observational
estimates and reported uncertainty. When pooling is justified, default to
random-effects meta-analysis with REML estimation of between-study variance
(tau-squared), using R/metafor. Use Hartung–Knapp inference subject to the
modified safeguard in R08.3. Report tau-squared, I-squared, Cochran's Q and
interpretation in clinical/methodological context; do not use arbitrary
I-squared thresholds to decide pooling. Report 95% prediction intervals only
when informative, with model and small-sample limitations. Compare common-
effect models and alternative variance/inference methods in sensitivity
analyses. For correlated estimates, first use the R06.3 primary estimate;
where multiple estimates are essential, justify an appropriate multilevel,
multivariate or robust-variance approach, or restrict to a nonoverlapping
subset/narrative synthesis. With two studies, emphasize individual results,
fragile heterogeneity estimates and interval sensitivity; with one study,
report the study result without meta-analysis. Preserve inputs, transformations,
model settings, package versions, diagnostics and warnings.

**R08.3 — Robustness and exploration.** Distinguish prespecified analyses,
approved protocol amendments and exploratory/post-hoc analyses. Assess
sensitivity to tool-consistent risk-of-bias restrictions, effect and outcome
definitions, exposure ascertainment, model choice, between-study variance
estimators and inference. Use modified Hartung–Knapp with residual scale
factor floored at 1 as the primary random-effects interval safeguard, subject
to validated implementation; report unmodified Hartung–Knapp and conventional
intervals as sensitivity comparisons. Explicitly flag unexpectedly narrower
unmodified Hartung–Knapp intervals; no interval method guarantees reliable
inference for very sparse evidence. Perform leave-one-out and influence
analyses when at least three independent studies contribute; do not exclude
an influential study merely for being influential. Prespecify scientifically
justified subgroups and use formal interaction tests where appropriate;
within-group significance differences are not evidence of interaction.
Distinguish individual-level effect modification from ecological study-level
associations. Inferential meta-regression requires at least 10 independent
studies and adequate information relative to model parameters; limit and
prespecify moderators. Address multiplicity, report all analyses and label
exploratory findings. Validate exact modified Hartung–Knapp implementation
before substantive analysis; any substantive change requires approval.

**R08.4 — Important effects and interpretation.** Use RR=1.10 as the
primary analytical reference threshold for an important relative ASD risk
increase, and RR=1.05 as a stringent sensitivity threshold. These are not
biological safety boundaries and do not establish that smaller increases are
harmless. For RR estimates, compare the upper 95% confidence bound with each
threshold (strictly less than 1.10 or 1.05, respectively) to determine whether
the *statistical interval* excludes that increase under model assumptions.
Do not equate that comparison with causal certainty. Do not transfer RR
thresholds mechanically to OR, HR or IRR; specify scientifically appropriate
scale interpretation. Translate to absolute effects per 1,000 or 10,000
children only with documented population- and follow-up-appropriate baseline
risks and valid assumptions. Distinguish (A) evidence supporting increased
risk, (B) evidence supporting little or no important increase, (C) suggestive
but inconclusive increase, and (D) insufficient evidence. Require at least
moderate GRADE certainty and adequate precision for category B; assess
category A using the totality of evidence, not significance alone. Apply
equivalent scrutiny to estimates below the null. Retain point estimates,
uncertainty, absolute-risk assumptions, threshold comparisons and rationales.

**R08.5 — Reproduction, verification and reporting.** Distinguish A1 WHO
numerical reproduction, A2 prespecified primary analyses, and A2 sensitivity
analyses. Classify each reproduction attempt as REPRODUCED, PARTIALLY_REPRODUCED,
NOT_REPRODUCED, NOT_REPRODUCIBLE_FROM_AVAILABLE_INFORMATION, or NOT_ATTEMPTED.
Compare published values using their documented rounding precision; for
independently calculated deterministic results use default tolerance
abs(x_calc - x_ref) <= 1e-8 * max(1, abs(x_ref)), with documented exceptions
for numerical algorithms or platform effects. Preserve unrounded and reported
values separately. Extend R06 provenance with permanent calculation IDs,
source/result links, exact original and normalized inputs, transformations,
code/function versions, outputs, tolerance, verification, and discrepancy
history. Verify 100% of synthesis-critical transformations, variances, pooled
results, intervals, heterogeneity, threshold comparisons, absolute effects,
and GRADE-relevant numerical summaries, using independent implementations
where practical. Investigate source selection, inputs, definitions, rounding,
models, defaults, versions and unavailable data before labeling discrepancies;
distinguish confirmed errors, methodological differences, and unexplained
discrepancies. Use append-only corrections. R is authoritative for statistical
analysis; Python supports validation and independent checks. Preserve Git
commit, environment/package versions, dependencies, hashes, input versions,
random seeds, scripts, outputs and logs; respect source redistribution rights.
Generate technical tables from validated outputs when feasible; maintain
numerical reproduction appendix and discrepancy register. Public-facing
claims must trace to technical evidence. Independent human verification is
preferred; delayed self-checks and AI assistance are not independent review.

**Execution preparation (before substantive use).** Implement and test the
approved R03/R05 eligibility, pending-state and exclusion procedures.
Validate R05–R09 dictionaries, templates and validators as applicable, and
validate R08 against the independent V01–V12 cases, including the modified
Hartung–Knapp safeguard and inference criteria. Apply the R07 source and
compatibility gates at their specified stages. Under R10, substantive use
requires complete protocol approval, separate freeze, verified public OSF
registration, applicable validation and separate research-start authorization.


**A1:** Reconstruct or check principal WHO calculations where feasible, documenting inputs, methods, software, and discrepancies. **A2:** Synthesize eligible evidence independently, with exposure-, comparator-, design-, and outcome-specific distinctions. Quantitative pooling is **conditional**, not obligatory, and must not become an unregistered substitute for the Phase B MMR review. [D14, D21; Charter §§2, 6]

Prefer appropriately adjusted observational estimates with a prespecified selection hierarchy; report alternate eligible estimates transparently. Do not treat odds ratios, hazard ratios, and risk ratios as automatically interchangeable. Identify overlapping cohorts and avoid double-counting. Evaluate clinical/methodological heterogeneity alongside statistical heterogeneity. Where pooling is inappropriate, use structured narrative synthesis. Any meta-analysis must document the effect scale, model, estimator, interval construction, heterogeneity inference, sensitivity analyses, and justified subgroups. Assess small-study/publication bias only when data support meaningful evaluation. [D21; original draft P8]

Interpret effect magnitude and uncertainty rather than significance alone. A nonsignificant result is not proof of zero effect; a confidence interval excluding a justified effect magnitude is a different claim. Do not invent a meaningful-effect threshold after inspecting results. Distinguish observational associations from causal claims. [D09, D21]

**Approved synthesis specification:** Apply R06.3 estimate-selection hierarchy, R08.1–R08.5 pooling and sensitivity rules, and Steps 124–126. Any conditional analysis insufficiently prespecified here must be reported as exploratory or governed by a prospectively approved amendment. Implement and test these specifications before substantive analysis.

## 10. Reproducibility, data management, and audit trail

### R10 — Protocol readiness, approval, registration, and post-registration governance (R10.1–R10.5 approved under D31)

**Status boundary.** Approval of R10 governance procedures under D31 did not itself approve the
integrated Phase A protocol. The integrated v1.0 protocol was subsequently approved by the investigator on 2026-11-14 and Git-frozen at `phase-a-v1.0-freeze`, but was not OSF-registered; v0.4/v0.5 were earlier development candidates. The v1.1 successor candidate is not approved or frozen. No substantive WHO audit or A2 evidence synthesis is
claimed. The activities below are prospective requirements, not completed work.

**Historical governance note:** R10 describes the prospective approval workflow as approved under D31; investigator approval of the v1.0 candidate occurred subsequently. Any future-tense approval requirements below are retained as historical prespecification, not a claim that approval remains ungranted.

**R10.1 — Completeness and consistency review.** Before full-protocol approval,
create a requirements inventory spanning questions/PECO, eligibility, searches,
identification, extraction, bias, GRADE, synthesis, interpretation, provenance,
disclosure and governance. Trace consequential requirements to all applicable approved decisions, including D01–D52 and any subsequently approved successor decisions, and protocol locations. Reconcile superseded, duplicate, ambiguous and
contradictory instructions, obtaining new approval for substantive changes.
Assess completeness against PRISMA-P with justified adaptations for the WHO
methodological audit. Verify Phase A boundaries versus separately registered
Phase B, and specify an execution-validation plan using synthetic or
methodological cases rather than premature substantive evidence analysis.
Produce a dated review report identifying version/commit, inventory, decision
mapping, conflicts/resolutions, reporting-checklist findings, scope, validation,
limitations and a READY / READY WITH DOCUMENTED LIMITATIONS / NOT READY
assessment. Unresolved critical methodological contradictions block **registration** readiness.
Unvalidated critical procedures block **execution** readiness, not registration,
provided the prespecified methods and validation gates are complete and unambiguous.

**R10.2 — Outstanding requirements and operational validation.** Review and
resolve outstanding R01–R03 specifications against later approved methods;
explicitly authorize substantive revisions. Preserve R03 E01–E09 codes and
reconcile with R05 screening states: AWAITING_RETRIEVAL and
AWAITING_CLARIFICATION remain pending while reasonable resolution efforts
continue. Use E07 only when documented completed efforts leave insufficient
information to establish eligibility; missing numerical estimates alone do not
justify E07 for an otherwise eligible study. Establish and test an explicit
primary-exclusion hierarchy, retaining secondary reasons when useful. Verify
applicable official ROBINS-E, RoB 2, ROBIS and GRADE versions,
instructions and assessment templates; bring material incompatibilities for
approval. Validate R08 transformations, REML, Hartung–Knapp, modified
Hartung–Knapp residual-scale floor of 1, heterogeneity, prediction intervals,
absolute risks, thresholds and tolerances against independent reference cases;
method changes require explicit approval. Implement and test minimum R05–R09
schemas, data dictionaries, templates and validators, including identifiers,
links, missingness, provenance, correction history and invalid test cases.
Distinguish operational readiness from completed research. Validate the
Kubuntu primary toolchain **before use in substantive research**; test Windows
independent compatibility where feasible, documenting nonblocking omissions.
Unresolved methodological choices block registration; critical data-integrity
or statistical-validation failures block execution of the affected activity.

**R10.3 — Explicit approval and Git freeze.** Following a READY or adequately
justified READY WITH DOCUMENTED LIMITATIONS assessment, prepare a final Phase A
protocol candidate and registration package. Distinguish normative supporting
files from explanatory records; identify normative materials by exact version
or cryptographic hash. Historically, Phase A Protocol v1.0 was reserved for the first explicitly approved complete protocol; apply the same approval controls to the v1.1 successor. Request separate investigator authorization naming
the candidate Git commit, manifest and known limitations; record that approval
as a distinct dated governance decision. Freeze the approved normative package
using a verified commit, annotated Git tag and hash manifest. Distinguish the
approved-content commit from any later approval-record commit. Verify the
package from the frozen Git state before submission. Do not silently modify
frozen normative materials; material corrections require renewed approval.
Freeze does not itself authorize substantive research.

**R10.4 — OSF registration and verification.** Use OSF for public Topic 001
registration, maintaining distinct Phase A and Phase B registrations. Confirm
current platform templates and select a mechanism that accommodates the WHO
audit plus independent evidence update. Include the complete approved protocol
and normative supporting files, with accurate title, investigators, disclosures,
visibility and metadata. Audit the proposed submission against the frozen Git
manifest and obtain distinct explicit investigator authorization to submit.
Verify the registration is completed and publicly accessible, not merely
submitted or pending. Record stable OSF identifier, URL, platform timestamp,
visibility and attachment reconciliation against commit/tag/hashes. Record
post-registration identifiers separately without altering the frozen package.
Preserve failed-submission and correction history; distinguish prospective
registration from completed research or publication.

**R10.5 — Amendments, execution gate, and releases.** Preserve frozen v1.0
as the historical preregistration baseline; do not describe it as registered. Classify subsequent changes as C0 administrative,
C1 operational clarification, C2 methodological amendment, or C3 major scope/
design change. Document consequential changes, approvals, timing, rationale,
impact, governing version, public record and whether relevant results were
already known. C2 requires explicit approval and publicly traceable amendment
or successor registration as appropriate; C3 may require a separate protocol
and registration. Label analyses accurately as originally prespecified,
amended or exploratory/post hoc; never retrospectively relabel. Require a
separate research-start authorization after complete-protocol approval, freeze,
verified public registration, Git/OSF reconciliation, applicable critical validation,
operational readiness, current disclosures and resolution of blockers. Permit
administrative and synthetic-data preparation before authorization, but not
substantive A1 judgments, formal A2 searches, study screening/extraction,
appraisal, synthesis or conclusions; document consequential early exposure to
results. Record stage chronology, governing protocol and execution environment.
Document deviations without rewriting the registered protocol. Require
validated outputs, reproducibility evidence, current disclosures and explicit
release authorization; retain transparent minor/material corrections,
superseding releases and withdrawals. Preserve A0–A2 stage designations unless
separately approved.

**Next work (not yet completed).** Complete remaining source/version and consistency checks, reconcile governance metadata, perform the Git freeze, obtain separate OSF submission authorization and verify registration. Thereafter implement and validate R05–R09 records, R07 forms,
R08 statistics and the applicable toolchain **before substantive use**; obtain
separate research-start authorization only when execution requirements pass.


### R09 — Reproducibility, provenance, transparency, and release validation (R09.1–R09.4 approved under D30)

**Scope and status.** These are approved methodological requirements, not
completed validation or public releases. The Phase A v1.0 protocol is investigator-approved and Git-frozen; OSF registration remains pending. The v1.1 successor candidate is not approved or frozen.

**R09.1 — Computational environment.** R and `metafor` are authoritative for
statistical analyses; Python supports validation, reconciliation and
independently implemented numerical checks. Use `renv` to preserve actual
validated R dependencies and `uv` for Python dependencies (`pyproject.toml`
and `uv.lock`); use Quarto for executable technical reporting after installation
and validation. Keep the Common tools repository separate from Topic 001;
record the Common commit when its tools materially affect an analytical release.
Preserve OS, R/Python and package versions, lockfiles, Git commits, input
versions/hashes, random seeds, commands, warnings and execution logs. Maintain
a clean-checkout reproduction guide using project-relative paths, explicit
software settings and deterministic transformations where feasible.

**Dual-OS isolation and verification.** The investigator's ThinkPad T430 runs
Kubuntu 26.04 as the primary authoritative research environment and Windows 11
as a separately configured secondary environment for cross-platform
reproduction and isolation. Both access the same shared research repository;
installed tools, R libraries, Python virtual environments, dependency caches,
platform-specific temporary files and scratch outputs must reside in OS-specific
locations, not shared runtime directories. Share source code, portable
configuration, evidence and documented validated outputs. Avoid simultaneous
writes to the shared repository; retain LF line endings and validate path,
permissions and Git behavior on both systems. Restore dependencies separately
on each OS. Compare canonical deterministic outputs exactly where applicable
and statistical outputs using justified R08.5 tolerances; investigate and log
differences. Cross-platform verification is not hardware-independent or
scientific replication. Perform Windows verification for analytical releases
where feasible; disclose omissions without automatically invalidating a
validated Linux release.

**R09.2 — Provenance and archival integrity.** Trace principal conclusions
from source publication through import, report, study, extraction, verified
calculation, synthesis and report. Preserve acquired original evidence
unchanged, separate derived text and datasets, and record SHA-256, acquisition
metadata, versions and sharing restrictions. Distinguish original publication
content, verified extraction records, generated analytical data and validated
report outputs. Regenerate derived datasets from verified authoritative inputs;
maintain append-only consequential correction/decision events and downstream
impact records, not immutable scratch files. Use Git for development history
and OSF for registered protocols and authorized archival releases. Preserve
original registration and explicitly identify later amendments. For each
formal release generate a validated machine-readable manifest linking release
ID, Git and protocol identifiers, inputs/hashes, dependencies, execution,
outputs, checks, omissions and restrictions. Stage acquisition, identity,
screening, extraction, appraisal, synthesis, certainty and reporting with
explicit validation boundaries; do not introduce unnecessary infrastructure.

**R09.3 — Transparency and disclosure.** Retain
`DISCLOSURE_AND_INDEPENDENCE.md` as authoritative, with dated reviews before
registration and publication and updates for material changes. Distinguish
organizational/financial independence from scientific impartiality. Share
investigator-created materials where legally and ethically permitted; classify
source redistribution permissions and explain reproducibility limitations.
Disclose AI involvement, with task-specific records and investigator
verification for consequential scientific uses. AI assistance is not
independent human review. Distinguish external human assessment, independent
computational implementation, within-investigator checks and AI-assisted
checks; describe actual verification accurately. Record consequential protocol
amendments and deviations with timing, rationale, authorization and impact.
Ensure public-facing findings trace to technical results, preserve uncertainty,
causal limitations, vaccine-specific scope, A1/A2 distinctions and search
cutoffs. Maintain visible minor/material correction and withdrawal procedures,
with prior public versions identifiable as superseded where appropriate.

**R09.4 — Validation and release.** Use component, pipeline and release-level
testing appropriate to change impact. Validate R05–R08 schemas, identifiers,
referential integrity, stage-specific completeness, numeric inputs, study
dependence, eligibility decisions, provenance and count reconciliation.
Distinguish blocking errors from warnings; resolve blockers and document warning
dispositions. Validate statistical calculations against independently
established reference cases, including transformations, uncertainty, REML,
heterogeneity, prediction intervals, absolute effects, threshold comparisons
and the modified Hartung–Knapp residual-scale floor approved in R08.3. Do not
validate a calculation solely by rerunning the same function. Before the first
analytical release, reproduce from a clean checkout with isolated dependencies,
verified inputs, validated pipeline, regenerated tables/reports and output
comparisons. Repeat for consequential analytical changes; perform secondary
Windows reproduction where feasible. Distinguish computational reproduction,
independent verification and scientific replication. Seek qualified independent
human review where feasible; otherwise document approved within-investigator
checks and computational verification accurately. Use separate preregistration
and post-analysis release checklists: no completed synthesis is required before
registration. Each analytical release needs explicit investigator approval,
unique identifier, Git commit, manifest, validation evidence, disclosure and
amendment records. Do not release with unresolved errors compromising principal
findings. Publish material corrections as identifiable new releases.

**Execution preparation (before substantive use).** Operationalize approved R01–R03 specifications
and R03/R05 exclusion-code procedures; apply R07 source and compatibility
checks at their specified gates; validate R08, including modified
Hartung–Knapp; and finalize and test R05–R09 operational dictionaries,
templates and validators. R10 protocol approval, freeze and verified public
OSF registration are separate prerequisites, followed by the applicable
execution gate and separate research-start authorization. No substantive
audit or synthesis has been performed.


Use the established Common framework: Git for history, R/`metafor` for primary statistics, Python for automation/validation, `renv` and `uv` for dependencies as appropriate, Markdown/CSV for portable records, and Quarto when useful. Preserve immutable original inputs and scripted transformations; record URLs, dates, hashes, versions, commands, intermediate products, and final results. Maintain source-to-claim traceability and automated checks for identifiers, duplicates, missingness, and consistency. [D04, D22; Charter §7]

### R04 — Search-specific reproducibility

Keep original exports and their SHA-256 manifest separate from derived normalized/deduplicated datasets. Use stable search-execution and record/report/study identifiers and reproducible scripts where practical. Preserve query text, interface metadata, timestamps, counts, transformations, linkage decisions, correction history, and PRISMA derivation logic. Follow existing Git, R, Python, `renv`, `uv`, and permitted data-sharing practices. Do not commit copyrighted or restricted inputs contrary to license or permission; publish allowable protocols, logs, code, and derived data with documented access limitations.

Do not commit restricted participant data or redistribute copyrighted material without permission. Publish permissible protocols, extraction data, analysis code, and documentation on OSF or a stable equivalent; clearly identify inaccessible inputs and resulting reproducibility limits. Separate reproduction of the team's own code from genuinely independent verification. [D22]

**Execution preparation (before substantive use):** Document actual environment lockfile procedures, run commands, expected outputs, input-access restrictions, and release checklist. Avoid adding containers or paid infrastructure without a demonstrated need.

## 11. Personnel, independence, and conflicts

One lead investigator is responsible for decisions, methods, interpretation, and reporting. Seek targeted independent **human** checks and external review where feasible; record where unavailable. Disclose financial, professional, organizational, intellectual, and assistance-related interests and any AI role. Do not equate AI-assisted checking with independent human review. Maintain and update the project's approved disclosure record. [D03, D10; Charter §§7, 9]

## 12. Reporting and deliverables

Prepare an A1 audit dossier (source inventory, traceability matrix, review-level assessment, numerical verification log, discrepancies, limitations) and an A2 evidence-update dossier (search logs, flow diagram, eligibility decisions, study/report map, extraction, appraisal, certainty, and synthesis where warranted). Produce a nonpartisan public summary with appropriate uncertainty and without individual medical advice. Use PRISMA 2020 reporting where applicable and accurately state any limited scope. [D12–D24; Charter §10]

## 13. Registration, quality gates, amendments, and deviations

**Registration readiness** requires a complete, internally consistent and
prespecified Phase A methodology; resolution of material methodological choices;
PRISMA-P review with justified adaptations; explicit investigator approval;
a verified Git freeze and manifest; and separate investigator authorization to submit to OSF. Completed public OSF registration is a subsequent milestone, verified after submission.
Full implementation and execution of synthetic software tests are **not**
prerequisites to registration. Git commit/tag alone is **not** OSF registration.
Phase B requires a separate registration.

**Execution readiness** additionally requires tested screening, extraction,
appraisal, statistical and provenance procedures appropriate to the activity;
validated toolchain and independent numerical checks; and a separate explicit
research-start authorization. No substantive A1/A2 research may begin before
verified public registration and the applicable execution gate. If testing
reveals a necessary methodological change, approve and publicly document an
appropriate amendment before applying it to actual evidence.

After registration, preserve the original protocol and document any amendment with identifier, date, rationale, methods affected, exposure to emerging findings, and interpretive consequences. Distinguish planned amendments from unplanned deviations and label exploratory departures. Report consequential changes in final outputs. [D23]

**Phase A gates (reconcile with live task ledger before freeze):**

1. **Pre-submission readiness:** Prespecified methodology internally reconciled; reporting checklist reviewed; source inventory and normative files identified; investigator final-protocol approval, freeze, manifest and separate OSF submission authorization obtained.
2. **Registration gate:** Frozen Phase A version publicly registered on OSF and registration recorded.
3. **A1 execution:** Registered WHO audit and selected numerical verification completed with traceable logs.
4. **A2 execution:** Registered search, screening, extraction, appraisal, and justified synthesis completed.
5. **Publication gate:** Discrepancies and limitations reviewed; permissible code/data prepared; public and technical reporting approved.

These are planned gates, **not claims of completion**.

## 14. Readiness requirements — registration versus execution

| ID | Specification to finalize | Relevant decisions |
|---|---|---|
| R01 | Maintain authoritative source/provenance inventory; verify unresolved versions, cutoff(s), and denominators as explicit A1 audit targets | D12–D15 |
| R02 | A1 reproduction selection/workload approved in Step 119; implement checklist and inventory before use | D12–D14 |
| R03 | A2 eligibility and E01–E09 hierarchy approved in Steps 120–121; apply distinct pending retrieval and eligibility states; validate before use | D15–D16, D26 |
| R04 | R04 methodological specifications approved (D24 and subsequent investigator approvals); translation escalation (R04.7), unavailable exports/full texts (R04.8), and the 30-day update rule (R04.6.2) incorporated. Live-interface query revalidation remains an execution-time requirement. Formal searches not run. | D05–D06, D15, D17, D23–D24 |
| R05 | Screening methodology approved under D26; apply approved Steps 120–121 exclusion hierarchy and E07/unretrieved boundary; implement and validate templates before use | D03, D18, D26 |
| R06 | Extraction methodology approved under D27; finalize and test operational column dictionaries, templates, and validation before use | D19, D27 |
| R07 | Risk-of-bias, GRADE and WHO-audit integration methodology approved under D28; document guidance sources and approved Steps 126–128 instruments and R08 effect thresholds; validate forms before use | D12, D20, D28 |
| R08 | Synthesis, statistical modeling, robustness, effect thresholds and numerical verification methodology approved under D29; prespecify validation; execute tests before substantive analysis | D09, D21, D29 |
| R09 | Reproducibility, provenance, transparency and release-validation methodology approved under D30; document planned operational checks; implement and validate before use/release | D04, D10, D22, D30 |
| R10 | R10.1–R10.5 governance methodology approved under D31; complete registration readiness and distinct approval/freeze/OSF verification; defer execution validation and research-start authorization | D07, D11, D23, D31 |

## 15. Historical documents and version control

- `CHARTER.md` v0.3 — approved governing scope (2026-10-30).
- `DECISION_REGISTER.md` — historical record: D01–D31 were recorded through 2026-11-14; D31 approved R10 governance methodology only. D32–D52 are now also recorded and installed.
- `01_protocol/PRESPECIFIED_PROTOCOL_DRAFT_v0.1.md` — historical draft, retained unchanged.
- `01_protocol/PRESPECIFIED_PROTOCOL_DRAFT_v0.2.md` — preceding working draft, retained unchanged.
- `01_protocol/working/R04_SEARCH_METHODOLOGY_DRAFT.md` — approved R04-methodology integration source; not a registered protocol.
- `01_protocol/PHASE_1_STEP_BY_STEP.md` — historical execution playbook; to be reconciled with this protocol and current task status.
- `WORK_LOG.md`, `TASK_LEDGER.csv`, and `02_sources/SOURCE_REGISTER.csv` — execution, task, and provenance records; verify their current contents before asserting completion.

**Next action:** Complete formal checklist and source/register reconciliation; obtain final protocol approval, freeze and distinct OSF submission authorization. **No protocol has yet been registered; no substantive WHO audit or evidence synthesis is claimed.**

## R02 — Reproducibility and numerical verification plan

The A1 audit will use PRISMA 2020, ROBIS, and the
reproducibility procedures specified in
`02_sources/WHO_AUDIT_GUIDE.md`.

All principal WHO numerical claims will receive documentary
verification (V1) and arithmetic verification (V2) wherever
sufficient information is available.

A target of 3–5 analyses will undergo deeper statistical
reproduction (V3), conditional on access to sufficient underlying
data and methodological documentation.

Candidate importance will be assessed before data availability.
Selection will consider influence, statistical importance,
complexity, study-design diversity, discordance regardless of
direction, and feasibility.

If fewer than three analyses are reproducible, all feasible
selected analyses will be completed and limitations documented.
Important discrepancies may justify expanding beyond five.

Unavailable data will be documented as a reproducibility
limitation, not evidence of an incorrect result.

The selection procedure and workload rules are specified in the
consolidated readiness resolutions below. No substantive audit or
reproduction will begin before registration and execution authorization.


## 16. Approved decision history — incorporated in D32–D38; dates under reconciliation

**Status and precedence.** The investigator approved the resolutions below in
conversation on 2026-11-14. These clarify or amend v0.3 and are incorporated
into the historical **v1.0 final-approval candidate**. Decision entries D32–D38 were committed in `791c80d`; the stated approval-date verification and consistency review were historical pre-freeze requirements, not outstanding claims about the already-frozen v1.0 baseline. If earlier text
in this draft conflicts with a resolution below, the conflict must be corrected
in the historical v1.0 approval process; this paragraph records the earlier instruction and does not impose a new v1.1 freeze requirement.

### 16.1 R02 — Prespecified V3 selection (Step 119)

Create a complete candidate inventory of potentially important WHO analyses.
Assess importance **before feasibility** and document the assessment before
examining independently reproduced numerical results. Prioritize influence on
principal conclusions, statistical/methodological complexity, diversity of
methods and study designs, and important discordance regardless of direction.
Document feasibility separately. Target 3–5 feasible V3 reproductions without
making three a minimum or five an absolute maximum. Retain influential analyses
lacking data in the inventory; record reasonable retrieval efforts and
reproducibility limitations, not presumed error. Additional V3 analyses may
be justified by important discrepancies with a documented rationale.

### 16.2 R03/R05 — Decision states and exclusion reasons (Steps 120–121)

Record separately (i) screening workflow state, (ii) eligibility determination,
and (iii) exclusion reason. Use `AWAITING_RETRIEVAL` and
`AWAITING_CLARIFICATION` for pending full-text cases. E07 applies only after
reasonable documented efforts leave eligibility undetermined; unavailable
numerical estimates do not exclude an otherwise eligible study. Preserve one
primary and all established secondary reasons, with dated evidence and
correction history. Record deduplication at the record level. E06 concerns
truly redundant **reports** and does not automatically exclude the underlying
study; multiple informative reports remain linked. E08 applies to a retracted
report and its dependent findings; assess corrected/replacement reports and
underlying studies separately. For established substantive exclusions use
E01 → E02 → E03 → E04 → E05 → E09; use E07 only when no established
exclusion reason applies and eligibility remains undetermined after efforts.
Retain distinct unretrieved and unresolved reporting and verify 100% of
full-text exclusions. Validate the sequence with synthetic cases **before use**.

### 16.3 R03/R06/R08 — Eligibility versus synthesis (Step 124)

Preserve R03 population, exposure, outcome and design criteria. Distinguish
study eligibility, eligibility for a specified exposure/comparator synthesis,
and suitability for quantitative pooling. Missing numerical results or inability
to pool do not negate study eligibility. Assess population overlap and
correlated estimates before synthesis; do not assume independence when overlap
cannot be ruled out. Preserve R06.3's **existing ordered estimate-selection
hierarchy**; apply Step 124 as clarification, not replacement. For qualifying
self-controlled designs document why the comparison is interpretable for the
vaccination–ASD question.

### 16.4 R07 — Design-appropriate appraisal and GRADE (historical Steps 125–128; apply later D40–D49 conditions)

Use ROBINS-E for observational exposure-study designs within its authoritative
scope; RoB 2 for eligible randomized trials; JBI Case-Control Checklist for
conventional case-control studies and conditionally for nested case-control studies under D46–D47, with design-specific sampling
and matching considerations; pause for prospective resolution if consequential items cannot meaningfully apply; and a **project-specific, not externally
validated** SC1–SC8 domain framework for qualifying self-controlled designs.
The SC domains are: (SC1) design suitability; (SC2) exposure ascertainment;
(SC3) ASD outcome ascertainment and meaningful event date; (SC4) temporal
assumptions and risk/reference windows; (SC5) time-varying confounding;
(SC6) event-dependent exposure/observation; (SC7) selection and missing data;
(SC8) design-appropriate statistical analysis. Record domain judgments,
evidence locations, uncertainties, potential direction of bias where assessable,
and assessment histories. Do not invent a composite SC score.

Use ROBIS as the primary review-level risk-of-bias instrument; do not apply AMSTAR 2 in the main Phase A etiological WHO audit. Do not construct a composite numerical review-quality score.
Apply the **current exposure-specific high-certainty GRADE starting point**
to nonrandomized evidence addressing exposure questions across eligible
designs, with justified domain-specific judgments, downgrading where
warranted, and protection against double-counting. Do not automatically transfer ROBINS-I-specific starting-point
rules to ROBINS-E or map JBI/SC checklist results mechanically to ROBINS-E
categories or fixed GRADE downgrades. GRADE applies to a coherent body of
evidence for a specified comparison/outcome, not indiscriminately to all
eligible studies. Identify authoritative guidance versions and implement
assessment forms and synthetic checks **before use**.

### 16.5 R08 — Statistical validation (Steps 125–126)

Preserve R08's prespecified models, effect-scale separation, importance
thresholds, inference categories and numerical tolerance. Before substantive
analysis, execute synthetic V01–V12 cases covering REML τ², conventional
random-effects intervals, unmodified and modified Hartung–Knapp, residual
scale factors below and above one, two-study and zero-τ² cases, effect-scale
transformations, prediction intervals, independent reference calculations and
sensitivity methods. Explicitly check the modified residual scale
`q* = max(1, q)` and use the prescribed t reference distribution. Preserve
inputs, expected and actual results, independent calculation, tolerances,
software versions, logs and PASS/FAIL/BLOCKED disposition. Test R08 conclusion
categories A–D, RR 1.10 primary and RR 1.05 sensitivity thresholds, certainty
requirements, and non-RR effect-scale limitations. No tests are claimed passed.

### 16.6 R10 — Separate registration and execution gates (Step 129)

**Pre-submission gate:** finalized prespecified methods; reconciled normative
references; complete internal-consistency and PRISMA-P review; investigator
approval; verified manifest, Git freeze and separate OSF submission authorization.
**Post-submission milestone:** verify completed public Phase A OSF registration
and reconcile the public record against the frozen manifest.

**Execution gate:** implemented and validated R05–R09 procedures, appraisal
forms, applicable statistical cases and computing environments, plus separate
investigator research-start authorization. Execution validation may occur
**after registration but before substantive use**. Material changes discovered
during validation require approved, publicly traceable protocol amendments
before application. Historical approved/registered versions remain immutable.

### 16.7 Outstanding items by gate

**Registration-critical:** reconcile the accepted decision-register installation with operative text and resolve any
contradictions with §§1–15 and supporting normative files; confirm authoritative
guidance versions and normative-document inventory; PRISMA-P checklist and
readiness report; complete-protocol approval; manifest/Git freeze; distinct
OSF submission authorization; verified public registration.

**Execution-critical:** R05–R09 schemas and validators; R07 assessment forms
and synthetic tests; R08 V01–V12 and interpretation tests; Kubuntu toolchain
validation and Windows checks where feasible; stage-specific research-start
authorization. No substantive evidence work before these gates.

## P305-1 — Authoritative GRADE and ROBINS-E verification gate (historical approval text)

Before approval or registration of the Phase A v1.1 successor, prepare a source/version-specific verification record for the GRADE exposure-effect and intervention-effect guidance relevant to the prespecified causal questions, and for the authoritative ROBINS-E edition, supported designs, and limitations. Record publisher/source identifier, edition or version, retrieval date, passage locator, and whether each project rule is supported, unsupported, ambiguous, or materially incompatible. Preserve D40/D41 high starting certainty for coherent nonrandomized exposure-effect bodies as an investigator-approved project rule **pending** external verification; do not claim that its authoritative compatibility has been established. Material ambiguity or incompatibility requires documented investigator resolution and, where a rule would change, a separately approved methodological amendment before successor approval/registration. Distinguish local file fixity, publisher authentication, methodological applicability, and licensing. Result-level question classification worksheets and synthetic assessment tests remain execution-stage obligations before assessment. [Historical status at P305-1 approval on 2026-11-23: external verification outstanding. See the Step 342C candidate verification status below for the later passage reconciliation.]

## Preregistration evidence-exposure boundary and disclosure (approved under D52)

**Purpose.** Minimize outcome-informed tailoring of the independent WHO audit and A2 review. Establish and register methodological rules before deliberately assessing the evidence those rules will judge. This is a prospective safeguard, not a claim that the investigator or AI assistance has been wholly blinded to all relevant background information.

**Permitted preparatory activity.** Before registration, review authoritative *methodological* sources (including GRADE, ROBINS-E, JBI, ROBIS, PRISMA; AMSTAR 2 may be consulted solely to document the historical applicability decision), their versions, scope, licensing, and applicability. Identify WHO audit objects using narrowly necessary publisher metadata, bibliographic identifiers, document versions, file fixity, and rights information. Develop eligibility, appraisal, synthesis, reporting, and audit procedures without using substantive WHO findings to tailor the rules. Generic prior knowledge of the subject and known-study retrieval probes must be transparently distinguished from substantive evidence assessment.

**Reserved activity.** Until the complete successor protocol is approved, frozen, registered, and research start is separately authorized, do not deliberately inspect or assess WHO's substantive findings, effect estimates, study-level results, conclusions, risk-of-bias judgments, or underlying studies' findings. Do not read WHO methods sections to tailor the audit framework, except for narrowly justified administrative information essential to identifying the review object; document any such exception. No substantive search, screening, extraction, appraisal, numerical reproduction, or synthesis is authorized.

**Exposure ledger.** Maintain an append-only preregistration exposure ledger for the investigator and for AI-assisted preparation **as separate categories**, recording date or best available period, actor, source, nature and extent of material encountered, whether exposure was intentional or incidental, potential methodological influence, and mitigation or unresolved uncertainty. The investigator's report that they personally avoided reading the WHO report and underlying studies is recorded as self-report, not independently verified. AI processing of source text, if any, must not be imputed to the investigator; conversely, the investigator's avoidance does not establish that AI assistance was source-blind. Do not invent a retrospective exposure history: mark unknown details as unknown and reconcile them when records permit.

**Deviations and changes.** If material substantive exposure occurs before registration, preserve it in the ledger, assess whether it could have influenced criteria, and seek an explicit investigator decision on whether an amendment, additional safeguard, or disclosure is required. Do not retrospectively present a post-exposure rule as prespecified. After registration, distinguish prespecified methods, registered amendments, and exploratory analyses, and preserve an audit trail. [Historical annotation: Evidence-exposure safeguard proposed during Step 306 revision; exact text not yet approved at that stage. Exact passage subsequently approved under D52 in Step 339 and installed in Steps 340–341.]

## P338-09 — D49 approved operational clarification (2026-11-23)

Preserve D40, D41 and D44–D47. For each exposure-specific evidence body, document the certainty framework, risk-of-bias benchmark, estimand, study-design applicability and compatibility of study-level assessments before assigning final GRADE certainty. The GRADE Book exposure guidance supports high starting certainty for nonrandomized exposure evidence; the 2026 exposure concept article (DOI 10.1016/j.envint.2026.110310) provides additional methodological recommendations, not an independently binding replacement for the Book. For target-experiment-calibrated high starting certainty, consider the article’s recommendation that downgrading by two or more levels will commonly be appropriate unless convincing evidence supports less. Justify the extent of downgrading, considering direction and magnitude of bias, study contributions, empirical confounding evidence and prespecified sensitivity analyses where applicable. Do not mechanically impose a minimum downgrade, average ratings, adopt the worst rating automatically, or convert JBI, ROBINS-E or SC1–SC8 ratings into GRADE categories. Establish compatibility before combining assessments across designs; JBI use alone does not establish target-experiment compatibility. If compatibility cannot be established, invoke D45 and PENDING_METHOD_DECISION; resolve prospectively before final certainty. No automatic instrument substitution or low-starting-certainty fallback is authorized. Preserve the prohibition on double-counting and RR 1.10 primary and RR 1.05 sensitivity thresholds. The authoritative GRADE passage and operational reconciliation gate before successor approval/registration remains in force.

The approved D48 requirements in DECISION_REGISTER.md are binding; the methodological guidance register is a supporting hash-verified provenance record, not an independently normative document in its entirety. Retain the seven-file normative boundary.

## P338-08 — exposure safeguard approval reconciliation

The existing Step 306 exposure safeguard, including its historical annotation, was explicitly approved under D52 in Step 339 on 2026-11-23. Preserve separate investigator and AI exposure records and unknowns.

Approved by investigator in Step 339 on 2026-11-23 (Arizona); installation pending separate authorization. D49–D52 are individually approved; this complete successor remains unapproved, unfrozen and unregistered.


## Steps 340–341 installation completion (2026-11-23 Arizona; 2026-11-24 UTC)

Eleven exact Step 339 representations were installed and verified; fifty other monitored files, Git HEAD, index and historical freeze tag remained unchanged. The investigator accepted the resulting 61-file baseline in Step 342. D01–D52 are approved and installed. This candidate remains unapproved, unfrozen and unregistered.


**Step 342C proposed bibliographic reconciliation.** WHO parent IRIS item metadata retrieved in Step 342B on 2026-11-24 UTC identifies the publication as Vaccines, thiomersal and autism spectrum disorder: evidence review 2010-2025, World Health Organization, issued 2026-09-02, electronic ISBN 9789240123533, print ISBN 9789240123540, English, handle https://iris.who.int/handle/10665/387099, item UUID 2fa63547-59da-4ffc-ad68-88bff84f3e7f. Parent item JSON SHA-256 bb9142423de733925c8396dcd31f142fb2c0a71f952207f8a04242fd8ad31a06. The declared license is CC BY-NC-SA 3.0 IGO; edition designation and document-specific exceptions remain unverified. Retain all three WHO archives privately; no public redistribution is authorized. Publisher byte authentication of the primary PDF is separate from these metadata and rights findings.

## Step 342C candidate verification status

The archived Step 338C rendered GRADE Book passages support the approved exposure-question high starting point and five limitation domains at framework level. The separate intervention chapter does not supply an exposure downgrade or fallback rule. Step 342C records the passage-specific reconciliation in the methodological guidance register. The investigator accepted the framework-level reconciliation in Step 343 and reaffirmed the archived passage-level reconciliation in Step 347. Resolve any material prospective incompatibility before the applicable approval or registration gate. During authorized execution, document estimand, benchmark, applicability and compatibility for each actual evidence body before final certainty; use PENDING_METHOD_DECISION if unresolved. Apply D46/D47 conditional nested case-control appraisal and D48 provenance separately.

## Steps 344–345 installation and Step 346 baseline acceptance

Steps 344–345 began on 2026-11-25 at 11:38 Arizona time. Eight exact Step 343 representations were installed and verified, including E343-01–05. The other 53 monitored paths and Git state were preserved. The investigator accepted the 61-file baseline in the Step 346 authorization. Complete Phase A v1.1 approval, freeze, registration and research-start authorization remain separate.

## Steps 348–349 installation and accepted baseline

Steps 348–349 began on 2026-11-25 at 12:05 Arizona time. Eight approved Step 347 representations were installed and verified; 53 other monitored paths and recorded branch, HEAD, index and tag were preserved. The investigator accepted the 61-file baseline before authorizing Step 350. Complete successor approval, freeze, OSF registration and research-start authorization remain separate.
