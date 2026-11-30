# Evaluating the Impact of Feature Selection Techniques on Machine Learning-Based Network Intrusion Detection

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange?logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data-150458?logo=pandas&logoColor=white)
![Dataset](https://img.shields.io/badge/Dataset-CIC--IDS2017-green)

This repository contains the research paper, the full Python experiment pipeline, and the result graphs for a study comparing **six feature selection techniques** across **five machine learning classifiers** for Network Intrusion Detection Systems (NIDS) using the **CIC-IDS2017** dataset.

Each selector keeps **35 of 70** eligible features (a 50% reduction). Every selected set is compared against the same classifier trained on all 70 features. Detection quality and computational cost are both measured.

📄 **Paper:** [`Feature_Selection_Techniques.pdf`](Feature%20Selection%20Techniques%20paper/Feature_Selection_Techniques.pdf)

---

## 👥 Authors

| Name | Affiliation |
|------|-------------|
| Mahmodul Hasan | Department of Computer Science, American International University-Bangladesh (AIUB) |
| Nabilah Farha | Department of Computer Science, AIUB |
| Sifat Al Muqtadir | Department of Computer Science, AIUB |
| S M Abdullah Shafi | Department of Computer Science, AIUB |

---

## 🔑 Key Findings

- **Best overall F1-score: 0.998343.** Random Forest with Random Forest (Gini) importance feature selection, slightly above its 70-feature baseline (0.998189).
- **Cutting features by 50% costs almost nothing for 4 of 5 classifiers.** With their best selector, Random Forest and Decision Tree stayed essentially unchanged, KNN improved, and Logistic Regression improved.
- **L1 regularization was the best selector on average.** It was the only method whose cross-classifier average F1 (0.9851) beat the baseline (0.9845). It also gave the largest average training-time reduction (63.02%).
- **Logistic Regression + L1:** F1 rose by **1.184 percentage points** (0.954940 → 0.966782) while training time fell by **45.2%**.
- **Linear SVM + L1:** training time fell by **83.6%** (15,665.63 s → 2,570.19 s) for a loss of less than one F1 percentage point. Linear SVM was the only classifier where no selector matched the baseline.
- **KNN + RF importance:** F1 rose by **0.311 percentage points** (0.994905 → 0.998014) and prediction time fell by **29.3%**.
- **No single selector suits every model.** L1 works best for linear models, RF importance for tree-based and distance-based models. Chi-Square was the weakest choice for linear and distance-based models on these continuous flow features.

---

## 🧪 Experimental Design

| Component | Specification |
|-----------|---------------|
| Dataset | CIC-IDS2017 (MachineLearningCVE flow CSVs), Canadian Institute for Cybersecurity, UNB |
| Raw merged records | 2,830,743 |
| Cleaning | 308,381 exact duplicate rows and 1,564 rows with infinite/missing rate values removed |
| Working data | **2,520,798 records**, **15 classes** (1 benign + 14 attack classes) |
| Features | 78 input columns → **70 eligible** (constant / zero-variance columns removed) → **35 selected** per method |
| Train / test split | Stratified **80 : 20**, `random_state = 42` (2,016,638 train / 504,160 test) |
| Scaling | `StandardScaler`, fitted on the training set only, used for Logistic Regression, Linear SVM and KNN |
| Feature selectors | 3 filter, 1 wrapper, 2 embedded |
| Classifiers | Random Forest, Decision Tree, KNN, Linear SVM, Logistic Regression |
| Conditions | 6 selectors × 5 classifiers + 5 full-feature baselines = **35 runs** |
| Metrics | Accuracy, Precision, Recall, **F1-score (weighted, primary)**, training time, prediction time |

### Feature Selection Methods

| Category | Method | How the 35 features were chosen |
|----------|--------|----------------------------------|
| Filter | Mutual Information | `mutual_info_classif`: top 35 by estimated dependency with the label |
| Filter | ANOVA F-value | `f_classif`: top 35 by between-class vs within-class variance |
| Filter | Chi-Square | `chi2` on features shifted to non-negative values: top 35 scores |
| Wrapper | Recursive Feature Elimination (RFE) | Logistic Regression (L2) base estimator, standardized features, removing 1 feature per step down to 35 |
| Embedded | L1 regularization | One-vs-Rest L1 Logistic Regression (`saga`, C = 1.0): ranked by max absolute coefficient across classes |
| Embedded | Random Forest Gini importance | 100-tree Random Forest: top 35 by impurity-based importance |

All selectors are fitted on the **training set only**. The same 35-feature subset from each selector is then given to all five classifiers.

### Classifiers

| Type | Model | Main settings |
|------|-------|---------------|
| Tree-based | Random Forest | 100 trees, Gini, `random_state = 42` |
| Tree-based | Decision Tree | Gini, `random_state = 42` |
| Distance-based | KNN | k = 5 |
| Linear | Linear SVM | `LinearSVC`, C = 1.0, `max_iter = 2000` |
| Linear | Logistic Regression | `saga` solver, `max_iter = 500` |

Hyperparameters are kept fixed across all feature sets. Any change in results therefore comes from the feature set, not from tuning.

---

## 📊 Results

### Weighted F1-score (all 35 conditions)

| Classifier | Baseline (70) | Mutual Info | ANOVA | Chi-Square | RFE | L1 | RF Importance |
|------------|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Random Forest | 0.9982 | 0.9981 | 0.9980 | 0.9973 | 0.9974 | 0.9982 | **0.9983** |
| Decision Tree | **0.9981** | 0.9980 | 0.9979 | 0.9970 | 0.9972 | 0.9980 | 0.9980 |
| KNN | 0.9949 | 0.9935 | 0.9979 | 0.9866 | 0.9942 | 0.9944 | **0.9980** |
| Linear SVM | **0.9763** | 0.9131 | 0.9479 | 0.9098 | 0.9262 | 0.9682 | 0.9529 |
| Logistic Regression | 0.9549 | 0.8990 | 0.9524 | 0.9032 | 0.9180 | **0.9668** | 0.9335 |

### Average F1 across all classifiers (baseline = 0.9845)

| Selector | L1 | ANOVA | RF Importance | RFE | Mutual Info | Chi-Square |
|----------|:---:|:---:|:---:|:---:|:---:|:---:|
| Avg. F1 (35 features) | **0.9851** | 0.9788 | 0.9762 | 0.9666 | 0.9603 | 0.9588 |
| Avg. training time reduction | **63.02%** | 50.79% | 50.87% | 58.56% | 53.71% | 33.96% |

### Computational performance of key selector–classifier pairs

| Classifier | Condition | Training time | Change | Prediction time | F1 |
|------------|-----------|--------------:|:------:|----------------:|:--:|
| Linear SVM | Baseline (70) | 15,665.6 s | — | 0.77 s | 0.9763 |
| Linear SVM | L1 (35) | 2,570.2 s | **−83.6%** | 0.11 s | 0.9682 |
| Logistic Regression | Baseline (70) | 3,889.5 s | — | 0.15 s | 0.9549 |
| Logistic Regression | L1 (35) | 2,130.4 s | **−45.2%** | 0.10 s | **0.9668** |
| Decision Tree | Baseline (70) | 225.5 s | — | 0.23 s | 0.9981 |
| Decision Tree | L1 (35) | 111.3 s | **−50.6%** | 0.12 s | 0.9980 |
| KNN | Baseline (70) | 4.4 s | — | 1,961.91 s | 0.9949 |
| KNN | RF Importance (35) | 0.4 s | — | 1,387.65 s (**−29.3%**) | **0.9980** |

KNN does almost no work during training, so nearly all of its cost is at prediction time. Even after reduction, its prediction cost is too high for real-time use without extra support such as approximate neighbour search.

### Per-classifier sensitivity to the selector

Random Forest and Decision Tree stay at about 0.997–0.998 with every selector, so tree-based models are robust to the choice of selector. Logistic Regression and Linear SVM change the most, dropping to about 0.90–0.91 with Chi-Square and Mutual Information and recovering with L1.

### All figures

| Figure | Description |
|--------|-------------|
| [`Graph_04_Confusion_Matrix.png`](Graphs_Final/Graph_04_Confusion_Matrix.png) | Confusion matrix: Random Forest with 35 selected features |
| [`Graph_01_Per_Class_F1_Random_Forest_Feature_Selection.png`](Graphs_Final/Graph_01_Per_Class_F1_Random_Forest_Feature_Selection.png) | Per-class F1: Random Forest with RF feature selection |
| [`Graph_02_Per_Class_F1_Random_Forest_35_Selected_Features.png`](Graphs_Final/Graph_02_Per_Class_F1_Random_Forest_35_Selected_Features.png) | Per-class F1: Random Forest with 35 selected features |
| [`Graph_03_Per_Class_Precision_Recall_Random_Forest_35_Selected_Features.png`](Graphs_Final/Graph_03_Per_Class_Precision_Recall_Random_Forest_35_Selected_Features.png) | Per-class precision and recall: Random Forest with 35 features |
| [`Graph_02_Feature_Space_Reduction.png`](Graphs_Final/Graph_02_Feature_Space_Reduction.png) | Feature space reduction (70 → 35) |
| [`graph_13_f1_heatmap.png`](Graphs_Final/graph_13_f1_heatmap.png) | Weighted F1 heatmap, all 35 conditions |
| [`graph_06_f1_before_after_feature_selection.png`](Graphs_Final/graph_06_f1_before_after_feature_selection.png) | Average F1 before vs after feature selection |
| [`Graph_F1_Trend_Across_Methods.png`](Graphs_Final/Graph_F1_Trend_Across_Methods.png) | Per-classifier F1 trajectory across selectors |
| [`Graph_Overall_Performance_Radar.png`](Graphs_Final/Graph_Overall_Performance_Radar.png) | Accuracy / Precision / Recall / F1 profile of each selector |
| [`graph_10_average_accuracy.png`](Graphs_Final/graph_10_average_accuracy.png) | Average accuracy per selector |
| [`graph_11_average_precision.png`](Graphs_Final/graph_11_average_precision.png) | Average precision per selector |
| [`graph_12_average_recall.png`](Graphs_Final/graph_12_average_recall.png) | Average recall per selector |
| [`graph_07_training_time_reduction.png`](Graphs_Final/graph_07_training_time_reduction.png) | Average training time reduction per selector |
| [`Graph_Training_Time_Heatmap.png`](Graphs_Final/Graph_Training_Time_Heatmap.png) | Training time heatmap (log scale) |
| [`Graph_Prediction_Time_Heatmap.png`](Graphs_Final/Graph_Prediction_Time_Heatmap.png) | Prediction time heatmap (log scale) |

---

## 📁 Repository Structure

```
NIDS_Research_Paper/
├── Feature Selection Techniques paper/
│   └── Feature_Selection_Techniques.pdf   # The research paper
├── Python/                                # Experiment pipeline (21 scripts)
│   ├── check_*.py                         # Raw data quality checks
│   ├── preprocess_cicids2017.py           # Merge + clean the 8 CIC-IDS2017 CSVs
│   ├── split_dataset.py                   # Stratified 80:20 split
│   ├── analyze_*.py                       # Feature inventory, statistics, correlation, class distribution
│   ├── create_baseline.py                 # 70-feature baseline set
│   ├── prepare_feature_selection.py       # Constant / highly-correlated feature report
│   ├── select_*.py                        # The six feature selection methods
│   ├── prepare_evaluation.py              # Builds the 7 feature sets (baseline + 6 × 35)
│   └── evaluate_models.py                 # Trains and evaluates all 35 conditions
├── Graphs_Final/                          # Result figures used in the paper
└── Review paper/                          # Related papers studied for the literature review
```

---

## ⚙️ Reproducing the Experiments

### 1. Requirements

```bash
pip install pandas numpy scikit-learn
```

The scripts were run with Python 3.12.

> ⚠️ The full experiment is computationally heavy. The working table has about 2.5 million rows, so expect several GB of RAM. The Linear SVM baseline alone took about 4.3 hours to train.

### 2. Get the dataset

Download the **MachineLearningCVE** CSV files of [CIC-IDS2017](https://www.unb.ca/cic/datasets/ids-2017.html). The dataset is not included in this repository. Place the files so the folder layout looks like this:

```
NIDS_Research_Paper/
├── MachineLearningCVE/      # the 8 raw CIC-IDS2017 CSV files
├── Processed_Data/          # create empty – cleaned + train/test CSVs go here
├── CSV/                     # create empty – rankings and results go here
└── Python/
```

### 3. Run the pipeline (in order)

| Step | Script(s) | Output |
|------|-----------|--------|
| 0 (optional) | `check_datatypes.py`, `check_missing.py`, `check_infinite.py`, `check_infinite_columns.py`, `check_cross_duplicates.py` | Console report on the raw CSVs |
| 1 | `preprocess_cicids2017.py` | `Processed_Data/cleaned_CICIDS2017.csv` |
| 2 | `split_dataset.py` | `train_CICIDS2017.csv`, `test_CICIDS2017.csv` |
| 3 | `analyze_features.py`, `analyze_feature_statistics.py`, `analyze_correlation.py`, `analyze_class_distribution.py` | `CSV/feature_inventory.csv`, `CSV/feature_statistics.csv`, `CSV/feature_correlation.csv` (\|r\| ≥ 0.90), class distribution CSVs |
| 4 | `create_baseline.py`, `prepare_feature_selection.py` | `CSV/baseline_features.csv` (70 features), `CSV/feature_selection_candidates.csv` |
| 5 | `select_mutual_information.py`, `select_anova.py`, `select_chi_square.py`, `select_rfe.py`, `select_l1.py`, `select_rf.py` | One score/ranking CSV per method in `CSV/` |
| 6 | `prepare_evaluation.py` | `CSV/evaluation_feature_sets.csv` |
| 7 | `evaluate_models.py` | `CSV/evaluation_results.csv` |

`evaluate_models.py` saves each result as soon as it finishes. If a long run is interrupted, running it again skips the completed conditions.

> **Path note:** Most scripts find their files relative to the repository root. Three scripts use bare file names in the current working directory instead:
> - `split_dataset.py`: run it from inside `Processed_Data/`.
> - `select_rf.py` and `select_rfe.py`: run them from a folder that contains `train_CICIDS2017.csv` and `baseline_features.csv`, then move the output (`rf_ranking.csv` / `rfe_ranking.csv`) into `CSV/`.

---

## ⚠️ Limitations

- Results come from **one dataset** (CIC-IDS2017), a **fixed 35-feature budget**, a **single train/test split**, and one hardware/software environment.
- The 35 conditions are configurations, not independent statistical replications.
- Weighted F1 can hide weak performance on rare attack classes. Per-class results and confusion matrices are reported for this reason.

## 🔭 Future Work

- Test different feature budgets to find the smallest subset with acceptable detection.
- Add gradient-boosted (XGBoost, LightGBM) and deep learning classifiers.
- Use time-based train/test partitioning to account for dependencies between flows.
- Validate the L1 and RF-importance results on newer benchmark datasets.

---

## 📚 Citation

If you use this work, please cite:

```bibtex
@unpublished{hasan2026featureselection,
  title  = {Evaluating the Impact of Feature Selection Techniques on Machine Learning Based Network Intrusion Detection},
  author = {Hasan, Mahmodul and Farha, Nabilah and Al Muqtadir, Sifat and Shafi, S M Abdullah},
  note   = {Department of Computer Science, American International University-Bangladesh (AIUB), Dhaka, Bangladesh},
  year   = {2026}
}
```

## 🙏 Acknowledgements

- The **Canadian Institute for Cybersecurity, University of New Brunswick**, for making the CIC-IDS2017 dataset publicly available.
- The faculty of the **Department of Computer Science and Engineering, AIUB**, for academic guidance and support.
- The open-source community behind **Python, scikit-learn, pandas and NumPy**.

This study did not receive any funding.
