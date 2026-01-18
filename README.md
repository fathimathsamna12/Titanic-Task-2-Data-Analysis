# Titanic Dataset Analysis – Task 2

## 📋 Project Overview

This project performs exploratory data analysis (EDA) on the Titanic dataset to answer key questions about survival rates based on **gender**, **passenger class**, and **age**.

## 🎯 Key Findings

### 1. **Who survived more – males or females?**
- **Females:** 233 survived out of 314 passengers (**74.2% survival rate**)
- **Males:** 109 survived out of 577 passengers (**18.89% survival rate**)
- ✅ **Females had significantly higher survival chances**

### 2. **Did passenger class affect survival chances?**
- **1st Class:** 136 survived out of 216 (**62.96% survival rate**)
- **2nd Class:** 87 survived out of 184 (**47.28% survival rate**)
- **3rd Class:** 119 survived out of 491 (**24.24% survival rate**)
- ✅ **First-class passengers had the best chance of survival**

### 3. **What was the survival rate by age group?**
- **Children (0-12):** 57.97% survival rate
- **Teenagers (13-18):** 42.86% survival rate
- **Young Adults (19-35):** 38.27% survival rate
- **Middle-aged (36-60):** 40.0% survival rate
- **Elderly (61+):** 22.73% survival rate
- ✅ **Children had better survival chances, elderly had the worst**

## 📊 Visualizations

The analysis includes three key visualizations:

1. **survival_by_gender.png** - Bar chart comparing male vs female survivors
2. **survival_by_class.png** - Bar chart comparing survival by passenger class
3. **age_histogram.png** - Histogram showing the age distribution of passengers

## 🚀 Getting Started

### Prerequisites
- Python 3.7+
- pip (Python package manager)

### Installation

1. Clone or download this repository
2. Navigate to the project directory
3. Install dependencies:

```bash
pip install -r requirements.txt
```

### Running the Analysis

Open and run the Jupyter Notebook:

```bash
jupyter notebook Titanic_Task_2.ipynb
```

Or run individual cells to execute the analysis step by step.

## 📁 Project Structure

```
Titanic_Task_2/
├── Titanic_Task_2.ipynb          # Main analysis notebook
├── requirements.txt               # Python dependencies
├── README.md                       # This file
├── analysis_results.json           # Analysis results in JSON format
└── train.csv/
    └── Titanic-Dataset.csv        # Titanic dataset
```

## 📦 Dependencies

- **pandas** - Data manipulation and analysis
- **seaborn** - Statistical data visualization
- **matplotlib** - Plotting library
- **numpy** - Numerical computing

## 🔍 Data Cleaning

The notebook performs the following data cleaning steps:

✅ Filled missing Age values with the median age
✅ Removed the Cabin column (too many missing values)
✅ Verified no remaining null values (except Embarked: 2)

## 📈 Analysis Results

Complete analysis results are stored in `analysis_results.json` including:
- Survival counts by gender and class
- Survival rates (percentages)
- Age group breakdowns
- Plot file references

## 📝 Conclusion

The Titanic survival analysis reveals that **gender, passenger class, and age** were critical factors in determining survival chances. Females, first-class passengers, and children had significantly better survival rates.

---

**Created:** January 2026  
**Dataset:** Titanic - Machine Learning from Disaster  
**Analysis Type:** Exploratory Data Analysis (EDA)
