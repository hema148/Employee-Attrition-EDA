# 📊 Employee Attrition Analysis using Python

## 📌 Project Overview

Employee attrition is one of the most important workforce metrics for organizations because high employee turnover can increase recruitment costs, reduce productivity, and impact business performance.

This project performs an end-to-end Exploratory Data Analysis (EDA) on an employee dataset to identify patterns associated with employee attrition. Using Python, the project analyzes demographic, educational, and employment-related factors to generate business insights and recommendations that can support HR decision-making.

---

## 🎯 Problem Statement

Employee attrition affects organizational stability, productivity, and hiring costs. Understanding which employee groups are more likely to leave can help HR teams design targeted retention strategies.

The objective of this project is to analyze employee data and identify trends related to employee attrition using data analysis techniques.

---

## 🎯 Objectives

- Perform data cleaning and preprocessing.
- Explore employee demographic and employment characteristics.
- Analyze employee attrition across different factors.
- Identify patterns using statistical analysis and visualizations.
- Generate business insights and recommendations.
- Build a portfolio-ready data analysis project.

---

## 📂 Dataset Information

The dataset contains anonymized employee information with the following attributes:

| Column | Description |
|---------|-------------|
| Education | Employee's highest education level |
| JoiningYear | Year the employee joined the company |
| City | Office location |
| PaymentTier | Employee salary tier |
| Age | Employee age |
| Gender | Employee gender |
| EverBenched | Whether the employee was ever on the bench |
| ExperienceInCurrentDomain | Years of experience in the current domain |
| LeaveOrNot | Target variable indicating whether the employee left the company |

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 🔄 Project Workflow

1. Data Collection
2. Data Cleaning
3. Data Preprocessing
4. Exploratory Data Analysis (EDA)
5. Statistical Analysis
6. Data Visualization
7. Correlation Analysis
8. Pivot Table Analysis
9. Business Insights
10. Business Recommendations

---
v## 📊 Key Visualizations

### 1. Employee Attrition Distribution

Shows the overall distribution of employees who stayed versus those who left the company.

![Employee Attrition Distribution](images/employee_attrition.png)

---

### 2. Payment Tier vs Employee Attrition

Compares attrition rates across different payment tiers to identify groups with higher turnover.

![Payment Tier vs Attrition](images/attrition_by_payment_tier.png)

---

### 3. Education vs Employee Attrition

Illustrates how employee attrition varies across education levels.

![Education vs Attrition](images/attrition_by_education.png)

---

### 4. Employee Attrition by City

Displays attrition patterns across different office locations.

![Employee Attrition by City](images/attrition_by_city.png)

---

### 5. Correlation Heatmap

Shows the correlation between numerical features to identify relationships among employee attributes.

![Correlation Heatmap](images/correlation_heatmap.png)
## 💡 Key Business Insights

- Approximately **34.4%** of employees left the organization.
- Employees in **Payment Tier 2** show the highest attrition rate.
- Employees who were **previously benched** have a noticeably higher attrition rate.
- **Master's degree holders** exhibit higher attrition compared to other education groups.
- **Pune** records the highest employee attrition among the three office locations.
- Employee age and domain experience show minimal influence on attrition.
- No single numerical variable strongly explains employee attrition, indicating that turnover is influenced by multiple factors.
## 📈 Business Recommendations

Based on the analysis, the following recommendations are suggested:

- Improve employee engagement in high-attrition locations.
- Review compensation and career growth opportunities for Payment Tier 2 employees.
- Reduce employee bench duration through proactive project allocation.
- Conduct regular employee satisfaction and exit interviews.
- Monitor employee attrition trends using HR dashboards.
- Build a predictive machine learning model for employee attrition.
## 📁 Project Structure

```text
Employee-Attrition-EDA/
│
├── data/
│   └── Employee.csv
│
├── notebooks/
│   └── Employee_Attrition_Analysis.ipynb
│
├── images/
│   ├── employee_attrition.png
│   ├── attrition_by_education.png
│   ├── attrition_by_paymennt_tier.png
│   ├── attrition_by_city.png
│   ├── correlation_heatmap.png
│
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```
## ▶️ How to Run the Project

1. Clone the repository.

```bash
git clone https://github.com/your-username/Employee-Attrition-EDA.git
```

2. Navigate to the project folder.

```bash
cd Employee-Attrition-EDA
```

3. Install the required libraries.

```bash
pip install -r requirements.txt
```

4. Open the notebook.

```bash
jupyter notebook
```

5. Run all cells to reproduce the analysis.

## 🚀 Future Improvements

- Build an interactive dashboard using Power BI or Tableau.
- Develop a machine learning model to predict employee attrition.
- Perform feature engineering for improved predictive analysis.
- Deploy the project as a web application using Streamlit or FastAPI.

## 📌 Conclusion

This project demonstrates an end-to-end Exploratory Data Analysis (EDA) workflow using Python. Through data cleaning, visualization, statistical analysis, and business interpretation, the project identifies employee groups associated with higher attrition and provides actionable recommendations for improving workforce retention. The analysis serves as a strong foundation for future predictive analytics and HR decision-making.