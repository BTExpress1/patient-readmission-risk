# Patient Readmission Risk Scoring

\[!\[Python 3.11](https://img.shields.io/static/v1?label=Python\&message=3.11\&color=blue)](https://www.python.org/downloads/release/python-3110/)

\[!\[Python](https://img.shields.io/badge/python-3.11-blue)](https://www.python.org/downloads/release/python-3110/)  

\[!\[Frameworks](https://img.shields.io/static/v1?label=Frameworks\&message=ScikitLearn%2C%20XGBoost%2C%20CatBoost\&color=green)](https://scikit-learn.org/stable/)



\[!\[scikit-learn](https://img.shields.io/badge/scikit--learn-1.3+-F7931E?logo=scikit-learn\&logoColor=white)](https://scikit-learn.org/stable/)  



\[!\[Optuna](https://img.shields.io/static/v1?label=Optimization\&message=Optuna\&color=orange)](https://optuna.org/)

\[!\[SHAP](https://img.shields.io/static/v1?label=Explainability\&message=SHAP\&color=yellow)](https://github.com/slundberg/shap)

\[!\[License: MIT](https://img.shields.io/badge/License-MIT-lightgrey)](LICENSE)



Predictive Modeling and Explainable AI Framework





##### Overview



This project develops a robust, interpretable machine learning framework to predict 30-day hospital readmission risk using structured EHR-style data.

The pipeline emphasizes end-to-end reproducibility, from data preprocessing to model explainability, with a focus on operational applicability in healthcare analytics.



The modeling framework leverages multiple approaches—Logistic Regression, Gradient Boosting, XGBoost, and CatBoost—to benchmark performance under severe class imbalance. CatBoost was selected as the final model for its native handling of categorical variables and strong calibration stability.



#### Objectives



Quantify drivers of hospital readmission risk.



Build interpretable, deployable models suitable for clinical operations.



Compare tree-based methods for performance and stability.



Produce transparent model explanations for compliance and clinical adoption.



#### Key Results

Model	Validation AUROC	Validation AUPRC	Test AUROC	Test AUPRC

Logistic Regression	0.61	0.18	–	–

Gradient Boosting	0.65	0.20	–	–

XGBoost	0.68	0.22	–	–

CatBoost (Final)	0.69	0.23	0.67	0.22



Performance demonstrates measurable improvement through tree-based ensemble methods, though readmission prediction remains a low-signal problem constrained by data quality and class imbalance.



#### Quick Start

1\. Clone the repository

git clone https://github.com/BTExpress1/patient-readmission-risk.git

cd patient-readmission-risk



2\. Create and activate environment

python -m venv venv

source venv/bin/activate       # (or venv\\Scripts\\activate on Windows)

pip install -r requirements.txt



3\. Run the workflow



Each notebook corresponds to a pipeline stage:



01\_EDA\_Preprocessing.ipynb

02\_LogisticRegression\_Baseline.ipynb

03\_TreeModels\_XGB\_CatBoost.ipynb

04\_Explainability\_Reporting.ipynb





Artifacts are automatically saved to /models and /reports/figures.



4\. Generate explanations



Open 04\_Explainability\_Reporting.ipynb to reproduce:



SHAP global and summary plots



Dependence and interaction heatmaps



Calibration and precision-recall analysis



#### Pipeline Summary

1\. Data Preparation



Raw dataset loaded and cleaned (eda\_output.parquet).



Removed low-utility and quasi-identifier fields (encounter IDs, weight).



ICD-9 diagnosis fields grouped to reduce high cardinality.



Stratified 70/15/15 train–validation–test split using patient-level balancing.



Stored cleaned artifacts in data/clean/ for reproducibility.



2\. Baseline Modeling (Notebook 2)



Logistic Regression with class balancing and scaling.



Established baseline metrics for AUROC and AUPRC.



Exported artifacts: scaler, model, metrics, and validation predictions.



3\. Tree-Based Modeling (Notebook 3)



Implemented Gradient Boosting, XGBoost, and CatBoost.



XGBoost optimized via Optuna (5-fold CV, AUPRC objective).



CatBoost tuned for categorical encoding and imbalance weighting.



Model and metadata persisted in /models.



4\. Explainability \& Reporting (Notebook 4)



Global SHAP importance (top 20 drivers).



SHAP summary (beeswarm) and dependence grids for non-linear interactions.



Interaction heatmaps for pairwise variable effects.



Calibration and precision-recall with iso-F1 overlays.



All figures saved under /reports/figures.



#### Repository Structure



├── data/

│   ├── raw/

│   ├── clean/

│   └── processed/

├── models/

│   ├── catboost\_final\_model.cbm

│   ├── feature\_meta.json

│   ├── final\_metrics.json

│   └── test\_proba.npy

├── notebooks/

│   ├── 01\_EDA\_Preprocessing.ipynb

│   ├── 02\_LogisticRegression\_Baseline.ipynb

│   ├── 03\_TreeModels\_XGB\_CatBoost.ipynb

│   └── 04\_Explainability\_Reporting.ipynb

├── reports/

│   ├── figures/

│   └── artifact\_manifest.json

└── README.md



#### Explainability Insights



SHAP analysis identified the following top predictors of readmission:



Number of inpatient visits – strongest indicator of recurrent utilization.



Insulin intensity – upward or steady insulin adjustments correlate with higher risk.



Comorbid diagnosis groups – chronic complications (e.g., cardiac, renal).



Time in hospital – prolonged stays correlate with readmission likelihood.



Emergency admissions – consistent signal across validation folds.



Dependence plots and interaction maps confirmed non-linear risk patterns across visit history, insulin use, and patient age group.



#### Limitations



Sparse and categorical EHR data limit precision; model signal is moderate (AUPRC≈0.22).



Readmission is influenced by unrecorded social, behavioral, and post-discharge variables.



Label distribution (≈11% positive) constrains recall without over-alerting.



#### Recommended Future Work



Integrate temporal features and care-path sequences.



Incorporate social determinants of health and provider identifiers.



Apply ensemble calibration for probability stability across subpopulations.



Transition from batch inference to REST-based model scoring for operational integration.



#### Environment



Python: 3.11+



Core libraries: pandas, scikit-learn, xgboost, catboost, optuna, shap, matplotlib, seaborn



Hardware: CPU-optimized; GPU optional for CatBoost/SHAP acceleration.



Reproducibility ensured via requirements.txt and deterministic random seeds (random\_state=42).



#### Author



Developed by Bini Teklehaimanot — Technical Program Manager \& Data Science Practitioner

Focused on leveraging AI/ML to improve access, equity, and operational decision-making in healthcare analytics.

