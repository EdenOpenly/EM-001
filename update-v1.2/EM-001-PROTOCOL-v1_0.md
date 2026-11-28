# Protocol: full-text verification and update of EM-001

**Sexual outcomes after gender-affirming hormones or genital surgery: an evidence map of where the evidence comes from, and how much comes from Korea**

*Eden Openly · Protocol v1.0 · 29 November 2026 (UTC) · For registration on OSF before any new search or full-text coding begins. Builds on EM-001 v1.1 (25 October 2026). Reporting guideline: PRISMA-ScR.*

**Status: final, for registration on OSF. Rulings in §12.**

---

## 1. Background and purpose

EM-001 v1.1 mapped 190 primary studies (19,819 participants) that reported a sexual outcome in transgender people after gender-affirming hormones or genital surgery. It found that Korea contributed 3 studies and 70 participants (0.35%; 4.3% if the KITE cohort is counted).

EM-001 v1.1 has two limits that this update addresses:

1. **Most data were charted from abstracts.** 167 of the 190 included studies were included and coded from the title and abstract; 20 were assessed in full text. The participant counts, the instruments used and, in places, the country were taken from abstracts. "No instrument named in the abstract" is not the same as "no instrument used", so the share using a named questionnaire (46/190, 24%) is likely to be an underestimate.
2. **International studies were searched in PubMed only.**

This protocol fixes, in advance, how the update is done. It covers the new searches, full-text assessment and charting of every included study, the human checks, and the analyses. The aim is that the updated figures can be defended in peer review, whichever way they move.

**What is retrospective and what is prospective.**
- **Retrospective:** EM-001 v1.0–v1.1 (searches run 24–25 October 2026) were not registered in advance. This protocol declares that.
- **Prospective:** everything in §§4–8 is registered before it starts.
- **Re-coding is blind to the current figures.** The decisions and data from v1.1 are re-used only as described in §5.4 and §6.

## 2. Review questions

1. **Where:** in which countries and regions were the participants of studies reporting sexual outcomes after gender-affirming hormones or genital surgery recruited or treated? Reported by number of studies and number of participants.
2. **Korea and Asia:** what share of studies and participants come from Korea, and from East, Southeast and South Asia?
3. **Measurement:** what proportion of studies used a named, published sexual-function or sexual-health questionnaire, and which instruments? For each instrument used, has it been validated in transgender people, and in Korean?
4. **The Korean evidence:** what are the design, size, interventions, outcomes and measures of every eligible Korean study?

## 3. Eligibility (population, concept, context)

- **Population:** transgender or nonbinary people.
  - No age limit. Studies that include adolescents (under 18) are included and flagged, and reported separately where results allow.
- **Exposure:** participants received gender-affirming hormone therapy and/or genital surgery. Genital surgery means vaginoplasty, vulvoplasty, phalloplasty, metoidioplasty or orchiectomy.
  - Hysterectomy, oophorectomy and chest surgery alone do not qualify unless participants also received hormones and the sexual outcome is reported for them.
- **Concept:** at least one **sexual outcome** is measured **and its result reported**. Sexual outcomes are:
  - sexual function score;
  - desire or libido;
  - arousal;
  - erection or lubrication;
  - orgasm;
  - erogenous or genital sensation;
  - dyspareunia or pain with intercourse;
  - sexual activity or intercourse;
  - sexual satisfaction or wellbeing, including sexual confidence or sexual self-esteem.
  - Qualitative findings on sexual experience after the exposure count.
  - A sexual variable reported only as a baseline characteristic or covariate of the sample (for example, number of sexual partners as a predictor of cancer screening), and not as an outcome among people who received the exposure, does not qualify.
- **Design:** primary empirical studies with participants: cohort, cross-sectional survey, case series of two or more, trial, or qualitative study.
  - **Excluded:** case reports (n = 1); reviews; editorials; commentaries; letters without original data; technique descriptions without outcome data; conference abstracts without a full report.
- **Mixed cohorts:** included only if results for the transgender participants are reported separately.
- **Brain-imaging studies:** studies whose only sexual outcome is a neural response measured by imaging are recorded and reported separately, not counted in the map. This is EM-001's existing rule.
- **Dates:** published from 1 January 2000 to the search date.
- **Language:** any. Non-English full texts are machine-translated for assessment, and the translation is noted.

