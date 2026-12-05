# CHANGELOG

## Pass 1: Thu 3 Dec 2026, 09:10 IST
- Created the IEEEtran journal manuscript `main.tex` from the verified report brief (v2) and the DL 901 final report.
- Structure: Introduction (RQ1–RQ4, four contributions); Related Work (detectors, foundation backbones, aircraft inspection + Table I); Data and Audit (taxonomy, audit, coverage regression, Algorithm 1 re-split); Methods (problem formulation, detectors, E20 architecture and specification, training, evaluation protocol, implementation); Results (Phase 1–3, scale analysis, per class, controlled observations, robustness and errors, cost); Deployment; Discussion (incl. threats to validity); Conclusion; Data/Code availability; Use of AI Tools.
- 12 numbered equations, 1 algorithm, 14 tables, 11 figures (vector PDFs where possible), 24 references in `refs.bib`.
- Preview build: 11 pages (shim layout; the real IEEEtran will differ slightly). 0 undefined references/citations; 3 overfull boxes < 5 pt (fix in pass 4).
- Open items carried forward: reference details marked "others"/VERIFY (pass 3); affiliation and e-mail to confirm (TODO in title block); E21 settings and the 22,231 → 20,471 annotation step (brief ⚠ VERIFY).

### Pass 1 amendment: Thu 3 Dec 2026, 09:40 IST
- Title changed at the author's request (the earlier title read as too informal for a deep-learning vision venue). New title: "Self-Supervised Vision Transformer Backbones for Small-Object Aircraft Surface-Defect Detection: A Leakage-Controlled, Scale-Stratified Benchmark". Running head updated to match. Later passes keep this title unless the author changes it.

### Pass 1 amendment 2: Thu 3 Dec 2026, 09:50 IST (author requests)
- Removed partial information: E17 (12 epochs) dropped from all tables, figures and text (E17X remains the Cascade R-CNN result); ensemble removed from the main results and model tables (it lacked validation and COCO values) but kept in the paired comparisons, which are complete; Phase 1 table drops the mAP50:95 column and the YOLO11s-P2 row (Ultralytics-only score now stated once in the text); inference-change table now shows point estimates with a significance mark for every cell; splits table drops the row without a v5 value; Table I keeps only studies with complete data/method/result entries (Rice, Suvittawat, Liao).
- "Eleven detectors" corrected to "nine detectors" throughout; ladder and compute figures regenerated without E17 (12 ep) and the ensemble.
- References limited to the six aircraft papers used in the report and presentation (Rice, Plastropoulos, Suvittawat, Liao, Huang, Liu) plus core method papers and datasets; removed Doğru 2020 and Costa 2026. Iteration plan updated (rules 5–7) so later passes keep these constraints.

### Pass 1 amendment 3: Thu 3 Dec 2026, 10:00 IST (author request)
- Replaced the short deployment section with "Enterprise MLOps on Databricks": a life-cycle table (Unity Catalog volumes, serverless GPU compute, MLflow, Unity Catalog model registry, Model Serving, Databricks Apps, Delta Lake audit tables, secret scopes) with the use in AeroTrust and the quality/governance property of each; subsections on the verified-model fidelity gate, serving and the inspection app, and engineering lessons.
- Contribution (iv), the abstract's final sentence (abstract now 244 words) and the index terms updated to name the Databricks implementation; the Methods implementation paragraph now points to this section. Preview: 12 pages.

