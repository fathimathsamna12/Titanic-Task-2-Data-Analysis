# 🚢 Titanic Dataset – Exploratory Data Analysis (EDA)

## 📌 Project Overview
This project performs Exploratory Data Analysis (EDA) on the famous Titanic dataset.  
The goal is to analyze passenger data and identify patterns that influenced survival rates.

---

## 📂 Dataset Information
The dataset contains the following features:

- PassengerId
- Pclass (Ticket Class)
- Name
- Sex
- Age
- SibSp (Siblings/Spouses aboard)
- Parch (Parents/Children aboard)
- Fare
- Embarked
- Survived (Target Variable)

---

## 🎯 Objective
- Understand dataset structure
- Handle missing values
- Perform data cleaning
- Analyze relationships between features
- Visualize important insights
- Identify factors affecting survival

---

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📊 EDA Steps Performed

### 1️⃣ Data Loading
- Loaded dataset using Pandas
- Checked dataset shape and info

### 2️⃣ Data Cleaning
- Handled missing values in Age and Embarked
- Checked for duplicates
- Removed unnecessary columns (if any)

### 3️⃣ Univariate Analysis
- Survival count plot
- Gender distribution
- Passenger class distribution
- Age distribution

### 4️⃣ Bivariate Analysis
- Survival vs Gender
- Survival vs Passenger Class
- Survival vs Age
- Survival vs Fare

### 5️⃣ Correlation Analysis
- Generated correlation heatmap
- Identified relationships between numerical features

---

## 📈 Key Insights
- Females had a higher survival rate than males.
- First-class passengers had better survival chances.
- Younger passengers had slightly better survival rates.
- Fare is positively correlated with survival.

---

## 🚀 How to Run the Project

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/your-username/your-repo-name.git