## 4. Information sources and searches

All searches are run within one week of registration and logged in `EM-001-search-log.csv`: database, date (UTC), exact string, records.

| Source | Search |
|---|---|
| PubMed | Rerun of the final EM-001 search (S10), unchanged, to the new search date |
| Europe PMC | S10 translated to Europe PMC syntax; same three concept blocks and the same exclusions |
| OpenAlex | S10 concept blocks as title/abstract keyword facets |
| KCI, RISS, KoreaMed | Rerun of the EM-001 Korean searches (same terms) to the new search date |
| *대한성학회지* (Korean Journal of Sexual Health) | Check for any issue after Vol 5(1), December 2021 |
| Citation checking | Reference lists of the included Korean and other East Asian studies, and of KITE |

- Embase and Scopus are not searched, because EO has no institutional access. This is stated as a limitation.
- The translated strings are published with the protocol amendment log before they are run.

## 5. Selection of studies

### 5.1 Deduplication
Records are deduplicated by DOI, then PMID, then normalised title and year. Duplicates removed are logged.

### 5.2 Title and abstract screening
- **AI-assisted**, using the published fixed prompt (`prompts/title-abstract-screening.txt`), unchanged except for the date.
- **Outcomes:** include, exclude, or unclear. Every "include" and "unclear" goes to full text.
- **Human check:** a random 10% sample of AI "exclude" decisions from the new records is screened blind by a human reviewer. κ and percentage agreement are reported. If the reviewer finds an AI exclusion that should have gone to full text, the sample is doubled.

### 5.3 Full-text assessment
- **Every candidate is assessed in full text**, AI-assisted, using the published full-text prompt. This includes every study previously included on its abstract.
- **Human check:** a random 20% sample of full-text decisions, plus every "unclear", is assessed **blind** by an independent human reviewer working without AI. κ is reported. The author rules on disagreements, and each ruling is recorded.
- **Records whose full text cannot be obtained** after the steps in §5.5 are listed as unresolved, not included.

### 5.4 Use of v1.1 decisions
- v1.1 **exclusions** at title and abstract stage stand.
- v1.1 **inclusions** are not carried forward: each is re-assessed in full text under §5.3, and the reason for any change is logged.

### 5.5 Studies known before registration
The author knew of the studies included in EM-001 v1.1, and of the KITE cohort (Lee ES et al., *Int J Transgend Health* 2026, doi:10.1080/26895269.2026.2626839), before this protocol was written. The definition of a sexual outcome in §3 was settled with KITE in view and is declared here for that reason. Known studies are assessed under the same rules as every other record; none is included or excluded by name.

### 5.6 Obtaining full texts
In order:
1. EO's source archive;
2. open-access copies (OpenAlex/Unpaywall);
3. publisher access available to the author (including ISSM membership, if taken);
4. library access;
5. a request to the corresponding author, with a 3-week wait.

Each step is logged per record.

## 6. Data charting

**From the full text of every included study.** AI-assisted extraction uses a fixed charting prompt, which is published with the registration, into these fields:

| Field | Rule |
|---|---|
| Country | Where participants were recruited or treated. Basis recorded: "stated" or "author affiliation" |
| Region | EM-001's region scheme, unchanged |
| Design | As in §3 |
| n | Transgender participants for whom a sexual outcome is analysed or reported. If only the enrolled total is known, record that, with a flag |
| Intervention | Hormones (feminising/masculinising) and/or named genital surgery |
| Sexual outcomes | List, per §3 |
| Instrument(s) | Named published questionnaire(s), or "ad hoc questionnaire", "ad hoc interview", "not stated" (in the full text) |
| Named published questionnaire | Yes/no |
| Overlap flag | Same centre and overlapping period as another included study |

- **Overlapping cohorts:** participants are counted once (as for Lawrence 2005/2006 in v1.1), including where one cohort has several reports (for example, a multi-paper cohort study). The larger or more complete report is kept, and the rule is applied the same way throughout.
- **Version of record:** each study is charted from its latest version, including any published erratum or correction.
- **Inconsistent figures within a report:** where a report gives different values for a charted field (for example, n in the abstract and in the results), the value from the results section or results table is used. The discrepancy is noted neutrally in the data file. The same rule applies to every study.
- **Queries to authors:** where a charted field cannot be settled from the report, the corresponding author is asked to confirm it, in the language of the report's country where possible, with a 3-week wait. Queries and replies are logged.
- **Scope of charting:** only the fields above are charted. As an evidence map, this review does not appraise the methods, analyses or conclusions of included studies (§7), and nothing in the charted data should be read as a judgement on them.
- **Instrument validation** (question 3) is charted at the instrument level, from the instrument's own validation literature, read in full. The record says whether a validation in transgender people, or in Korean, exists.

