\# 🏏 IPL Data Engineering \& Analytics



\*\*An end-to-end IPL data engineering and analytics project using Databricks, PySpark, Delta Lake, and Medallion Architecture.\*\*



Transforming raw IPL match and ball-by-ball data into reliable, analytics-ready datasets and interactive dashboards.



\---



\## 📌 Project Overview



This project demonstrates an end-to-end data engineering workflow using IPL datasets covering the 2008–2025 seasons.



The pipeline processes raw CSV files through a structured \*\*Bronze → Silver → Gold\*\* Medallion Architecture using Databricks and PySpark. The transformed data is stored as Delta tables and used to build an interactive IPL Analytics Dashboard.



\### Key Highlights



\- Processed \*\*1,169 IPL matches\*\* and \*\*278,202 delivery records\*\*.

\- Implemented Medallion Architecture using PySpark and Delta Lake.

\- Performed data cleansing, standardization, deduplication, and validation.

\- Built analytical Gold tables for batting, bowling, teams, and matches.

\- Developed an interactive Databricks AI/BI dashboard with six pages.

\- Implemented data quality checks and aggregation validations.



\---



\## 🏗️ System Architecture







The pipeline follows a structured data engineering workflow:



1\. \*\*Data Source:\*\* IPL match and ball-by-ball CSV datasets.

2\. \*\*Databricks \& PySpark:\*\* Data ingestion, processing, and transformation.

3\. \*\*Delta Lake:\*\* Reliable storage across Bronze, Silver, and Gold layers.

4\. \*\*Analytics:\*\* Business-oriented aggregations and performance metrics.

5\. \*\*Dashboard:\*\* Interactive visualization and analytical insights.



\---



\## 🔄 Medallion Architecture







\### 🥉 Bronze Layer – Raw Data Ingestion



\- Ingested original IPL CSV files into Databricks.

\- Stored raw data as Delta tables.

\- Preserved source information and ingestion metadata.

\- Applied minimal transformations.



\*\*Output Tables:\*\*



\- `bronze\_matches`

\- `bronze\_deliveries`



\### 🥈 Silver Layer – Data Transformation



\- Cleaned and standardized source data.

\- Handled missing and inconsistent values.

\- Removed exact duplicate business records.

\- Standardized team names across seasons.

\- Validated extra runs and delivery-level data integrity.



\*\*Output Tables:\*\*



\- `silver\_matches`

\- `silver\_deliveries`



\### 🥇 Gold Layer – Business Analytics



Created analytical datasets for business-ready insights.



| Gold Table              | Purpose                                                |

| ----------------------- | ------------------------------------------------------ |

| `gold\_batting\_stats`    | Batter performance, runs, boundaries, and strike rates |

| `gold\_bowling\_stats`    | Wickets, economy, bowling average, and strike rates    |

| `gold\_team\_performance` | Team wins, losses, and win percentages                 |

| `gold\_match\_summary`    | Match-level analytical summaries                       |

| `gold\_team\_runs`        | Actual team runs aggregated from delivery-level data   |



\---



\## 🛠️ Technology Stack



| Technology             | Usage                               |

| ---------------------- | ----------------------------------- |

| Databricks             | Data engineering platform           |

| PySpark                | Distributed data processing         |

| Python                 | Data processing and validation      |

| Delta Lake             | Reliable data storage               |

| SQL                    | Analytical queries and aggregations |

| Medallion Architecture | Structured data pipeline            |

| Databricks AI/BI       | Interactive dashboards              |

| Git \& GitHub           | Version control and documentation   |



\---



\## 📊 IPL Analytics Dashboard



An interactive dashboard developed using Databricks AI/BI, featuring \*\*6 analytical pages, 13 datasets, and 31 visualizations/widgets\*\*.



\### Dashboard Previews



\*\*1. IPL Overview\*\*







\*\*2. Batting Intelligence\*\*







\*\*3. Bowling Intelligence\*\*







\*\*4. Team Performance\*\*







\*\*5. Match \& Venue Insights\*\*







\### Full Dashboard



