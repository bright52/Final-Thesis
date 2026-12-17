# AI-Based Intrusion Detection System for Zero-Day Cyber Attacks Using Explainable Machine Learning

Code for the MSc thesis by **Bright Boateng Obeng** (MSc Data Science, AI & Digital Business, GISMA University of Applied Sciences).

The project compares three supervised classifiers — **Random Forest, SVM, XGBoost** — on a labelled network-traffic benchmark
(normal vs anomalous connections) and explains the selected model (**XGBoost**) with **SHAP**.

> **Scope note.** The dataset labels mark *anomalous* traffic, not verified zero-day exploits, and train/test data come from the same
> benchmark. The results therefore show in-dataset anomaly classification, **not confirmed zero-day detection** (see thesis §5.3 and notebook §16).

## Repository structure

```
notebooks/ids_xai_pipeline.ipynb   complete pipeline (data -> models -> evaluation -> SHAP)
data/                              put Train_data.csv here (not committed; see data/README.md)
results/figures/                   Figures 4.1-4.10 exported from the notebook
results/tables/                    Tables 4.2, 4.3 and best hyperparameters (CSV)
docs/thesis_to_code_map.md         which thesis table/figure comes from which notebook section
requirements.txt                   library versions used for the reported results
```

## Setup and run

**Option A - Google Colab (used for the thesis results)**
1. Open `notebooks/ids_xai_pipeline.ipynb` in Colab.
2. Upload `Train_data.csv` to `/content/` (see `data/README.md`).
3. Runtime -> Run all.

**Option B - local**
```bash
git clone https://github.com/bright52/<Final-Thesis>.git
cd <Final-Thesis>
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt
# place data/Train_data.csv, then:
jupyter notebook notebooks/ids_xai_pipeline.ipynb
```
Runtime: a few minutes on a standard laptop CPU (the SVM search and SHAP computation take the longest).

## Method summary (matches thesis Chapter 3)

| Step | What the code does | Notebook § |
|---|---|---|
| Inspection | shape, dtypes, missing values, duplicates, class balance | 3, 5 |
| Split | stratified 80:20 (`random_state=42`); test set untouched until final evaluation | 6 |
| Cleaning | drop features constant in the training set (`land`, `num_outbound_cmds`, `is_host_login`) -> 38 predictors | 6 |
| Preprocessing | one-hot encode `protocol_type`, `service`, `flag` (-> 115 features); standardise numerics **for SVM only**; all inside pipelines so nothing leaks from validation folds | 7-8 |
| Tuning | `RandomizedSearchCV`, 5-fold stratified CV on the training set only, `n_iter=3` per model, `refit='f1'` | 9 |
| Evaluation | accuracy, precision, recall, F1, ROC-AUC, confusion matrix on the held-out test set | 10-13 |
| Model selection | pre-defined order: test F1 -> recall -> ROC-AUC (XGBoost selected) | 14 |
| Explainability | TreeSHAP on 1,000 test records: global bar, beeswarm, waterfall for one true-positive anomaly | 15 |

## Headline results (independent test set, n = 5,039)

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC | FP | FN |
|---|---|---|---|---|---|---|---|
| **XGBoost** | 0.9968 | 0.9979 | 0.9953 | 0.9966 | 0.9999 | 5 | 11 |
| Random Forest | 0.9964 | 0.9983 | 0.9940 | 0.9962 | 1.0000 | 4 | 14 |
| SVM | 0.9909 | 0.9885 | 0.9919 | 0.9902 | 0.9989 | 27 | 19 |

Most important feature (mean |SHAP|): `src_bytes` (3.1587). Full-precision values: `results/tables/`.

## Reproducibility notes
- Fixed seed `RANDOM_STATE = 42` for the split, CV folds, search and models.
- Saved notebook outputs come from the original Colab run; re-running with the pinned versions should reproduce them.
- Different library versions (especially XGBoost/SHAP) can change last-digit values.

## Data and citation
The dataset is a public benchmark in the NSL-KDD / KDD'99 feature schema; please cite the dataset source and the NSL-KDD paper
(Tavallaee et al., 2009) if you reuse it. This repository does not redistribute the data.

## Author / contact
Bright Boateng Obeng - [LinkedIn](https://linkedin.com/in/bright-obeng-a03a39302) - [GitHub](https://github.com/bright52)
