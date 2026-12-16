# Open issues for Enrico

Running log of problematic points found during screening: decisions that need
a human, borderline judgement calls taken by agents, inconsistencies in papers
or in the inventory, and tool problems. Agents append new items here (rules in
`../AGENTS.md`); Enrico resolves them. Canonical decisions stay in
`records/*/record.yml` and `ledger/screening.csv`; this file only points to them.

Format: one bullet per item under **Open**, starting with date, record id or
DOI, the problem, and the action needed. When resolved, move the item to
**Resolved** with the date and outcome (or delete it if trivial). Never put
PDF text, local paths or private workbook fields here beyond what the records
already hold.

## Open

### 2026-12-16 batch 33 (last shortlist item + diagnostic hits of 2026-11-25)

- 2026-12-16 the regenerated shortlist (`reports/candidati-keyword-2026-12-16.csv`) held a single candidate (`10.3390/s25154813`); the batch was completed with the five diagnostic hits listed on 2026-11-25. With them, **no listed signal remains**: 139 unprocessed 2025+ articles stay unscreened (no link, no preregistration; not rejected). Decide how to continue: stop the online search, or screen low-signal papers (for example those mentioning data in supplements) in ordinary batches.
- 2026-12-16 `doi-10-1007-s00426-024-02064-2` (numerosity in natural scenes via computer vision, Hou, Zorzi, Testolin): `ready` with open_data/open_code, declared "freely available online on GitHub" with a hyperlink to CCNL-UniPD/natural_scenes_pipeline. The paper presents the pipeline as a tool for future research: add reusable_tool if you consider it one. Inventory closed, no OA badge. Resource check pending.
- 2026-12-16 `doi-10-1007-s11357-026-02325-5` (GeroScience, rsEEG in Lewy body and Alzheimer's): Cauzzo, Fiorenzato and Antonini (inventory DPG) printed only at Neuroscience/PNC; only Biundo at DPG. Rejected (data on request); online 2026 without volume.
- 2026-12-16 `00-shortlist.R` fails with an invalid-regex error under `LC_ALL=C.UTF-8` (Git Bash); it runs with `en_US.UTF-8`, as in `render.bat`. Europe PMC search again returned HTTP 500/503 (cached XML used).
- 2026-12-16 batch 33: one keep, five rejects (Sensors and GeroScience data on request, Psychometrika rejoinder and SSM Mental Health reply letter without resources, Molecules data only promised). `data/` rebuilt and validated (one new card); `docs/` not rendered and stale. Visual check deferred.

### 2026-11-25 batch 32 (improved shortlist 2026-11-25, priorities 0-3)

- 2026-11-25 `doi-10-1016-j-nicl-2026-104078` (ECT and hippocampus, NeuroImage Clinical): scope reject; Biondi (inventory DPG) printed only at Padova Neuroscience Center. Data on request anyway, so no override needed.
- 2026-11-25 `doi-10-1186-s12955-026-02515-x` (UIQ questionnaire, Bottesi group): rejected; data on request and the questionnaire is not declared available (example items only; Supplementary Material 1 is footnoted as an English translation, not opened). Override to open_materials/reusable_tool only if the supplement holds the full Italian instrument (compare `doi-10-1007-s12311-025-01878-z`).
- 2026-11-25 batch 32: all seven rejected. Most `ref:` links of the improved shortlist were other papers' deposits or cited software, as expected. One candidate is left in the shortlist (`10.3390/s25154813`, Sensors, priority 3); after it the queue is empty again and about 145 unprocessed articles remain without signal (unscreened, not rejected). `data/` unchanged by this batch; `docs/` not rendered and stale. Visual check deferred.

### 2026-11-25 batch 31 (shortlist empty; diagnostic selection)

- 2026-11-25 shortlist was empty (all 159 unprocessed 2025+ articles scored `C-no-signal`), although a broader scan showed missed signals: links cited only in the reference list and DOIs split across PDF lines. Batch 31 was selected from that diagnostic. On Enrico's request `00-shortlist.R` now also matches repository DOIs in the reference list (prefixed `ref:`), in a space-free copy of the text, and registry identifiers (NCT, PROSPERO/CRD42, ISRCTN, DRKS, ACTRN, AsPredicted) as a preregistration signal; it falls back to cached XMLs when the Europe PMC search fails (HTTP 500 on 2026-11-25). Regenerated shortlist 2026-11-25: 8 candidates (1 at priority 0, 3 at 1, 4 at 3), mostly weak (`ref:` links may cite other studies' deposits). The other ~145 unprocessed articles remain unscreened, not rejected.
- 2026-11-25 remaining diagnostic hits worth a read (unprocessed, not rejected): `10.1007/s00426-024-02064-2`, `10.1017/psy.2024.24`, `10.1016/j.ssmmh.2026.100589` (open-availability wording), `10.1186/s40359-025-03446-w`, `10.3390/s25154813`, `10.1016/j.nicl.2026.104078` (registration terms), `10.1007/s11357-026-02325-5`, `10.3390/molecules31030402` (repository named but data private or promised: likely rejects); about 48 more only mention data in supplements.
- 2026-11-25 `doi-10-1371-journal-pone-0319875` (Dialogue VR avatar trial protocol, Cardi DPG) and `doi-10-1136-bmjopen-2026-119492` (DISCARD antidepressant tapering protocol, Cristea and Novara DPG): borderline `ready` as open_protocol only (article itself), as for `doi-10-1186-s12877-026-07603-7`, but both were published after recruitment started. Preregistration: NCT06345040 registered 17 days after the first enrolment (set `false`); NCT07393919 printed without date (left null, identifier-only family). Confirm that mid-recruitment protocols fit the showcase.
- 2026-11-25 `doi-10-1007-s10071-025-02031-3` (ManyFishes big team science network, Agrillo): rejected as OA only (no datasets, coordination infrastructure only). Override if you want to showcase the collaboration itself.
- 2026-11-25 `doi-10-1016-j-jenvp-2026-103015`: the final PDF still prints "Ethics Committee of the University of ***" (anonymisation left in); summary unaffected.
- 2026-11-25 batch 31: `doi-10-1098-rspb-2026-1209` (dogs and Bouba-Kiki, Loconsole) and `doi-10-1016-j-jenvp-2026-103015` (pointing kinematics, Meneghetti group) `ready`; Frontiers and Sleep papers rejected (data promised or on request). Read from the local full-text cache (Europe PMC XML, OA PDF). `data/` rebuilt and validated (four new cards); `docs/` not rendered and stale. Visual check deferred.

### 2026-11-24 batch 30 (last items of shortlist 2026-11-13)

- 2026-11-24 `doi-10-1007-s12311-025-01878-z` (Italian CCAS-S standardization, Devita, Panzeri, Ghisi, Mapelli): borderline `ready` as open_materials, final Italian versions A and B of the scale stated to be in the supplementary materials (cut-offs too; not opened). Could be reusable_tool instead: decide with the Di Rosa precedents (`doi-10-1017-s1355617726102148`, `doi-10-1007-s10072-026-09385-7`).
- 2026-11-24 `doi-10-1080-00220973-2025-2530006` (working memory and writing, J Exp Educ, Carretti): `needs-review`; T&F not covered by the subscription, no IRIS file (Padova or Turin); Padova authors printed as generic University of Padua on the abstract page. Supply the PDF.
- 2026-11-24 batch 30: Lancet Psychiatry Comment `doi-10-1016-s2215-0366-25-00030-6` read from the UvA-DARE author copy and Correspondence `doi-10-1016-s2215-0366-25-00168-3` on thelancet.com, both rejected (no own resources); three Transportation Research Procedia conference papers rejected (no statements). The shortlist of 2026-11-13 is now exhausted: regenerate it with `Rscript scripts/00-shortlist.R` for the next batch. `data/` rebuilt and validated (one new card); `docs/` not rendered and stale. Visual check deferred.

