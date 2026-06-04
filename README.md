# 🏥 Hospital Emergency Room Dashboard

An interactive Excel dashboard for analyzing Hospital Emergency Room data, built to track patient metrics, wait times, admission patterns, and department referrals on a monthly basis.

![Dashboard Preview](https://github.com/KundanPw/hospital-er-dashboard-excel/blob/main/Screenshot%202026-06-04%20134839.png)

---

## 📊 Project Overview

This project transforms raw hospital emergency room data into a clean, interactive dashboard that allows healthcare administrators and analysts to monitor key performance indicators at a glance. The dashboard supports filtering by **year** and **month** using interactive slicers, updating all charts and KPIs automatically.

---

## 📁 Dataset

- **File:** `Hospital_Emergency_Room_Data.csv`
- **Total Records:** 9,216 patient entries
- **Time Period:** January 2023 – December 2024

### Columns in the dataset

| Column | Description |
|---|---|
| Patient Id | Unique identifier for each patient |
| Patient Admission Date | Date and time of ER admission |
| Patient First Initial | First initial of patient's name |
| Patient Last Name | Last name of patient |
| Patient Gender | Gender of patient (M/F) |
| Patient Age | Age of patient (1–79 years) |
| Patient Race | Patient's racial/ethnic background |
| Department Referral | Department the patient was referred to |
| Patient Admission Flag | Whether patient was admitted (True/False) |
| Patient Satisfaction Score | Score out of 10 (avg: 4.99) |
| Patient Waittime | Wait time in minutes (10–60 mins) |

---

## 📈 Dashboard Features

### KPI Cards
- **Total Patients** — total number of ER visits for selected period
- **Average Wait Time** — average time (in minutes) patients waited
- **Patient Satisfaction Score** — average satisfaction rating out of 10

### Charts & Visuals
- **Patient Attend Status** — donut chart showing on-time vs delayed attendance (Delay: 38–44% | On-time: 56–62%)
- **Genderwise Analysis** — donut chart showing male vs female patient split (Male: ~49% | Female: ~51%)
- **Age Group Distribution** — bar chart showing patient count across 8 age groups (0–9, 10–19 ... 70–79)
- **Admission Status Table** — breakdown of admitted vs not admitted patients with percentages
- **No. of Patient By Department Referral** — horizontal bar chart showing referrals across 7 departments

### Department Referrals Tracked
- General Practice (highest — 1,840 patients)
- Orthopedics (995)
- Physiotherapy (276)
- Cardiology (248)
- Neurology (193)
- Gastroenterology (178)
- Renal (86)

### Interactive Filters (Slicers)
- **Year Slicer** — filter between 2023 and 2024
- **Month Slicer** — filter by individual month (Jan–Dec)

---

## 🛠️ Tools Used

- **Microsoft Excel** — dashboard design, charts, pivot tables, slicers
- **Pivot Tables** — data aggregation and dynamic filtering
- **Pivot Charts** — bar charts, donut charts, sparklines
- **Custom Slicer Styles** — styled with navy and teal color palette
- **Conditional Formatting** — visual highlights for key metrics

---

## 🎨 Design Choices

| Element | Color | Hex |
|---|---|---|
| Background / Header | Dark Navy | `#0C2D4E` |
| Cards & Accents | Teal | `#1D9E75` |
| Chart Bars | Dark Navy | `#0C2D4E` |
| Slicer Selected | Navy | `#0C2D4E` |
| Slicer Unselected | Teal | `#1D9E75` |

---

## 💡 Key Insights from the Data

- Average patient wait time is approximately **35 minutes**
- Around **50% of patients are admitted** and 50% are not
- **General Practice** receives the highest department referrals by far
- Patient age is fairly evenly distributed across all age groups
- Gender split is nearly equal — **51% Female, 49% Male**
- Patient satisfaction averages around **5 out of 10**

---

## 🚀 How to Use

1. Download the `.xlsx` file from this repository
2. Open in **Microsoft Excel** (2016 or later recommended)
3. Click **Enable Editing** if prompted
4. Use the **Year** slicer to switch between 2023 and 2024
5. Use the **Month** slicer to filter by a specific month
6. All KPIs and charts will update automatically

---

## 📂 Repository Structure

```
hospital-er-dashboard-excel/
│
├── Hospital_Manage_Patient_Data_And_Create_Dashboard.xlsx   # Main Excel dashboard
├── Hospital_Emergency_Room_Data.csv                         # Raw dataset
├── README.md                                                # Project documentation
└── dashboard_screenshot.png                                 # Dashboard preview image
```

---

## 🙋 About

This project was built as a data analytics learning project to practice Excel dashboard design, data visualization, and storytelling with data in a real-world healthcare context.

---

## 📬 Feedback

If you have suggestions or feedback, feel free to open an issue or connect with me on [LinkedIn](https://www.linkedin.com/in/kundan-mca/?skipRedirect=true).

---

⭐ If you found this project helpful, please give it a star!
