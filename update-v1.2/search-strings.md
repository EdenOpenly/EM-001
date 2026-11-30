# EM-001 update: search strings (published before running)

*Eden Openly · 29 November 2026 (UTC) · Registered protocol: doi:10.17605/OSF.IO/YM8K3 (§4)*

These are the translations of the final EM-001 PubMed search (S10) for the two new sources. They are published here before any of them is run, as protocol §4 requires. Any change after a run is logged below with its date and reason.

## PubMed (rerun)
S10 exactly as in `data/EM-001-search-log.csv`, with the end date set to the run date.

## Europe PMC (REST API, `/webservices/rest/search`)
- **Translation:** each S10 MeSH term becomes `MESH:`. Each [tiab] term becomes `(TITLE: OR ABSTRACT: OR KW:)`, keeping S10's truncation (`*`).
- **Years:** 2000–2026.
- **Sources:** `SRC:MED`, `SRC:PMC` and `SRC:AGR` (journal literature). **Preprints (`SRC:PPR`) are excluded.** The protocol requires a full report in a journal (§3), and S10 itself covered only journal literature. This is a clarification of §3, logged here before running.
- **Exclusions:** S10's publication-type exclusions, mapped to Europe PMC `PUB_TYPE`.

```
(MESH:"Transgender Persons" OR MESH:"Sex Reassignment Procedures" OR MESH:"Gender Dysphoria" OR (TITLE:transgender* OR ABSTRACT:transgender* OR KW:transgender*) OR (TITLE:transsexual* OR ABSTRACT:transsexual* OR KW:transsexual*) OR (TITLE:"trans women" OR ABSTRACT:"trans women" OR KW:"trans women") OR (TITLE:"trans men" OR ABSTRACT:"trans men" OR KW:"trans men") OR (TITLE:"trans people" OR ABSTRACT:"trans people" OR KW:"trans people") OR (TITLE:"trans individuals" OR ABSTRACT:"trans individuals" OR KW:"trans individuals") OR (TITLE:transfeminine OR ABSTRACT:transfeminine OR KW:transfeminine) OR (TITLE:transmasculine OR ABSTRACT:transmasculine OR KW:transmasculine) OR (TITLE:nonbinary OR ABSTRACT:nonbinary OR KW:nonbinary) OR (TITLE:non-binary OR ABSTRACT:non-binary OR KW:non-binary) OR (TITLE:"gender dysphoria" OR ABSTRACT:"gender dysphoria" OR KW:"gender dysphoria") OR (TITLE:"gender incongruence" OR ABSTRACT:"gender incongruence" OR KW:"gender incongruence") OR (TITLE:"gender affirming" OR ABSTRACT:"gender affirming" OR KW:"gender affirming") OR (TITLE:"gender-affirming" OR ABSTRACT:"gender-affirming" OR KW:"gender-affirming") OR (TITLE:"gender confirming" OR ABSTRACT:"gender confirming" OR KW:"gender confirming") OR (TITLE:"gender confirmation" OR ABSTRACT:"gender confirmation" OR KW:"gender confirmation") OR (TITLE:"sex reassignment" OR ABSTRACT:"sex reassignment" OR KW:"sex reassignment") OR (TITLE:vaginoplasty OR ABSTRACT:vaginoplasty OR KW:vaginoplasty) OR (TITLE:phalloplasty OR ABSTRACT:phalloplasty OR KW:phalloplasty) OR (TITLE:metoidioplasty OR ABSTRACT:metoidioplasty OR KW:metoidioplasty) OR (TITLE:"gender identity disorder*" OR ABSTRACT:"gender identity disorder*" OR KW:"gender identity disorder*") OR MESH:"Transsexualism" OR (TITLE:"sex change" OR ABSTRACT:"sex change" OR KW:"sex change") OR (TITLE:"male-to-female" OR ABSTRACT:"male-to-female" OR KW:"male-to-female") OR (TITLE:"female-to-male" OR ABSTRACT:"female-to-male" OR KW:"female-to-male")) AND (MESH:"Sexual Dysfunction, Physiological" OR MESH:"Sexual Dysfunctions, Psychological" OR MESH:"Orgasm" OR MESH:"Libido" OR MESH:"Dyspareunia" OR (TITLE:"sexual function*" OR ABSTRACT:"sexual function*" OR KW:"sexual function*") OR (TITLE:"sexual dysfunction*" OR ABSTRACT:"sexual dysfunction*" OR KW:"sexual dysfunction*") OR (TITLE:"sexual satisfaction" OR ABSTRACT:"sexual satisfaction" OR KW:"sexual satisfaction") OR (TITLE:"sexual wellbeing" OR ABSTRACT:"sexual wellbeing" OR KW:"sexual wellbeing") OR (TITLE:"sexual well-being" OR ABSTRACT:"sexual well-being" OR KW:"sexual well-being") OR (TITLE:"sexual pleasure" OR ABSTRACT:"sexual pleasure" OR KW:"sexual pleasure") OR (TITLE:"sexual desire" OR ABSTRACT:"sexual desire" OR KW:"sexual desire") OR (TITLE:orgasm* OR ABSTRACT:orgasm* OR KW:orgasm*) OR (TITLE:libido OR ABSTRACT:libido OR KW:libido) OR (TITLE:dyspareunia OR ABSTRACT:dyspareunia OR KW:dyspareunia) OR (TITLE:erogenous OR ABSTRACT:erogenous OR KW:erogenous) OR (TITLE:FSFI OR ABSTRACT:FSFI OR KW:FSFI) OR (TITLE:"sexual intercourse" OR ABSTRACT:"sexual intercourse" OR KW:"sexual intercourse") OR (TITLE:"sexual activity" OR ABSTRACT:"sexual activity" OR KW:"sexual activity") OR (TITLE:"sexual life" OR ABSTRACT:"sexual life" OR KW:"sexual life") OR (TITLE:"sexual experience*" OR ABSTRACT:"sexual experience*" OR KW:"sexual experience*") OR (TITLE:"sexual sensation" OR ABSTRACT:"sexual sensation" OR KW:"sexual sensation") OR (TITLE:"sexually active" OR ABSTRACT:"sexually active" OR KW:"sexually active") OR (TITLE:coitus OR ABSTRACT:coitus OR KW:coitus) OR MESH:"Coitus" OR (TITLE:"sexual quality of life" OR ABSTRACT:"sexual quality of life" OR KW:"sexual quality of life") OR (TITLE:"sexual arousal" OR ABSTRACT:"sexual arousal" OR KW:"sexual arousal") OR MESH:"Sexual Arousal" OR (TITLE:arousal OR ABSTRACT:arousal OR KW:arousal) OR (TITLE:erectile OR ABSTRACT:erectile OR KW:erectile) OR (TITLE:erection* OR ABSTRACT:erection* OR KW:erection*) OR (TITLE:lubrication OR ABSTRACT:lubrication OR KW:lubrication) OR (TITLE:"genital sensation" OR ABSTRACT:"genital sensation" OR KW:"genital sensation") OR (TITLE:"clitoral sensation" OR ABSTRACT:"clitoral sensation" OR KW:"clitoral sensation") OR (TITLE:"neoclitoral sensation" OR ABSTRACT:"neoclitoral sensation" OR KW:"neoclitoral sensation") OR (TITLE:"tactile sensation" OR ABSTRACT:"tactile sensation" OR KW:"tactile sensation")) AND ((TITLE:vaginoplasty OR ABSTRACT:vaginoplasty OR KW:vaginoplasty) OR (TITLE:vulvoplasty OR ABSTRACT:vulvoplasty OR KW:vulvoplasty) OR (TITLE:phalloplasty OR ABSTRACT:phalloplasty OR KW:phalloplasty) OR (TITLE:metoidioplasty OR ABSTRACT:metoidioplasty OR KW:metoidioplasty) OR (TITLE:orchiectomy OR ABSTRACT:orchiectomy OR KW:orchiectomy) OR MESH:"Sex Reassignment Surgery" OR (TITLE:"sex reassignment" OR ABSTRACT:"sex reassignment" OR KW:"sex reassignment") OR (TITLE:"gender affirming" OR ABSTRACT:"gender affirming" OR KW:"gender affirming") OR (TITLE:"gender-affirming" OR ABSTRACT:"gender-affirming" OR KW:"gender-affirming") OR (TITLE:"gender confirming" OR ABSTRACT:"gender confirming" OR KW:"gender confirming") OR (TITLE:"hormone therapy" OR ABSTRACT:"hormone therapy" OR KW:"hormone therapy") OR (TITLE:"hormone treatment" OR ABSTRACT:"hormone treatment" OR KW:"hormone treatment") OR (TITLE:testosterone OR ABSTRACT:testosterone OR KW:testosterone) OR (TITLE:estradiol OR ABSTRACT:estradiol OR KW:estradiol) OR (TITLE:oestradiol OR ABSTRACT:oestradiol OR KW:oestradiol) OR (TITLE:estrogen OR ABSTRACT:estrogen OR KW:estrogen)) AND (PUB_YEAR:[2000 TO 2026]) AND (SRC:MED OR SRC:PMC OR SRC:AGR OR SRC:CBA) NOT (PUB_TYPE:"review" OR PUB_TYPE:"systematic review" OR PUB_TYPE:"meta-analysis" OR PUB_TYPE:"editorial" OR PUB_TYPE:"comment" OR PUB_TYPE:"letter" OR PUB_TYPE:"case reports" OR TITLE:review OR TITLE:"meta-analysis")
```

