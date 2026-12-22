Credit Risk Modeling and Analysis
📌 Project Overview

This project focuses on developing a Credit Scoring and Underwriting System using Machine Learning techniques.

The objective is to analyze historical customer data and predict whether a loan applicant represents a Good Risk or Bad Risk.

The project also demonstrates how predicted risk probabilities can be converted into practical loan approval decisions.

📂 Dataset
Dataset Name: German Credit Dataset
CSV File: german_credit_data.csv
Total Records: 1,000 applicants
Total Attributes: 21
Target Variable: Risk
Original Target Column: kredit
🛠️ Technologies & Libraries Used
Python
Jupyter Notebook
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
📊 Project Workflow
Importing Required Libraries
Loading the German Credit Dataset
Data Exploration and Analysis
Target Variable Preparation
Feature Selection
Train-Test Split (70% Training and 30% Testing)
Building Classification Models
Model Evaluation using Accuracy and AUC
Decision Tree Visualization
Random Forest Feature Importance Analysis
Developing a Loan Underwriting Decision System
📌 Selected Features

The following six features are used for credit risk prediction:

Feature	Description
laufzeit	Loan duration
hoehe	Loan amount
rate	Installment rate
alter	Applicant's age
bishkred	Existing credits at the bank
pers	Number of dependents
🤖 Machine Learning Models

Three classification algorithms are implemented:

Logistic Regression – Traditional credit scoring approach.
Decision Tree Classifier – Rule-based decision-making model.
Random Forest Classifier – Ensemble learning model using multiple decision trees.
📈 Model Performance

According to the notebook:

Model	Accuracy	AUC
Logistic Regression	69.0%	0.64
Decision Tree	62.3%	Not reported
Random Forest	71.3%	0.67

Best Performing Model: Random Forest Classifier.

🔍 Feature Importance

The Random Forest model identifies the following important factors:

Feature	Importance
Loan Amount (hoehe)	33.5%
Loan Duration (laufzeit)	29.3%
Age (alter)	21.1%
Other selected features	Lower contribution
🏦 Loan Underwriting Decision System

A simple decision rule is developed using the Random Forest predicted probability:

Below 30%: Approve – Standard Rate
30% to 50%: Approve – Higher Rate / Lower Limit
Above 50%: Reject or Manual Review

This demonstrates how Machine Learning predictions can support lending decisions.

📁 Project Structure
text
Credit-Risk-Modeling-and-Analysis/
│
├── Lab_2_1_Credit_Risk_Modeling_Analysis.ipynb
├── german_credit_data.csv
└── README.md

🚀 How to Run the Project
Clone the repository:
bash
git clone YOUR_REPOSITORY_URL

Install the required libraries:
bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter

Keep the CSV dataset in the same project folder.
Update the dataset path:
python
df = pd.read_csv('german_credit_data.csv')

Start Jupyter Notebook:
bash
jupyter notebook

Open the notebook and run all cells.
🎯 Project Objective

To understand how Machine Learning can be applied in banking and financial services to evaluate borrower creditworthiness, identify potential credit risks, and support loan underwriting decisions.

👩‍💻 Author

Misha Hindocha
