# Drug Classification Using Machine Learning

## Project Overview

This project explores a drug classification dataset using Python and machine learning libraries. The objective is to analyze patient-related attributes and understand their relationship with different drug categories.

The project uses Exploratory Data Analysis (EDA) techniques to examine patient information, identify patterns, and visualize the distribution of drug classes.

The notebook also introduces several classification algorithms for potential predictive modelling.

## Problem Statement

A pharmaceutical company or hospital wants to explore whether patient attributes can be used to classify suitable drug categories using machine learning techniques.

The dataset contains patient information such as age, sex, blood pressure, cholesterol levels, and sodium-to-potassium ratio.

## Project Objectives

- Explore and understand the drug classification dataset.
- Perform data inspection and descriptive statistical analysis.
- Examine the distribution of different drug categories.
- Analyze relationships between patient attributes and drug classes.
- Visualize categorical feature distributions.
- Establish a foundation for machine learning classification.

## Dataset Description

The dataset contains 200 patient records with the following attributes:

| Feature | Description |
|---|---|
| Age | Age of the patient |
| Sex | Patient gender category |
| BP | Blood pressure category |
| Cholesterol | Cholesterol category |
| Na_to_K | Sodium-to-potassium ratio |
| Drug | Target drug classification |

**Target Variable:** Drug

**Dataset Size:** 200 records

## Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Machine Learning Algorithms Introduced

The notebook imports the following classification algorithms for the project:

1. K-Nearest Neighbors (KNN)
2. Decision Tree Classifier
3. Support Vector Machine (SVM)
4. Random Forest Classifier
5. Gaussian Naive Bayes
6. Stochastic Gradient Descent (SGD) Classifier
7. Linear Support Vector Classifier (Linear SVC)

**Note:** These algorithms are introduced through imports in the current notebook. Model training and performance evaluation have not yet been implemented.

## Exploratory Data Analysis

The notebook covers the following analysis:

### 1. Data Loading and Inspection
- Loading the dataset using Pandas.
- Displaying sample records.
- Identifying dataset columns.
- Checking dataset dimensions.

### 2. Descriptive Statistics
- Statistical summary of numerical features.
- Data type inspection.
- Correlation analysis.
- Covariance analysis.
- Missing-value inspection.

### 3. Drug Distribution Analysis
- Examining the distribution of drug categories.
- Visualizing drug classification counts.

### 4. Gender-Based Analysis
- Exploring gender distribution.
- Analyzing drug categories across gender groups.

### 5. Blood Pressure Analysis
- Examining blood pressure categories.
- Analyzing the relationship between blood pressure groups and drug categories.

## Project Structure

```text
drug-classification/
│
├── drug-classification-analysis.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
└── data/
    └── drug200.csv
```

## Installation and Execution

**Step 1: Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/drug-classification.git
```

**Step 2: Navigate to the project directory**

```bash
cd drug-classification
```

**Step 3: Install dependencies**

```bash
pip install -r requirements.txt
```

**Step 4: Place the dataset**

Place `drug200.csv` inside the `data` folder.

**Step 5: Launch Jupyter Notebook**

```bash
jupyter notebook
```

**Step 6: Execute the notebook**

Open `drug-classification-analysis.ipynb` and run the notebook cells.

Update the dataset loading path if necessary:

```python
data = pd.read_csv("data/drug200.csv")
```

## Future Enhancements

- Implement and train the classification algorithms.
- Perform categorical feature encoding.
- Split the dataset into training and testing sets.
- Compare classification model performance.
- Generate confusion matrices and classification reports.
- Evaluate accuracy, precision, recall, and F1-score.
- Visualize model performance comparisons.

## Responsible Use Disclaimer

This is an educational machine learning project intended for data analysis and learning purposes only. It is not a medical diagnostic system and must not be used to recommend, prescribe, or modify medication for real patients.

## Author

**Kaviyanand R P**

B.Tech – Electronics and Communication Engineering

SRM Institute of Science and Technology, Tiruchirappalli

- Email: kaviyanand2000@gmail.com
- LinkedIn: https://www.linkedin.com/in/kaviyanandrp/

---

*Developed as a Python-based data analysis and machine learning learning project.*
