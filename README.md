# Automated ETL Pipeline & Business Intelligence Dashboard — Lomba Peneliti Belia (2016–2025)

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data_Cleaning-150458?logo=pandas&logoColor=white)
![Google Sheets API](https://img.shields.io/badge/Google_Sheets-gspread_API-34A853?logo=googlesheets&logoColor=white)
![Looker Studio](https://img.shields.io/badge/BI-Google_Looker_Studio-4285F4?logo=google&logoColor=white)

> **Live Interactive Dashboard:** [View Dashboard on Google Looker Studio](https://datastudio.google.com/reporting/f0d82706-a2ff-465b-9433-bd4bc5d56e08)

## 1. Executive Summary & Business Problem
**Center for Young Scientists (CYS)** organizes the annual **Lomba Peneliti Belia (LPB)**, a national youth research competition across 34 Indonesian provinces. Between 2016 and 2025, participant records accumulated across **125 fragmented Excel/Google Sheets files (>10,000 raw participant rows)**. 

Prior to this project, reporting relied on manual spreadsheet compilation and static graphics, creating two major operational bottlenecks:
1. **Severe Data Inconsistency:** Non-standardized school names, gender labels, grade formats, research categories, and duplicate records prevented reliable multi-year aggregation.
2. **Lack of Formal Performance Metrics:** CYS had no standardized Key Performance Indicators (KPIs) to evaluate longitudinal program growth or support National Achievement Center (*Puspresnas*) curation.

This project delivers an **end-to-end automated Python ETL pipeline** integrated with a **single-page Google Looker Studio BI dashboard**, eliminating manual copy-pasting and achieving an **89.33 / 100 usability score** in stakeholder evaluation.

![Dashboard Preview](assets/dashboard_preview.png)

---

## 2. System Architecture & Tech Stack
Built using the **Design Science Research Methodology (DSRM)** and a lightweight BI architecture tailored for organizational scalability without heavy relational data warehouse overhead:

* **Data Source:** 125 regional spreadsheets (Excel/Google Sheets) spanning 34 provinces (2016–2025).
* **ETL Environment:** Python 3.10 (`pandas`, `numpy`, `re`, `thefuzz`, `gspread`, `google-auth`) executed in Google Colab.
* **Centralized Data Storage:** Google Sheets (`Master Sheet LPB 2016–2025`), structured into 6 analytical tabs (`Main Data`, `Trend`, `Jenjang`, `Gender`, `Kelas`, `Bidang Penelitian`) containing <2,000 clean aggregated rows.
* **Visualization Layer:** Google Looker Studio single-page interactive dashboard with dynamic `Province` and `Year` filters.

![System Architecture](assets/etl_architecture.png)

---

## 3. Automated ETL Pipeline (`notebooks/etl_pipeline_gspread.ipynb`)

### A. Extract
* Automated batch ingestion using `pathlib.Path.glob("*.xlsx")` across 125 regional files, dynamically extracting `tahun` (year) and `provinsi` (province) metadata from standardized filenames.

### B. Transform (6 Data Quality & Normalization Pipelines)
1. **Gender Standardization:** Mapped inconsistent labels (`"L"`, `"Laki"`, `"Male"`, etc.) into standardized `"Laki-laki"` and `"Perempuan"` categories.
2. **Supervising Teacher Entity Resolution:** Cleaned punctuation/whitespace via regex and applied fuzzy string matching (`fuzz.ratio > 91`) to deduplicate unique supervising teachers.
3. **School Name Normalization:** Standardized casing, whitespace, and Indonesian school abbreviations via regex (e.g., converting `"SMAN"`, `"SMA N"`, `"Sekolah Menengah Atas"` into `"SMA NEGERI"`).
4. **Education Level Classification:** Extracted school tiers (`SMP`, `MTs`, `SMA`, `MA`, `SMK`) using regex boundary matching on normalized school names.
5. **Student Grade Normalization:** Converted mixed Roman numerals and text (`"VII"`, `"Kelas 7"`, `"Tujuh"`) into standardized numeric grades (`7`–`12`).
6. **Research Field Mapping:** Standardized diverse topic labels into **10 official LPB categories**: Computer Science (`CS`), Mathematics (`M`), Physics (`P`), Environmental Science (`ES`), Life Sciences (`LS`), Economics (`E`), Geography (`G`), History (`H`), Psychology (`PS`), and Sociology (`SO`).

### C. Load
* Automated loading into Google Sheets via the **`gspread` API** (`worksheet.clear()` followed by `worksheet.update()`), supporting full historical initialization and clean full-load refreshes for subsequent competition cycles.

---

## 4. Key Performance Indicators (GQM Framework)
Through semi-structured interviews with CYS leadership and the **Goal–Question–Metric (GQM)** framework, **11 KPIs** were formulated and validated:

| Strategic Goal | Key Performance Indicator (KPI) | Visualization Format | Priority |
| :--- | :--- | :--- | :--- |
| **Consistent Participant Growth** | 1. Total Participants per Year | KPI Scorecard | High |
| | 2. Year-over-Year (YoY) Participant Growth Rate (%) | KPI Scorecard Delta | High |
| | 3. Participant Gender Ratio (Male vs. Female) | Donut Chart | Medium |
| **School Outreach Expansion** | 4. Total Participating Schools per Year | KPI Scorecard | High |
| | 5. School Distribution by Level (`SMP`, `SMA`, `SMK`, `MA`, `MTs`) | Horizontal Bar Chart | Medium |
| | 6. Student Distribution by Grade (`7`–`12`) | Horizontal Bar Chart | Medium |
| **Educator Engagement** | 7. Total Unique Supervising Teachers per Year | KPI Scorecard | Medium |
| **Research Field Diversity** | 8. Research Distribution Across 10 LPB Fields | Horizontal Bar Chart | High |
| | 9. Top 3 Most Popular Research Fields per Year | Top-N Horizontal Bar | High |
| **Student Research Productivity** | 10. Total Research Projects per Year | KPI Card & Line Chart | High |
| | 11. Unique Research Topic Proportion *(2025 baseline only)* | Excluded from multi-year chart | Low |

---

## 5. Key Analytical Findings (2016–2025)
* **10-Year Growth & Post-Pandemic Recovery:** National participation grew from **1,565 participants (948 projects)** in 2016 to an all-time peak of **2,805 participants (1,485 projects)** in 2024—recovering strongly after a COVID-19 dip in 2021 (920 participants)—before normalizing to **2,175 participants (-18.2% YoY)** across **483 schools** and **752 supervising teachers** in 2025.
* **Dominant Research Domains:** Environmental Science (`ES`), Life Sciences (`LS`), and Social/Behavioral Sciences (`SO`, `PS`) consistently ranked as the top research fields nationwide.

---

## 6. Usability Evaluation (DATUS)
Evaluated using the **Dashboard Assessment Usability Tool (DATUS)** (20 Likert-scale items across 8 usability dimensions) with **6 key stakeholders** (Director, Treasurer, Secretary, Program Manager, Operational Manager, and Supervising Teacher):

* **Overall Usability Score:** **89.33 / 100** (Median: `90`, Min: `82`, Max: `100` | Mean Likert: `4.44 / 5.00` — *Satisfactory*).
* **Top-Performing Dimensions:** Satisfaction (`4.54`), Operability (`4.53`), Effectiveness (`4.50`), and UI Aesthetics (`4.50`).

---

## 7. Data Privacy & Security
* **Zero PII Exposure:** Raw participant spreadsheets containing student names, emails, and school contact details are strictly excluded from this repository. The `data/` directory provides only an anonymized, aggregated sample matching the production Google Sheets schema.
* **Credential Protection:** Google Service Account keys (`credentials.json`) and internal spreadsheet IDs are omitted from the codebase.
