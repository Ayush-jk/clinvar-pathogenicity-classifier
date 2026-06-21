# ClinVar Variant Pathogenicity Classifier

An end-to-end machine learning pipeline for classifying genetic variants from the ClinVar database as **Pathogenic** or **Benign**, with VAE-based latent-space sensitivity analysis and LLM-generated clinical reports.

---

## Results

| Metric | Score |
|---|---|
| Test Accuracy | **96.6%** |
| AUC-ROC | **0.9938** |
| Precision (Pathogenic) | 0.92 |
| Recall (Pathogenic) | 0.95 |
| Training variants | 353,252 |

---

## Pipeline Overview

```
ClinVar VCF (3.5M variants)
        │
        ▼
01 · C3I Data Refining
        Filter high-confidence variants → Benign / Pathogenic
        Collapse VARIANT_TYPE → SNV / NON-SNV
        Output: df_highconf.csv, df_train.csv, df_test.csv
        │
        ▼
02 · KNN Imputation
        OrdinalEncoder (Encoder A) on categorical features
        KNNImputer (k=23) on allele frequency columns
        Output: df_highconf_imputed.csv, feature_encoder.pkl, knn_imputer.pkl
        │
        ▼
03 · Encoding & Balancing
        Encode training + test data with Encoder A
        class imbalance handled via scale_pos_weight in XGBoost
        Output: X_train_balanced.csv, X_test_final.csv, y_*.csv
        │
        ▼
04 · XGBoost Classifier  (Bayesian hyperparameter search, 50 iter × 5-fold CV)
        Output: xgboost_model.pkl, roc_curve.png, confusion_matrix.png
        │
        ▼
05 · Consequence Prediction  (Groq LLaMA-3.3-70b API)
        Predicts molecular consequence for VAE-generated variants
        Output: used inline in VAE pipeline
        │
        ▼
06 · VAE Latent-Space Sensitivity Analysis
        VAE encodes variants → adds noise at 5 drift levels → decodes
        Gene + chromosome frozen, POS/ALT/AF values free to drift
        Generates input.csv → prediction_pipeline → sensitivity report
        Output: sensitivity_curve.png, variant_report.pdf
        │
        ▼
07 · Prediction Pipeline
        Applies Encoder A → KNN imputation → XGBoost inference
        Output: predictions_output.csv
```

---

## Key Finding :: Sensitivity Analysis

The XGBoost model was probed using VAE-generated variant perturbations across 5 latent-space drift levels (0.01 → 0.5) with gene and chromosome identity frozen.

- **First prediction flip at drift = 0.05** (10% of variants)
- **Plateau at 40% flip rate** beyond drift = 0.2 :: model retains confident Pathogenic signal even under large perturbations
- Consequence changes (not allele frequency drift) were the primary driver of prediction flips

![Sensitivity Curve](report/sensitivity_curve.png)

---

## Tech Stack

- **ML:** XGBoost, scikit-learn, Bayesian optimization (scikit-optimize)
- **Deep Learning:** PyTorch (VAE)
- **LLM:** Groq API :: LLaMA-3.3-70b-versatile
- **Data:** ClinVar VCF (GRCh38), 3.5M variants
- **Platform:** Google Colab (T4 GPU)

---

## Repository Structure

```
├── notebooks/
│   ├── 01_C3I_data-refining.ipynb       ← VCF parsing, filtering, cleaning
│   ├── 02_KNN_imputation.ipynb          ← KNN imputation of allele frequencies
│   ├── 03_encoding_balancing.ipynb      ← Feature encoding and data prep
│   ├── 04_hyper_parameter.ipynb         ← Bayesian XGBoost training
│   ├── 05_consequence_groq.ipynb        ← Groq API consequence prediction
│   ├── 06_VAE_rewritten.ipynb           ← VAE training + sensitivity analysis
│   └── 07_prediction_pipeline.ipynb     ← Inference on new variants
│
├── data/
│   ├── stage1_cleaned/                  ← After VCF parsing and filtering
│   ├── stage2_imputed/                  ← After KNN AF imputation
│   ├── stage3_encoded/                  ← After Encoder A transformation
│   ├── stage5_vae/                      ← VAE-generated tweaked variants
│   └── stage6_predictions/              ← Final XGBoost predictions
│
├── models/
│   ├── xgboost_model.pkl                ← Trained XGBoost classifier
│   ├── feature_encoder.pkl              ← Encoder A (ColumnTransformer)
│   ├── knn_imputer.pkl                  ← KNN imputer for AF columns
│   ├── label_encoder.pkl                ← Label encoder (Benign/Pathogenic)
│   ├── vae_weights_only.pth             ← VAE model weights
│   ├── best_hyperparameters.txt         ← Bayesian search best params
│   ├── feature_importance.csv/png       ← XGBoost feature importance
│   ├── roc_curve.png                    ← ROC curve (AUC = 0.9938)
│   └── confusion_matrix.png             ← Test set confusion matrix
│
└── report/
    ├── variant_report.pdf               ← 3-section sensitivity report
    └── sensitivity_curve.png            ← Prediction flip rate vs drift level
```

---

## How to Run

### 1. Get the raw data

Download ClinVar VCF (GRCh38):
```
https://ftp.ncbi.nlm.nih.gov/pub/clinvar/vcf_GRCh38/clinvar.vcf.gz
```
Place it at: `mutation/clinvar.vcf/clinvar.vcf`

### 2. Set up API keys in Colab Secrets

| Secret name | Where to get it |
|---|---|
| `HF_TOKEN` | huggingface.co/settings/tokens |
| `GROQ_API_KEY` | console.groq.com → API Keys |

### 3. Run notebooks in order

Run each notebook in `notebooks/` from 01 to 07 on Google Colab (T4 GPU recommended for notebooks 04 and 06).

---

## Limitations

- Gene labels change at all drift levels due to discrete-to-continuous VAE encoding :: gene changes reflect encoding geometry, not biological mutation
- Sensitivity analysis uses n=10 variants per drift level (high variance at each point)
- KNN imputation uses ordinal codes as distance metric, which has no biological distance meaning

---

## Dataset

ClinVar is a public NCBI database of genetic variants and their clinical significance.
- Source: https://www.ncbi.nlm.nih.gov/clinvar/
- Version used: clinvar_20250601.vcf.gz (GRCh38)
- High-confidence subset: variants with review status of *criteria provided, multiple submitters* or *reviewed by expert panel*

---

## Contributors

| Name | GitHub |
|---|---|
| Ayush Pathak | [@Ayush-jk](https://github.com/Ayush-jk) |
| Ankur Sharma | [@HelloWorld18112005](https://github.com/HelloWorld18112005) |