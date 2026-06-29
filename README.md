# CHARMS-Cross-lingual-Harm-Analysis-Risk-Monitoring-Support
CHARMS 
Cross-lingual Harm Analysis, Risk Monitoring & Support System

A bilingual (English + Hinglish) cyberbullying detection and mental health harm prediction framework built for Indian social media context.


Overview
CHARMS is an NLP-based early warning system that goes beyond simple cyberbullying detection. It analyzes social media posts, predicts the mental health harm associated with detected cyberbullying, tracks cumulative risk over time, and suggests real-world interventions — all in both English and Hinglish.

Novel Contributions

Bilingual Detection — First system to combine English + Hinglish cyberbullying detection in a single model
Harm Mapping — Maps detected cyberbullying category to specific mental health outcomes (Depression, Anxiety, Social Withdrawal, Self Esteem)
Cumulative Early Warning Score — Tracks a user's exposure to cyberbullying over time and raises alerts before crisis hits
Intervention Suggestion — Automatically recommends actions and real Indian helpline resources based on detected harm type


Project Structure
CHARMS/
├── data/
│   ├── cyberbullying_tweets.csv       # Raw English dataset
│   ├── cleaned_data.csv               # Preprocessed dataset
├── model/
│   ├── model.pkl                      # English Logistic Regression model
│   ├── vectorizer.pkl                 # English TF-IDF vectorizer
│   ├── model_bilingual.pkl            # English + Hinglish model
│   └── vectorizer_bilingual.pkl       # Bilingual TF-IDF vectorizer
├── notebooks/
│   ├── 01_data_exploration.ipynb      # Dataset analysis and visualization
│   ├── 02_data_cleaning.ipynb         # Text preprocessing pipeline
│   ├── 03_model_training.ipynb        # 4 model comparison and selection
│   ├── 04_harm_prediction.ipynb       # Mental health harm mapping
│   ├── 05_hinglish.ipynb              # Hinglish dataset + bilingual model
│   └── 06_early_warning.ipynb         # Cumulative risk + intervention system

Notebooks Walkthrough
NotebookDescription01Exploratory data analysis — 47,692 tweets, 6 categories, balanced distribution02Text cleaning — remove URLs, mentions, hashtags, special characters03Train and compare Logistic Regression, Naive Bayes, Linear SVM, Decision Tree04Map cyberbullying type to mental health impact scores and visualize05Create Hinglish dataset, combine with English, train bilingual model06Simulate user post history, compute cumulative risk, suggest interventions

Model Performance
ModelAccuracyLogistic Regression81.15%Linear SVM80.97%Decision Tree75.90%Naive Bayes75.49%Bilingual Model (English + Hinglish)81.18%

Harm Mapping Framework
Cyberbullying TypeDepressionAnxietySocial WithdrawalSelf EsteemEthnicity85%75%90%50%Gender75%80%70%45%Religion70%65%80%60%Age65%60%75%55%Other60%65%70%50%

Early Warning Levels
Cumulative ScoreWarning LevelAction0 - 50LOWMonitor50 - 100MEDIUMAlert user100 - 200HIGHRecommend counseling200+CRITICALImmediate intervention

Dataset

English: Cyberbullying Classification Dataset — 47,692 tweets
Hinglish: Custom curated dataset — 30 annotated Hinglish sentences across 6 categories


Tech Stack
ComponentTechnologyLanguagePython 3.10ML LibraryScikit-learnNLPTF-IDF VectorizerData ProcessingPandas, NumPyVisualizationMatplotlib, SeabornNotebook EnvironmentJupyter (VS Code)

Installation
bashgit clone https://github.com/ananyaprashasti15ui/CHARMS-Cross-lingual-Harm-Analysis-Risk-Monitoring-Support-System-NITP-Summer-Internship-Project
cd CHARMS
pip install pandas numpy scikit-learn matplotlib seaborn nltk jupyter ipykernel

Future Scope

Expand Hinglish dataset with 1000+ annotated samples
Integrate transformer models (BERT, MuRIL) for better accuracy
Add explainability using LIME/SHAP
Real-time Twitter/Instagram API integration
Deploy as web application with Flask


Research Paper
This project is being prepared for submission as:

"CHARMS: A Cross-lingual Harm Analysis, Risk Monitoring and Support System for Cyberbullying Detection on Indian Social Media"


Support Resources
OrganizationContactiCall Helpline9152987821Vandrevala Foundation1860-2662-345Cyber Crime Portalcybercrime.gov.inNational Mental Health Helpline14416

