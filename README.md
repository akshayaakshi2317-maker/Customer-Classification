
# Customer Classification Using Logistic Regression

## Project Overview
This project is used to predict whether a customer will leave a company or continue using its services. It uses the Logistic Regression algorithm for customer churn prediction.

## Objective
- Load the customer dataset.
- Select suitable customer features.
- Preprocess categorical data.
- Train a Logistic Regression model.
- Predict customer churn.
- Calculate model accuracy.

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Dataset
**Dataset:** Telco Customer Churn Dataset

Features Used:
- Tenure
- Monthly Charges
- Total Charges
- Contract
- Internet Service
- Payment Method

Target Variable: Churn

## Algorithm Used
**Logistic Regression**

Logistic Regression is a supervised Machine Learning algorithm used for classification.

- 0 – Customer will not leave.
- 1 – Customer will leave (Churn).

## Project Workflow
1. Import Libraries
2. Load Dataset
3. Check Dataset Information
4. Select Features and Target
5. Data Preprocessing
6. Split Dataset into Training and Testing Data
7. Train Logistic Regression Model
8. Predict Customer Churn
9. Calculate Accuracy
10. Display Confusion Matrix
11. Visualize Accuracy Graph

## Model Performance
The model achieved approximately 81% accuracy in the current run.

## Output
- Customer Dataset
- Predicted Values
- Model Accuracy
- Confusion Matrix
- Accuracy Graph

## Libraries Installation

```bash
pip install pandas numpy matplotlib scikit-learn
```

## How to Run the Project
1. Download or clone this repository.
2. Install the required libraries.
3. Place the CSV dataset in the project folder.
4. Open the notebook in VS Code.
5. Run all cells one by one.

## Project Structure

```text
Customer Classification/
│
├── customer_churn.csv
├── Customer_Classification.ipynb
└── README.md
```

## Conclusion
This project demonstrates customer churn prediction using Logistic Regression. It helps to understand data preprocessing, feature selection, model training, prediction and accuracy calculation using Python.

---

**Project Name:** Customer Classification

**Domain:** Machine Learning

**Algorithm:** Logistic Regression

**Programming Language:** Python

**IDE:** Visual Studio Code