## OpenAlex (API, `/works`)
- **Translation:** OpenAlex has no MeSH and no truncation operator (it applies stemming), so the S10 [tiab] terms are used without `*`. The search runs on title and abstract: `filter=title_and_abstract.search:<query>`.
- **Further filters:** `publication_year:2000-2026`, `type:article`.
- **Exclusions after retrieval:** records whose title contains "review" or "meta-analysis", to mirror S10.

```
(transgender OR transsexual OR "trans women" OR "trans men" OR "trans people" OR "trans individuals" OR transfeminine OR transmasculine OR nonbinary OR non-binary OR "gender dysphoria" OR "gender incongruence" OR "gender affirming" OR "gender-affirming" OR "gender confirming" OR "gender confirmation" OR "sex reassignment" OR vaginoplasty OR phalloplasty OR metoidioplasty OR "gender identity disorder" OR "sex change" OR "male-to-female" OR "female-to-male") AND ("sexual function" OR "sexual dysfunction" OR "sexual satisfaction" OR "sexual wellbeing" OR "sexual well-being" OR "sexual pleasure" OR "sexual desire" OR orgasm OR libido OR dyspareunia OR erogenous OR FSFI OR "sexual intercourse" OR "sexual activity" OR "sexual life" OR "sexual experience" OR "sexual sensation" OR "sexually active" OR coitus OR "sexual quality of life" OR "sexual arousal" OR arousal OR erectile OR erection OR lubrication OR "genital sensation" OR "clitoral sensation" OR "neoclitoral sensation" OR "tactile sensation") AND (vaginoplasty OR vulvoplasty OR phalloplasty OR metoidioplasty OR orchiectomy OR "sex reassignment" OR "gender affirming" OR "gender-affirming" OR "gender confirming" OR "hormone therapy" OR "hormone treatment" OR testosterone OR estradiol OR oestradiol OR estrogen)
```

