Customer Purchase Prediction - Decision Tree Classifier
📖 Project Overview

This project involves building an end-to-end machine learning model to predict whether a customer will subscribe to a bank's term deposit. The goal was to practice the full data science workflow, from data cleaning and exploration to model building, tuning, and evaluation. This was completed as Task 3 during my internship at Skill Craft Technology.

📊 Dataset

The dataset used is the Bank Marketing Dataset from the UCI Machine Learning Repository. It contains information about bank clients, including demographics, past campaign interactions, and economic indicators, along with the final subscription outcome.

🛠️ Tools & Libraries

Language: Python

Libraries: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

Environment: Google Colab

📈 Analysis & Findings

The project followed a complete machine learning pipeline:

Data Cleaning: Handled 'unknown' values, which were treated as missing data, and ensured the dataset was ready for analysis.

Exploratory Data Analysis (EDA): Visualized feature distributions and their relationships with the subscription outcome to gather initial insights.

Data Preprocessing: Encoded categorical features into a numerical format using one-hot encoding for model compatibility.

Modeling & Tuning: Trained a Decision Tree Classifier and optimized its hyperparameters using GridSearchCV to achieve the best performance.

Evaluation: Assessed the final model using a classification report, confusion matrix, and ROC/AUC score to verify its predictive power.

Key Findings:

Model Performance: The tuned model can reliably predict customer subscriptions, providing a valuable tool for targeted marketing.

Key Predictors: Feature importance analysis revealed that call duration, the outcome of the previous campaign (poutcome), and economic factors like the euribor3m rate were the most influential factors.

Marketing Insights: The model provides a data-driven approach to identify and target high-potential customers, which can significantly improve marketing campaign efficiency and ROI.

🚀 How to Run

Clone this repository to your local machine.

Install the required libraries using pip install -r requirements.txt.

Open the .py or .ipynb notebook file in a Jupyter environment or Google Colab and run the cells sequentially.
