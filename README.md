# 🏏 IPL Data Engineering & Analytics

**An end-to-end IPL data engineering and analytics project built using Databricks, PySpark, Delta Lake, and Medallion Architecture.**

Transforming raw IPL match and ball-by-ball data into clean, reliable, analytics-ready datasets and interactive dashboards.

<p align="center">
  <img src="https://img.shields.io/badge/Databricks-Free%20Edition-orange?logo=databricks" />
  <img src="https://img.shields.io/badge/PySpark-Data%20Processing-red?logo=apachespark" />
  <img src="https://img.shields.io/badge/Delta%20Lake-Storage-blue" />
  <img src="https://img.shields.io/badge/Architecture-Medallion-purple" />
  <img src="https://img.shields.io/badge/Seasons-2008--2025-green" />
</p>

---

## 📌 Project Overview

This project implements an end-to-end data engineering pipeline using IPL datasets covering the **2008–2025 seasons**.

Raw CSV files are ingested and processed through a **Bronze → Silver → Gold** Medallion Architecture using Databricks and PySpark. The transformed data is stored in Delta tables and used to create an interactive IPL Analytics Dashboard using Databricks AI/BI.

### Key Highlights

- Processed **1,169 IPL matches** and **278,202 delivery records**.
- Implemented Medallion Architecture using PySpark and Delta Lake.
- Performed data cleansing, standardization, deduplication, and validation.
- Built analytical Gold tables for batting, bowling, team performance, and match summaries.
- Developed an interactive dashboard with **6 pages, 13 datasets, and 31 widgets**.
- Implemented data quality checks and aggregation validations.

---

## 🏗️ System Architecture

The project follows an end-to-end data engineering workflow, from raw data ingestion to business intelligence.

<p align="center">
  <img src="docs/architecture.png" alt="IPL Data Engineering System Architecture" width="100%" />
</p>

### Pipeline Workflow

1. **Data Source:** IPL match and ball-by-ball CSV datasets.
2. **Ingestion:** Load raw datasets into Databricks using PySpark.
3. **Transformation:** Clean, standardize, and validate data.
4. **Storage:** Store processed data in Delta Lake tables.
5. **Analytics:** Generate business-ready Gold-layer aggregations.
6. **Visualization:** Build an interactive IPL dashboard using Databricks AI/BI.

---

## 🔄 Medallion Architecture

The pipeline uses three layers to organize data processing and improve data quality.

<p align="center">
  <img src="docs/medallion_architecture.png" alt="Bronze Silver Gold Medallion Architecture" width="100%" />
</p>

### 🥉 Bronze Layer – Raw Data Ingestion

- Ingested original IPL CSV files into Databricks.
- Stored raw data as Delta tables.
- Preserved source information and ingestion metadata.
- Applied minimal transformations.

**Output tables:**
- `bronze_matches`
- `bronze_deliveries`

### 🥈 Silver Layer – Data Transformation

- Cleaned and standardized source data.
- Handled missing and inconsistent values.
- Removed exact duplicate business records.
- Standardized team names across seasons.
- Validated extra runs and delivery-level data integrity.

**Output tables:**
- `silver_matches`
- `silver_deliveries`

### 🥇 Gold Layer – Business Analytics

Created analytical datasets for business-ready insights.

| Gold Table | Purpose |
|---|---|
| `gold_batting_stats` | Batter performance, total runs, boundaries, and strike rates |
| `gold_bowling_stats` | Wickets, economy, bowling average, and strike rates |
| `gold_team_performance` | Team wins, losses, and win percentages |
| `gold_match_summary` | Match-level analytical summaries |
| `gold_team_runs` | Team runs aggregated from delivery-level data |

---

## 🛠️ Technology Stack

| Technology | Usage |
|---|---|
| Databricks Free Edition | Data engineering platform |
| PySpark | Distributed data processing |
| Python | Data processing and validation |
| Delta Lake | Reliable data storage |
| SQL | Analytical queries and aggregations |
| Medallion Architecture | Structured data pipeline |
| Databricks AI/BI | Interactive dashboard development |
| Git & GitHub | Version control and documentation |

---

## 📊 IPL Analytics Dashboard

An interactive dashboard developed using **Databricks AI/BI**, featuring six analytical pages, 13 datasets, and 31 visualizations/widgets.

### Dashboard Screenshots

#### 1. IPL Overview

High-level overview of IPL statistics, matches, teams, and scoring trends.

<p align="center">
  <img src="screenshots/01_ipl_overview.jpg" alt="IPL Overview Dashboard" width="100%" />
</p>

#### 2. Batting Intelligence

Analyze batter performance, total runs, strike rates, fours, sixes, and top run scorers.

<p align="center">
  <img src="screenshots/02_batting_intelligence.jpg" alt="Batting Intelligence Dashboard" width="100%" />
</p>

#### 3. Bowling Intelligence

