# Topic 001 — Formal Research Charter (v0.3 — approved)

**Created:** 2026-10-24 | **Revised:** 2026-10-30 | **Framework:** v1.0
**Status:** Charter approved by investigator on 2026-10-30. Neither research protocol has been registered. No evidence synthesis has been completed.
**Working title:** Childhood vaccinations and autism spectrum disorder: independent audit of systematic evidence and focused MMR review.

## 1. Purpose and public-interest commitment

Critically assess the published evidence concerning childhood vaccination and autism spectrum disorder (ASD), beginning with an audit of the WHO's 2026 evidence review. Independently investigate eligible evidence omitted from that review or published after its actual search cutoff. Subsequently conduct a separately registered, focused MMR–ASD systematic review, with quantitative synthesis only when justified. Reproduce numerical claims where feasible, distinguish association from causation, and communicate uncertainty accurately. Neither study inclusion nor conclusions will be determined by policy implications or preferred findings. This project is not individual medical advice.

## 2. Approved research sequence (D01, D02, D11)

| Stage | Purpose | Completion gate |
|---|---|---|
| G0 | Governance and charter | Record decisions, reconcile project records, approve charter |
| A0 | WHO audit preparation | Identify source versions, define audit/update methods, register Phase A protocol publicly |
| A1 | WHO methodological audit | Apply registered criteria to methods, inventory, appraisal and traceable claims |
| A2 | Omitted and updated evidence | Search for potentially eligible omitted/excluded and subsequently available evidence; assess implications |
| B0 | MMR evidence-feasibility assessment | Inventory available designs, comparators, estimates, data and access constraints |
| B1 | Independent MMR protocol | Select defensible estimands and synthesis methods; publicly register Phase B protocol |
| B2 | Independent MMR review | Execute systematic review and justified synthesis, with complete audit trail |
| P0 | Publication | Independent checks where feasible, technical dossier, public summary and reproducibility materials |

Phase A covers **all vaccine exposures within the WHO review's actual stated scope**, not just MMR. Phase A1 audits the review; Phase A2 separately investigates omissions and evidence available after the review's actual cutoff. Distinguish eligible omissions, justified exclusions, and studies unavailable at the time. Do not treat an audit of WHO as independent replication of all original studies.

The first independent causal-evidence question in Phase B focuses on MMR. Thiomersal, aluminum adjuvants, cumulative exposure/schedules, and prevalence trends require separately scoped future modules; do not pool materially different exposures into one effect estimate.

## 3. Provisional Phase B research question and PECO (D08)

**Question:** What can existing human epidemiological evidence establish about the relationship between MMR vaccination and subsequent ASD diagnosis, including the magnitude, uncertainty and causal interpretability of estimated effects?

| Element | Provisional specification |
|---|---|
| Population | Children eligible for MMR; document geography, cohort years and eligibility |
| Exposure | Documented MMR vaccination, including timing where available |
| Comparator | Design-valid unvaccinated, not-yet-vaccinated, delayed-vaccination or other explicitly defined contrasts |
| Outcome | ASD diagnosis; document definition, ascertainment, diagnostic age and follow-up |
| Designs | Relevant human epidemiological designs assessed separately according to validity |
| Effects | Report the estimands actually supported by study design and available data; do not equate OR, HR and RR or dissimilar contrasts |
| Biases | Confounding, reverse causation, selection, healthcare use, differential ascertainment, immortal time, missingness, calendar and cohort effects |

**No final primary estimand is selected at charter stage.** B0 will assess feasible estimands without selecting analyses for favorable results. B1 will justify and register an estimand hierarchy before corresponding confirmatory analyses. Evidence that cannot identify the preferred causal effect may still inform a clearly qualified synthesis. Disclose prior exposure to results and label post hoc analyses.

## 4. Phase A audit questions

1. Were WHO's research questions, searches, eligibility criteria and decisions sufficiently transparent and reproducible?
2. Can included/excluded studies, risk-of-bias assessments, counts and consequential claims be traced to their sources?
3. Were evidence and contrary findings assessed consistently across study designs and vaccine exposures?
4. Did interpretations distinguish nonsignificance from evidence excluding specified effect magnitudes, and association from causation?
5. What potentially eligible evidence was omitted, excluded, or published after the actual search cutoff, and does its inclusion alter interpretation?
6. Which numerical checks or original-study reanalyses are possible with accessible data and code?

