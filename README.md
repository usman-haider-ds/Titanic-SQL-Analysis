# 🚢 Titanic Data Analysis using SQL

## 📌 Project Overview

This project performs an in-depth analysis of the Titanic dataset using SQL to uncover survival patterns and relationships between passenger attributes such as class, gender, age, fare, and family structure.

---

## 🎯 Objectives

* Analyze overall survival trends
* Compare survival rates across passenger classes
* Examine gender-based survival differences
* Investigate the relationship between fare and survival
* Analyze the impact of family size on survival

---

## 🛠️ Tools & Technologies

* SQL (SQLite)
* Jupyter Notebook
* Python (Pandas for data handling)

---

## 📊 Dataset Description

The dataset contains information about 891 passengers, including:

* PassengerId
* Survival status (0 = No, 1 = Yes)
* Passenger class (1, 2, 3)
* Name, Gender, Age
* Fare and Ticket details
* Family-related features (SibSp, Parch)
* Embarkation port

---

## 🔍 Analysis Performed

### 1. Survival Analysis

* Overall survival rate
* Survival by gender
* Survival by passenger class
* Combined analysis (class + gender)

### 2. Age Analysis

* Age distribution
* Survival by age groups

### 3. Fare Analysis

* Average fare by class
* Fare vs survival
* Highest fare passengers

### 4. Family Analysis

* Survival by family size
* Alone vs with family comparison

### 5. Location Analysis

* Survival by embarkation port

---

## 🔥 Key Insights

* Female passengers had significantly higher survival rates than males
* First-class passengers were more likely to survive
* Higher fares were associated with higher survival probability
* Passengers traveling with small families had better survival chances
* Survival rates varied based on embarkation port

---

## 📊 Sample SQL Query

```sql
SELECT Pclass, AVG(Fare) AS Avg_Fare
FROM titanic
GROUP BY Pclass;
```

---

## ⚠️ Limitations

* Missing values in Age and Cabin columns
* Presence of zero fare values (possible data anomalies)
* Limited dataset may not fully represent all passengers
* Lack of additional contextual features (e.g., evacuation timing, crew data)

---

## 🧠 Conclusion

The analysis shows that survival on the Titanic was strongly influenced by socioeconomic factors, gender, and family structure. Higher-class passengers and females had significantly better chances of survival, highlighting inequalities in access to safety during the disaster.

---

## 📁 Project Structure

* `Titanic_SQL_Analysis.ipynb` → Main analysis notebook
* `titanic.csv` → Dataset file

---

## 🚀 How to Run

1. Clone this repository
2. Open the notebook in Jupyter
3. Run all cells to reproduce the analysis

---

## 👤 Author

**Usman Haider**
BS Data Science Student | Aspiring Data Analyst