Explore leading wicket-takers, bowling economy, bowling averages, and strike rates.

<p align="center">
  <img src="screenshots/03_bowling_intelligence.jpg" alt="Bowling Intelligence Dashboard" width="100%" />
</p>

#### 4. Team Performance

Compare team performance, wins, losses, win percentages, and season-wise results.

<p align="center">
  <img src="screenshots/04_team_performance.jpg" alt="Team Performance Dashboard" width="100%" />
</p>

#### 5. Match & Venue Insights

Explore match results, winning margins, venue scoring patterns, and match-level statistics.

<p align="center">
  <img src="screenshots/05_match_venue_insights.png" alt="Match and Venue Insights Dashboard" width="100%" />
</p>

### 📄 Full Dashboard Report

The complete dashboard is also available as a PDF.

<p align="center">
  <a href="screenshots/IPL_Analytics_Dashboard.pdf">
    <img src="https://img.shields.io/badge/View%20Full%20Dashboard-PDF-red?style=for-the-badge&logo=adobeacrobatreader" alt="View Full Dashboard PDF" />
  </a>
</p>

[**Open or download the complete IPL Analytics Dashboard PDF**](screenshots/IPL_Analytics_Dashboard.pdf)

---

## 📈 Key Analytics

The Gold layer supports analysis of:

- Top-performing batters by total runs.
- Batting strike rates, fours, and sixes.
- Leading wicket-takers and bowling economy.
- Team performance across IPL seasons.
- Match results and winning margins.
- Venue-level scoring patterns.
- Season-wise performance comparisons.

---

## 🔍 Data Quality & Validation

Data validation was incorporated throughout the pipeline to improve reliability and consistency.

Checks included:

- Null and duplicate record checks.
- Match ID uniqueness validation.
- Negative-run validation.
- Extra-run integrity checks.
- Legal delivery validation.
- Gold aggregation consistency against source data.

---

## 📂 Repository Structure

```text
IPL-Data-Engineering-Analytics/
│
├── notebooks/
│   ├── 01_IPL_Data_Profiling.ipynb
│   ├── 02_IPL_Bronze_Ingestion.ipynb
│   ├── 03_IPL_Silver_Transformation.ipynb
│   └── 04_IPL_Gold_Analytics.ipynb
│
├── dashboard/
│   └── IPL Analytics Dashboard 2026-11-20 13_54_35.lvdash.json
│
├── docs/
│   ├── architecture.png
│   └── medallion_architecture.png
│
├── screenshots/
│   ├── 01_ipl_overview.png
│   ├── 02_batting_intelligence.png
│   ├── 03_bowling_intelligence.png
│   ├── 04_team_performance.png
│   ├── 05_match_venue_insights.png
│   └── IPL_Analytics_Dashboard.pdf
│
├── README.md
└── .gitignore
```

---

## 📥 Dataset

The project uses publicly available IPL match and ball-by-ball datasets covering the 2008–2025 seasons.

**Original Dataset Source:** [IPL Dataset GitHub Repository](https://github.com/hmnshudhmn24/indian-premier-league-dataset-2008-2025?utm_source=chatgpt.com)

The raw datasets are not included in this repository because of their large size. Download the source files separately and upload the required CSV files to your Databricks volume.

---

## 🚀 Reproducing the Project

### Prerequisites

- Databricks workspace (Free Edition can be used).
- Access to Databricks notebooks and Delta tables.
- IPL source CSV datasets.
- Basic knowledge of Python, PySpark, and SQL.

### Execution Steps

1. Clone or download this repository.
2. Download the IPL datasets from the original source.
3. Upload the CSV files to a Databricks volume.
4. Import the notebooks into your Databricks workspace.
5. Update file paths and catalog/schema references if your environment differs.
6. Execute the notebooks in the following order:
   - Data Profiling
   - Bronze Ingestion
   - Silver Transformation
   - Gold Analytics
7. Verify the generated Delta tables.
8. Import the dashboard JSON into Databricks and update dataset references if necessary.

**Note:** The notebooks and dashboard are provided as project artifacts. Workspace-specific paths, permissions, and configurations may need adjustment before execution.

---

## 🎯 Project Learnings

Through this project, I gained practical experience with:

- Building an end-to-end data engineering pipeline.
- Processing large datasets using PySpark.
- Implementing Medallion Architecture.
- Working with Delta Lake tables.
- Performing data quality and validation checks.
- Developing analytical datasets using SQL.
- Creating interactive dashboards with Databricks AI/BI.
- Organizing and documenting data engineering projects using GitHub.

---

## 👨‍💻 Author

**Jebarsy Dyana**

Computer Science & Engineering Graduate | AI-Native Data Engineer

- **GitHub:** [@Jebarsydyana](https://github.com/Jebarsydyana)
- **LinkedIn:** [Connect with me](https://www.linkedin.com/in/jebarsy-dyana/)

---

⭐ If you find this project useful, consider giving the repository a star!