## Pass 2: Thu 3 Dec 2026, ~13:50 IST (evidence and requirements audit)
- **Numbers:** all 296 numeric values in main.tex were checked by script against `sources/`; every value is found. Fixed two internal inconsistencies left by removing E17 (12 ep): "eight timed runs" → "training the v5 detectors took about 35 GPU hours"; "Six detectors passed" → "All five detectors in Table XIV passed".
- **Target venue: IEEE Access.** IEEE TIM was rejected as a target because it typically rejects papers whose main contribution lies outside instrumentation and measurement, and requires strong I&M discussion and justification for papers built on existing datasets. IEEE Access fits a broad engineering/vision contribution: no page limit (under 20 recommended), 3–10 keywords (we use 10), AI-generated text disclosed in the acknowledgements, short biographies for all authors after the references, abbreviations defined at first use in the body even if defined in the abstract, careful proofreading, and references checked for retraction.
- **Applied:** AI statement moved under "Acknowledgment" (wording unchanged); abbreviations defined at first body use (IoU, CI, AP50, MLOps, UAV, OR, LLRD, NMS, COCO); biography block added as a commented TODO for the author.
- **DL 901 coverage:** mapped all 12 report sections. Two were missing and are now added to the Discussion: "Practical Challenges and Mitigations" (Table XV, six complete rows) and "Ethical and Safety Considerations".
- **⚠ VERIFY items from the brief:** none of the unresolved items is asserted in the paper (9 unexplained images and the 22,231 → 20,471 step are not claimed; E21 settings are hedged; 306 near-duplicates stated as unconfirmed; only E20's endpoint is claimed ready; E17 bins removed). Dataset URLs/licences remain for pass 3.
- Preview: 12 pages; 0 undefined references; 1 overfull box (3.6 pt, pass 4).
- Note: the final submission must use the official IEEE Access LaTeX template (ieeeaccess.cls, on Overleaf). Pass 6 will add `main_ieeeaccess.tex` with the same body in that template.

## Pass 3: Thu 3 Dec 2026, ~18:50 IST (references and related work)
- **Verified on publisher/indexing pages:** Plastropoulos et al. 2024 (MDPI Technologies; full 5-author list), Suvittawat et al. 2025 (MDPI Aerospace; full 7-author list; 983 frames from 13 videos of one B747; public set 9,651/642/429; mAP50 0.70–0.75), Liao et al. 2024 (MDPI AI; 1,535 images, 10,029 exported samples, split 70/20/10; YOLOv9c mAP@0.5 0.853), Huang et al. 2024 (Measurement 238, 115300; 5 authors), Liu et al. 2022 (IEEE TIM 71, pp. 1–15; **corrected author list: Yida Li was missing**), Rice et al. 2026 (AAAI vol. 40 no. 48, pp. 41676–41678; full 9-author list).
- **Not verifiable here:** the Rice et al. F1 scores (0.853/0.891/0.935) and test-set sizes (125/73/52) come from the author's own literature review; the AAAI PDF blocks automated access. Author to confirm against the PDF.
- **Table I:** added a complete Plastropoulos row (1,518 images, 6,816 annotations; five TF2 detectors and sizing; precision 0.71 with SSD EfficientDet D1). Huang and Liu stay text-only (no complete data/method/result entry could be verified).
- **Related Work:** each aircraft-paper statement now matches what the paper reports (Plastropoulos: detectors, data size, best precision; Suvittawat: data sources; Liao: export-then-split; Huang: wording softened to what the title and abstract confirm). Positioning paragraph sharpened: the gap is an evaluation protocol (validation predicts test, CIs, size-binned accuracy), not a higher single-dataset score.
- **Datasets:** UTS = "Aircraft Defect Detection" by University of Technology Sydney on Roboflow Universe, public domain (URL added). **Yaked v4 could not be found by search; author must add its URL and licence** (TODO in refs.bib).
- **Software:** Ultralytics cited per its CITATION.cff authors (Jocher, Qiu, Chaurasia), version 8.4.90, AGPL-3.0.
- Removed printed "VERIFY" notes from bibliography entries. Method references (COCO, Faster R-CNN, ResNet, FPN, Cascade R-CNN, DETR, copy-paste, SAHI, ViTDet, DINOv2, registers, DINOv3, bootstrap) unchanged; entries with more than six authors print as "et al." per IEEE style.
- Preview: 12 pages, 0 undefined references, 1 overfull box (pass 4).

## Pass 4: Fri 4 Dec 2026, ~09:00 IST (figures, tables, reproducibility)
- **Figures redrawn at final print size** by a new script `sources/paper_figures.py` (single column 3.5 in, double 7.16 in; all text ≥ 8 pt in print, apart from one 6.9 pt label removed; vector PDF; colour-blind-safe palette with distinct markers, line styles, grey levels and hatching so every figure reads in greyscale). Previously most column figures were drawn 7 in wide and shrunk to 3.5 in, which put text near 4 pt.
  - New: pf_pipeline, pf_phase1, pf_resplit (now a single-column dumbbell chart), pf_ladder, pf_scale (both scale panels in one double-column figure), pf_perclass, pf_robust_errors (two panels), pf_arch (redrawn left-to-right as a double-column figure with tensor shapes), pf_deploy (double column).
  - Kept: class_examples.png and size_share_heatmap.png (images from the DL 901 report). Unused old figures moved to `sources/old_figures/`.
- **New tables:** "Training Settings of Fully Recorded Runs" (E13, E19, E15, E20, E22; E17X, E18 and E21A/B left out because their optimiser or epochs are not recorded) and "Reproducibility Details" (hardware, software versions, data and test fingerprint, selection rule, evaluator, uncertainty method, integrity checks, code link). Section renamed "Implementation and Reproducibility".
- **Table polish:** regression and training tables re-fitted to the column; captions clarified (OR per halving of area; validation circles / test squares).
- Overfull boxes: 0 (was 1). Preview: 13 pages, 0 undefined references.

## Pass 5: Fri 4 Dec 2026, ~13:50 IST (simulated peer review, depth, language)
- Wrote `REVIEW.md`: three reviewer reports (methodology, statistics, aviation practice; 15 comments) with a response to each.
- **Addressed in main.tex:**
  - R1.1: E20 vs E15 now states that the optimiser and test size also differ; E20 vs E22 is named as the clean single-factor contrast.
  - R1.2: test-time up-scaling reported with the E22 validation sweep (0.639 → 0.646; tiny 0.220 → 0.274).
  - R1.4: per-family training schedules explained.
  - R2.2: the three contrasts behind the conclusions are named; other differences are descriptive and not multiplicity-corrected.
  - R2.1, R2.3, R2.4: grouped-image bootstrap bias, winner's curse and the regression window's sensitivity added to the threats.
  - R3.1, R3.4: relative area vs physical size; photo-capture and review guidance.
  - R3.2: acceptance criteria owned by a domain expert; recall-weighted per-class thresholds suggested.
  - R3.3: no field trial, no MRO data, no human baseline.
- "Threats to Validity" expanded into "Limitations and Threats to Validity" with statistical, design and data/external-validity parts. Future work adds a group-level bootstrap and an evaluation with inspectors on maintenance-organisation data.
- Language: scanned for hype and filler words; one "robust" reworded. Abstract 244 words.
- **[author] still open:** the stratum-assignment rule and the dHash threshold in Algorithm 1 (script D1); affiliation and e-mail; biography; Yaked dataset URL and licence; Rice et al. F1 values against the PDF.
- Preview: 13 pages, 0 undefined references, 0 overfull boxes.

## Pass 6 (final): Fri 4 Dec 2026, ~18:45 IST
- **Consistency:** 367 numeric values re-checked against sources (all found; "13.0" is the CUDA version recorded as cu130). All figure, table and equation labels resolve; 0 undefined references or citations; 0 overfull boxes. Abbreviations: "P2" was defined three times and is now defined once.
- **Added:**
  - `main_ieeeaccess.tex`: the same body in the official IEEE Access template structure (\history, \doi, \address, \corresp, keywords environment, biography block, \EOD). Compile on Overleaf with the template files.
  - `cover_letter.tex`: one page, compiled and checked.
  - `highlights.md`: five highlights.
  - `SUBMISSION_CHECKLIST.md`: done vs author-to-do.
  - README updated.
- Preview: 13 pages (IEEEtran stand-in).

## Summary of the two-day revision (3–4 Dec 2026)
1. Full IEEE draft from the verified project results.
2. Evidence and requirements audit; IEEE Access chosen; ethics and challenges sections added.
3. References checked on publisher pages; related work matched to what each paper reports.
4. Figures redrawn at print size; training and reproducibility tables added.
5. Three simulated reviews answered; limitations and practical guidance expanded; language pass.
6. Final consistency check; Access template version, cover letter, highlights, checklist.

Author requests applied along the way: technical title; no partial results (E17 at 12 epochs removed); references limited to the six papers in the report and presentation; enterprise Databricks MLOps section.

## Post-final update: Sat 5 Dec 2026, ~03:10 IST (author requests)
- **Figures:** fixed text running past box edges in the dataset-pipeline and E20 architecture diagrams (pipeline: step numbers dropped from titles and boxes re-spaced so the last box is no longer clipped; architecture: boxes re-spaced, ViT box widened, labels shortened; all text still ≥ 8 pt).
- **References cut to six** at the author's request: Faster R-CNN, ViTDet, DINOv2, Liao et al. 2024, Suvittawat et al. 2025, Plastropoulos et al. 2024. All other citations were removed from the text and the surrounding sentences rewritten (method background now uncited; the Rice, Huang and Liu mentions were removed; Rice row dropped from Table I, which also removes its unverified F1 values). The datasets are now credited by name and URL in the Data Availability section.
- `main_ieeeaccess.tex` regenerated from main.tex (body verified identical). Preview: 13 pages, 0 undefined references, 0 overfull boxes.

## DL 901 course version: Sat 5 Dec 2026, ~03:15 IST (author request, course brief)
- Authors: Hozefa Mustan Kanchwala, Suchitra Samuel, Muskan Khurrana, Naveen Kumar (University of Wollongong in Dubai).
- Headings restructured to the brief: Abstract, Introduction (with Background and Related Work), Methodology (Data and Audit; problem formulation; detectors; E20; training; evaluation; implementation; Databricks MLOps), Results, Discussion (incl. ethics), Conclusion, References. Cross-references updated to IEEE "II-A" style.
- Added "Technical Decisions and Alternatives" (Table XVII, 14 decisions with the alternative considered and the evidence), as required by the brief.
- Added a two-line "Author Contributions" statement with each member's role as given by the author.
- The IEEE Access files (main_ieeeaccess.tex, cover letter, highlights) are not part of the course package and are not synced with this version.
- Preview: 13 pages, 0 undefined references, 0 overfull boxes.
- Removed the date (title block and running head) and added "University of Wollongong in Dubai, Dubai, United Arab Emirates" under the author names.
- Author contributions expanded with the roles provided by H. M. Kanchwala, plus one additional point per member (to be confirmed by each member).
- Added \raggedbottom to remove 'Underfull \vbox ... while \output is active' warnings reported on Overleaf.
- Trimmed from 13 to 10 pages (author request). Removed tables: classes, audit findings, split comparison, E20 specification, training settings, reproducibility details, Phase 1 inference changes, E20 tiling strategies, practical challenges, logistic regression (key values moved into the text); removed figures: v5 pipeline (Algorithm 1 covers it), model ranking (Table main covers it), per-class heatmap, deployment diagram; removed subsections: Problem Formulation, Engineering Lessons, Comparison With Published Results and Implications for Use (merged into the Discussion and Ethics); dropped three secondary paired-comparison rows and the Databricks "Secrets" row; shortened Data and Code Availability. Pre-trim version kept as sources/main_before_trim_10p.tex.
- Updated author name from Naveen Kumar (`N. Kumar`) to Naveen Kumar Gottipalli (`N. K. Gottipalli`) and updated the GitHub repository URL to `https://github.com/NaveenKumarGottipalli/AeroTrust` in `main.tex` and recompiled `main.pdf`.
