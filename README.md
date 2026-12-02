# 💳 German Credit Risk Classifier

<p align="center">
  <b>A machine-learning study comparing models that classify credit risk as good or bad</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project-In%20Progress-7c3aed?style=for-the-badge" alt="Project in progress">
  <img src="https://img.shields.io/badge/Task-Binary%20Classification-2563eb?style=for-the-badge" alt="Binary classification">
  <img src="https://img.shields.io/badge/Data-German%20Credit-059669?style=for-the-badge" alt="German credit dataset">
  <img src="https://img.shields.io/badge/Python-3.14-3776ab?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.14">
</p>

<p align="center">
  <i>Explore the data · Compare models · Learn from their mistakes</i>
</p>

---

## 🌟 About the project

This project studies whether applicant information can help classify a recorded credit-risk label as **good** or **poor/bad**. It uses the German Credit dataset and compares several binary-classification models.

This is an educational project. It is **not a validated credit-scoring system** and should not be used to approve or reject real loan applications.

## 🎯 Project goals

- Inspect and explore the dataset.
- Prepare numeric and categorical features for modeling.
- Compare several classifiers using a consistent test set.
- Pay close attention to how well each model detects bad-risk cases.
- Review model errors and document the project’s limits.

## 📊 Dataset

The project uses the [German Credit dataset from Kaggle](https://www.kaggle.com/datasets/benjaminmcgregor/german-credit-data-set-with-credit-risk/data).

The current prepared dataset contains **954 records** and **9 applicant features**, including age, sex, job, housing, savings, checking-account status, credit amount, loan duration, and loan purpose.

### Target labels

| Source label | Meaning | Project label |
|---:|---|---:|
| `1` | Good credit risk | `0` |
| `2` | Poor/bad credit risk | `1` |

The dataset has **665 good-risk records (69.7%)** and **289 bad-risk records (30.3%)**. The `Saving accounts` and `Checking account` features contain missing values. The preprocessing workflow imputes missing values using statistics learned from the training data.

## 🧪 Model comparison

The table below summarizes the saved predictions for the **191-row test set**. Precision, recall, and F1 are for the **bad-risk class (`1`)**. Predictions use a 0.50 threshold.

| Model | Accuracy | Bad-risk precision | Bad-risk recall | Bad-risk F1 |
|---|---:|---:|---:|---:|
| Decision Tree | 52.9% | 36.7% | **75.9%** | **49.4%** |
| Logistic Regression | 62.8% | 42.2% | 60.3% | **49.6%** |
| Random Forest | 62.3% | 40.5% | 51.7% | 45.5% |
| XGBoost | 69.1% | 48.9% | 37.9% | 42.7% |
| LightGBM | 71.2% | 53.8% | 36.2% | 43.3% |
| CatBoost | 70.2% | 51.7% | 25.9% | 34.5% |
| SVM | **73.8%** | **75.0%** | 20.7% | 32.4% |
| KNN | 69.6% | 50.0% | 8.6% | 14.7% |

> **How to read this:** Recall measures the share of actual bad-risk cases the model catches. Precision measures how many cases predicted as bad risk are actually bad risk. The Decision Tree catches the most bad-risk cases in this saved test run, while the SVM has the highest accuracy and precision. No final model has been selected.

These are preliminary results from one train/test split. They are useful for exploration, but should not be treated as a final ranking. Model and threshold selection should be based on validation results from the training data, followed by a final evaluation on an untouched test set.

## 🧭 Workflow

```text
📁 Raw data
   ↓
🔎 Data quality and exploration
   ↓
🧹 Train/test split and preprocessing
   ↓
🤖 Model experiments
   ↓
📏 Shared metrics and error analysis
   ↓
🚧 Prototype (planned)
```

The preprocessing workflow uses median imputation and scaling for numeric features, and most-frequent imputation and one-hot encoding for categorical features. The transformer is fit on training data and applied to test data.

## 🗂️ Repository map

```text
data/
├── raw/                    Original dataset
├── in-between/             Binary target labels
└── processed/              Prepared train/test features and labels

docs/                       Project notes and definitions

notebooks/
├── 01_data_quality.ipynb
├── 02_eda.ipynb
├── 03_preprocessing.ipynb
├── model_metrics.ipynb
└── models/
    ├── 01_logisticRegression.ipynb
    ├── 02_knn.ipynb
    ├── 03_svm.ipynb
    ├── 04_catboost.ipynb
    ├── 05_decisionTree.ipynb
    ├── 06_randomForest.ipynb
    ├── 07_xgboost.ipynb
    └── 08_lightGM.ipynb

reports/
├── figures/                EDA and model charts
└── predictions/            Per-model test predictions

src/                        Reusable project code
requirements.txt            Project dependencies
```

## 🚀 Getting started

Use the project’s Python environment and install the listed dependencies:

```bash
python -m pip install -r requirements.txt
```

Run the notebooks in this order:

1. `01_data_quality.ipynb`
2. `02_eda.ipynb`
3. `03_preprocessing.ipynb`
4. Run the model notebooks in `notebooks/models/`
5. Run `notebooks/model_metrics.ipynb` to compare the saved prediction files

## 🛠️ Prototype plan

The planned prototype will accept applicant details, allow some fields to be left blank, and return a model prediction. Before using it, the project needs a selected and validated model, a saved preprocessing transformer, and a saved model artifact. Missing or blank fields should be passed through the same training-fitted imputer used during model development.

The prototype is for demonstration and learning only. It should not present its output as a real lending decision.

## ⚠️ Limitations and responsible use

- The dataset is small and may not represent other applicants, lenders, or time periods.
- The two risk classes are unevenly represented.
- A single test split can produce unstable results, especially for bad-risk recall.
- Observed feature relationships do not prove cause and effect.
- A model prediction should never be the sole basis for a real credit decision.

## 👥 Contributors

<h3 align="center">🪐 Our Team in Orbit</h3>

<table align="center" border="0">
  <tr>
    <td align="center">
      <img src="https://avatars.githubusercontent.com/u/223609195?v=4" width="68" height="68" style="border-radius:50%;vertical-align:middle;">
      &nbsp;<strong>Ayush</strong>
    </td>
    <td width="90"></td>
    <td align="center">
      <img src="https://avatars.githubusercontent.com/u/324847143?v=4" width="68" height="68" style="border-radius:50%;vertical-align:middle;">
      &nbsp;<strong>Somya</strong>
    </td>
  </tr>
  <tr>
    <td colspan="3" align="center"><br>|────\\\\\\\\\\\\\\\\\\\\\\\\\────[ 💳 Credit Risk ]────////////////////////////────|<br><br></td>
  </tr>
  <tr>
    <td align="center">
      <img src="https://avatars.githubusercontent.com/u/251821799?v=4" width="68" height="68" style="border-radius:50%;vertical-align:middle;">
      &nbsp;<strong>Prateeksya</strong>
    </td>
    <td width="90"></td>
    <td align="center">
      <img src="https://avatars.githubusercontent.com/u/359433064?v=4" width="68" height="68" style="border-radius:50%;vertical-align:middle;">
      &nbsp;<strong>Jyoti</strong>
    </td>
  </tr>
</table>





## © Copyright and dataset attribution

© 2026 Ayush Saw and contributors. The project code, analysis, visualizations, and documentation are project materials.

The German Credit dataset was created by Hans Hofmann (1994) and is available from the [UCI Machine Learning Repository](https://doi.org/10.24432/C5NC77) under the [Creative Commons Attribution 4.0 International license](https://creativecommons.org/licenses/by/4.0/). This project uses a copy downloaded from [Kaggle](https://www.kaggle.com/datasets/benjaminmcgregor/german-credit-data-set-with-credit-risk). The dataset remains subject to its own source license; this project does not claim ownership of it.