## Korean databases (rerun)
KCI, RISS and KoreaMed: the EM-001 terms in `data/EM-001-search-log.csv`, rerun to the run date. 대한성학회지: checked for any issue after Vol 5(1).

## Change log

### 29 November 2026 (UTC): Europe PMC string corrected before the recorded run
The string published above did not execute as intended in Europe PMC's parser. This was found on test counts, before any results were retrieved or screened:

1. Unbracketed `OR` between field terms is not parsed as a union. For example, `MESH:"Transgender Persons" OR MESH:"Gender Dysphoria"` returned 237 records, fewer than the first term alone (264). The first concept block returned 606,502 records, a parser fallback.
2. Truncation inside quoted phrases (`"sexual function*"`) is not supported in Europe PMC, so those terms matched nothing.
3. The source filter wrongly included `SRC:CBA`.

**Corrections, with no change to the search's concepts or terms:**
- every term bracketed;
- `TITLE:`/`ABSTRACT:`/`KW:` replaced by Europe PMC's `TITLE_ABS:` field;
- the four truncated phrases written out (`"sexual function"`, `"sexual functions"`, `"sexual functioning"`; `"sexual dysfunction(s)"`; `"sexual experience(s)"`; `"gender identity disorder(s)"`);
- sources limited to `SRC:MED`, `SRC:PMC` and `SRC:AGR`.

