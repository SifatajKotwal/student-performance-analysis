# 🎓 Student Performance Data Analysis

## 🏆 Achievement

This project was developed as part of a college-level data analysis competition and was awarded a **Gold Medal 🥇** for its insights and implementation.

---

## 📌 Overview

This project analyzes student performance data to identify patterns and factors influencing academic outcomes. It also applies machine learning models to predict student performance based on various attributes.

---

## 📊 Dataset

* **File:** `StudentsPerformance.csv`
* **Features include:**

  * Gender
  * Race/Ethnicity
  * Parental Level of Education
  * Lunch Type
  * Test Preparation Course
  * Scores in:

    * Cloud Computing
    * Data Science
    * Computer Networks

---

## 🔍 Project Workflow

### 1. Data Loading & Cleaning

* Loaded dataset using Pandas
* Checked for missing values and duplicates
* Dataset was clean (no missing or duplicate values)

### 2. Exploratory Data Analysis (EDA)

* Statistical summary of features
* Distribution analysis of categorical variables
* Relationship analysis between features and scores

### 3. Feature Engineering

* Created:

  * **Total Score**
  * **Average Score**
  * **Performance Category** (Excellent, Good, Average, Poor)

### 4. Data Visualization

* Gender distribution
* Parental education distribution
* Test preparation impact
* Lunch type vs performance
* Correlation heatmap

### 5. Machine Learning Models

Implemented and compared:

* Linear Regression
* Decision Tree Regressor
* Random Forest Regressor

---

## 🤖 Model Performance

| Model             | R² Score |
| ----------------- | -------- |
| Linear Regression | 1.000    |
| Decision Tree     | 0.997    |
| Random Forest     | 0.996    |

⚠️ **Note:**
The Linear Regression model achieved perfect accuracy due to **data leakage**, as the target variable (Average Score) is directly derived from input features.

---

## 📈 Key Insights

* Data Science had the highest average student score
* Students who completed test preparation performed better
* Lunch type showed noticeable impact on performance
* Gender differences in performance were minimal
* Strong correlation exists between subject scores

---

## 📁 Project Structure

```
student-performance-analysis/
│
├── data/
│   └── StudentsPerformance.csv
│
├── notebook/
│   └── student_analysis.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🚀 How to Run

1. Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/student-performance-analysis.git
```

2. Navigate to the project folder:

```bash
cd student-performance-analysis
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Run the notebook:

```bash
jupyter notebook
```

---

## 🛠 Tech Stack

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## 🎯 Conclusion

This project demonstrates how data analysis and machine learning can be used to uncover meaningful insights from educational data. It highlights the importance of feature engineering, visualization, and model evaluation while also emphasizing awareness of pitfalls like data leakage.

---