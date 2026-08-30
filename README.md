# HealthConnect Clinic — Patient Appointment Attendance Analysis
**AnalystLab Africa Experience Lab Internship Program** | **Track:** Data Analytics | **Week 4**

---

## 📌 Project Overview
HealthConnect Clinic is a healthcare provider managing appointment-based services. The clinic faces ongoing operational challenges, including high appointment no-show rates, inefficient schedule utilization, and administrative bottlenecks.

This project investigates patient attendance patterns using historical appointment data to identify key drivers of no-shows and propose data-informed solutions to improve attendance and patient engagement.

---

## 🎯 Central Project Question
> **How can HealthConnect Clinic use data and analytics to reduce missed appointments and optimize patient scheduling efficiency?**

---

## 📑 Week 4 Deliverables & Scope
Week 4 focuses on project kickoff, resource evaluation, data quality assessment, and defining the analytical framework.

### 1. Dataset & Data Quality Assessment
* **Dataset**: `HealthConnect_Appointment_Data.csv` (5,000 appointment records across 18 features).
* **Key Observations**:
  * **Missing Data**: `reminder_channel` has 1,366 missing values, corresponding strictly to appointments where `reminder_sent` = `"No"`. Minor missingness exists in `distance_to_clinic_km` (1.8%) and `waiting_time_minutes` (1.2%).
  * **Data Integrity**: Zero negative lead times or post-appointment booking dates. Numerical ranges (age 18–80, distance 0.5–45 km) and historical counts are bounded correctly.
  * **Outcome Distribution**: No-Shows account for **48.5%** (2,423), Attended accounts for **46.3%** (2,314), and Cancellations account for **5.3%** (263).

---

### 2. Business Questions
* **BQ1**: What demographic and geographic factors (e.g., age group, distance to clinic) are most strongly associated with appointment no-shows?
* **BQ2**: How do booking lead times (days between booking and appointment date) and clinic waiting times influence patient attendance behavior?
* **BQ3**: What impact do automated reminders (and specific channels like SMS, WhatsApp, Email) have on reducing no-shows among high-risk patients?

---

### 3. Proposed Key Performance Indicators (KPIs)
* **Overall No-Show Rate (%)**: Percentage of total scheduled appointments resulting in a no-show (excluding cancellations).
* **Lead-Time No-Show Rate**: No-show rate segmented by booking lead time intervals (<7 days, 7–14 days, 15–30 days, >30 days).
* **Reminder Impact Delta (% pts)**: Difference in no-show percentage between patients who received a reminder vs. those who did not, broken down by notification channel.
* **High-Risk Repeat Rate (%)**: Percentage of total no-shows originating from patients with a history of prior missed appointments (`previous_no_shows` > 0).

---

## 🛠️ Tools & Technologies Used
* **Data Processing & EDA**: Python (`pandas`, `numpy`, `matplotlib`, `seaborn`), Jupyter Notebook.
* **Documentation & Reporting**: Microsoft Word.
* **Dashboarding (Upcoming - Week 5)**: Power BI.

---

## 📅 Next Steps (Week 5 Focus)
1. Complete dataset cleaning and median imputation for missing numerical fields (`distance_to_clinic_km`, `waiting_time_minutes`).
2. Perform comprehensive exploratory data analysis (EDA) and feature aggregation in Python/SQL.
3. Compute baseline metrics for all defined KPIs.
4. Export clean dataset aggregates to Power BI to construct interactive visual dashboards.

---

## 📁 Repository Structure
```text
.
├── data/
│   ├── HealthConnect_Appointment_Data.csv
│   └── HealthConnect_Data_Dictionary.xlsx
├── docs/
│   └── HealthConnect_Week4_Initial_Analysis_Document.docx
└── README.md