**Human verification:**
- **Every field**, for a random 20% of included studies, checked blind by the independent reviewer against the full text.
- **The instrument field for every included study**, checked by the author against the full text, because it carries question 3.
- **Every field for every Korean study and for KITE**, checked by the author.

Error rates are reported by field. If any field's error rate in the 20% sample exceeds 10%, that field is re-checked for all studies.

## 7. Synthesis and analysis

- **Descriptive only:** counts and proportions of studies and participants by region and country; the Korean share and the East/Southeast/South Asian share; the proportion using a named published questionnaire, overall and by period (2000–09, 2010–19, 2020 onwards); instruments used; and a description of each Korean study.
- **No risk-of-bias appraisal**, consistent with an evidence map; stated under PRISMA-ScR item 12.
- **Sensitivity analyses:**
  - **KITE:** KITE is counted in the primary analysis if it meets §3 (R1). Korea's share is always reported both with and without KITE (house rule), so the contribution of a single cohort is visible;
  - excluding studies where n is the enrolled total rather than the outcome sample;
  - with v1.1's abstract-based figures beside the full-text figures, so the effect of full-text charting is visible.
- **Every figure is produced by a published script** from the frozen dataset.

## 8. Freeze, versioning and corrections

- **The dataset is frozen at the end of charting**, target 31 December 2026, and published as **EM-001 v1.2**. The data and scripts go on GitHub, and the dataset gets an EO Crossref DOI once that is live.
- **Any change to a published figure** is listed, dated, on the EM-001 page, with old and new values, before any journal submission.

## 9. Use of AI

- Claude (Anthropic) is the only AI system used.
- It is used for screening, full-text assessment and data charting with fixed, published prompts, and for building scripts.
- Every AI decision is labelled in the data files.
- Human checks are as set out in §§5–6.
- AI checks are never reported as human verification.

## 10. Reporting and data availability

- PRISMA-ScR, with the checklist and flow diagram.
- All decisions, charted data, prompts and scripts: github.com/EdenOpenly/EM-001 (CC BY 4.0; code MIT).
- Deviations from this protocol are logged with dates and reasons, and reported.

## 11. Timeline

| When | Step |
|---|---|
| Early Dec 2026 | Rulings settled; protocol registered on OSF |
| Week after registration | Searches (§4) |
| December | Screening, full-text retrieval and assessment, charting, human checks |
| 31 Dec 2026 | Freeze; EM-001 v1.2 |
| January 2027 | Manuscript |

## 12. Rulings (settled 29 November 2026)

- **R1. KITE.** Assessed against §3 like any other study and counted if it meets it. Sexual confidence counts as a sexual outcome (§3). It is declared as known in advance (§5.5), charted under the uniform rules in §6, and both Korea figures are always reported (§7).
- **R2. Second reviewer.** The blinded human checks in §§5–6 are done by the reviewer who did the v1.1 full-text check: an academic with no role in the AI-assisted screening or charting, who did not see the AI's decisions. They are described in the registration as "a second reviewer, blinded to the AI-assisted decisions". **They are not described as independent of Eden Openly**, because they review EO papers and may join Eden Institute. That relationship is declared under competing interests.
  - Open point: journals normally expect the second reviewer to be named, in the author list or the acknowledgements. Settle before the paper is written whether they can be named there, or whether a reviewer who can be named does the checks.
- **R3. Check proportions.** 10% of title/abstract exclusions, 20% of full-text decisions, 20% of charted studies, plus the instrument field for every study (§§5–6).
- **R4. Adolescents.** Included and flagged (§3).
- **R5. Name on the registration.** "Eden" (first name only), with ORCID 0009-0001-2205-5702, for now. Can be updated later.

---
*Prepared with AI assistance (Claude); reviewed and approved by the author. Figures in §1 are from EM-001 v1.1's data files, recomputed with its published scripts on 28 November 2026.*