### 2026-11-24 batch 29 (shortlist priority 5, 2025)

- 2026-11-24 `doi-10-1080-10503307-2025-2455470` (countertransference awareness measures, Spoto DPG): borderline `ready` as open_materials only; the 24 items of both new scales are stated to be in Appendix A of the online supplement (not opened), without a data statement. Decide with the supplement precedents (`doi-10-1037-rep0000645`, `doi-10-1016-j-chbr-2026-101183`). Rocco printed at DPSS (inventory DPG). Official citation 2026, 36(1).
- 2026-11-24 `doi-10-3390-sym17071030` (lateralization and boldness in eight fish species, Agrillo): borderline `ready` as open_data, "data are available in the Supplemental Material" (MDPI supplement link, not opened). Decide with `doi-10-1016-j-applanim-2025-106788` and `doi-10-1126-science-adq7188`.
- 2026-11-24 batch 29: four rejects (Psychology of Music without statement, RRQ and Sustainability data on request, SSM Mental Health case study). `data/` rebuilt and validated (two new cards); `docs/` not rendered and stale. Visual check deferred.

### 2026-11-24 batch 28 (shortlist priority 5, 2025; partial)

- 2026-11-24 `doi-10-1098-rstb-2023-0495` (APACS ten-year analysis, Phil Trans B): scope reject; Arcara and Lago printed only at IRCCS San Camillo and generic University of Padua (`dpg.verified: no`). Analysis code declared in the figshare supplement: override to keep with open_code if the affiliation is accepted.
- 2026-11-24 `doi-10-1037-bul0000465` (Metapsy psychotherapy meta-analytic domain, Cristea and Matbouriahi DPG): `ready` with preregistration (OSF ha745, cited as Harrer 2023, no date printed; analyses added at peer review not registered: confirm timing), open_data (Zenodo) and open_code (GitHub). The paper presents the Metapsy open databases and open-source R packages: not counted as reusable_tool for consistency with the earlier Metapsy records; add it if you consider the infrastructure this paper's tool.
- 2026-11-24 `doi-10-1037-per0000703` (personality functioning and psychopathology, Bottesi, Iannattone): `ready` with open_data/open_code (OSF QBNC5); stated not preregistered. The local screen scored it 1 because the two-column layout scrambled the OSF statement.
- 2026-11-24 `doi-10-1080-1047840x-2025-2482358` (Moè commentary, Psychological Inquiry): `needs-review`; T&F not covered by the university subscription, IRIS file restricted. Supply the PDF (probably a reject: short commentary).
- 2026-11-24 batch 28: Chrome disconnected mid-batch and was reopened by Enrico; two APA PDFs saved from PsycNet and finalized with 01/02; PNPBP rejected (third-party HCP data). `data/` rebuilt and validated (two new cards); `docs/` not rendered and stale. Visual check deferred.

### 2026-11-24 batch 27 (shortlist priority 5, 2025)

- 2026-11-24 `doi-10-1038-s41598-025-89257-w` (Sci Rep, replicability bias in brain-wide association studies, Burns, Fracasso, Rousselet): scope reject; the inventory row carries the bioRxiv DOI 10.1101/2023.09.21.558661 (a `duplicate` ledger event links it) and Fracasso is printed only at Glasgow. The paper declares R/MATLAB code on GitHub, so override to keep with open_code if publication-time DPG affiliation is accepted.
- 2026-11-24 batch 27: `doi-10-1016-j-paid-2025-113274` and `doi-10-1016-j-paid-2025-113410` (Toffalini) rejected because the authors state they lack permission to share data. `data/` rebuilt and validated, unchanged; `docs/` not rendered and stale. Visual check deferred.

### 2026-11-24 batch 26 (shortlist priority 5, 2025)

- 2026-11-24 `doi-10-1080-09658211-2025-2599401` (mouse dynamics and lies about holidays, Monaro, Melis): borderline `ready` with open_data; Results declare the dataset "publicly available" on Zenodo (DOI printed, cited twice), but the closing Data availability statement says materials, data and code are available upon request. Confirm during the resource check or reject. Official citation 2026, 34(9), although the inventory says 2025.
- 2026-11-24 `doi-10-23736-s0026-4806-25-09709-5` (GLP-1 agonists systematic review, Minerva Medica, Devita DPG): `needs-review`; full text and supplement require purchase, IRIS has no file. Supply the PDF.
- 2026-11-24 `doi-10-1016-j-nbd-2025-106807` (EEG rhythms and sex in dementia): scope reject; Biundo and Antonini printed only at Neuroscience (inventory lists them as DPG). Data on request anyway.
- 2026-11-24 batch 26: Taylor & Francis Memory was readable as HTML on the university network; Wiley, Nature, ScienceDirect (no captcha) too. `data/` rebuilt and validated (one new card); `docs/` not rendered and stale. Visual check deferred.

### 2026-11-24 batch 25 (shortlist priority 5, 2025)

- 2026-11-24 `doi-10-1016-j-lindif-2025-102726` (test anxiety and INVALSI performance, Feraco and Toffalini DPG): rejected; data are third-party INVALSI data accessible only with INVALSI permission, no code or materials shared. Overturn only if you consider the INVALSI service open data.
- 2026-11-24 batch 25 inventory inconsistencies: Pigozzo, Coin, Sergi (`doi-10-1016-j-jamda-2025-105764`) printed only at DIMED; Fiorenzato, Musso, Misenti, Cauzzo and others (`doi-10-1016-j-jns-2025-123617`) not printed at DPG (only Biundo is). Records use printed affiliations.
- 2026-11-24 batch 25: six papers read as publisher HTML in Enrico's browser (ScienceDirect opened without a human check, MDPI), all rejected (no new cards). `data/` rebuilt and validated; `docs/` not rendered and stale. Visual check deferred.

### 2026-11-20 batch 24 (shortlist priority 5, 2025)

- 2026-11-20 `doi-10-1177-02698811251375895` (cannabinoids in dementia, systematic review, Devita DPG): `needs-review`; PROSPERO CRD42025635299 printed without URL or date, data on request. Decide together with the other identifier-only registrations (`doi-10-1121-10-0046098`, `doi-10-1186-s12877-025-06472-w`, `doi-10-1016-j-ridd-2025-105182`). Official citation 2026, 40(3).
- 2026-11-20 `doi-10-1016-j-jenvp-2025-102840` (Italian Preferences for Nature Questionnaire): `ready` with open_data/open_code (OSF view-only link, "available at") and open_materials for the Italian items printed in Table 2 (article resource, appendix-items convention). Resource check pending.
- 2026-11-20 `doi-10-1177-13591053251341797` (COVID life stories, J Health Psychol 2026): rejected; Cipolletta printed only as generic Università di Padova, DPG not confirmed.
- 2026-11-20 batch 24 inventory inconsistencies: Giovannini, Tenconi, Meneguzzo, Collantoni (`doi-10-1016-j-jpsychires-2025-01-043`) printed at Neuroscience; Papa, Simioni, Sergi, Coin (`doi-10-1177-02698811251375895`) at Medicine. Records use printed affiliations.
- 2026-11-20 batch 24: `data/` rebuilt and validated (one new card); `docs/` not rendered and stale. Visual check deferred.

### 2026-11-20 batch 23 (shortlist priority 5, 2025)

