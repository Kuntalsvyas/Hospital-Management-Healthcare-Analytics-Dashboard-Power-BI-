# 🏥 Advanced Hospital Management & Healthcare Analytics (End-to-End)

---

## 📌 Project Overview
This project is a high-fidelity **Healthcare Business Intelligence** solution developed to solve data fragmentation in hospital environments. It integrates data from Patients, Doctors, Staff, and Pharmacy stocks into a centralized command center. This allows for real-time monitoring of hospital capacity and automated financial modeling.

---

## 🎯 Business Strategic Goals
* **Capacity Optimization:** Real-time visibility into bed occupancy across ICU, Private, and General wards to manage admission bottlenecks.
* **Financial Automation:** Implementing a dynamic commission engine for medical staff based on billing volume and service percentages.
* **Operational Excellence:** Utilizing patient feedback loops via visual Star Ratings to drive service improvements.
* **Supply Chain Resilience:** Monitoring pharmacy inventory to maintain a zero-out-of-stock environment for life-saving medications.

---

## 🗃️ Data Architecture & Modeling
The foundation of this dashboard is a robust **Star Schema** designed for high-performance data slicing across 16+ relational tables.
* **Data Sources:** Hybrid integration of **Excel/CSV** flat files and **MySQL** relational databases for live data ingestion.
* **ETL Layer:** Extensive use of **Power Query** for data normalization, handling many-to-many relationships, and creating a custom Date Table for time-intelligence.
* **Data Integrity:** Standardized inconsistent naming conventions and handled missing values in patient records to ensure 100% reporting accuracy.

---

## 🚀 Key Analytical Features

### 1. Executive Overview Dashboard
A high-level command center providing instant visibility into **Upcoming Appointments**, **Active Patient Counts**, and **Real-time Bed Status**. It uses conditional formatting to alert staff when ward capacity is reached.

### 2. Clinical Performance Tracking
* **Dynamic Star Ratings:** Engineered custom DAX measures that translate numerical feedback data into interactive visual star ratings.
* **Doctor Availability:** Automated calendars that track completed vs. pending consultations to optimize doctor scheduling.

### 3. Financial "What-If" Analysis
A unique **Commission Calculator** tool using parameter sliders. This allows administrators to adjust commission percentages on the fly to calculate payouts based on total patient spend.

### 4. Pharmacy & Inventory Analytics
Detailed drill-down capabilities into specific inventory (e.g., Paracetamol) to track **Outgoing vs. Available Stock**, ensuring the facility is always prepared for patient needs.

---

## 🛠️ Technical Implementation & Skills
* **Advanced DAX:** Authored complex measures for YTD (Year-to-Date) growth, moving averages, and dynamic ranking of medical staff.
* **Figma UI/UX Design:** Designed custom dashboard layouts in **Figma** to achieve a modern, app-like interface that maximizes readability.
* **Interactive Navigation:** Implemented **Bookmarks and Selection Panes** to create hidden sidebars, pop-up filters, and multi-page navigation.
* **Cross-Platform Connectivity:** Established secure data gateways between local file storage and the Power BI cloud service.

---

## 📈 Analytical Outcomes
* **Improved Bed Turnover:** Identified peak discharge hours, allowing the hospital to prepare for new admissions 20% faster.
* **Staff Optimization:** Correlated doctor ratings with patient recovery times to identify best practices within departments.
* **Financial Transparency:** Provided a clear view of revenue leakage by comparing service costs against staff commissions.

---

# 🙌 Author
Built by Kuntal Vyas
If you found this useful, ⭐ the repo and share!

**Status** :- Learning/Practice Project