\[View or download the complete IPL Analytics Dashboard PDF](screenshots/IPL\_Analytics\_Dashboard.pdf)



\---



\## 📈 Key Analytics



The Gold layer supports analysis of:



\- Top-performing batters by total runs.

\- Batting strike rates, fours, and sixes.

\- Leading wicket-takers and bowling economy.

\- Team performance across IPL seasons.

\- Match results and winning margins.

\- Venue-level scoring patterns.

\- Season-wise performance comparisons.



\---



\## 📂 Repository Structure



```text

IPL-Data-Engineering-Analytics/

│

├── notebooks/

│   ├── 01\_IPL\_Data\_Profiling.ipynb

│   ├── 02\_IPL\_Bronze\_Ingestion.ipynb

│   ├── 03\_IPL\_Silver\_Transformation.ipynb

│   └── 04\_IPL\_Gold\_Analytics.ipynb

│

├── dashboard/

│   └── IPL Analytics Dashboard 2026-11-20 13\_54\_35.lvdash.json

│

├── docs/

│   ├── architecture.png

│   └── medallion\_architecture.png

│

├── screenshots/

│   ├── 01\_ipl\_overview.png

│   ├── 02\_batting\_intelligence.png

│   ├── 03\_bowling\_intelligence.png

│   ├── 04\_team\_performance.png

│   ├── 05\_match\_venue\_insights.png

│   └── IPL\_Analytics\_Dashboard.pdf

│

├── README.md

└── .gitignore

```



\---



\## 📥 Dataset



The project uses publicly available IPL match and ball-by-ball datasets covering the 2008–2025 seasons.



\*\*Original Dataset Source:\*\* \[IPL Dataset GitHub Repository](PASTE\_DATASET\_GITHUB\_URL\_HERE)



Download the original dataset from the source repository and upload the required CSV files to your Databricks volume.



The raw dataset is not included in this repository because of its large size.



\---



\## 🚀 Reproducing the Project



\### Prerequisites



\- Databricks workspace (Free edition can be used).

\- Access to a Databricks notebook environment.

\- IPL source CSV datasets.

\- Basic knowledge of Python, PySpark, and SQL.



\### Execution Steps



1\. Clone or download this repository.



2\. Download the IPL datasets from the original source.



3\. Upload the CSV files to a Databricks volume.



4\. Import the notebooks into your Databricks workspace.



5\. Update file paths and catalog/schema references if your environment differs.



6\. Execute the notebooks in pipeline order:



&#x20;  - Data Profiling

&#x20;  - Bronze Ingestion

&#x20;  - Silver Transformation

&#x20;  - Gold Analytics



7\. Verify the generated Delta tables.



8\. Import the dashboard JSON into Databricks and update dataset references if necessary.



\*\*Note:\*\* The notebooks and dashboard are provided as project artifacts. Workspace-specific paths, permissions, and configuration may need adjustment before execution.



\---



\## 🔍 Data Quality \& Validation



Data validation was incorporated into the pipeline to improve reliability.



Checks included:



\- Null and duplicate record checks.

\- Match ID uniqueness.

\- Negative-run validation.

\- Extra-run integrity checks.

\- Legal delivery validation.

\- Gold aggregation consistency against source data.



\---



\## 🎯 Project Learnings



Through this project, I gained practical experience with:



\- Building an end-to-end data engineering pipeline.

\- Processing large datasets using PySpark.

\- Implementing Medallion Architecture.

\- Working with Delta Lake tables.

\- Performing data quality validation.

\- Developing analytical datasets using SQL.

\- Creating interactive dashboards with Databricks AI/BI.



\---



\## 👨‍💻 Author



\*\*Jebarsy Dyana\*\*



Computer Science \& Engineering Graduate | Aspiring AI Data Engineer



\- \*\*GitHub:\*\* \[@Jebarsydyana](https://github.com/Jebarsydyana)

\- \*\*LinkedIn:\*\* \[Connect with me](https://www.linkedin.com/in/jebarsy-dyana/)



\---



⭐ If you find this project useful, consider giving the repository a star!