- 2026-11-20 `doi-10-1016-j-jbct-2025-100525` (S.A.N.A. study protocol, Meregalli, Tosi, Cardi): `needs-review`; Padova does not subscribe to this ScienceDirect journal, IRIS has no file, the FreiDok copy is embargoed. Supply the PDF; as a protocol article it may qualify for open_protocol (precedents `doi-10-1186-s13690-026-01903-5`, `doi-10-1186-s12877-026-07603-7`).
- 2026-11-20 `doi-10-1037-edu0001008` (math anxiety meta-analysis, Pelegrina, Toffalini, Martín-Puga): `ready` with open_data, open_code, open_materials (OSF fr7h2, "publicly available"); preregistration recorded as false (stated not preregistered). Official citation 2026, 118(5). Resource check pending.
- 2026-11-20 `doi-10-1080-17482798-2025-2463675` (problematic media use measure): scope reject; Bassi, Mancinelli, Salcuni printed at DPSS (inventory lists them as DPG). Data and code on request anyway.
- 2026-11-20 batch 23: APA PDF saved from PsycNet via the connected browser; a duplicate copy `10.1037_edu0001008.pdf` remains in Enrico's Downloads folder, locked by another process when deletion was attempted. Delete it manually. `data/` rebuilt and validated (one new card); `docs/` not rendered and stale. Visual check deferred.

### 2026-11-20 batch 22 (shortlist priority 5, 2025)

- 2026-11-20 `doi-10-1001-jamapsychiatry-2024-2854` (suicide psychotherapy meta-analysis) and `doi-10-1001-jamapsychiatry-2025-0482` (CBT unified meta-analyses), both Cuijpers/Metapsy team with Cristea at DPG: `ready` with open_data only, from the JAMA Data Sharing Statements (Supplement 2, "anyone"/"completely open") pointing to Metapsy databases. The 0482 statement used future wording ("will be made available ... with publication"). No preregistration stated; metapsyTools not counted as a tool of these papers. Inventory green, no OA badge. Resource check pending.
- 2026-11-20 batch 22: JAMA supplements read as signed CDN PDFs downloaded to a temporary folder and deleted. `data/` rebuilt and validated (two new cards); `docs/` not rendered and stale. Visual check deferred.

### 2026-11-20 batch 21 (shortlist priority 5, 2025)

- 2026-11-20 `doi-10-1016-j-ijpsycho-2025-112524` (NCANDA sleep and substance use): scope reject; Menghini (inventory DPG) printed only at University of Trento. Override only with publication-time DPG evidence (no own open resource anyway).
- 2026-11-20 `doi-10-1016-j-inpsyc-2025-100155` (Pro.V.A. depression follow-up, Devita): rejected as OA only; in press without volume, recorded as 2025; recheck the year when assigned. Inventory DPG names Pigozzo, Coin, Sergi printed at DIMED/Geriatric Unit.
- 2026-11-20 batch 21 inventory inconsistencies: Scrimin (`doi-10-1016-j-ijer-2025-102603`) printed at DPSS; Bettelli (`doi-10-1016-j-ijhcs-2025-103553`) printed only at the HIT Centre. Records use printed affiliations.
- 2026-11-20 batch 21: six ScienceDirect articles read as HTML without a human check, all rejected (no new cards). `data/` rebuilt and validated; `docs/` not rendered and stale. Visual check deferred.

### 2026-11-20 batch 20 (shortlist priority 5, 2025)

- 2026-11-20 `doi-10-1016-j-heliyon-2025-e44279` (foveal masking, Oletto, Contemori, Cessa, Battaglini, Bertamini): `ready` with preregistration (Experiments 2a-2b, OSF registration DOI K9NPC, no date printed; data collected from October 2022) and open_data ("all datasets have been deposited at" OSF z5qh3, same "deposited at" convention as `doi-10-3389-fpsyg-2026-1813559`). Confirm timing and wording during the resource check. Official citation 2026, 12(1).
- 2026-11-20 `doi-10-1421-117926` (forensic neuropsychology review, GIP 2025): rejected for no practices; Preschern, Sartori, Scarpazza printed only as Università di Padova (correspondence at SCUP), so DPG affiliation not confirmed (`dpg.verified: no`). Irrelevant to the reject.
- 2026-11-20 `doi-10-1421-116148` (Cornoldi and Toffalini target article): only Cornoldi printed at DPG via the correspondence address; Toffalini printed generically. Rejected (theoretical).
- 2026-11-20 `doi-10-1016-j-gerinurse-2025-103440`: inventory DPG names Coin and Sergi printed at DIMED; only Mapelli and Devita at DPG. Rejected as OA only.
- 2026-11-20 batch 20: four GIP PDFs downloaded from Rivisteweb (university network), two ScienceDirect articles read in the browser without a human check. `data/` rebuilt and validated (one new card); `docs/` not rendered and stale. Visual check deferred.

### 2026-11-20 batch 19 (shortlist priority 5, 2025)

- 2026-11-20 `doi-10-1080-02699931-2025-2568555` (emotional prospective memory in TBI, Mioni): rejected; the supplement describes the tasks with their emotional photos (third-party OASIS set) and Virtual Week screenshots, not declared as shared materials. Overturn as open_materials if you follow the `doi-10-1016-j-chbr-2026-101183` precedent rather than `doi-10-3390-ani15131936`. Official citation 2026, 40(6), although the inventory says 2025.
- 2026-11-20 `doi-10-1007-s00221-025-07152-2` (Exp Brain Res, Fracasso): the inventory row carries the bioRxiv preprint DOI 10.1101/2025.07.14.664707; the journal version was screened (data on request, rejected) and a `duplicate` ledger event links the preprint DOI so the shortlist drops it. Fracasso printed at DPG only as "present address".
- 2026-11-20 `doi-10-1080-03007995-2025-2458530` (CMRO perspective, Cristea): rejected from the Helda accepted manuscript; the final T&F text is not covered by the university subscription.
- 2026-11-20 `doi-10-1016-j-comppsych-2025-152613`: of the five inventory DPG names only Bottesi is printed at DPG (Marino, Sacchi, Vieno, Canale at DPSS). Rejected as OA only.
- 2026-11-20 batch 19: six papers, all rejected (no new cards); ScienceDirect captcha passed by Enrico in two tabs. `data/` rebuilt and validated, unchanged; `docs/` not rendered and stale. Visual check deferred.

### 2026-11-13 batch 18 (shortlist priority 5, 2025)

- 2026-11-13 Taylor & Francis access: `doi-10-1080-10888691-2025-2498730` (RIBES-C scale, Moè) and `doi-10-1080-07420528-2025-2490499` (sleep and time perspective, Cellini/Mioni) are `needs-review`; the university subscription does not cover these T&F journals (as for Work & Stress) and the IRIS files are private. Supply the PDFs; several later shortlist items are T&F too.
- 2026-11-13 `doi-10-1111-bjop-70042` (Venus effect, Bertamini): `ready` with open_data (OSF gaznd) and open_materials for the artwork catalogue on OSF 4pxhc (stimulus source). Official citation 2026, 117(3) although the inventory says 2025.
- 2026-11-13 `doi-10-1016-j-clinph-2025-2110929` (tACS and aperiodic EEG): `ready` with open_data/open_code from "all R scripts, and data, are available at" OSF 6cft4 in Methods (no separate availability statement).
- 2026-11-13 batch 18: `data/` rebuilt and validated (two new cards); `docs/` not rendered and stale. Visual check deferred.

### 2026-11-13 batch 17 (last 2026 shortlist items + first 2025)

- 2026-11-13 `doi-10-1016-s2215-0366-25-00330-x` (antidepressant deprescribing NMA, Lancet Psychiatry, Cristea DPG): `ready` with preregistration (OSF 9bsxz, "prospectively registered") read only from the ScienceDirect preview; Padova does not subscribe. Data/code/materials unknown: check the full text if you can get it.
- 2026-11-13 `doi-10-1016-j-applanim-2025-106788` (zebrafish larvae, Agrillo/Dadda/Bisazza): borderline `ready` as open_data, "datasets are available as supplementary material" (article resource, not opened). Decide together with `doi-10-1126-science-adq7188`.
- 2026-11-13 `doi-10-1080-02678373-2026-2631986` (Work & Stress, workaholism): `needs-review`, T&F full text not covered by the university subscription and IRIS has no file. Supply the PDF (or ask Menghini).
- 2026-11-13 `doi-10-1007-s40299-024-00963-x`: inventory has two rows (handles 11577/3544289 year 2024 and 11577/3596999 year 2026) for the same DOI; official citation 2026, vol. 35. Rejected (data on request).
- 2026-11-13 batch 17: the 2026 part of the shortlist is now exhausted; next batches are 2025 priority 5. `data/` rebuilt and validated (two new cards); `docs/` not rendered and stale. Visual check deferred.