**Benchmark:**
- The corrected string returns 628 records. It finds 181 of the 190 studies included in EM-001 v1.1 (95%) using title, abstract and non-exploded MeSH alone.
- Most PubMed-only records came from MeSH explosion in PubMed. For example, `"Sexual Dysfunctions, Psychological"[MeSH]` includes Gender Dysphoria in its tree, and Europe PMC does not explode MeSH.
- PubMed is searched directly, so Europe PMC's role is the non-MEDLINE literature, which has no MeSH and is reached by the text-word strategy.

**Corrected string as run:**

```
((MESH:"Transgender Persons") OR (MESH:"Sex Reassignment Procedures") OR (MESH:"Gender Dysphoria") OR (TITLE_ABS:transgender*) OR (TITLE_ABS:transsexual*) OR (TITLE_ABS:"trans women") OR (TITLE_ABS:"trans men") OR (TITLE_ABS:"trans people") OR (TITLE_ABS:"trans individuals") OR (TITLE_ABS:transfeminine) OR (TITLE_ABS:transmasculine) OR (TITLE_ABS:nonbinary) OR (TITLE_ABS:non-binary) OR (TITLE_ABS:"gender dysphoria") OR (TITLE_ABS:"gender incongruence") OR (TITLE_ABS:"gender affirming") OR (TITLE_ABS:"gender-affirming") OR (TITLE_ABS:"gender confirming") OR (TITLE_ABS:"gender confirmation") OR (TITLE_ABS:"sex reassignment") OR (TITLE_ABS:vaginoplasty) OR (TITLE_ABS:phalloplasty) OR (TITLE_ABS:metoidioplasty) OR ((TITLE_ABS:"gender identity disorder") OR (TITLE_ABS:"gender identity disorders")) OR (MESH:"Transsexualism") OR (TITLE_ABS:"sex change") OR (TITLE_ABS:"male-to-female") OR (TITLE_ABS:"female-to-male")) AND ((MESH:"Sexual Dysfunction, Physiological") OR (MESH:"Sexual Dysfunctions, Psychological") OR (MESH:"Orgasm") OR (MESH:"Libido") OR (MESH:"Dyspareunia") OR ((TITLE_ABS:"sexual function") OR (TITLE_ABS:"sexual functions") OR (TITLE_ABS:"sexual functioning")) OR ((TITLE_ABS:"sexual dysfunction") OR (TITLE_ABS:"sexual dysfunctions")) OR (TITLE_ABS:"sexual satisfaction") OR (TITLE_ABS:"sexual wellbeing") OR (TITLE_ABS:"sexual well-being") OR (TITLE_ABS:"sexual pleasure") OR (TITLE_ABS:"sexual desire") OR (TITLE_ABS:orgasm*) OR (TITLE_ABS:libido) OR (TITLE_ABS:dyspareunia) OR (TITLE_ABS:erogenous) OR (TITLE_ABS:FSFI) OR (TITLE_ABS:"sexual intercourse") OR (TITLE_ABS:"sexual activity") OR (TITLE_ABS:"sexual life") OR ((TITLE_ABS:"sexual experience") OR (TITLE_ABS:"sexual experiences")) OR (TITLE_ABS:"sexual sensation") OR (TITLE_ABS:"sexually active") OR (TITLE_ABS:coitus) OR (MESH:"Coitus") OR (TITLE_ABS:"sexual quality of life") OR (TITLE_ABS:"sexual arousal") OR (MESH:"Sexual Arousal") OR (TITLE_ABS:arousal) OR (TITLE_ABS:erectile) OR (TITLE_ABS:erection*) OR (TITLE_ABS:lubrication) OR (TITLE_ABS:"genital sensation") OR (TITLE_ABS:"clitoral sensation") OR (TITLE_ABS:"neoclitoral sensation") OR (TITLE_ABS:"tactile sensation")) AND ((TITLE_ABS:vaginoplasty) OR (TITLE_ABS:vulvoplasty) OR (TITLE_ABS:phalloplasty) OR (TITLE_ABS:metoidioplasty) OR (TITLE_ABS:orchiectomy) OR (MESH:"Sex Reassignment Surgery") OR (TITLE_ABS:"sex reassignment") OR (TITLE_ABS:"gender affirming") OR (TITLE_ABS:"gender-affirming") OR (TITLE_ABS:"gender confirming") OR (TITLE_ABS:"hormone therapy") OR (TITLE_ABS:"hormone treatment") OR (TITLE_ABS:testosterone) OR (TITLE_ABS:estradiol) OR (TITLE_ABS:oestradiol) OR (TITLE_ABS:estrogen)) AND (PUB_YEAR:[2000 TO 2026]) AND ((SRC:MED) OR (SRC:PMC) OR (SRC:AGR)) NOT ((PUB_TYPE:"review") OR (PUB_TYPE:"systematic review") OR (PUB_TYPE:"meta-analysis") OR (PUB_TYPE:"editorial") OR (PUB_TYPE:"comment") OR (PUB_TYPE:"letter") OR (PUB_TYPE:"case reports") OR (TITLE:review) OR (TITLE:"meta-analysis"))
```

