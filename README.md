# Automatic classification of colorectal cancer stage from clinical records
Daniel Ayala · Andrés Faúndez · Emilio Lagos · Sebastián Wulf

This repository contains the final project developed for the Natural Language Processing course (CC6205) at Universidad de Chile. 

The project explores four logistic regression approaches to automatically classify colorectal cancer stages (I–IV) from pathology reports, combining TF-IDF text representations with domain-specific TNM features.

| # | Model | Description |
|---|-------|-------------|
| 1 | Baseline | TF-IDF (uni+bigrams) + logistic regression (SGD), trained on CRC reports only |
| 2 | Expanded training | Same model, trained on CRC train + reports from all other TCGA cancer types |
| 3 | Fine-tuning | Pretrained on all cancers, then fine-tuned on CRC only (lower learning rate) |
| 4 | Regex | Baseline + 16 binary TNM features extracted with hand-written regular expressions |

The model with the best macro-F1 on the development set (Model 4) is evaluated once on the test set.

---

## Repository structure

```
├── NLP_CRC.ipynb      # Full pipeline: data download, models, evaluation, error analysis
└── README.md
```

> The dataset is **not stored in the repository**. The notebook builds it automatically from public sources the first time it runs (Section 1).

---

## Dataset

- **Reports:** `TCGA_Reports.csv`, a collection of TCGA (The Cancer Genome Atlas) pathology reports in English, downloaded from
  `https://raw.githubusercontent.com/AnalyticLabs/Onco_TGCA/main/TCGA_Reports.csv`
  (originally derived from the public [TCGA-Reports](https://github.com/tatonetti-lab/tcga-path-reports) collection).
- **Labels:** the reports have no stage. The stage of each patient is retrieved from the public [GDC API](https://api.gdc.cancer.gov) (`ajcc_pathologic_stage`, falling back to `ajcc_clinical_stage` and then `tumor_stage`) and joined to the report through the TCGA patient ID. Substages (e.g. IIIB) are merged into the main stage; cases without a valid I–IV stage are dropped, and duplicate report texts are removed.
- **Final size:** 6,127 reports, of which 562 are colorectal (TCGA-COAD: 409, TCGA-READ: 153) and 5,565 come from 26 other cancer projects.
- **Splits (CRC only, stratified by stage, split by patient):** train 70% (392), development 15% (85), test 15% (85). The expanded training set is CRC train + all non-CRC reports (5,957). Random seed: `42`.

**Access instructions.** No login or API key is required; both sources are public. Running Section 1 of the notebook downloads the reports and queries the GDC API (paginated, a few minutes) and writes `dataset_cancer.csv`. An internet connection is therefore required on the first run; later runs in the same directory reuse the cached CSV. Note that the GDC is a live database, so counts could differ slightly if it is updated.

---

## Dependencies

- Python ≥ 3.10
- numpy, pandas, scipy, scikit-learn, matplotlib, requests
- jupyter (or Google Colab, where everything above is preinstalled)

No GPU is needed; everything runs on CPU.

## How to reproduce the results


1. Open `NLP_CRC.ipynb` in [Google Colab](https://colab.research.google.com) (File → Upload notebook, or open it directly from GitHub).
2. Run **Runtime → Run all**. The dataset is downloaded automatically in Section 1 (Colab has internet access and all dependencies preinstalled).


### What each notebook section does

| Section | Content |
|---------|---------|
| 0. Setup | Imports, constants, seed |
| 1. Dataset construction | Download reports and GDC stages, build/cached `dataset_cancer.csv`, deduplicate |
| 2. Data exploration | CRC vs. other cancers, stage distribution, basic checks |
| 3. Splits | Patient-level stratified train/development/test split and expanded training set |
| 4. Features and model | TF-IDF configuration and SGD logistic regression |
| 5. Evaluation tools | Metrics and Naive reference (Model 0) |
| 6–9. Models 1–4 | Baseline, Expanded training, Fine-tuning, Regex |
| 10. Comparison on development | Global and per-stage metrics; model selection by macro-F1 |
| 11. Final evaluation | Selected model evaluated once on the test set |
| 12. Error analysis | Confusion matrices, error distance, accuracy by tumor site, top terms per stage |

---

## Expected results

**Development set (CRC, n = 85)**

| Model | Accuracy | Precision (macro) | Recall (macro) | F1 (macro) | F1 (weighted) |
|-------|---------:|------------------:|---------------:|-----------:|--------------:|
| 0. Naive | 0.353 | 0.088 | 0.250 | 0.130 | 0.184 |
| 1. Baseline | 0.729 | 0.750 | 0.695 | 0.714 | 0.730 |
| 2. Expanded training | 0.659 | 0.684 | 0.610 | 0.628 | 0.649 |
| 3. Fine-tuning | 0.694 | 0.711 | 0.670 | 0.681 | 0.690 |
| **4. Regex** | **0.847** | **0.833** | **0.815** | **0.821** | **0.843** |

**Test set (CRC, n = 85), selected model: 4. Regex**

| Accuracy | Precision (macro) | Recall (macro) | F1 (macro) | F1 (weighted) |
|---------:|------------------:|---------------:|-----------:|--------------:|
| 0.859 | 0.840 | 0.815 | 0.825 | 0.855 |

Of the 12 test errors, 10 are off by one stage and 2 by two or more stages.

> With the fixed seed (`42`) and the same data, results should match the tables above. Small differences may appear with other scikit-learn versions (`SGDClassifier` training is sensitive to implementation details) or if the GDC database has been updated since the experiments were run.

---

## Notes

- The test set is used only once, in Section 11, after model selection on development.
- TNM extraction rules (Model 4) are hand-written and are not fitted on any data. A diagnostic of their coverage and agreement with the labels is computed on the CRC train set only (Section 9).
- The data are public, de-identified TCGA reports, used for research purposes only.

## Reference

Course project for CC6205 – Natural Language Processing. 

