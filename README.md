# Multi-Task Learning with RoBERTa for Implicit Sentiment Detection in Educational Course Reviews

COS700 Honours research project, University of Pretoria

| | |
|---|---|
| **Authors** | Kaylee Bibis, Thendo Mudau |
| **Supervisor** | Dr. Olaperi Okuboyejo |
| **Last updated** | 03/11/2026 |

## Table of Contents

1. [What this project does](#1-what-this-project-does)
2. [Data](#2-data)
3. [Folder layout](#3-folder-layout)
4. [How to run](#4-how-to-run)
5. [Key design decisions](#5-key-design-decisions)
6. [Results](#6-results)
7. [Limitations](#7-limitations)
8. [Ethics](#8-ethics)
9. [References](#9-references)

---

## 1. What this project does

We test whether training one shared RoBERTa-base encoder on two tasks at once (aspect detection and sentiment classification) beats training separate single-task models, especially on reviews with implicit sentiment.

Three models share the same architecture, data, splits, scoring and settings. Only the loss weights differ, so any difference comes from multi-task learning alone.

| Model | Task | `w_aspect` | `w_sent` |
|---|---|:---:|:---:|
| Model A | Aspect only | 1 | 0 |
| Model B | Sentiment only | 0 | 1 |
| MTL | Both | 1 | 1 |

```text
total_loss = w_aspect * aspect_loss + w_sent * sentiment_loss
```

- **Aspect head:** token-level BIO tagging with entity category (e.g. `B-Staff`, `I-Staff`)
- **Sentiment head:** token-level polarity (Positive / Negative / Neutral) aligned to the aspect spans

## 2. Data

- **Dataset:** EduRABSA (Hua et al., 2025), student reviews from University of Waterloo course reviews, RateMyProfessor and University of Exeter
- **Source:** <https://github.com/yhua219/edurabsa_dataset_and_annotation_tool>
- **Licence:** CC BY-NC-SA 4.0 (non-commercial, share-alike, attribution)

### Raw files (in `Data/`)

- `Train_validation_Merged_ASQE_N4000.json`
- `DEV_TEST_Merged_ASQE_N2500.json`

### Things to know about the raw data

- Loads as a dict keyed by string IDs, not a list.
- Implicit aspects/opinions are marked with the **string** `"null"`, not `None`.
- Sentiment labels appear as both `Pos/Neg/Neu` and `Positive/Negative/Neutral`; the notebook normalises them.

### Cleaned and split files (created by the notebook)

- `Data/reviews_clean.csv`, `Data/quads_clean.csv`
- `Data/splits/{train,val,test}_{reviews,quads}.csv`

The split is 70/15/15 at **review level** (stratified on overall sentiment, `random_state=42`), so no review leaks across splits.

> **Important:** all models load these saved files. Never re-split.

## 3. Folder layout

```text
EduRABSA_Project/
├── Data/                     raw JSON, cleaned CSVs
│   └── splits/               train/val/test CSVs (shared by every model)
├── Results/                  charts, summary tables (phase7_*.csv)
│   └── mtl_model/
│       ├── runs/             Phase 4+5 runs (default settings)
│       ├── runs_tuning/      Phase 6 grid search (validation only)
│       └── runs_final/       final runs, best settings, 3 seeds
│                             (or runs_final_ep10/ if the 10-epoch schedule was chosen)
├── ResearchCode.ipynb        the full pipeline
└── README.md                 this file
```

## 4. How to run

1. Open the notebook in **Google Colab**. Set runtime to **GPU (T4)**.
2. Mount Google Drive. The notebook searches for the data files itself (under `EduRABSA_Project/Data`), so it works on either of our Drives. No path editing needed.
3. Run top to bottom.
4. Training skips any run that already has a saved result file, so it is safe to re-run after a Colab disconnect. If you change the model or training code, **delete the affected runs folder first** or old results will be reused.

### Pipeline phases

| Phase | Description |
|:---:|---|
| 1 | Data exploration (flatten JSON, build review/quad tables, charts) |
| 2 | Environment setup, confirm RoBERTa loads and tokenises |
| 3 | PII removal, framework definition |
| 4 | Split, shared model/dataset/eval code, train Model A and B |
| 5 | Train MTL |
| 6 | Hyperparameter tuning (one shared config for all three models) |
| 7 | Evaluation on test set, implicit vs explicit analysis |
| 8 | Benchmark comparison against Hua et al. (2025) |

### Settings

| Setting | Value |
|---|---|
| Seeds | 42, 43, 44 |
| Default config | lr 3e-5, batch 16, 5 epochs, weight decay 0.01 |
| Tuning grid | lr {2e-5, 3e-5, 5e-5} × batch {16, 32}, seed 42, scored on **validation only** (test set never used to choose settings) |
| Epoch check | 5 vs 10 epochs |
| **Final config** | **lr 5e-5, batch 16, 10 epochs** |

### Requirements

`transformers`, `torch`, `datasets`, `spacy` (`en_core_web_sm`), `seqeval`, `scikit-learn`, `pandas`, `matplotlib`, `nltk` (`opinion_lexicon`)

## 5. Key design decisions

- **BIO span tagging** (not sequence-level classification), because the proposal commits to span-level extraction and it keeps us comparable to Hua et al. (2025).
- **`-100` is the ignore index** for padding, sub-word pieces, and non-aspect tokens in the sentiment labels.
- **PII removal before splitting:** emails via regex, PERSON entities via spaCy NER. `MODE = "drop"` or `"redact"` (set at the top of Phase 3; pending supervisor confirmation).
- **Implicit opinion is a proxy:** an opinion is implicit if it contains no word from the Hu & Liu opinion lexicon. Implicit **aspects** are the dataset's `"null"` aspects.

## 6. Results

Test set, mean over 3 seeds.

| Metric | MTL | Single-task | Note |
|---|:---:|:---:|---|
| Aspect F1 (strict span) | 0.652 | 0.684 (Model A) | MTL lower on all seeds |
| Sentiment F1, overall | 0.752 | 0.740 (Model B) | Within seed variation |
| Sentiment F1, implicit | 0.749 | 0.732 (Model B) | Higher on all seeds; tentative |

### Hypotheses

| ID | Hypothesis | Outcome |
|---|---|---|
| H1a | MTL has higher aspect F1 than Model A | Not supported |
| H1b | MTL has higher sentiment F1 than Model B | Not supported |
| H2 | MTL has higher sentiment F1 than Model B on implicit opinions | Weakly supported |
| H3 | Results reported alongside published EduRABSA results | Reported with caveats |

Full tables: `Results/phase7_*.csv`

## 7. Limitations

- The model tags aspect **terms**, so quads with a `"null"` (implicit) aspect cannot be scored by it.
- Opinion-term extraction (ASTE/ASQE) is not implemented, so scores are **not** directly comparable to Hua et al.'s quadruplet scores.
- Implicit opinion is lexicon-based and has an error rate we have not fully measured (see the sanity-check sample printed in Phase 7).
- Only 3 seeds: differences smaller than the seed-to-seed standard deviation should not be treated as real.
- Some explicit aspect spans could not be matched back to the text and were skipped (count printed in Phase 4).

## 8. Ethics

- Public dataset, CC BY-NC-SA 4.0.
- PII removal applied before any modelling.
- No attempt to identify individuals.
- Use is non-commercial.
- Faculty Committee for Research Ethics and Integrity approval, reference number: **EBIT/130/2026**

## 9. References

- Hua et al. (2025). *EduRABSA dataset and annotation tool.*
- Gul et al. (2025). *MTL for course evaluation.*
- Liu et al. (2019). *RoBERTa.*
- Hu & Liu (2004). *Opinion lexicon.*

9. REFERENCES
-------------
  Hua et al. (2025). EduRABSA dataset and annotation tool.
  Gul et al. (2025). MTL for course evaluation.
  Liu et al. (2019). RoBERTa.
  Hu & Liu (2004). Opinion lexicon.