### 29 November 2026 (UTC): runs recorded
| Source | Date (UTC) | Records | Note |
|---|---|---|---|
| PubMed (S10 rerun to 2026/11/28) | 2026-11-28 | 966 | 9 not in the v1.1 set; 2 v1.1 records no longer returned (to check) |
| Europe PMC (corrected string) | 2026-11-29 | 628 | 86 not in the PubMed set |
| OpenAlex | 2026-11-29 | 1,345 (1,301 after the review/meta-analysis title filter) | 769 not in the PubMed set; finds 177 of the 190 v1.1 includes. Retrieved with page-based paging, because OpenAlex refused cursor paging without an API key (HTTP 401) |

### 29 November 2026 (UTC): Korean databases rerun
Run in a web browser on the sites' own search forms. Raw results: `search-results/koreamed-2026-11-29.json`, `search-results/kci-2026-11-29.json`, `search-results/riss-2026-11-29.json`.

| Source | Search | Records now (October) | Records new since October | Eligible new records |
|---|---|---|---|---|
| KoreaMed | Basic search, same string | 65 (65) | None dated after Sep 2026 | 0 |
| KCI | 12 recorded terms (see note) | 1,418 unique; 트랜스젠더 190 (190), 성전환 500 (497) | 125 dated 2026, all title-screened; 7 dated Oct 2026 or later | 0 |
| RISS theses | 트랜스젠더; 성전환 | 174 (171); 12,889 (12,748) | All 20 theses dated 2026 for 트랜스젠더, plus the first 100 by relevance for 성전환 2026, title-screened | 0 |
| RISS domestic articles | 트랜스젠더; 성전환; 성주체성장애 | 333 (328); 4,851 (4,824); 32 (32) | All 23 articles dated 2026 for 트랜스젠더 and the single 성주체성장애 2026 record, plus the first 100 by relevance for 성전환 2026, title-screened | 0 |
| 대한성학회지 (ekjsh.org) | Issue archive | Latest issue Vol 5(1), 2021 | No issue since | 0 |