## 5. Evidence identification and access (D05, D06)

Use a thorough free-first search strategy (including PubMed/MEDLINE and Europe PMC, with supplementary citation tracking, OpenAlex, Google Scholar and reference lists as appropriate). Subscription databases such as Embase, Scopus and Web of Science may be used **if legitimately available** but are not prerequisites. Log exact queries, platforms, dates, limits, counts, deduplication and gaps. Distinguish bibliographic discovery from full-text access; disclose inaccessible publications and avoid claiming exhaustive coverage.

Do not exclude by publication language a priori. Use tiered translation, including AI assistance where helpful, and verify consequential methodological or numerical ambiguities against original-language sources or human translation when feasible. Log uncertainty and studies that remain unassessable.

## 6. Statistical interpretation (D09)

Prioritize effect sizes, uncertainty intervals, and absolute-risk context when defensible. A failure to reject a null hypothesis does not prove zero effect or equivalence. Separate statistical precision from bias, confounding and causal certainty. Do not set an arbitrary meaningful-effect threshold at charter stage. Any formal threshold used in confirmatory interpretation requires scientific justification and advance documentation; exploratory threshold analyses must be labeled.

Do not pool studies merely because they report numerical estimates. Consider exposure, comparator, outcome, design, estimand, effect scale, cohort overlap, heterogeneity and risk of bias. Narrative synthesis is an acceptable outcome.

## 7. Methods, reproducibility and verification (D03, D04)

Single lead investigator with targeted independent **human** verification of consequential eligibility, extraction, risk-of-bias and interpretive judgments where feasible; seek external review before publication if practical. Clearly disclose any unavailable independent review. AI assistance is not an independent human reviewer.

Use Git for provenance; R (including `metafor`) for primary statistical analysis; Python for processing, validation and automation; `renv` and `uv` for reproducible environments; Markdown/CSV for portable records; Quarto as the preferred, not mandatory, publishing system. Preserve legally accessible source material and scripted transformations, document checksums and software versions, and support Linux/Windows workflows. Distinguish arithmetic checking, aggregate reconstruction, original-data reruns, alternative-model reanalysis and independent dataset replication.

## 8. Registration, quality gates and amendments (D07)

Maintain separate publicly time-stamped OSF registrations for Phase A and Phase B, each before substantive registered evidence work for that phase. A0 may include clearly documented preparatory source identification and methodological piloting; disclose any pre-registration exposure to findings. Phase A registration must cover A1 and A2 methods. B0 is a documented exploratory feasibility exercise; Phase B registration follows in B1 before confirmatory B2 work. Consider PROSPERO for Phase B if eligible, but do not treat registration as endorsement. Material changes after registration require dated, reasoned amendments, including disclosure of results already seen.

## 9. Governance, funding and conflicts (D10)

The investigator retains responsibility for design, methods, analysis, interpretation and publication. Maintain structured disclosures of relevant financial, professional, organizational and intellectual interests, personal or external funding, data-access conditions, substantive assistance and AI roles. No sponsor may require predetermined conclusions or suppress unfavorable findings. Update disclosures when circumstances change. Do not assume a specific disclosure is true until the investigator confirms it. Publish a concise independence statement with reports.

## 10. Deliverables and limitations

Deliver a public-facing summary, technical dossier, source/search and study registers, appraisal and extraction records, verification results, analysis scripts and environments, decision/amendment history, and limitations statement. Preserve copyrighted and restricted data appropriately. No individual medical recommendations.

## 11. Initial contextual sources — not independent findings

- WHO September 2026 review: https://www.who.int/publications/i/item/9789240123533
- WHO December 2025 technical document: https://www.who.int/publications/m/item/update-vaccines-thimerosal-autism
- WHO December 11, 2025 advisory statement: https://www.who.int/news/item/11-12-2025-statement-gacvs-vaccines-autism
- PRISMA protocol guidance: https://www.prisma-statement.org/protocols

The project has identified these publications but has not independently audited their full texts or conducted a comprehensive search, original-data reanalysis, or meta-analysis. Verify exact document versions and search cutoffs during A0/A1.

## 12. Sign-off

**Investigator approval:** Approved
**Approval date:** 2026-10-30
**Charter version approved:** v0.3

Approval of this charter will not itself freeze or register a Phase A or Phase B protocol.
