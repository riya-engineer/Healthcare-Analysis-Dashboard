# 🏥 Healthcare Analytics Dashboard | Power BI

An interactive **Healthcare Analytics Dashboard** built using **Microsoft Power BI** to provide actionable insights into hospital operations, patient trends, admissions, billing, and overall healthcare performance. This dashboard enables healthcare administrators and decision-makers to monitor key performance indicators (KPIs) and improve operational efficiency.

---

## 📌 Project Overview

The Healthcare Analytics Dashboard transforms raw healthcare data into meaningful visualizations, helping users analyze patient demographics, hospital performance, financial metrics, and treatment outcomes through an intuitive and interactive interface.

---

## 🎯 Objectives

- Monitor hospital performance using real-time KPIs.
- Analyze patient admissions and discharge trends.
- Track hospital revenue and billing performance.
- Evaluate department-wise performance.
- Improve healthcare decision-making with interactive reports.

---

## 🖥️ Dashboard Pages

### 📊 1. Executive Summary
Provides a high-level overview of hospital performance with key metrics:

- Total Patients
- Total Admissions
- Total Discharges
- Average Length of Stay
- Bed Occupancy Rate
- Total Revenue
- Overall Satisfaction Score

---
<img width="766" height="433" alt="image" src="https://github.com/user-attachments/assets/a68b9b47-ad70-4847-a3b2-145148ab7200" />



### 📈 2. Patient Analytics

Analyze patient-related insights including:

- Age Group Distribution
- Gender Analysis
- Admission Type
- Disease Categories
- Department-wise Patients
- Monthly Admission Trends

---
<img width="759" height="426" alt="image" src="https://github.com/user-attachments/assets/22f6d25d-a494-488e-89db-9a420d3ae939" />


### 💰 3. Financial & Operational Analysis

Track financial and operational performance:

- Revenue by Department
- Billing Analysis
- Treatment Costs
- Insurance vs Self-Pay Patients
- Doctor Performance
- Bed Utilization
- Resource Allocation

---
<img width="760" height="428" alt="image" src="https://github.com/user-attachments/assets/54d45f9f-b2fa-4e3a-af73-9d04c5717c05" />


## 📊 Key Features

- Interactive KPI Cards
- Dynamic Filters & Slicers
- Drill-through Reports
- Cross-filtering Visuals
- Trend Analysis
- Department-wise Performance
- Patient Demographics
- Financial Analysis
- Operational Metrics

---

## 🛠️ Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Data Modeling
- Data Cleaning
- Business Intelligence
- Interactive Data Visualization

---

## 📊 Visualizations Used

- KPI Cards
- Line Chart
- Bar Chart
- Clustered Column Chart
- Donut Chart
- Pie Chart
- Tree Map
- Matrix Table
- Area Chart
- Slicers
- Navigation Buttons

---

## 📈 KPIs

- 👥 Total Patients
- 🏥 Total Admissions
- ✅ Total Discharges
- 🛏 Bed Occupancy Rate
- 💵 Total Revenue
- 📅 Average Length of Stay
- 😊 Patient Satisfaction
- 🩺 Department Performance

---

## 🧮 Sample DAX Measures

```DAX
Total Patients =
COUNT(Patients[Patient ID])

Total Revenue =
SUM(Billing[Amount])

Average Stay =
AVERAGE(Patients[Length of Stay])

Bed Occupancy % =
DIVIDE([Occupied Beds],[Total Beds],0)

Average Treatment Cost =
AVERAGE(Billing[Treatment Cost])
```

---

## 📂 Repository Structure

```
Healthcare-Analytics-Dashboard/
│
├── Healthcare dashboard.pbix
├── Dataset/
│   └── Healthcare_Data.csv
├── Images/
│   ├── dashboard-overview.png
│   ├── patient-analysis.png
│   └── financial-analysis.png
├── README.md
└── LICENSE
```

---

## 🚀 Getting Started

1. Clone this repository:

```bash
git clone https://github.com/yourusername/Healthcare-Analytics-Dashboard.git
```

2. Open **Healthcare dashboard.pbix** using Microsoft Power BI Desktop.

3. Refresh the dataset if required.

4. Explore the interactive dashboard.

---

## 📈 Business Insights

- Identify peak admission periods.
- Monitor hospital revenue trends.
- Analyze patient demographics.
- Compare department performance.
- Improve resource allocation.
- Track operational efficiency.
- Support data-driven healthcare decisions.

---

## 💡 Skills Demonstrated

- Power BI Dashboard Development
- Data Modeling
- Power Query (ETL)
- DAX Calculations
- Data Visualization
- Healthcare Analytics
- Business Intelligence
- KPI Design
- Dashboard Storytelling

---

## 🔮 Future Enhancements

- Real-time hospital data integration
- Predictive patient admission forecasting
- AI-powered healthcare insights
- Power BI Service deployment
- Mobile-responsive dashboard
- Row-Level Security (RLS)

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome. Feel free to fork this repository and submit a pull request.

---

## ⭐ Support

If you found this project helpful, consider giving it a ⭐ to support the repository.

---

## 👩‍💻 Author

**Riya Thokal**

- Aspiring Data Engineer
- Power BI Developer
- SQL Enthusiast
- Python Developer

**GitHub:** https://github.com/yourusername

**LinkedIn:** https://www.linkedin.com/in/your-linkedin/

---

## 📄 License

This project is licensed under the **MIT License**.