**Notes and deviations:**
1. **KCI terms.** The October log records 12 of the 33 KCI terms by name. The other 21 are not on file, so only the 12 were rerun. The full list is to be recovered from the October exports and the remaining terms run before the freeze. Until then, the KCI rerun is incomplete.
2. **KCI English phrases.** Unquoted, `gender dysphoria` and `sex reassignment` match the words separately (18,015 and 5,100 records). They were rerun as quoted phrases (22 and 20).
3. **No October record-ID lists** for the Korean databases are on file, only counts. New records were therefore identified by publication date (2026), not by set difference. A record indexed late with an earlier date would be missed. Record IDs from this run are saved, so the next rerun can be compared by ID.
4. **Screening** was AI-assisted (Claude), on titles. The nearest records were: a 2026 fMRI study of sexual arousal in trans men after surgery (WJMH; imaging-only outcome, excluded by the existing rule, and also in KoreaMed); a review of gender-affirming voice surgery; and a study of voice satisfaction in trans women. None reports a sexual outcome after hormones or genital surgery.

### 29 November 2026 (UTC): deduplication and title/abstract screening of new records
**Deduplication** (protocol §5.1). Records were matched on PMID, DOI and normalised title. The 966 PubMed, 628 Europe PMC and 1,301 OpenAlex records (2,895 in total) form 1,794 unique records.
- 957 had already been screened in v1.1. Under §5.4 those decisions stand.
- **837 records are new.** Most were found by OpenAlex only (743); 77 were found by Europe PMC only and 4 by PubMed only.

**The two v1.1 records no longer returned by PubMed** were PMIDs 38842883 and 38842870. Both are bioethics pieces in the Hastings Center Report (2024), and both were excluded in v1.1. PubMed now tags them "Comment", so S10's `comment[pt]` exclusion removes them. This has no effect on the map.

**Screening** (protocol §5.2). AI-assisted (Claude), using `prompts/title-abstract-screening.txt` unchanged.
- Each record's identifier was passed in the prompt's `pmid` field (`PMID:`, `OA:` or `EPMC:` followed by the ID), so the prompt text did not change.
- No author affiliations were supplied. Country is therefore recorded only where the title or abstract states it, and is completed at full text.
- 141 records had no abstract available from PubMed, OpenAlex or Europe PMC. As the prompt requires, these were screened on title.

| Decision | Records | Of which probable conference abstracts |
|---|---|---|
| Include | 91 | 55 |
| Unclear | 55 | 21 |
| Exclude | 691 | 102 |

All 146 includes and unclears go to full text (§5.3).

**Conference abstracts.** OpenAlex indexes journal congress supplements, notably *J Sex Med* abstracts, and these make up about half of the records going to full text. Protocol §3 excludes conference abstracts without a full report. At full text, each is matched to its full publication where one exists; that publication is usually already in the screened set. If none is found, the abstract is excluded with that reason and listed. The screening prompt does not name conference abstracts, so they are handled at full text rather than by editing the fixed prompt.

**Human check** (§5.2). A seeded random sample (seed 20261129) of 10% of AI exclusions, 69 records, goes to the human reviewer blind. The record-level decisions file is published after the check is complete, so that the reviewer cannot see the AI decisions in advance.

### 29 November 2026 (UTC): deviation. The title-word "review" exclusion removed primary studies
**What was found.** During full-text retrieval, a Korean primary study was found that none of the three searches had returned: Kim KH et al., *Medicine (Baltimore)* 2026, PMID 41760062. It reports sexual activity after robot-assisted sigmoid vaginoplasty in 12 trans women at Kangdong Sacred Heart Hospital.
- **Cause.** Its title says "a retrospective review of 12 cases". S10's exclusion `review[ti]` removes any record with "review" in the title, whatever the study design. The same rule was carried into Europe PMC (`TITLE:review`) and into the OpenAlex title filter.
- **Scope.** This affects EM-001 v1.0–v1.1 as well as this update.