### 2026-11-13 batch 16 (shortlist priority 4)

- 2026-11-13 `doi-10-1016-j-ridd-2025-105182` (time processing and dyscalculia, Mioni and Toffalini DPG): `needs-review`; PROSPERO CRD42024525843 declared without URL, data on request. Decide with the other identifier-only cases (`doi-10-1186-s12877-025-06472-w`, `doi-10-1121-10-0046098`); keep only if the identifier suffices.
- 2026-11-13 `doi-10-1037-rep0000645` (VR prospective-memory RCT in Parkinson): borderline `ready` as open_materials, from "CONSORT checklist and relevant study materials are provided in the Online Supplemental Material" with printed supplement link (not opened). ClinicalTrials.gov NCT06801782 identifier only, timing unknown: preregistration null. Check that the supplement actually holds the training materials.
- 2026-11-13 `doi-10-1126-science-adq7188` (bouba-kiki in chicks): borderline `ready` as open_data, from "all data are available in the main text or supplementary materials" with Data S1-S2 listed (article resource, not opened). Movies on request; Audio S1-S4 stimuli not counted as materials because the authors state no new materials were generated.
- 2026-11-13 `doi-10-1177-09226028261480542` (eye-tracking perimetry): `ready` with open_data and reusable_tool (perimetry software on OSF view-only link); software not also counted as open_code. Confirm during the resource check.
- 2026-11-13 `doi-10-1016-j-puhe-2025-106108`: scope reject; Mancinelli and Salcuni printed only at DPSS (inventory lists them as DPG). Override only with publication-time DPG evidence.
- 2026-11-13 batch 16: APA PDF obtained by saving it from the connected browser after PsycNet institutional access (direct script download 403). `data/` rebuilt and validated (three new cards); `docs/` not rendered and stale. Visual check deferred.

### 2026-11-13 batch 15 (shortlist priority 4)

- 2026-11-13 `doi-10-1111-papt-70106` (nature and body image focus groups, Mancin et al.): borderline `ready` as open_materials only, for the complete focus-group guide printed in Table 2 (article resource); transcripts on request. Decide with the appendix-items precedents (`doi-10-1421-119930`, `doi-10-1007-s12144-026-09136-z`). Minor inconsistency: abstract age range 22-35 vs Table 1 ages 20-35 (summary omits ages). Early View, no volume yet.
- 2026-11-13 `doi-10-14605-pcc3212601` (MBSR protocol, Psicoterapia cognitiva e comportamentale): `needs-review`, Erickson full text requires a subscriber login (university network not enough) and IRIS has no file. Supply the PDF (or ask Moret/Patron) to screen it.
- 2026-11-13 `doi-10-1016-j-psychsport-2026-103079` (overtraining review): rejected as OA only; PROSPERO preregistration stated with no identifier or link, data on request. Override if the registration should count.
- 2026-11-13 `doi-10-1016-j-paid-2026-113979`: `ready` with open_data (OSF vq2hg, "data are available at"); only Moè printed at DPG, Voci and Fuochi at FISPPA. Resource check pending.
- 2026-11-13 batch 15: ScienceDirect captcha passed by Enrico in three tabs (it reappears on each automated navigation). `data/` rebuilt and validated (two new cards); `docs/` not rendered and stale. Visual check deferred.

### 2026-11-11 batch 14 (shortlist priority 4)

- 2026-11-11 `doi-10-1007-s10072-026-09385-7` (language-executive norms, Neurol Sci 2026, Di Rosa DPG): borderline `ready` as reusable_tool only, for the scoring spreadsheet stated to be in Supplementary Material 2 (supplement not opened). Same team and same question as the SCWT-SF precedent `doi-10-1017-s1355617726102148`: decide both together.
- 2026-11-11 `doi-10-1016-j-neubiorev-2026-106821` (hypersexuality review): `ready` with data/materials (OSF e9tqf, "available in the OSF repository" wording). PROSPERO CRD42023446088 without URL: preregistration left null, pending the identifier-only decision.
- 2026-11-11 `doi-10-1016-j-neuropsychologia-2025-109343` (schizophrenia MMN): scope reject; Arcara and Zago printed only at San Camillo (inventory lists Arcara at DPG). Group-level grand averages declared on OSF 3y2kw. Override only with publication-time DPG evidence.
- 2026-11-11 `doi-10-1097-j-pain-0000000000003962`: DOI and LWW links redirect to the Ovid journal home; the letter was found through the Ovid journal search. Rejected (letter, no practices).
- 2026-11-11 batch 14: `data/` rebuilt and validated (three new cards); `docs/` not rendered and stale. Visual check deferred.

### 2026-11-11 batch 13 (shortlist priority 4)

- 2026-11-11 `doi-10-1016-j-neunet-2025-108029` (Neural Networks, Testolin and Zorzi DPG): rejected; no availability statement or repository, only reuse of third-party public fMRI datasets. Override if the code is published elsewhere by the authors.
- 2026-11-11 `doi-10-1177-13524585261442777` (MSJ narrative review): rejected; inventory closed but Sage shows the article as free access, so OA classification may be stale (irrelevant to the reject).
- 2026-11-11 `doi-10-1002-mds-70392`: inventory DPG names (Fiorenzato, Cauzzo, Musso, others) not printed at DPG; only Biundo is. Early View, no volume yet.
- 2026-11-11 batch 13: six papers read as publisher HTML in Enrico's browser (Wiley, Sage, ScienceDirect without human check), all rejected (data on request or no resources). `data/` rebuilt and validated, unchanged; `docs/` not rendered and stale. Visual check deferred.

### 2026-11-10 access recovery (university network + connected browser)

