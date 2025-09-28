# Task 5: Data Science Example – Text Classification on Consumer Complaint Dataset

**This is the fifth task in my assignment submission.**

---

## Task Overview

This project involves performing text classification on the [Consumer Complaint Database](https://catalog.data.gov/dataset/consumer-complaint-database). The objective is to categorize complaint texts into the following labels:
- **0** Credit reporting, repair, or other
- **1** Debt collection
- **2** Consumer Loan
- **3** Mortgage

---

## Steps Followed

### 1. Exploratory Data Analysis (EDA) and Feature Engineering

- Loaded the consumer complaint dataset and inspected key features relevant for classification.
- Analyzed text distribution, frequency of complaint types, and null values.
- Engineered features such as length of complaint, presence of keywords, and cleaned labels.

### 2. Text Pre-Processing

- Lowercased and removed punctuation from text.
- Applied tokenization, stopword removal, and optional stemming/lemmatization.
- Cleaned missing or empty text entries for quality data preparation.

### 3. Model Selection (Multi-Classification)

- Compared several models including Logistic Regression, Naive Bayes, and Random Forest.
- Used TF-IDF and CountVectorizer to convert text into numerical features for classification models.

### 4. Model Performance Comparison

- Evaluated each model using accuracy, precision, recall, and F1-score.
- Used stratified data splits for balanced evaluation across all categories.

### 5. Model Evaluation

- Detailed confusion matrix and classification reports for the final model.
- Interpreted metrics to determine strengths and weaknesses in classification.

### 6. Prediction

- Provided sample predictions on test set complaints and compared predicted labels with ground truth.

---

## Screenshots

**Each screenshot includes my name and current date/time, as per requirements.**  
*(Replace the image paths with your own screenshots)*

### 1. Data Analysis and Feature Engineering
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/58592f71-96ab-4607-bad6-6af848e3c743" />


### 2. Text Preprocessing Example
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/8089013b-13e1-4423-b1e5-c0293a8c9be7" />


### 3. Model Comparison Table
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/66961a3f-3ec3-48a0-8931-919b47d90189" />


### 4. Evaluation Metrics and Confusion Matrix
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/7fff9207-2f8d-43d2-8552-5fd729eff63e" />


### 5. Sample Predictions
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/ad5469e0-4171-4099-835e-f138e918bb9b" />


---


