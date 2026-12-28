# MLOPS_practical_1

# Graduate Admission Prediction Using Machine Learning

## Project Overview

The **Graduate Admission Prediction** project aims to predict the probability of a student's admission into a graduate university based on their academic performance and application profile.

Machine Learning regression techniques are used to analyze factors such as GRE score, TOEFL score, CGPA, university rating, Statement of Purpose (SOP), Letter of Recommendation (LOR), and research experience.

The objective is to understand how these factors influence admission chances and build a predictive model using historical admission data.

## Dataset Description

**Dataset:** Admission_Predict.csv

- Total Records: 400
- Total Features: 8 input features and 1 target variable
- Data Type: Structured numerical data
- Problem Type: Supervised Machine Learning – Regression

### Dataset Attributes

| Feature | Description |
|---|---|
| Serial No. | Unique record identifier |
| GRE Score | Graduate Record Examination score |
| TOEFL Score | Test of English as a Foreign Language score |
| University Rating | Rating of the university |
| SOP | Statement of Purpose strength |
| LOR | Letter of Recommendation strength |
| CGPA | Undergraduate CGPA |
| Research | Research experience (0 or 1) |
| Chance of Admit | Probability of admission (Target Variable) |

## Project Objectives

1. Analyze the factors affecting graduate admission chances.
2. Perform data cleaning and preprocessing.
3. Explore relationships between academic features and admission probability.
4. Implement Machine Learning regression algorithms.
5. Evaluate model performance using suitable evaluation metrics.
6. Predict admission chances based on student profiles.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Git and GitHub

## Machine Learning Workflow

1. Dataset Collection
2. Data Loading
3. Data Preprocessing
4. Exploratory Data Analysis (EDA)
5. Feature Selection
6. Train-Test Split
7. Model Training
8. Model Evaluation
9. Admission Prediction

## Suggested Algorithms

- Linear Regression
- Decision Tree Regression
- Random Forest Regression
- Ridge Regression
- Lasso Regression

## Repository Structure

```text
Graduate-Admission-Prediction/
│
├── data/
│   └── Admission_Predict.csv
│
├── notebooks/
│   └── analysis.ipynb
│
├── src/
│   └── model.py
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Expected Outcome

The project will develop a Machine Learning model capable of estimating graduate admission chances based on students' academic and application-related information.

It will also help identify the factors that have a significant influence on admission probability.

## Learning Outcomes

- Understanding supervised Machine Learning.
- Working with structured datasets.
- Performing Exploratory Data Analysis.
- Implementing regression algorithms.
- Evaluating predictive models.
- Understanding GitHub repository management and collaboration.

## Collaboration

This project uses GitHub for version control and collaboration.

Contributors can:
- Clone the repository.
- Create separate branches.
- Make changes to project files.
- Commit and push their changes.
- Submit Pull Requests for review.

---

**Project Category:** Machine Learning

**Domain:** Education / Predictive Analytics

**Problem Type:** Regression