- 2026-11-10 `doi-10-1177-09388982261452122` (Feraco et al., LDRP 2026, SEB skills and SLD): `ready` with preregistration, data, code and materials (OSF BJ4E5, registration 8CWJ6). No registration date printed and data come from an existing MUR school project: confirm prospective timing.
- 2026-11-10 `doi-10-1016-j-jad-2026-122148` (Dell'Acqua et al., EMA suicide risk): `ready` with preregistration, data and code (OSF t3uvw); no registration date printed, confirm timing. OA badge assigned from the publisher page (Open access, Creative Commons) and Unpaywall hybrid, although the inventory says closed.
- 2026-11-10 `doi-10-1017-s1355617726102148` (Stroop short-form norms, Di Rosa DPG): borderline `ready` as reusable_tool only, for the scoring spreadsheet stated to be in Supplementary Material 1 (article resource; supplement not opened). Record form, stimuli and data on request. Reject if updated norms plus a supplement spreadsheet should not qualify.
- 2026-11-10 `doi-10-1421-119930` (Fietta et al., GIP 2026, resilience in prison): `ready` with open_materials only, for the complete Italian RMS-25 printed in Table 2 (same appendix-items convention as EAI-3, `doi-10-1007-s12144-026-09136-z`). Confirm or reject together with that precedent.
- 2026-11-10 `doi-10-1421-120866` (Ruffo, Aleotti, Priftis, SNARC): `ready` with open_materials; the OSF view-only link is line-wrapped in the PDF and was reconstructed. Confirm the token during the resource check. Only Priftis printed at DPG (correspondence address); co-authors generic Università di Padova.
- 2026-11-10 `doi-10-1177-00222194261417592` (Pellegrino et al., JLD 2026): `ready` with data/code (OSF 69q84). Sage HTML exposes only the corresponding author's affiliation, so only Pellegrino is listed as DPG; add Feraco, Meneghetti, Carretti if the PDF prints them at DPG.
- 2026-11-10 `doi-10-1111-lcrp-70074` (Preti et al., Melis and Sartori DPG): `ready` with open_data (Zenodo DOI). Inventory closed vs Unpaywall bronze; Wiley showed only institutional access, so no OA badge. Online first, no volume yet.
- 2026-11-10 `doi-10-1016-j-jad-2026-122176` (Filippi, Mancinelli): scope reject, both printed only at DPSS (inventory lists them at DPG). Override only with publication-time DPG evidence.
- 2026-11-10 session: Sage, Wiley, Cambridge, JAMA read as HTML in the connected browser; Rivisteweb PDFs downloaded by script from the university network (GARR); ScienceDirect required a human check, which Enrico passed in the browser. `data/` rebuilt and validated; `docs/` not rendered and stale. Visual check deferred.

### 2026-11-07 batch 12 (shortlist priority 4)

- 2026-11-07 `doi-10-1016-j-lindif-2026-102988` (Pellegrino et al., SEB skills and engagement): `ready` with open_data/open_code (OSF hrws7, "available on OSF"). T1/T3 data reused from two earlier papers by the team; resource check pending.
- 2026-11-07 batch 12: the remaining shortlist is all priority 4-5 (no open full text); with the browser connected and the university network available (2026-11-10) these can now be read. `data/` rebuilt and validated; `docs/` not rendered and stale.

### 2026-11-07 batch 11 (shortlist priority 4)

- 2026-11-07 `doi-10-1016-j-jad-2026-121539` (LPP meta-analysis, Dell'Acqua et al.): `ready` with data/code/materials (OSF y946c, "provided in" wording). Stated "entirely preregistered" in PROSPERO CRD420251023748 but no registry URL: preregistration left null, pending your decision on identifier-only registrations (same question as `doi-10-1121-10-0046098` and `doi-10-1186-s12877-025-06472-w`).
- 2026-11-07 `doi-10-1016-j-jad-2025-120474`: IRIS publisher PDF is image-only; read via local OCR (tesseract), superscripts partly illegible, so the DPG author list (Cainelli, Guglielmi, Devita, Patron) is approximate. Rejected as OA only.
- 2026-11-07 batch 11: connected Chrome extension not available; scripted ScienceDirect PDF download refused by the permission classifier (bot protection), so Elsevier articles without an IRIS file stay unresolved. `data/` rebuilt and validated; `docs/` not rendered and stale. Visual check deferred.

### 2026-11-07 batch 10 (shortlist priority 4)

- 2026-11-07 `doi-10-1080-1750984x-2026-2717406` (concussion meta-analysis, Masina DPG): `ready` with open_code only; Methods point to an OSF link "containing all relevant scripts" without explicit "publicly available" wording. Confirm during the resource check (compare `doi-10-1002-pmh-70056`, left null). Online first, no volume/issue; recheck when assigned.
- 2026-11-07 `doi-10-1016-j-ijlp-2025-102164`: rejected as OA only; the numbered forensic assessment steps were not counted as a reusable tool/protocol. Enrico may overturn.
- 2026-11-07 `inbox/10.1121_10.0046098.pdf` (already `needs-review`, batch 5) was left out of `decisions.csv` so the finalizer did not delete it; still retained pending Enrico's decision.
- 2026-11-07 batch 10: connected Chrome extension not available; `data/` rebuilt and validated; `docs/` not rendered and stale. Visual check deferred.

### 2026-11-06 batch 9 (shortlist priority 4)

- 2026-11-06 `doi-10-1177-21676968251390953` (ASA-27, Emerging Adulthood 2026): `needs-review`; raw data and R scripts stated to be in the Supplemental Materials of a closed article, without explicit public wording. Decide whether this qualifies (then keep with open_data/open_code and write summary) or reject. The screener requested the supplement once (403, contents not read); no further attempt.
- 2026-11-06 `doi-10-3390-forensicsci6020047`: `ready`; open_materials rests on the full item pool printed in Appendix Table A1, without a separate availability statement (EAI-3 precedent). Confirm. Bobbio printed at FISPPA; Polver DPG missing from inventory. Minor internal inconsistency in Study 1 sample size (349 vs 355).
- 2026-11-06 `doi-10-1177-08902070261467477` (Living SEB): `ready`; preregistration is a GitHub Pages document, not a time-stamped registry; confirm prospective timing. Protocol left unknown to avoid double counting; app URL recorded only in evidence (no tool resource field). Inventory closed vs Unpaywall green: no OA badge.
- 2026-11-06 `doi-10-1080-10409289-2026-2755008` (ENKS): scope reject; no author printed at DPG (inventory Sella, Porru, Lucangeli at Loughborough/DPSS). Open data/code/materials declared on OSF. Override only with publication-time DPG evidence.
- 2026-11-06 `doi-10-1080-0163853x-2026-2692885`: `ready`; volume/issue/pages from Crossref (read PDF is online first). Materials left unknown (landmark qualities in appendix, no shared descriptions declared).
- 2026-11-06 `doi-10-1016-j-exger-2026-113123`: rejected; of eight inventory DPG names only Devita is printed at DPG.
- 2026-11-06 batch 9: `data/` rebuilt and validated; `docs/` not rendered and stale. Visual check deferred.

### 2026-11-06 batch 8 (shortlist priority 4: 2026 without open full text)

- 2026-11-06 `doi-10-1016-j-chbr-2026-101183`: `ready`, open_materials based solely on stimulus lists and placement grids in the article's own Supplementary Materials (article DOI link), following the `doi-10-1016-j-jenvp-2025-102734` precedent. Confirm the interpretation and check the supplement; data on request.
- 2026-11-06 `doi-10-1016-j-cognition-2026-106633`: `ready`; OSF view-only link is line-wrapped in the PDF and was reconstructed. Confirm the exact token during the resource check.
- 2026-11-06 `doi-10-1016-j-cortex-2026-02-002`: `ready`; two OSF links printed (plain project link and view-only data link), both recorded. Resource check pending.
- 2026-11-06 `doi-10-1016-j-biopsycho-2026-109216`: rejected; the public mobile approach-avoidance task app (University of Padova site) is from Collantoni et al. 2023 and was not counted as a reusable tool of this paper. Enrico may overturn.
- 2026-11-06 `doi-10-1016-j-biopsycho-2026-109235`: rejected; Data availability says links to code and data are provided, but none is printed in final PDF, supplement or ScienceDirect HTML. Override if the authors supply the links.
- 2026-11-06 batch 8 inventory inconsistencies: DPG names wrong or incomplete for 109216 (Neurosciences authors), 109235 (Menardi, Vallesi not DPG; Özer missing), 101043 (Navarin at Mathematics), 101183 (Puccio, Franceschini missing), 106633 (Felisatti missing). Records use printed affiliations. Unpaywall labels IRIS final PDFs as submittedVersion for 101043 and 101183.
- 2026-11-06 batch 8: `data/` rebuilt and validated; `docs/` not rendered and stale until the next `render.bat`. Visual check deferred.

### 2026-11-06 summaries pass

- 2026-11-06 `doi-10-1177-10731911261469521`: public summary written from the final abstract plus the earlier record reading of the author manuscript; ResearchGate and Sage returned 403 this session, so the manuscript was not reread. Check the summary against the full text when convenient.
- 2026-11-06 placeholder `SINTESI DIVULGATIVA DA SCRIVERE` left in five `needs-review` records (`doi-10-1111-nyas-70194`, `doi-10-1121-10-0046098`, `doi-10-1186-s12877-025-06472-w`, `doi-10-1192-bjo-2025-10876`, `doi-10-3390-bs15020107`) and two rejects (`doi-10-1177-25152459261445951`, `doi-10-1186-s40337-025-01509-2`). Write the summary only if a record becomes `ready`; placeholders are not shown on the site.
- 2026-11-06 summaries pass: `data/` rebuilt and validated; `docs/` not rendered and stale until the next `render.bat`.

### 2026-11-06 batch 7

- 2026-11-06 `doi-10-3758-s13428-025-02908-8`: `ready`; TEP-Task counted as a reusable tool alongside explicitly public code/data/materials. Confirm tool interpretation if desired; Enrico resource check pending. Official 2026 citation used, with green OA classification retained.
- 2026-11-06 `doi-10-1186-s40337-025-01509-2`: rejected; original TRIANGLE trial registration not treated as preregistration of these exploratory secondary comparisons. Supplementary aggregate results not counted as shared participant data or new materials/protocol. Enrico may overturn this judgement. Official citation is 2026, volume 14:35, despite online/inventory 2025; retain corrected year.
- 2026-11-06 `doi-10-1126-sciadv-adu4098`: scope reject; Arcara printed only at San Camillo and other authors at institutions outside DPG. Override only with publication-time DPG evidence. Data/code links preserved privately, with public-access wording left unknown; no resource checked.
- 2026-11-06 `doi-10-1038-s41598-025-96784-z`: `ready` for data/materials; preregistration left unknown because the statement mentions a first experiment while the article describes one, and provides no specific registration link. Enrico to clarify registration identity and check declared resources.
- 2026-11-06 `doi-10-1177-25152459261445951`: rejected; earlier Music Ensemble practices not attributed to this commentary. Its own additional analysis supplies a bare OSF link without a specific open-resource declaration. Enrico may overturn this judgement. Grassi printed at DPG, Talamini at Innsbruck.
- 2026-11-06 `doi-10-1177-10731911261469521`: `ready` despite closed OA classification. Final publisher declarations support data/code/materials; separate preregistration link read in the author manuscript. No registration date printed; confirm timing and final-version registration wording during Enrico resource review. OnlineFirst 2026, no volume/issue; recheck when assigned.

### 2026-11-06 batch 6

- 2026-11-06 `doi-10-1186-s12877-025-06472-w`: `needs-review`; PROSPERO CRD42023407986 explicitly declared but no actual registry URL supplied. Decide whether the identifier satisfies the supporting-link rule or supply qualifying article evidence. Data only on request; supplementary search/extraction descriptions not treated as a separately declared open protocol/materials resource.
- 2026-11-06 `doi-10-1186-s12916-025-04435-x`: `ready` as an explicitly documented Registered Report. Dated registrations have no registry links; preregistration left unknown. Code and analysis plan declared shared on OSF without explicit public-access wording for the specific linked resources; code/protocol badges left unknown. Enrico to clarify these claims. YODA data require request and approval; retain open_data false.
- 2026-11-06 `doi-10-1136-bmjopen-2025-111686`: `ready`; detailed protocol in the article counted as open_protocol. Confirm this interpretation if desired. Future PROSPERO registration promise not counted as completed preregistration.
- 2026-11-06 `doi-10-1136-bmjoq-2024-003131`: `ready` based on raw-data declaration and actual linked supplement. Relative supplement target resolved without opening it; Enrico to check accessibility and contents.
- 2026-11-06 `doi-10-1109-tnsre-2025-3621769`: data on request and an earlier co-author toolbox do not establish a qualifying shared contribution; review the reusable-tool judgement if desired. The initial cache held a 2024 preprint, so screening was rerun on the institutional accepted manuscript carrying the actual article DOI. Check the final version if convenient.
- 2026-11-06 `doi-10-1016-j-invent-2025-100860`: `ready`; explicit preregistration with OSF link counted although no date/timing is printed. Enrico to confirm timing. Data and materials explicitly open; no code inferred from GitHub.
- 2026-11-06 `doi-10-2196-73896`: `ready`; detailed published protocol counted as open_protocol. Confirm this interpretation if desired. IRRID is not evidence of Registered Report status. Orso and Gamberini printed at DPG; Bassi and Salcuni at DPSS; retain corrected affiliation list.
- 2026-11-06 `doi-10-2196-73896`: Results reports initial data collection from 12 participants, while Data Availability says no datasets were generated or analysed. Clarify the inconsistency if needed; no open-data badge assigned.

### 2026-11-06 batch 5

- 2026-11-06 `doi-10-1121-10-0046098`: `needs-review`; explicit PROSPERO identifier CRD42023449606 but no supporting registration URL. Decide whether the identifier satisfies the link requirement or supply qualifying article evidence. PDF retained pending decision.
- 2026-11-06 `doi-10-1093-geronb-gbaf243`: rejected as OA only; shortlist preregistration match was a negation. Inventory includes authors printed at DIMED; only Mapelli and Devita are printed at DPG. Retain corrected affiliations.
- 2026-11-06 `doi-10-1080-13506285-2026-2711392`: `ready`; full task instructions in the article appendix counted as open materials. Confirm this interpretation if desired. Data/code view-only link preserved; Enrico resource check pending. Online first, no volume/issue; recheck when assigned.
- 2026-11-06 `doi-10-3390-bs15020107`: `needs-review`; Mondini printed at FISPPA, Arcara at San Camillo and generic University of Padua. Confirm Arcara's DPG affiliation at publication. Open data declared; inconsistent present/future test and scoring-software availability leaves materials/tool unknown. Clarify if scope confirmed.
- 2026-11-06 `doi-10-3390-ani15131936`: rejected as OA only; GitHub is an existing third-party Illustrator plugin. Stimulus figures and the experimental description were not counted as shared materials/protocol; Enrico may overturn this judgement. Miletto Petrazzini is printed at Biomedical Sciences; Gjinaj and Dadda at DPG.
- 2026-11-06 `doi-10-1016-j-bpsgos-2025-100626`: official publisher issue is January 2026 despite the 2025 inventory/online date; retain citation year correction. Prospective preregistration declared; Enrico resource check pending.
- 2026-11-06 `doi-10-1192-bjo-2025-10876`: `needs-review`; Box 1 contains a proposed methodological checklist, while preregistration mentions are recommendations. Decide whether this checklist qualifies as a concrete reusable tool/materials resource.

### Decisions needing Enrico (scope: DPG affiliation)

- 2026-11-05 `doi-10-3758-s13428-025-02743-x` (Behav Res Methods 2025):
  Cipolletta and Tomaino printed only as "University of Padua". Open data,
  code, materials and tool declared. If DPG at publication is confirmed:
  keep. Status `needs-review`.
- 2026-11-05 `doi-10-1371-journal-pone-0339975` (PLOS One 2025): all authors
  printed at DPSS, but the inventory lists Mancinelli at DPG since 2024-10-01.
  Minimum dataset public on figshare. Decide scope. Status `needs-review`.
- 2026-11-05 `doi-10-1007-s10902-026-01089-1` (J Happiness Stud 2026):
  Meneghetti printed only as "University of Padua". Study 2 stated
  pre-registered (OSF cvp9w), data and scripts on OSF ge7ms. If DPG
  confirmed: keep. Status `needs-review`.
- 2026-11-05 `doi-10-1186-s40359-026-04991-8` (BMC Psychol 2026, phubbing
  in pregnancy): Cellini, Mioni, Mancinelli, Salcuni printed only as
  "Universita degli Studi di Padova". Data "deposited into the Open Science
  Framework" (osf.io/xfszc), without explicit open wording. Decide scope and
  whether the wording qualifies. Status `needs-review`. Note: the companion
  paper `doi-10-1038-s41598-026-47775-1` (same team, 2026) prints Cellini
  and Mioni at DPG.
- 2026-11-06 `doi-10-33009-fsop-jpss139649` (J Postsecond Stud Success
  2026, Fietta, Gaggi, Navarin, Monaro): all authors printed only as
  "University of Padova". Questionnaire in Zenodo SI 18187015 (p.6 also says
  materials by email); data on request. Decide scope and whether the SI
  qualifies. Status `needs-review`.

### Decisions needing Enrico (wording)

- 2026-11-06 `doi-10-1016-j-jenvp-2026-102920` (Miola, Cellini, Bellini,
  Pazzaglia, J Environ Psychol 2026, all DPG): final version says data "will
  be available" on Zenodo, with dataset DOI 10.5281/zenodo.18280821 printed.
  Keep (open_data) if a printed DOI outweighs the future tense, otherwise
  reject. Status `needs-review`.

### Decisions needing Enrico (scope: preprints)

- 2026-11-06 `doi-10-64898-2026-05-04-722738` (bioRxiv 2026, Duma, Mento et
  al., ADHD brain dynamics): preprint, not peer reviewed, although the
  inventory types it as a journal article; no journal version named. Four DPG
  authors; data and materials declared on OSF fkhe9. Decide whether preprints
  are in scope (keep) or wait for the journal version. Status `needs-review`.

### Out-of-scope rejects worth a glance

- 2026-11-06 `doi-10-1016-j-neuroimage-2026-121695` (Mura et al., NeuroImage
  2026): rejected; data on request; the GitHub BHI toolbox is co-author
  Catrambone's earlier tool (2019). Override if you count it as a reusable
  tool.
- 2026-11-06 `doi-10-1186-s12984-026-01928-5` (Napoli et al., J NeuroEng
  Rehabil 2026): unregistered systematic review rejected; supplementary
  extraction tables not counted as open data.
- 2026-11-06 `doi-10-1038-s41746-026-03230-z` (D'Ascanio et al., npj Digit
  Med 2026, nine DPG authors incl. Enrico): protocol overview, data sharing
  "not applicable", MobGap GitHub is third-party; rejected.

- 2026-11-05 `doi-10-1016-j-schres-2024-12-005` and
  `doi-10-1016-j-neuroimage-2025-121514`: Fracasso printed only at University
  of Glasgow; rejected as no DPG author at publication. NeuroImage also
  declares data and code on OSF. Override only if you consider him DPG at
  publication.

### Agent judgement calls to confirm (records are `ready`)

- `doi-10-1017-s2045796025000095` (Miguel et al. 2025): protocol "registered
  in OSF" (osf.io/c9tbz) without date; not counted as preregistration or
  protocol.
- `doi-10-1002-pmh-70056` (Sica et al. 2026): "code file uploaded on OSF" not
  stated as openly accessible; open_code left null.
- `doi-10-1038-s41598-026-43063-0` (Di Rosa et al. 2026): PROSPERO record
  stated "pre-registered" but no registration date printed; counted as
  preregistration.
- `doi-10-1016-j-leaqua-2026-101991` (Peters et al. 2026, Feraco only DPG):
  Stage 1 in-principle acceptance; counted as both registered_report and
  preregistration (same convention as `doi-10-1371-journal-pone-0351764`).
- `doi-10-1016-j-heliyon-2026-e44660` (Khodami et al. 2026): "data and
  related materials" counted as open_materials although unspecific.
- `doi-10-3390-jintelligence13060069` (Pellegrino et al. 2025): reanalysed
  third-party dataset not counted as open data; only the R script counts.
- `doi-10-3389-fnut-2025-1622087` (Sarlo et al. 2025): food images on request
  only; open_materials false.
- `doi-10-1007-s10433-025-00903-8` (Vicentin et al. 2026): Human Connectome
  Project data restricted by licence; open_data false, only the R code counts.
- `doi-10-3389-fpsyg-2025-1657531` (Contemori et al. 2026): Frontiers
  template "datasets can be found in online repositories" + OSF DOI counted
  as an explicit open-data declaration (same convention for the five
  2026 Frontiers keeps 1670292, 1740985, 1765058, 1769309, 1795190).
- `doi-10-3389-fpsyg-2026-1770212` (Dalla Bona et al. 2026): original study
  "preregistered prior to data analysis" (OSF RXK6V), not explicitly before
  data collection; counted as preregistration. Confirm or set to null.
- `doi-10-3389-fpsyg-2026-1769309` (Freuli et al. 2026, Noventa only DPG):
  simulation paper; "datasets generated" on GitHub counted as open_data;
  code not explicitly declared, open_code left null.
- `doi-10-3389-fpsyg-2026-1813559` (Costa et al. 2026): analysis scripts
  "deposited at" OSF 9d4ca, with data declared available there; counted as
  open_code. Clepsydra stimuli not declared shared.
- `doi-10-1186-s13690-026-01903-5` (White et al. 2026, Moè and Pazzaglia
  DPG): programme protocol article; counted as open_protocol (the article
  itself, documented in `curation.article_resources`) and preregistration
  (dated trial registrations, e.g. Padua CS4 ISRCTN74582097, and OSF/
  AsPredicted analysis pre-registrations). No data yet. Confirm that a
  protocol paper fits the showcase.
- 2026-11-06 `doi-10-1186-s12877-026-07603-7` (Sabatini et al., BMC Geriatr
  2026, Borella only DPG): study protocol article counted as open_protocol;
  ClinicalTrials.gov NCT07113860 (release 03-07-2025, before planned data
  collection; ID printed without URL, card URL built from it) counted as
  preregistration. Data only promised; "Open Science Framework [101]"
  citations point to a 2020 article, no OSF link.
- 2026-11-06 `doi-10-1007-s12144-026-09136-z` (Granziol et al., Curr Psychol
  2026): only practice is the EAI-3 items printed in the article appendix
  (open_materials via `curation.article_resources`, as for
  `doi-10-1016-j-tele-2025-102262`); data on request. Reject if appendix
  items alone should not qualify.
- 2026-11-06 `doi-10-1016-j-chb-2026-109019` (Loconte et al., CHB 2026,
  Monaro DPG): AsPredicted timing not printed, counted as preregistration
  (final version checked 2026-11-10, see Resolved).
- 2026-11-06 `doi-10-3390-brainsci16090899` (Marson and Cona, Brain Sci 2026):
  read as Europe PMC XML (MDPI PDF not scriptable); code and stimulus list in
  the publisher supplement counted as open_code/open_materials; data withheld
  for privacy. Marson printed only at Padova Neuroscience Center.
- 2026-11-06 `doi-10-1080-21548455-2025-2594048` (Toniolo et al., Int J Sci
  Educ B 2026, Grassi DPG): read only in the arXiv original manuscript
  (final T&F version paywalled, green OA); OSF templates/questionnaires
  counted as open_materials. Confirm in the final version if convenient.
- 2026-11-06 `doi-10-1109-access-2026-3687097` (Orlando et al., IEEE Access
  2026): GitHub pipeline counted as open_code and reusable_tool; the paper
  also calls its cobot dataset/model "publicly available" without a specific
  link, so open_data left null.
- 2026-11-06 `doi-10-1007-s00221-025-07220-7` (Craighero et al., Exp Brain Res
  2026): data "can be found on" OSF wcsp9, stated only in the results (no
  data availability section); counted as open_data.
- 2026-11-06 `doi-10-1038-s41586-025-09844-9` (Aczel, Szaszi et al., Nature
  2026, multi100): only DPG author is Enrico Toffalini (1 of 494); read from
  the author manuscript, bibliography from Crossref. Preregistration (no
  dates printed), data, code and materials counted. You may prefer to
  decide yourself whether to showcase it.
- 2026-11-06 `doi-10-1037-xan0000433` (Dalbagno et al., JEP Anim Learn Cogn
  2026, Betti DPG): read only in the UNIGE submitted (pre-review)
  manuscript; OSF data/code/materials statement to confirm in the final
  version. Online first, no volume yet.
- 2026-11-06 `doi-10-1038-s41597-026-06654-0` (Talamini et al., Sci Data
  2026, Music Ensemble): data, code, materials counted; preregistration not
  counted here (it belongs to the companion Registered Report
  `doi-10-1177-25152459251379432`). Typeset PDF still shows "Published: xx".
- 2026-11-06 `doi-10-1111-psyp-70367` (Dell'Acqua et al., Psychophysiology
  2026): data and code "provided in" OSF sybdu without the word "publicly";
  counted as open.

### Inconsistencies inside papers (summaries avoid them)

- `doi-10-1038-s41598-026-43063-0`: abstract says no significant moderator,
  results report setting (home vs lab) as significant; abstract 16 studies /
  1,216 participants vs discussion 17 / 1,398.
- `doi-10-3390-brainsci16090899`: Highlights say stimulation increases delay
  discounting, while title, abstract and results report no reliable effect.
- `doi-10-1007-s12144-026-09136-z`: Discussion says higher extraversion and
  openness, Table 3 shows negative correlations; cut-off 33.5 vs 34.
- `doi-10-1016-j-futures-2025-103720`: scalar-invariance fit in the text
  differs from Table 4.
- `doi-10-1016-j-envint-2026-110277`: survey protocol cited as Swami et al.
  2022a, listed as 2022b in the references.
- `doi-10-1007-s00221-025-07220-7`: "F(1, 18) = 0.06, p = 0.08" (p.10),
  probably a typo.
- `doi-10-1038-s41597-026-06654-0`: abstract 678 matched pairs vs methods
  637 and data records 600.
- `doi-10-1016-j-sleep-2026-108858`: abstract lists low self-directedness
  among predictors, results show it only in an interaction.
- `doi-10-1016-j-heliyon-2026-e44660`: Experiment 3 text says low-stress
  group had higher reaction times, contradicting Table 4.

### Bibliographic follow-ups

- `doi-10-1080-15374416-2026-2660289` (J Clin Child Adolesc Psychol): online
  first, no volume/issue yet; recheck citation year when assigned.
- `doi-10-1017-s1366728926101412` (Biling Lang Cogn 2026): online first, no
  volume/issue yet.
- `doi-10-1111-bjep-70084` (Early View) and
  `doi-10-1038-s41746-026-03230-z` (article in press): no volume yet.
- `doi-10-1038-s41598-026-51912-1` and `doi-10-1111-jcpp-70162` (Toffoli et
  al.): typically developing sample probably shared (same schools and ethics
  protocol); distinct articles, both kept.
- `doi-10-3389-fpsyg-2025-1657531`: printed citation "(2026)" with volume 16
  (the 2025 Frontiers volume); recorded as 2026, vol. 16. Admissible either way.

### Inventory and tool problems

- Inventory "Anno di pubblicazione" can lag the official citation year
  (e.g. both Br J Psychol papers and J Sleep Res listed 2025, officially
  2026). Always use the year printed in the final version.
- Inventory DPG names are unreliable: Dalmaso, Pastore, Ronconi, Leonardi,
  Mancinelli, Bassi, Dalla Rosa, Montefinese, Navarrete, Suitner, Vianello and
  Fracasso appeared as DPG but were printed elsewhere; DPG co-authors missing
  from the inventory were found in several papers. Always use printed
  affiliations.
- `scripts/01-screen.R` suggested reject for most papers later kept from the
  keyword shortlist, and once took an OSF DOI as the article DOI
  (`10.17605/osf.io/825c6` for `10.1017/s2045796025000095`). Check record id
  and DOI in `reports/decisions.csv` before finalizing; consider improving the
  DOI extraction and patterns.
- 148 unprocessed inventory papers had no retrievable open full text (mostly
  Elsevier/closed): tier `D-no-fulltext` in the shortlist, still unscreened.
- Inventory types bioRxiv preprints as "01.01 - Articolo in rivista"
  (e.g. 10.64898/2026.05.04.722738); the shortlist cannot exclude them.

### Resource checks pending (ordinary mode)

- All records with `curation.resource_review.status: pending` need Enrico's
  manual check of the declared links (find them with
  `grep -l "status: pending" records/*/record.yml`).

## Resolved

- 2026-11-10 access recovery: full texts read through the University of Padova network/browser for 16 records previously blocked or judged from preliminary versions. Former `needs-review` now keep: `doi-10-1177-00222194261417592`, `doi-10-1177-09388982261452122`, `doi-10-1111-lcrp-70074`, `doi-10-1017-s1355617726102148`, `doi-10-1016-j-jad-2026-122148`, `doi-10-1421-120866`, `doi-10-1421-119930` (flags in Open above). Former `needs-review` now reject: `doi-10-1177-09388982261422712` (data on request), `doi-10-1016-j-jcomdis-2025-106606` (data on request), `doi-10-1016-j-jad-2026-122176` (no DPG author), `doi-10-1001-jamapsychiatry-2025-3242` (letter to the editor), `doi-10-1111-nyas-70194` (no resources declared), `doi-10-1421-120863` (narrative tribute). Earlier rejects confirmed on the final version: `doi-10-1421-120881`, `doi-10-1016-j-jad-2026-121397`, `doi-10-1016-j-dr-2026-101263`. Records and ledger updated; validation passed.
- 2026-11-10 final-version checks: `doi-10-1111-2041-210x-70411` (Zenodo data/code statement confirmed in the Wiley version), `doi-10-1016-j-chb-2026-109019` (AsPredicted and OSF 28avp statements confirmed, vol. 182), `doi-10-1016-j-sleep-2026-108858` (publisher page Open access under Creative Commons: hybrid OA badge confirmed). Evidence added to the records.

- 2026-11-06 summaries pass: public summaries written and reviewed for the ten deferred `ready` records of batches 5-7 (`doi-10-1016-j-bpsgos-2025-100626`, `doi-10-1016-j-invent-2025-100860`, `doi-10-1038-s41598-025-96784-z`, `doi-10-1080-13506285-2026-2711392`, `doi-10-1136-bmjopen-2025-111686`, `doi-10-1136-bmjoq-2024-003131`, `doi-10-1177-10731911261469521`, `doi-10-1186-s12916-025-04435-x`, `doi-10-2196-73896`, `doi-10-3758-s13428-025-02908-8`); summary_review updated, validation passed.

- 2026-11-06 `doi-10-3758-s13428-025-02908-8`: publisher preview and repository challenge did not supply the article; UNIGE provided the published PDF after approved network escalation. Article read locally; no unresolved article-access action for this decision.

- 2026-11-06 `doi-10-1177-25152459261445951`: Sage/Edinburgh article routes failed or presented challenges; coauthor lab supplied the published PDF after approved network escalation. Local screening extracted a trailing `rom` in the DOI; corrected identity before finalization. No unresolved tool action for this decision.
- 2026-11-06 `doi-10-1111-nyas-70194`: sandbox initially blocked an institutional metadata fetch; approved network escalation retrieved the page, confirming no attached files. Technical fetch failure resolved; full-text access remains open above.

- 2026-11-06 `doi-10-1109-tnsre-2025-3621769`: initial article downloads blocked by sandbox network; approved network escalation obtained the institutional accepted manuscript. Correct article DOI and hash used on rerunning screening; no remaining access/tool action needed for this decision.

- 2026-11-06 batch 5: rebuilt and rendered `docs/`, including prior data-only batches; final validation passed. Previous stale-output warning resolved.
- 2026-11-06 batch 5: Quarto initially failed opening its cache database; using a project-local cache and preserving the existing R package library allowed the full render to pass. No persistent configuration change needed.
- 2026-11-06 batch 5: seven distinct article agents ran in waves because only three child-agent slots are available. Initial agents were interrupted by a server restart before saving reviews. MiKTeX PDF tools failed; local pdftools rendering succeeded. R locale/BOM errors were corrected before canonical writes. No remaining tool action needed.
