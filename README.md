# Employee Performance & Retention Analysis

![Business Analytics with AI Training - Certificate of Completion](certificate_1.jpg)

Final capstone project for the **6-week Business Analytics with AI** training from **Internshala Trainings** (completed December 18, 2026, scoring **88%**).

## Overview
This project analyzes an HR dataset of **17,414 unique employees** across 9 departments to uncover patterns in employee performance, training effectiveness, and retention, and to provide data-backed recommendations for HR.

## Tools Used
- **Python** (`pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`)
- **Jupyter Notebook**

## Repository Contents
- `ProjectA_Employee_Analysis.ipynb` — Complete notebook covering data cleaning, EDA, visualizations, correlation analysis, and a Random Forest model predicting KPI achievement.
- `employees_dataset.csv` — Source HR dataset.
- `certificate.pdf` — Course completion certificate.

## Key Steps
1. **Data Cleaning:** Removed duplicate `employee_id` entries, filled missing `education` values (mode) and `previous_year_rating` values (median), standardized gender labels, and created age/tenure groups.
2. **EDA & Visualizations:** Examined department headcount, age distribution, KPI achievement rates, training scores, and tenure trends across departments, education levels, and ratings.
3. **Predictive Modeling:** Built a Random Forest classifier (`scikit-learn`) to identify the top factors influencing whether an employee meets more than 80% of their KPIs.

## Key Findings
- **Company Snapshot:** Avg age **34.8 years**, avg tenure **5.8 years**, avg training score **63.18**, avg previous year rating **3.32**, KPI > 80% rate **35.88%**, and awards won **2.34%**.
- **Top Departments (KPIs):** R&D (**44.9%**) and Operations (**44.1%**).
- **Highest Training Scores:** Analytics (**84.57**) and R&D (**84.45**).
- **Area for Improvement:** Sales & Marketing (5,458 employees) has the lowest KPI rate (**27.7%**), rating (**3.10**), and training score (**50.06**).
- **Retention:** Employees with a **Master's & above** stay the longest (**7.37 yrs**), followed by **Bachelor's** (**5.28 yrs**) and **Below Secondary** (**1.76 yrs**). By department, Operations (**6.43 yrs**) and Procurement (**6.19 yrs**) lead retention, while Legal (**4.50 yrs**) and R&D (**4.80 yrs**) have shorter average tenures.

## Recommendations
1. **Targeted Training:** Upgrade role-specific training and coaching in Sales & Marketing to lift KPI achievement and training scores.
2. **Early-Tenure Support:** Add mentorship and structured onboarding check-ins during the first 2 years, especially for entry-level staff.
3. **Retain High Performers:** Review career growth and recognition programs (only 2.34% win awards) in shorter-tenure departments like R&D and Legal.
4. **Scale Best Practices:** Replicate Operations' management approach across other teams to balance retention and KPI performance.

## Certificate
- **Program:** Business Analytics with AI — Internshala Trainings (6 Weeks)
- **Score:** 88%
- **Date:** December 18, 2026
- **Certificate No.:** `al9y3p1t4kl`
- **Verify:** https://trainings.internshala.com/verify_certificate
```[cite: 14]