**Correction**, made before any further screening:
- The title-word exclusion `review[ti]` / `TITLE:review` / the "review" title filter is removed from all three sources.
- Publication-type exclusions (`review[pt]`, `PUB_TYPE:"review"`, and so on) are kept, as are the "meta-analysis" and "systematic review" title terms.
- Each source was rerun without the term:
  - PubMed: 974 records (8 more).
  - Europe PMC: 634 records (6 more).
  - OpenAlex: the 44 records removed by the title filter were recovered from the saved raw results.
- After deduplication against everything already screened, 50 records were new.

**Screening of the 50** (AI-assisted, Claude, same criteria): 47 excluded (reviews, case reports, MRKH and other non-trans populations, facial surgery); 3 to full text.
- **PMID 41760062** (Korea; Kim KH et al. 2026): eligible. Confirmed from the full text: sexual activity in 9 of 12 patients, a yes/no item with no named questionnaire.
- **PMID 34026813** (Brazil; da Silva et al., *Front Surg* 2021): 214 penile inversion vaginoplasties over 20 years, with regular intercourse reported in 181 (85%). Likely eligible; full-text check pending.
- **PMID 41133896**: excluded on reading the abstract (systematic review).
- 36162722 (adolescent sexual and reproductive health conversations) was excluded: no exposure outcome.

**Overlap.** The *J Sex Med* 2026 conference abstract from the same Kangdong team (22 patients, 11 sigmoid and 11 peritoneal, Jan 2021 to May 2023) overlaps this cohort. Under the overlap rule, participants are counted once, through the full paper. The conference abstract is excluded under §3 unless a full report of the peritoneal arm appears.

**Effect on published figures.** Both eligible studies were published before the v1.1 search (25 October 2026), so **v1.1 missed them**. The Korean study count rises from 3 to 4 (pending the §6 checks), and the published Korea share will change. Under protocol §8, the corrected figures are computed at the freeze and listed on the EM-001 page, dated, with the old and new values, before any journal submission.

### 29 November 2026 (UTC): conference abstracts, other sources, full-text assessment (batch 1)
**Conference abstracts** (76 of the 146 records sent to full text). Each was matched to a later full paper by first author and title overlap, using OpenAlex. The matching was automated and is included in the 20% human check of full-text decisions.
- 7 are earlier abstracts of studies already included in v1.1. They are counted once, through the full paper.
- 4 led to full papers that none of the searches had retrieved. These are recorded under PRISMA "other sources: follow-up of conference abstracts" and go to full-text assessment:
  - 10.1016/j.esxm.2022.100572
  - 10.1016/j.urology.2025.11.150
  - 10.21037/tau-2025-714
  - 10.1007/s44337-026-00612-w
- 65 had no full report found and are excluded under §3 (conference abstract without a full report). They are listed in the conference-abstract file.

**Full-text assessment, batch 1** (11 records with full text in hand). AI-assisted, using `prompts/full-text-screening.txt`. One logistics change: the full texts were read from local extracted files rather than the archive, because most are not yet archived. The decision rule was unchanged.
- **Result:** 8 included, 3 excluded.
- **One AI decision was changed on a second read.** The PDF of Namba et al. 2007 (*Acta Med Okayama*, Japan, PMID 18183081) did not extract with the first tool (an embedded Japanese font), so the first read rested on the abstract and included it. The full text, extracted with a second tool, shows that sexual activity appears only as post-operative permission in the Methods; the Results report no sexual outcome. It is excluded under §3(d), using the §6 results-section rule. This is recorded as an AI second read, for the author's ruling, not as human verification.
- **Flagged for the author's ruling:** OA:W3106811189, a nonsystematic review whose Table 5 summarises 22 of the authors' own patients without methods. Excluded under criterion (a).

Record-level full-text decisions are published with the screening decisions after the human checks.

### 29 November 2026 (UTC): full-text assessment, batch 2 (152 full texts from the author's archive)
**Source.** 183 PDFs from the author's EM-001 Sources folder. 152 matched records needing full text: 125 of the 190 v1.1 included studies and 27 of the new records. One scanned PDF (Hage 2001, *Plast Reconstr Surg*) was read by OCR.

