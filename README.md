# 🚲 Cyclistic Bike-Share Case Study

![Python](https://shields.io)
![Jupyter Notebook](https://shields.io)
![Pandas](https://shields.io)

## 📌 Introduction & Background
**Cyclistic** is a bike-share program in Chicago featuring a fleet of classic and electric bikes that can be unlocked at one station and returned to any other station in the system. Customers are divided into two segments:
* **Annual Members:** Riders who purchase an annual subscription.
* **Casual Riders:** Customers who purchase single-ride or full-day passes.

Financial analysis shows that **annual members are significantly more profitable** than casual riders. Rather than launching a broad campaign targeting brand-new customers, the marketing team aims to design targeted strategies to **convert existing casual riders into annual members**. Understanding the behavioral differences between both groups is the essential first step.

---

## 🎯 Business Task
> **How do annual members and casual riders use Cyclistic bikes differently?**

The insights from this analysis will support data-driven marketing recommendations aimed at converting casual riders into annual members.

---

## 📊 Data Source
* **Source:** Public historical trip data provided by Motivate International Inc. under the [Divvy Data License Agreement](https://divvybikes.com) (used as a proxy for Cyclistic).
* **Time Period:** 12 months (**November 2025 – October 2026**), stored as 12 monthly CSV files.
* **Structure & Privacy:** Each row represents a single trip containing `ride_id`, `rideable_type` (bike type), `started_at`, `ended_at`, start/end station details, and `member_casual` (user type). Due to data privacy policies, no personally identifiable information (user IDs or credit card details) is included, meaning trips—rather than unique individuals—are analyzed.

*(Note: The 12 monthly CSV files are stored locally and excluded from this repository due to GitHub file size limits).*

---

## 🛠️ Analytical Approach
1. **Data Consolidation:** Imported, validated schemas, and merged the 12 monthly CSV files into a unified dataset.
2. **Data Cleaning:** Removed duplicate records, filtered out internal maintenance/service stations, and excluded trips with invalid or negative ride durations.
3. **Feature Engineering:** Created new analytical variables including date components (month, day of week), hour of day, day type (weekday vs. weekend), and calculated `ride_length`.
4. **Exploratory & Comparative Analysis:** Contrasted annual members and casual riders across total ride volume, average/median ride duration, weekly patterns, seasonal trends, hourly demand, and bike type preferences.
5. **Recommendations:** Synthesized key behavioral differences into actionable marketing strategies.

---

## 📂 Repository Contents
* [`cyclistic_members_vs_casual.ipynb`](./cyclistic_members_vs_casual.ipynb) — Complete Jupyter Notebook containing data cleaning, statistical analysis, visualizations, and final conclusions.

---

## 💡 Key Findings & Recommendations
* **Finding 1:** [Ej. Casual riders take longer trips on average and peak on weekends, indicating leisure use...]
* **Finding 2:** [Ej. Annual members show sharp peaks during weekday commuting hours (8 AM and 5 PM)...]
* **Recommendation:** [Ej. Introduce a seasonal weekend-to-annual upgrade pass during spring/summer...]
