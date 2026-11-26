# Medical-Insurance-Cost-Prediction-Using-Linear-Regression
A Machine Learning project that predicts medical insurance charges using Linear Regression. Includes Exploratory Data Analysis (EDA), data preprocessing, feature engineering, model building, and performance evaluation using R² Score and Adjusted R² Score.

# Medical Insurance Cost Prediction Using Linear Regression

## 1. Project Overview

This project focuses on predicting medical insurance charges using the Linear Regression Machine Learning algorithm.

The project uses a medical insurance dataset containing information about individuals, such as age, gender, BMI, number of children, smoking status, and residential region.

The main objective is to analyze the dataset, understand the relationship between different features, and build a Linear Regression model to predict medical insurance costs.

## 2. Objectives

- To perform Exploratory Data Analysis (EDA).
- To understand the dataset and its features.
- To clean and preprocess the data.
- To perform feature engineering and feature extraction.
- To apply feature selection techniques.
- To implement the Linear Regression algorithm.
- To predict medical insurance charges.
- To evaluate model performance using R² Score and Adjusted R² Score.

## 3. Dataset Description

Dataset link : https://www.kaggle.com/datasets/mirichoi0218/insurance

The project uses the Medical Insurance dataset stored in `insurance.csv`.

The dataset contains the following features:

| Feature | Description |
|---|---|
| age | Age of the individual |
| sex | Gender of the individual |
| bmi | Body Mass Index |
| children | Number of children |
| smoker | Smoking status |
| region | Residential region |
| charges | Medical insurance charges |

**Target Variable:** `charges`

The target variable represents the medical insurance cost that the model aims to predict.

## 4. Technologies and Libraries Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy

## 5. Project Workflow

### Step 1: Data Loading

- Imported the required Python libraries.
- Loaded the insurance dataset using Pandas.
- Examined the dataset structure and records.

### Step 2: Exploratory Data Analysis (EDA)

Performed EDA to understand the dataset using:

- Dataset shape and information.
- Statistical summary.
- Missing value checking.
- Histograms.
- Count plots.
- Box plots.
- Correlation heatmap.

### Step 3: Data Cleaning and Preprocessing

- Created a copy of the original dataset.
- Removed duplicate records.
- Checked missing values and data types.
- Applied Label Encoding to categorical columns such as gender and smoking status.
- Applied One-Hot Encoding to the region column.
- Converted categorical values into numerical format.

### Step 4: Feature Engineering and Extraction

- Created BMI categories using BMI values.
- Applied One-Hot Encoding to BMI categories.
- Applied Standard Scaling to numerical features such as age, BMI, and children.
- Calculated Pearson Correlation to analyze relationships between features and the target variable.
- Applied the Chi-Square Test to analyze categorical features.
- Selected relevant features for model building.

### Step 5: Model Building

**Algorithm: Linear Regression**

Linear Regression is a supervised Machine Learning algorithm used to predict continuous numerical values.

In this project, Linear Regression is used to predict medical insurance charges based on selected input features.

The following steps were performed:

- Separated independent variables (X) and dependent variable (y).
- Split the dataset into training and testing sets.
- Used 80% of the data for training and 20% for testing.
- Trained the Linear Regression model.
- Generated predictions using test data.

### Step 6: Model Evaluation

The model performance was evaluated using the following metrics:

**1. R² Score (Coefficient of Determination)**

R² Score measures how well the model explains the variation in the target variable.

**2. Adjusted R² Score**

Adjusted R² Score evaluates model performance while considering the number of independent variables used in the model.

Both metrics were calculated to understand the performance of the Linear Regression model.

## 6. Linear Regression Formula

The general multiple linear regression equation is:

y = b₀ + b₁x₁ + b₂x₂ + ... + bₙxₙ

Where:

- y = Predicted insurance charges
- b₀ = Intercept
- b₁, b₂, ... = Regression coefficients
- x₁, x₂, ... = Independent variables

## 7. Project Files

The repository contains the following files:

- `insurance project.ipynb` – Jupyter Notebook containing the complete implementation.
- `insurance.csv` – Medical insurance dataset.
- `README.md` – Project documentation.

## 8. How to Run the Project

**Step 1:** Clone or download this repository.

**Step 2:** Install the required libraries.

```bash
pip install numpy pandas matplotlib seaborn scikit-learn scipy
```

**Step 3:** Open Jupyter Notebook.

```bash
jupyter notebook
```

**Step 4:** Open `insurance project.ipynb`.

**Step 5:** Make sure `insurance.csv` is available in the same folder as the notebook.

**Step 6:** Run all the cells to execute the project.

## 9. Key Results

- Successfully performed Exploratory Data Analysis on the medical insurance dataset.
- Completed data cleaning and preprocessing.
- Applied feature engineering and feature selection techniques.
- Built a Linear Regression model for predicting medical insurance charges.
- Evaluated model performance using R² Score and Adjusted R² Score.

## 10. Conclusion

This project demonstrates the implementation of the Linear Regression algorithm for medical insurance cost prediction.

Through data analysis, preprocessing, feature engineering, and model evaluation, this project provides practical understanding of the Machine Learning workflow.

The model helps analyze how different factors such as age, BMI, smoking status, and other attributes are related to medical insurance charges.

## 11. Author

**Sneha Arvind Jujagar**

Branch: Artificial Intelligence and Data Science

## 12. Faculty GitHub Reference

This activity follows the GitHub submission instructions provided by the faculty.

**Submission GitHub ID:**

(https://github.com/complexiota)

## 13. Repository Information

- Repository Type: Individual Student Project
- Visibility: Public
- Algorithm: Linear Regression
- Subject: Regression and Classification Algorithms