**Method.** Twenty parallel batches, AI-assisted, using the fixed full-text prompt (with the same logistics change as batch 1). Re-coding was blind to the v1.1 figures: batches received citation details only. Every decision file was checked against its batch's record list, and none was mismatched.

**Results.**
- **v1.1 included studies, 125 assessed:** 119 confirmed and 6 excluded on full text.
  - Djordjevic 2016: sexual outcomes are after reversal surgery, not after gender-affirming care.
  - Kennis 2022: outcomes are not linked to hormones or genital surgery.
  - Terrier 2014: mixed cohort, not disaggregated.
  - Stelmar 2024: no sexual result reported despite the title.
  - Santanelli 2000: only protective and tactile sensation measured.
  - Ratanalert 2026 (Thailand): only depth and urinary outcomes measured.
- **New records, 27 assessed:** 13 included, 13 excluded, 1 unclear. The unclear record is a conference abstract whose text could not be located.

**AI second reads** (recorded as AI, for the author's check; not human verification):
- **Kim 2003** (PMID 12832887, Korea): the batch gave n=22, the number who had intercourse. Intercourse status is reported for all 28 trans patients, so n=28, as in v1.1.
- **Two ENIGI conference abstracts:** included by the batch, then excluded under §3. Their data are reported in full in Defreyne 2020, which is already included.

**Korea, after full text:**
- Kim 2003: n=28.
- Kim 2008 (PMID 18164673): n=40.
- Kim 2011 (PMID 22150145): n=2.
- Kim KH 2026 (PMID 41760062): n=12.

Total 82, pending the author check of every Korean field (§6).

**Still without full text:** 65 of the v1.1 included studies, and 35 new records plus 4 from other sources. These stay on the hunting list.

### 30 November 2026 (UTC): full-text assessment, batch 3 (41 full texts already in the author's archive)
**Source.** A DOI match of the hunting list against the author's whole document archive (2,848 documents) found 41 of the 100 missing full texts already filed there for other reviews. They were read through the archive's retrieval tools; every text was complete (not truncated).

**Method.** Four parallel batches, AI-assisted, using the fixed full-text prompt. Batches received citation details only. Every decision file was checked against its batch's record list, and none was mismatched.

**Results.**
- **v1.1 included studies, 40 assessed:** 39 confirmed. One is held for the author's ruling:
  - Özkan 2018 (PMID 29519186): the batch excluded it as a mixed cohort (9 trans women, 34 MRKH) with pooled FSFI. v1.1 included it on the reasoning that intercourse outcomes were attributable to the trans patients (8/9). It stays included until ruled.
- **New records, 1 assessed:** Smith 2022 (*Sexual Medicine*, revision peritoneal vaginoplasty), included, n=10.

**Flagged for the author's ruling (borderline inclusion):**
- Yang 2024 (PMID 39055628): the only sexual result is satisfaction with reduced erections (cyproterone vs spironolactone).
- van Heesewijk 2026 (PMID 42217199): the only sexual result is open-ended perceived change in sex drive (2 participants).

**Possible overlapping cohorts, for the author's ruling:**
- Lawrence 2005 and Lawrence 2006: the same mailed survey (232 trans women, one Portland surgeon).
- Wierckx 2011 (PMID 21602316, 45 trans men) and Wierckx 2011 (PMID 21699661, 49 trans men): Ghent, same period.
- ENIGI: Gieles 2023, Kerckhof 2019 and Wierckx 2014 (PMID 24828032) against Defreyne 2020 (already proposed).
- Ghent: Weyers 2009 (50 trans women after surgery) and Wierckx 2014 (PMID 24165564, 352 trans women and men on hormones).
- Amsterdam vaginoplasty: Buncamper 2015 (49) and Buncamper 2017 (58).

**Running totals:** 165 of the 190 v1.1 included studies assessed on full text (158 confirmed, 6 excluded, 1 held for ruling); 39 new records assessed (22 included). Still without full text: 25 v1.1 included studies and 34 new records.

**Korea:** no Korean study among these 41. The figures are unchanged: 4 studies, 82 participants, pending the author check (§6).
