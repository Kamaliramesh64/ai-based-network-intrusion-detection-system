
<div align="center">

<img src="assets/nids-banner.svg" width="100%" alt="AI-Based Network Intrusion Detection System">

### AI-Powered Network Security | NSL-KDD Dataset

![Domain](https://img.shields.io/badge/Domain-Cybersecurity-00D4FF?style=for-the-badge)
![AI](https://img.shields.io/badge/Technology-Machine%20Learning-5271FF?style=for-the-badge)
![Dashboard](https://img.shields.io/badge/Interface-Streamlit-FF4B4B?style=for-the-badge)
![Dataset](https://img.shields.io/badge/Dataset-NSL--KDD-00A896?style=for-the-badge)

**DETECT • CLASSIFY • ALERT**

</div>

---

## 🛡️ Project Overview

Network security threats continue to evolve, making the identification of suspicious network activities an important part of cybersecurity.

This project presents an **AI-Based Network Intrusion Detection System (NIDS)** that analyses network traffic and classifies activities into normal and potentially malicious categories using machine learning techniques.

The system uses the **NSL-KDD dataset** to train and evaluate multiple machine learning models. An interactive Streamlit dashboard provides simulated live traffic monitoring, intrusion alerts, model evaluation and downloadable PDF reports.

## 🎯 Project Objectives

- Analyse network traffic using machine learning techniques.
- Distinguish normal network activity from potential intrusions.
- Classify detected attacks into different categories.
- Compare the performance of multiple machine learning models.
- Develop an interactive dashboard for network security monitoring.
- Explore alert thresholds and the trade-off between detection rates and false alarms.

## 🧠 Machine Learning Models

The project explores three classification algorithms:

| Algorithm | Purpose |
|---|---|
| Random Forest | Ensemble-based intrusion classification |
| XGBoost | Gradient boosting-based classification |
| Support Vector Machine (SVM) | Classification using decision boundaries |

**Model optimization:** GridSearchCV is used for Random Forest hyperparameter tuning.

**Feature selection:** Mutual Information is used to select 30 features.

## 📂 Dataset

**Dataset:** NSL-KDD

The project uses:

- `KDDTrain+` — Training dataset.
- `KDDTest+` — Testing dataset.

The dataset supports the classification of network traffic into five categories:

| Traffic Category | Description |
|---|---|
| Normal | Legitimate network activity |
| DoS | Denial of Service |
| Probe | Network scanning and probing |
| R2L | Remote to Local attacks |
| U2R | User to Root attacks |

## ⚙️ System Workflow

<div align="center">

**NSL-KDD Dataset**

⬇️

**Data Preprocessing**

⬇️

**Feature Selection – 30 Features**

⬇️

**Machine Learning Model Training**

⬇️

**Model Evaluation & Comparison**

⬇️

**Best Model Selection**

⬇️

**Streamlit Monitoring Dashboard**

⬇️

**Intrusion Alerts & PDF Reports**

</div>

## 📊 Model Evaluation

The system evaluates model performance using classification metrics and visualizations.

### Model Comparison
[📊 View Model Comparison Results](results/model_comparison.csv)

### Model Performance Results

The following table presents the validation and test performance of the three evaluated machine learning models.

| Model | Test Accuracy | Precision (Macro) | Recall (Macro) | F1-Score (Macro) | Detection Rate |
|---|---:|---:|---:|---:|---:|
| Random Forest | 74.15% | 76.13% | 47.28% | 47.29% | 58.37% |
| **XGBoost** | **77.31%** | **77.95%** | **53.92%** | **55.62%** | **64.65%** |
| SVM (Linear) | 71.49% | 61.99% | 50.50% | 49.35% | 60.54% |

### Key Findings

- XGBoost achieved the highest test accuracy of **77.31%**.
- XGBoost achieved the highest macro F1-score of **55.62%**.
- Random Forest recorded the lowest false positive rate of **2.64%**.
- SVM recorded the lowest prediction latency of **3.52 ms per record**.

**Best Overall Test Performance:** XGBoost, based on test accuracy and macro F1-score.



### Confusion Matrix

<div align="center">
<img src="results/confusion_matrix.png" width="85%" alt="Confusion matrix">
</div>

### Feature Importance

<div align="center">
<img src="results/feature_importance.png" width="85%" alt="Feature importance">
</div>

### Streamlit Dashboard

<div align="center">
<img src="results/dashboard_screenshot.png" width="90%" alt="NIDS Streamlit Dashboard">
</div>

## 🖥️ Interactive Streamlit Dashboard

The project includes an interactive dashboard with four main sections:

### 1. Live Traffic Monitor
- Simulated live network traffic using KDDTest+.
- Detection summaries and monitoring KPIs.
- Traffic distribution and risk indicators.
- Filterable intrusion alert log.
- Alert inspection.

### 2. Model Performance
- Model evaluation and comparison.
- Classification performance visualizations.

### 3. Dataset Analysis
- Dataset information and traffic categories.
- Network traffic exploration.

### 4. How It Works
- Explanation of the detection workflow.

<div align="center">
<img src="results/dashboard_screenshot.png" width="95%" alt="NIDS Streamlit Dashboard">
</div>

## 🚨 Intrusion Detection & Alert System

The system identifies potentially suspicious network activity and generates alerts for analyst review.

- Attack categories are mapped to risk levels.
- Risk level combines class severity with model confidence.
- Alert thresholds can be adjusted to explore detection-rate and false-alarm trade-offs.
- Alerts are saved to `logs/alerts_log.csv`.

**Important:** The system generates alerts for review. It does not automatically block network traffic.

## 📈 Alert Threshold Analysis

The project includes a threshold analysis module that explores the relationship between:

- Detection rate
- False alarm rate
- Alert sensitivity

This supports the evaluation of detection sensitivity and alert generation behaviour.

## 🧪 Methodology & Validation

The implementation incorporates the following evaluation practices:

- Scaler, encoder and feature selector are fitted using the training portion only to prevent data leakage.
- Model selection is performed using a validation split from KDDTrain+.
- The selected model is evaluated on KDDTest+.
- KDDTest+ contains attack types that are not present in the training data, which can result in lower testing performance compared with validation performance.

## 🛠️ Technology Stack

| Category | Tools & Technologies |
|---|---|
| Programming Language | Python |
| Machine Learning | Scikit-learn, XGBoost |
| Data Processing | Pandas, NumPy |
| Feature Selection | Mutual Information |
| Model Optimization | GridSearchCV |
| Dashboard | Streamlit |
| Visualization | Matplotlib |
| Reporting | PDF Report Generation |
| Dataset | NSL-KDD |

## 📁 Project Structure

```text
ai-based-network-intrusion-detection-system/
│
├── assets/
│   └── nids-banner.svg
│
├── data/
│   ├── KDDTrain+...
│   └── KDDTest+...
│
├── results/
│   ├── model_comparison.csv
│   ├── metrics.json
│   ├── confusion_matrix.png
│   ├── feature_importance.png
│   └── dashboard_screenshot.png
│
├── app.py
├── common.py
├── train.py
├── report.py
├── tradeoff.py
├── requirements.txt
├── DEPLOY.md
└── NIDS_results_report.pdf
```

## 🚀 Installation & Execution

### Prerequisites

- Python installed
- pip package manager
- Project files and NSL-KDD dataset

### 1. Clone the Repository

```bash
git clone https://github.com/Kamaliramesh64/ai-based-network-intrusion-detection-system.git
```

### 2. Navigate to the Project Directory

```bash
cd ai-based-network-intrusion-detection-system
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Train the Models

```bash
python train.py
```

This performs preprocessing, feature selection, model training, evaluation and model selection.

### 5. Launch the Dashboard

```bash
streamlit run app.py
```

The dashboard replays KDDTest+ as simulated live network traffic.

## 🔮 Future Scope

- Integration with real-time network traffic monitoring.
- Exploration of additional intrusion detection algorithms.
- Improved detection of previously unseen attack patterns.
- Advanced alert prioritization and security analytics.
- Integration with automated security monitoring platforms.

## 📚 Dataset Reference

Tavallaee, M., Bagheri, E., Lu, W., & Ghorbani, A. A. (2009). *A Detailed Analysis of the KDD CUP 99 Data Set.* Proceedings of the Second IEEE International Conference on Computational Intelligence for Security and Defense Applications.

---

<div align="center">

### 🔐 Detect. Analyse. Secure.

*Artificial Intelligence • Machine Learning • Cybersecurity*

**Academic AI Capstone Project**

</div>
