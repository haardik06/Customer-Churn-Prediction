# Customer Churn Prediction using Logistic Regression

## AI-ML Internship Assignment - 2

---

## Student Information

**Name:** Hardik Verma

**Registration Number:** 23BAI10915

**Application Number:** IN26009808

**Internship Batch:** MPOnline – AI/ML Internship Batch 2(B) – Nishant Srivastava (6:00 PM – 8:00 PM, Monday to Friday)

**Email:** vhardik536@gmail.com

**College email:** hardik.23bai10915@vitbhopal.ac.in

**College Name:** VIT Bhopal University

---

# Objective

The objective of this project is to develop a Machine Learning model using Logistic Regression to predict whether a telecom customer is likely to churn based on demographic information and service usage. The project demonstrates the complete machine learning workflow, including data preprocessing, model training, prediction, and performance evaluation.

---

# Dataset Link

This repository does **not** include the dataset, as per the internship assignment instructions.

Dataset Name:

**Telco Customer Churn Dataset**

Kaggle Link:

https://www.kaggle.com/datasets/blastchar/telco-customer-churn

---

# How to Download the Dataset

1. Open the Kaggle dataset link.
2. Sign in to your Kaggle account.
3. Click on **Download**.
4. Extract the downloaded ZIP file.
5. Locate the CSV file:

```
WA_Fn-UseC_-Telco-Customer-Churn.csv
```

---

# How to Run the Notebook in Google Colab

1. Open **Assignment-2.ipynb** in Google Colab.

2. Run the first upload cell:

```python
from google.colab import files

uploaded = files.upload()
```

3. A file picker will appear.

4. Select:

```
WA_Fn-UseC_-Telco-Customer-Churn.csv
```

5. After uploading, run the remaining notebook cells from top to bottom.

---

# Libraries Used

The following Python libraries were used in this project:

- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

---

# Methodology

The project follows a complete Machine Learning pipeline:

### 1. Data Loading

- Loaded the Telco Customer Churn dataset using Pandas.

### 2. Data Understanding

- Displayed the first five records.
- Identified numerical features.
- Identified categorical features.
- Identified the target variable.

### 3. Data Preprocessing

- Checked for missing values.
- Converted the `TotalCharges` column into numeric format.
- Replaced missing values using the median.
- Removed the `customerID` column.
- Encoded categorical variables using Label Encoding.
- Split the dataset into 80% training data and 20% testing data.

### 4. Model Development

- Built a Logistic Regression model.
- Trained the model using the training dataset.
- Predicted customer churn on the testing dataset.

### 5. Model Evaluation

The model was evaluated using:

- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix

### 6. Conclusion

The final observations and conclusions were recorded based on the model's performance.

---

# Results

The Logistic Regression model was successfully trained and evaluated on the Telco Customer Churn dataset.

The model achieved good performance in predicting customer churn using customer demographic information and service-related features.

Evaluation was performed using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

The model correctly classified the majority of customer records and provided a strong baseline solution for binary classification.

---

# Conclusion

This project successfully demonstrates customer churn prediction using Logistic Regression. The dataset was cleaned, preprocessed, and transformed before training the model. The evaluation metrics indicate that Logistic Regression performs well for this binary classification problem and provides meaningful insights into customer churn behavior. Features such as tenure, monthly charges, contract type, and internet service play an important role in predicting customer churn. However, Logistic Regression assumes a linear relationship between the features and the target variable, which may limit its performance on more complex datasets. More advanced machine learning models can be explored in the future to improve prediction accuracy.

---

# Project Structure

```
Customer-Churn-Prediction/
│
├── Assignment-2.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

---

# Note

The dataset has **not been uploaded** to this repository in accordance with the internship assignment instructions. Please download it from the Kaggle link provided above before running the notebook.

---

## Author

**Hardik Verma**

Registration Number: **23BAI10915**

Application Number: **IN26009808**

Email: **vhardik536@gmail.com**