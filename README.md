# 🎓 Student Performance – Academic & Behavioral Insights

An interactive **Power BI** dashboard that brings together student scores, attendance and behavior records to show how academic performance relates to day-to-day conduct across classes, sections, subjects and terms.

---

## 📸 Dashboard Preview

![Student Performance Dashboard](Screenshot/Screenshot%202026-11-28%20180930.png)

---

## 📌 Project Overview

| Item | Details |
|------|---------|
| **Tool** | Microsoft Power BI Desktop |
| **Language** | DAX (measures), Power Query (M) |
| **Data Source** | 4 CSV files (Students, Scores, Attendance, Behavior) |
| **Goal** | Analyse academic performance together with attendance and behavior patterns |
| **Output** | `Student Performance Dashboard - Academic & Behavioral Insights.pbix` |

---

## 🎯 Objectives

- Track overall **score %**, **average score per subject**, and **attendance %** through KPI cards.
- Compare **subject-wise performance across classes**.
- Understand the **distribution of behavior types** among students.
- Observe **score trends across terms**.
- Identify low-performing students quickly using **conditional formatting**.
- Let users explore the data by **Subject, Section, Student ID and Term** using slicers.

---

## 🗂️ Dataset Description

| File | Rows | Columns | Description |
|------|------|---------|-------------|
| `Students.csv` | ~1,000 | StudentID, Name, Gender, Class, Section | Student master (dimension) table |
| `Scores.csv` | ~30,000 | StudentID, Subject, ExamType, Score, MaxScore, Term | Exam results per student, subject and term |
| `Attendance.csv` | ~100,000 | StudentID, Date, Status, Reason | Daily attendance records |
| `Behavior.csv` | ~6,500 | StudentID, Date, BehaviorType, Notes | Behavior incidents and observations |

---

## 🔄 Workflow

```
┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│ 1. Import    │ → │ 2. Clean &   │ → │ 3. Data      │ → │ 4. DAX       │ → │ 5. Visuals & │
│    CSV Data  │   │    Transform │   │    Model     │   │    Measures  │   │    Dashboard │
└──────────────┘   └──────────────┘   └──────────────┘   └──────────────┘   └──────────────┘
```

### 1️⃣ Data Import
- Loaded `Students`, `Scores`, `Attendance` and `Behavior` CSV files into Power BI using **Get Data → Text/CSV**.

### 2️⃣ Data Cleaning & Transformation (Power Query)
- Verified data types (text, whole number, decimal, date).
- Checked for nulls, duplicates and inconsistent values.
- Promoted headers and renamed columns for clarity.

### 3️⃣ Data Modeling
- `Students` is the central **dimension** table; `Scores`, `Attendance` and `Behavior` are **fact** tables.
- Created one-to-many relationships on **StudentID** (Students → Scores / Attendance / Behavior).

```
                    ┌──────────────┐
                    │   Students   │
                    │  (StudentID) │
                    └──────┬───────┘
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
   ┌────────────┐   ┌─────────────┐   ┌────────────┐
   │   Scores   │   │ Attendance  │   │  Behavior  │
   └────────────┘   └─────────────┘   └────────────┘
```

### 4️⃣ DAX Measures
All measures are stored in a dedicated **`_Measures`** table to keep the model organised.

| Measure | Purpose |
|---------|---------|
| `%Score` | Overall score percentage (total score ÷ total max score) |
| `Avg Score per Subject` | Average score across subjects |
| `Attendance %` | Share of days marked present |
| `Behavior Count` | Number of behavior records |
| `Performance Category` | Classifies performance as Low / Medium / High based on score % |

### 5️⃣ Visualisation & Dashboard Design
- Built KPI cards, charts, table and slicers.
- Applied a consistent grey theme with custom icons from the `Assets` folder.
- Added conditional formatting to highlight low scores in red.

---

## 📊 Dashboard Components

| Component | Visual Type | Insight |
|-----------|-------------|---------|
| **%Score** | KPI Card | Overall score percentage – **49.87%** |
| **Avg. Score per Subject** | KPI Card | Average subject score – **49.87** |
| **Attendance %** | KPI Card | Overall attendance – **90.05%** |
| **Performance** | KPI Card | Performance category – **Low** |
| **Avg. Score by Subject and Class** | Clustered Column Chart | Compares English, Geography, History, Math and Science across classes |
| **Student Table** | Table with conditional formatting | StudentID, Name and Score; low scores highlighted in red |
| **Behavior Type Distribution** | Donut Chart | Disruptive, Late, Helpful, Participative, Absent without notice (~20% each) |
| **Performance by Term** | Line Chart | Total score trend across Term 1, Term 2 and Term 3 |
| **Slicers** | Dropdown | Filter by Subject, Section, StudentID and Term |

---

## 💡 Key Insights

- 📉 Overall score is **49.87%**, placing performance in the **Low** category.
- ✅ Attendance is healthy at **90.05%**, so low scores are not explained by absence alone.
- 📚 Average scores are fairly uniform (~49–52) across subjects and classes, with no standout subject.
- 🧑‍🏫 Behavior types are almost evenly split (~20% each), so negative behaviors (Disruptive, Late, Absent without notice) make up roughly **60%** of records.
- 📆 Total score is highest in **Term 3** and declines through Term 2 to Term 1.

---

## 📁 Project Structure

```
Practical Exam/
│
├── Assets/                  # Icons used in the dashboard
│   ├── elearning.png
│   ├── good-score.png
│   ├── immigration.png
│   ├── performance.png
│   └── roll-call.png
│
├── Data/                    # Source datasets
│   ├── Attendance.csv
│   ├── Behavior.csv
│   ├── Scores.csv
│   └── Students.csv
│
├── Screenshot/              # Dashboard preview
│   └── Screenshot 2026-11-28 180930.png
│
├── Student Performance Dashboard - Academic & Behavioral Insights.pbix
└── README.md
```

---

## 🚀 How to Run

1. Clone or download this repository.
2. Open `Student Performance Dashboard - Academic & Behavioral Insights.pbix` in **Power BI Desktop**.
3. If prompted, update the data source path: **Home → Transform data → Data source settings** and point to the `Data/` folder.
4. Click **Refresh** to reload the data.
5. Use the slicers to explore the dashboard.

---

## 🛠️ Skills Demonstrated

- Data import and cleaning with Power Query
- Star-schema data modeling
- DAX measures and organisation in a measures table
- Dashboard design, KPI cards and conditional formatting
- Interactive filtering with slicers
- Turning data into actionable insights

---

## 👤 Author

**Akshar**
Red & White Skill Education – Power BI Practical Exam

---

> *Built with ❤️ using Microsoft Power BI*
