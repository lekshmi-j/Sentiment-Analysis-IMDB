# Sentiment-Analysis-IMDB
Sentiment Analysis using TF-IDF and Logistic Regression

**Sentiment Analysis on IMDB Movie Reviews**

A complete end-to-end NLP sentiment analysis project using classical machine learning techniques.
This project demonstrates data preprocessing, feature engineering, model comparison, evaluation, interpretability, and improvement strategies on a real-world dataset.

**Project Overview**

The goal of this project is to classify movie reviews as Positive or Negative using supervised machine learning.

Dataset: IMDB Movie Reviews

Task: Binary Text Classification

Approach: TF-IDF + Machine Learning models

Focus: Strong baselines, interpretability, and evaluation

 Machine Learning Concepts Used

Supervised Learning (Binary Classification)

Text Preprocessing & Normalization

Tokenization (Word & N-grams)

Exploratory Data Analysis (EDA)

Feature Engineering with TF-IDF

Logistic Regression & Naive Bayes

Model Evaluation (Accuracy, Precision, Recall, F1)

Confusion Matrix & Error Analysis

Cross-Validation

Threshold Tuning

Model Interpretability (Feature Weights)

📂 Dataset

IMDB Movie Reviews Dataset

50,000 labeled movie reviews

Balanced classes:

0 → Negative

1 → Positive

Loaded using Hugging Face datasets

🔄 Project Pipeline
1️⃣ Data Loading

Loaded training and test splits

Inspected dataset schema and labels

2️⃣ Text Preprocessing

Lowercasing

Removing punctuation & numbers

Stopword removal

Clean text generation

3️⃣ Exploratory Data Analysis (EDA)

Class distribution analysis

Review length statistics

Vocabulary and word frequency analysis

Class-wise word comparison (positive vs negative)

4️⃣ Feature Engineering

TF-IDF Vectorization

Unigrams + Bigrams

Document frequency filtering

Experimented with:

Trigrams

Character n-grams

5️⃣ Model Training

Logistic Regression (main model)

Naive Bayes (baseline comparison)

6️⃣ Model Evaluation

Accuracy

Precision, Recall, F1-score

Confusion Matrix visualization

Cross-validation for stability

7️⃣ Interpretability & Error Analysis

Extracted top positive & negative words

Analyzed misclassified reviews

Studied failure cases (sarcasm, mixed sentiment)

8️⃣ Threshold Tuning

Used prediction probabilities

Adjusted decision threshold to control precision–recall tradeoff

📊 Results
Model	Accuracy
Logistic Regression	~0.89
Naive Bayes	~0.86

Logistic Regression consistently outperformed Naive Bayes and provided better interpretability.
Technologies Used

Python

NumPy, Pandas

scikit-learn

NLTK

Hugging Face datasets

Matplotlib, Seaborn

🚀 Future Improvements

Use Pipeline and GridSearchCV

Try advanced classifiers (SVM, XGBoost)

Implement transformer models (BERT)

Deploy as a REST API

Add inference on custom user input

🎯 What This Project Demonstrates

✔ End-to-end ML workflow
✔ Strong NLP fundamentals
✔ Model comparison & evaluation
✔ Interpretability & debugging
✔ Interview-ready ML reasoning

Author-Lekshmi Jyothish
