# CHARMS-Cross-lingual-Harm-Analysis-Risk-Monitoring-Support
# CHARMS
## Cross-lingual Harm Analysis, Risk Monitoring & Support System

A cross-lingual Natural Language Processing (NLP) framework for cyberbullying detection, mental health harm prediction, cumulative risk monitoring, and intervention recommendation in the Indian social media context.

---

# Overview

CHARMS (Cross-lingual Harm Analysis, Risk Monitoring & Support System) is an NLP-based early warning framework that extends conventional cyberbullying detection by estimating the potential psychological impact of abusive online interactions.

The framework identifies cyberbullying in both English and Hinglish social media posts, predicts associated mental health risks, monitors cumulative exposure over time, and recommends appropriate interventions based on the detected level of harm.

The project is designed specifically for multilingual Indian social media environments, where users frequently switch between English and Hinglish.

---

# Motivation

Most existing cyberbullying detection systems stop at classifying abusive content. However, prolonged exposure to cyberbullying can have severe psychological consequences including depression, anxiety, reduced self-esteem, and social withdrawal.

CHARMS aims to bridge this gap by introducing an early warning framework that not only detects cyberbullying but also estimates its possible mental health impact and recommends timely interventions.

---

# Key Contributions

- Cross-lingual cyberbullying detection for English and Hinglish text
- Mental health harm prediction based on detected cyberbullying categories
- Cumulative risk scoring using a user's historical exposure
- Early warning system for identifying high-risk users
- Intervention recommendation framework with Indian support resources

---

# Project Structure

```text
CHARMS/
│
├── data/
│   ├── cyberbullying_tweets.csv
│   └── cleaned_data.csv
│
├── model/
│   ├── model.pkl
│   ├── vectorizer.pkl
│   ├── model_bilingual.pkl
│   └── vectorizer_bilingual.pkl
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_model_training.ipynb
│   ├── 04_harm_prediction.ipynb
│   ├── 05_hinglish.ipynb
│   └── 06_early_warning.ipynb
│
└── README.md
```

---

# Workflow

```
Social Media Posts
        │
        ▼
Text Preprocessing
        │
        ▼
TF-IDF Feature Extraction
        │
        ▼
Cyberbullying Classification
        │
        ▼
Mental Health Harm Prediction
        │
        ▼
Cumulative Risk Assessment
        │
        ▼
Early Warning Generation
        │
        ▼
Intervention Recommendation
```

---

# Notebook Description

| Notebook | Description |
|-----------|-------------|
| 01_data_exploration.ipynb | Exploratory analysis of the cyberbullying dataset |
| 02_data_cleaning.ipynb | Text preprocessing and feature preparation |
| 03_model_training.ipynb | Training and comparison of machine learning models |
| 04_harm_prediction.ipynb | Mental health harm mapping and visualization |
| 05_hinglish.ipynb | Construction of bilingual dataset and model training |
| 06_early_warning.ipynb | Risk monitoring and intervention recommendation |

---

# Model Performance

| Model | Accuracy |
|--------|---------:|
| Logistic Regression | **81.15%** |
| Linear SVM | 80.97% |
| Decision Tree | 75.90% |
| Naive Bayes | 75.49% |
| Bilingual Model | **81.18%** |

Logistic Regression achieved the highest overall performance and was selected as the final baseline model. After incorporating Hinglish samples, the bilingual model maintained comparable performance while supporting multilingual classification.

---

# Harm Prediction Framework

The predicted cyberbullying category is mapped to likely psychological outcomes.

| Cyberbullying Category | Depression | Anxiety | Social Withdrawal | Self-Esteem |
|-------------------------|-----------:|---------:|------------------:|------------:|
| Ethnicity | 85% | 75% | 90% | 50% |
| Gender | 75% | 80% | 70% | 45% |
| Religion | 70% | 65% | 80% | 60% |
| Age | 65% | 60% | 75% | 55% |
| Other | 60% | 65% | 70% | 50% |

---

# Early Warning Framework

A cumulative risk score is computed using a user's history of detected cyberbullying.

| Score Range | Risk Level | Recommended Action |
|-------------|------------|--------------------|
| 0–50 | Low | Continue monitoring |
| 51–100 | Moderate | Notify the user |
| 101–200 | High | Recommend professional counselling |
| Above 200 | Critical | Immediate intervention |

---

# Dataset

### English Dataset

- Cyberbullying Classification Dataset
- 47,692 annotated tweets
- Six cyberbullying categories

### Hinglish Dataset

- Custom annotated dataset
- 30 manually labelled Hinglish sentences
- Combined with English dataset for bilingual training

---

# Technologies Used

| Component | Technology |
|-----------|------------|
| Programming Language | Python 3.10 |
| Machine Learning | Scikit-learn |
| Feature Extraction | TF-IDF Vectorizer |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Development Environment | Jupyter Notebook |

---

# Installation

```bash
git clone https://github.com/ananyaprashasti15ui/CHARMS-Cross-lingual-Harm-Analysis-Risk-Monitoring-Support-System-NITP-Summer-Internship-Project.git

cd CHARMS-Cross-lingual-Harm-Analysis-Risk-Monitoring-Support-System-NITP-Summer-Internship-Project

pip install pandas numpy scikit-learn matplotlib seaborn nltk jupyter ipykernel
```

---

# Future Work

- Expand the Hinglish corpus with over 1,000 annotated samples
- Integrate transformer-based models such as BERT, IndicBERT and MuRIL
- Add explainable AI using LIME and SHAP
- Deploy the framework as a web application
- Integrate real-time social media APIs
- Develop a dashboard for mental health monitoring

---

# Research

This project is being prepared for submission as:

**CHARMS: A Cross-lingual Harm Analysis, Risk Monitoring and Support System for Cyberbullying Detection on Indian Social Media**

---

# Support Resources

| Organization | Contact |
|--------------|---------|
| iCall | +91 9152987821 |
| Vandrevala Foundation | 1860-2662-345 |
| National Mental Health Helpline (Tele-MANAS) | 14416 |
| National Cyber Crime Portal | https://cybercrime.gov.in |

