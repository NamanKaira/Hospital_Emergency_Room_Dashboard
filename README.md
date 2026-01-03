🏥 Hospital Emergency Room Analytics Dashboard
📌 Project Overview

This project focuses on building an interactive analytics dashboard to monitor and improve the performance of a hospital emergency room.
The dashboard provides real-time insights into patient volume, waiting times, admission trends, and patient satisfaction to support data-driven healthcare decisions.

The solution is built using Microsoft Excel, Power Query, Power Pivot, and DAX, following proper data modeling and BI best practices.

🎯 Business Problem

Emergency rooms often face challenges such as:

Long patient waiting times

Overcrowding during peak periods

Lack of visibility into department-wise referrals

Difficulty tracking patient satisfaction trends

This dashboard solves these problems by providing a centralized performance monitoring system.

📊 Key KPIs Tracked

Total Number of Patients

Average Patient Waiting Time

Average Patient Satisfaction Score

Percentage of Patients Seen Within 30 Minutes

Admission vs Non-Admission Trends

Department-wise Referral Distribution

Age Group and Gender Analysis

🛠 Tools & Technologies Used

Microsoft Excel

Power Query (Data Cleaning & Transformation)

Power Pivot (Data Modeling)

DAX (KPI Calculations)

Pivot Tables & Pivot Charts

Interactive Slicers & Drill-down Reports

🔄 Data Processing Workflow
1. Data Preparation (Power Query)

Imported raw CSV patient data

Standardized gender and admission status values

Merged patient names into a single column

Split admission date and time for better analysis

Removed duplicates and unnecessary columns

2. Calendar Table Creation

Built a custom Calendar table using List.Dates()

Enabled proper month/year filtering and time intelligence

3. Data Modeling (Power Pivot)

Created a one-to-many relationship between Calendar and Patient tables

Loaded cleaned data into Excel Data Model

4. DAX Measures

Total Patients using DISTINCTCOUNT()

Average Wait Time

Average Patient Satisfaction Score

% Patients Seen Within 30 Minutes (On-Time vs Delay KPI)

📈 Dashboard Features

Dynamic Month & Year slicers

KPI cards with drill-down navigation

Department, age group, gender, and admission status analysis

Fully interactive pivot charts

Professional layout design for management reporting

💡 Business Impact

Helps hospital management reduce waiting times

Improves staffing and shift planning

Identifies high-load departments

Enhances patient experience through data-driven decisions
