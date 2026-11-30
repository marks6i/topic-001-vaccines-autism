# Topic 001 — Update and Correction Policy

**Version:** 1.0
**Date:** 2026-10-30
**Status:** Approved by investigator on 2026-10-30
**Applies to:** All phases of Topic 001
**Responsible investigator:** Topic 001 Researcher

## 1. Purpose

This policy establishes procedures for identifying, documenting, correcting, and communicating errors or changes in the research conducted under Topic 001.

Its objectives are to:

1. Preserve the integrity of the research record.
2. Ensure that corrections are transparent and traceable.
3. Distinguish corrections from changes in research methodology.
4. Prevent retrospective changes from being misrepresented as prespecified decisions.
5. Maintain public access to earlier versions of published findings.

The policy applies to protocols, source registers, study inventories, extracted data, analysis code, research reports, and public summaries.

## 2. General principles

The project will follow these principles:

**Transparency:** Material changes will be documented with their reasons and consequences.

**Traceability:** Every substantive correction will identify the affected document, data, analysis, or conclusion.

**Preservation:** Earlier versions will remain recoverable through version control or archived releases.

**Independence:** Corrections will be evaluated according to their evidentiary merit, regardless of whether they strengthen or weaken the project's conclusions.

**Timeliness:** Confirmed material errors will be corrected promptly, with priority given to errors that could mislead readers.

**Reproducibility:** Corrections affecting calculations or analyses will include sufficient information to reproduce the revised results.

## 3. Categories of changes

Changes will be classified into five categories.

### C1 — Editorial correction

Examples:

- Spelling or formatting corrections.
- Broken links.
- Typographical errors that do not alter meaning.
- Clarifications that do not change substantive interpretation.

These changes may be incorporated directly into the working version.

They remain traceable through Git history.

### C2 — Factual or documentary correction

Examples:

- Incorrect publication dates.
- Incorrect source identifiers.
- Citation errors.
- Incorrectly transcribed study characteristics.
- Errors in source provenance.

Corrections must identify the original error, corrected information, supporting source, and affected artifacts.

### C3 — Data or analytical correction

Examples:

- Incorrect extracted numerical values.
- Coding errors.
- Incorrect statistical calculations.
- Duplicate study inclusion.
- Errors affecting effect estimates, uncertainty intervals, or evidence synthesis.

Corrections require verification of the revised calculation or analysis.

The correction record must state whether the error changes any reported findings or conclusions.

### C4 — Methodological amendment

Examples:

- Changes to eligibility criteria.
- Changes to primary outcomes or estimands.
- Changes to search strategy or coverage.
- Changes to risk-of-bias assessment procedures.
- Changes to prespecified statistical methods.

Before protocol registration, changes are documented through ordinary protocol version control and the decision register.

After registration, material changes require a formal protocol amendment.

Each amendment must document:

1. The original methodological provision.
2. The proposed replacement.
3. The reason for the change.
4. The date and time of the decision.
5. Whether relevant evidence or results had already been examined.
6. The expected effect on interpretation.
7. Whether the resulting analysis is confirmatory or exploratory.

The original registered protocol will not be silently overwritten.

### C5 — Major finding revision or withdrawal

Examples:

- A correction materially changes a principal conclusion.
- A major analytical error invalidates a published result.
- Newly discovered evidence demonstrates that a central claim is unsupported.
- A report can no longer be defended as an accurate representation of the research.

The investigator will issue a clearly identified revision, correction notice, or withdrawal statement, as appropriate.

The notice will explain the reason, affected findings, and current status.

Previous versions will remain identifiable and recoverable.

## 4. Reporting potential errors

Potential errors may be identified by:

- The investigator.
- Independent reviewers.
- Readers.
- Researchers attempting replication.
- Authors of studies included in the review.
- Other interested parties.

Reports should identify the suspected error and provide supporting information when available.

The investigator will acknowledge substantive reports when a working contact channel is available.

Reports will be evaluated on their merits, without regard to the reporter's position on vaccination or autism.

## 5. Correction workflow

The standard correction process is:

**Step 1 — Record**

Create an entry in the project's correction register.

**Step 2 — Classify**

Assign a preliminary category (C1–C5).

**Step 3 — Investigate**

Review the relevant source documents, data, code, and decisions.

**Step 4 — Determine impact**

Identify affected findings, tables, figures, conclusions, and public-facing materials.

**Step 5 — Correct**

Implement the verified correction or document why no correction is warranted.

**Step 6 — Verify**

Perform an independent verification pass when feasible.

If independent review is unavailable, disclose that limitation.

**Step 7 — Publish or document**

Record the disposition and communicate material corrections in affected public materials.

**Step 8 — Preserve**

Retain the previous version and a traceable history of the change.

## 6. Correction register

A correction register will be maintained in the project repository.

Each substantive entry will include:

- Unique correction identifier.
- Date reported.
- Reporter or source, when appropriate.
- Affected artifact and version.
- Description of the reported issue.
- Preliminary classification.
- Investigation findings.
- Final classification.
- Corrective action.
- Effect on findings or conclusions.
- Verification method.
- Resolution date.
- Status.
- Relevant Git commit, release, or amendment reference.

Sensitive personal information will not be included in the public register.

## 7. Protocol amendments

The project will maintain a separate amendment register for methodological changes.

A correction to a factual error is not automatically a methodological amendment.

Conversely, a change to prespecified methods is not merely an editorial correction.

When a change qualifies as both, it will be cross-referenced in both registers.

Changes made after relevant results have been examined must disclose that exposure.

Exploratory analyses will not be presented as prespecified analyses.

## 8. Published corrections

For publicly released reports, material corrections will be accompanied by a correction notice.

The notice will identify:

1. The affected publication and version.
2. The original error.
3. The corrected information.
4. The effect on findings or conclusions.
5. The date of correction.
6. The location of the revised publication.

Corrections affecting public summaries will also be reflected in those summaries.

When feasible, the original publication will display a prominent notice directing readers to the corrected version.

## 9. New evidence and scheduled updates

The discovery of new evidence does not necessarily establish that an earlier review was incorrect.

New evidence will be distinguished from corrections to previously reported information.

The project may issue updated evidence reviews when warranted.

A detailed schedule for periodic evidence updates will be established during the publication phase (P0), considering available resources and the rate of relevant new research.

Until then, no fixed periodic update interval is promised.

Any updated evidence review will identify its search dates, newly included studies, methodological changes, and relationship to previous versions.

## 10. Version control and archival policy

Git will serve as the primary version-control system for project files.

Material public releases should receive identifiable version numbers or Git tags.

Where feasible, registered protocols and published reports will also be preserved through persistent public archives.

Previously released versions will not be silently replaced.

Any necessary removal of sensitive or legally restricted material will be documented to the extent appropriate without redisclosing the material.

## 11. Independence and conflicts of interest

Corrections will be assessed using the same evidentiary standards regardless of their implications for the project's conclusions.

Relevant funding, professional, or personal conflicts will be disclosed.

External criticism will not be dismissed solely because of the source's affiliations or stated position.

## 12. Policy maintenance

This policy may be revised as the project develops.

Material revisions will require investigator approval and version control.

Revisions will not retroactively change the documented status of earlier methodological decisions.

The policy will be reviewed before the first public research report is released.

---

**Approval status:** Approved by investigator on 2026-10-30.

**Implementation:** This policy governs Topic 001 correction handling upon approval. A correction register will be initialized, and Task 012 will be marked completed.
