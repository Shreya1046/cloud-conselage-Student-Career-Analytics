Copy-paste this directly into your `README.md` file.

# Student Career Analytics Dashboard

## Project Overview

This project focuses on analyzing student career-related data using Python and Power BI.
The goal of the project is to clean raw student data, perform exploratory data analysis (EDA), and build an interactive dashboard to discover insights related to student academics, salary expectations, technical skills, and promotion channels.

---

# Tools & Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook
* Power BI
* Excel

---

# Dataset Information

The dataset contains student-related information such as:

* First Name
* Email ID
* College Name
* City
* CGPA
* Python Experience
* Expected Salary
* Family Income
* Leadership Skills
* Promotion Channel
* Graduation Year

---

# Data Cleaning Steps Performed

## Missing Value Handling

Missing values were identified and handled properly.

### Missing Values Found

* college_name → 15 missing values
* how_did_you_come_to_know_about_this_event → 2216 missing values
* specify_in_others → 4805 missing values

### Actions Performed

* Dropped highly missing irrelevant column:

  * `specify_in_others`
* Filled remaining categorical missing values using:

  * `Unknown`

---

## Duplicate Checking

Checked duplicate records using:

```python
df.duplicated().sum()
```

Result:

* No duplicate rows found.

---

## Column Name Cleaning

Column names were standardized by:

* converting to lowercase
* replacing spaces with underscores
* removing special characters

Example:

* `Expected salary (Lac)` → `expected_salary_lac`

---

## Datatype Fixing

Incorrect datatypes were fixed where necessary.

Example:

* Family income converted into ordered categorical format.

---

## Feature Engineering

Created cleaned promotion channel column:

* `clean_promotion_channel`

Used for dashboard visualization and promotion analysis.

---

# Exploratory Data Analysis (EDA)

Performed analysis on:

* CGPA distribution
* City-wise participation
* Salary expectation trends
* Python experience trends
* Promotion channel effectiveness
* Family income vs salary expectation
* Leadership skills impact on salary expectation

---

# Dashboard Features

The Power BI dashboard includes:

## KPI Cards

* Total Students
* Average CGPA
* Average Salary Expectation
* Average Python Experience

## Visualizations

* Students count by CGPA bins
* Students count by city
* Promotion channel performance
* Salary expectation by Python experience
* Average salary expectation by family income
* Top 10 cities by student participation

---

# Key Insights

* Most students have CGPA between 7–8.
* Students with higher Python experience generally expect higher salaries.
* WhatsApp is one of the strongest promotion channels.
* Students from higher family income groups show slightly higher salary expectations.
* Student participation is concentrated among a few major cities.

---

# Project Structure

```bash
cloud-conselage-student-career-analytics/
│
├── data/
│   ├── raw/
│   └── cleaned/
│
├── notebook/
│   └── data_cleaning.ipynb
│
├── dashboard/
│   └── student_dashboard.pbix
│
├── visuals/
│   └── dashboard.png
│
├── reports/
│   └── Student_Career_Analytics_Report.pdf
│
├── README.md
└── requirements.txt
```

---

# Future Improvements

* Add interactive filters and slicers
* Add prediction models for salary estimation
* Improve dashboard responsiveness
* Deploy dashboard using Power BI Service

---

# Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook
* Power BI

---

# Author

Shreya kadam
