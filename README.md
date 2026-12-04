# 🇨🇦 Canadian Tech-Housing Affordability Analysis

### Evaluating Employment Opportunities, Advertised Salaries, and Rental Housing Affordability Across Toronto, Vancouver, and Montréal

<p align="left">
  <a href="https://canadian-tech-housing-affordability.streamlit.app/">
    <img src="https://img.shields.io/badge/Live_Dashboard-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Live Streamlit Dashboard"/>
  </a>
  <img src="https://img.shields.io/badge/Course-DAMO--699--1_Fall_2026-0052CC?style=for-the-badge" alt="Course"/>
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Status-Completed-2ea44f?style=for-the-badge" alt="Status"/>
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="MIT License"/>
</p>

> **Interactive Dashboard:** Explore the data, affordability indicators, and statistical comparisons live at **[canadian-tech-housing-affordability.streamlit.app](https://canadian-tech-housing-affordability.streamlit.app/)**

---

## 📌 Project Overview

Canada's economic and innovation growth is heavily supported by skilled STEM and data professionals, with **Toronto (#3)**, **Vancouver (#9)**, and **Montréal (#11)** ranking among North America's leading technology talent markets (CBRE, 2026). However, for immigrating and relocating professionals, evaluating job opportunities by advertised salary alone is insufficient without accounting for local rental housing conditions.

This Master of Data Analytics Capstone Project (**DAMO-699-1**) investigates how advertised salaries align with rental housing costs across **Toronto**, **Vancouver**, and **Montréal** for three core data occupations:
* **Data Analyst**
* **Data Scientist**
* **Data Engineer**

By integrating multi-platform job postings, listing-level rental data, and official federal benchmarks, this project combines exploratory data analysis, non-parametric inferential statistics, 5,000-iteration percentile bootstrapping, threshold sensitivity analysis, and Shapley decomposition into an end-to-end analytical pipeline and interactive Streamlit dashboard.

---

## 🎯 Research Questions

**Central Question:**
> *To what extent do advertised salaries for data-related occupations align with rental housing costs across Toronto, Vancouver, and Montréal?*

**Supporting Sub-Questions:**
1. How do advertised salaries and job availability for **Data Analyst**, **Data Scientist**, and **Data Engineer** positions vary across the three cities?
2. How do monthly rental costs vary across **Toronto**, **Vancouver**, and **Montréal**?
3. Which combinations of **job position and city** show the most favorable relationship between salary and rental cost?

---

## 🗂️ Data Sources & Sample Selection

### 1. Primary & Supporting Datasets

| Domain | Source | Collection Method | Role in Analysis |
| :--- | :--- | :--- | :--- |
| **Job Postings (Primary)** | **Adzuna API & Jooble API** | Python API Ingestion | Advertised salaries, job roles, seniority levels, work modes, and posting counts |
| **Rental Listings (Primary)** | **Realtor.ca & Rentals.ca** | Structured Manual Collection | Listing-level monthly asking rents, bedroom counts, building types, square footage, and neighborhood ratings |
| **Wage Benchmarks (Supporting)** | **Government of Canada Job Bank** & **Statistics Canada (`14-10-0441-01`)** | Open Data Portals (2021–2025) | Official wage ranges, job prospects, and job vacancy vs. offered wage context |
| **Rental Benchmarks (Supporting)** | **Statistics Canada (`46-10-0092-01`)** & **CMHC (`34-10-0133-01`)** | Open Data Portals (2021–2025) | Official quarterly asking vs. paid rents and annual average occupied rents |

### 2. Data Cleaning & Sample Selection Funnel

To ensure analytical rigor, raw records underwent text normalization, pay-period annualization, duplicate handling, impossible-value imputation (e.g., imputing 7 Toronto listings with `< 100` sq ft using city-bedroom medians), and 1.5 IQR outlier filtering grouped by city/occupation and city/bedroom category:

| Processing Stage | Job Listings | Rental Listings |
| :--- | :---: | :---: |
| **Raw Collected Records** | 14,745 *(4,948 Adzuna + 9,797 Jooble)* | 360 *(180 Realtor.ca + 180 Rentals.ca)* |
| **Initial Cleaned Datasets (Valid Salaries / Complete Fields)** | 3,558 | 313 |
| **After Salary Review Exclusion** | 3,538 | 313 |
| **After Duplicate Handling (EDA Sample)** | **3,378** | **313** |
| **IQR Outliers Removed (1.5 IQR Rule)** | 83 | 18 |
| **Final Analytical Sample (Inferential & Affordability Models)** | **3,295** | **295** |

---

## 🔬 Analytical Methodology

1. **Exploratory Data Analysis (EDA):**
   * Prioritized **medians and interquartile ranges (IQR)** over means due to right-skewed salary and rental distributions.
   * Parsed **seniority levels** (`Intern/Co-op`, `Junior`, `Mid/not stated`, `Senior`, `Lead/Manager`) from job titles and evaluated rental distributions across bedroom categories and neighborhood ratings.
2. **Non-Parametric Inferential Statistics:**
   * **Kruskal-Wallis H-test** to evaluate overall differences across cities, occupations, and bedroom categories without assuming normality.
   * **Dunn's Pairwise Test** with **Holm-Bonferroni correction** ($\alpha = 0.05$) applied separately to 11 overall tests and 33 pairwise comparisons.
   * **Effect Sizes:** **Ordinal eta-squared** ($\eta^2_H$) for overall magnitude and **Cliff's delta** ($\delta$) for pairwise magnitude.
3. **Dual Housing Affordability Indicators:**
   * **Estimated Rent Burden (%)** *(adapting Statistics Canada's Shelter-Cost-to-Income Ratio)*:
     $$\text{Estimated Rent Burden} = \frac{\text{Median Monthly Rent} \times 12}{\text{Median Annual Salary}} \times 100$$
   * **Share of Affordable Rental Listings (%)** *(at the 30% gross income benchmark)*:
     $$\text{Affordable Listings (\%)} = \frac{\text{Listings with Rent Below Affordability Limit}}{\text{Total Eligible Listings}} \times 100$$
4. **Percentile Bootstrap Confidence Intervals (5,000 Iterations):**
   * Independent resampling with replacement (preserving original group sizes) to construct pointwise **95% confidence intervals** ($[Q_{0.025}, Q_{0.975}]$) for both affordability indicators and pairwise city gaps relative to **Toronto**.
5. **Affordability Threshold Sensitivity Analysis:**
   * Evaluated **66 alternative income allocation thresholds** (10% to 75% in 1-percentage-point increments) and computed the **minimum gross salary allocation** required to afford **50%**, **75%**, and **90%** of sampled rental listings.
6. **Shapley Decomposition:**
   * Quantified the exact marginal contribution of **advertised salary differences** vs. **rental market differences** to total affordability gaps relative to Toronto by averaging across alternative sequences of changes.
7. **Interactive Visualization:**
   * Built a multi-view **Streamlit** web application combining dynamic exploratory filters with precomputed inferential and bootstrap results.

---

## 📊 Key Results & Findings

### 1. Rental Costs Vary Far More Across Cities Than Salaries
* **Geographical Effect Sizes:** Rental costs showed a large geographical effect across cities ($\eta^2_H = 0.2655, p < .001$), whereas salary differences across cities were small ($\eta^2_H = 0.0037$ to $0.0354$) and **not statistically significant for Data Engineers** ($p = .0661$).
* **Toronto vs. Vancouver:** There were **no statistically significant salary differences** between Toronto and Vancouver for any of the three occupations, yet Vancouver's median monthly rent was **$402.50 higher** ($p = .0032, \delta = -0.311$).

### 2. Housing Affordability Estimates & 95% Bootstrap Confidence Intervals (30% Benchmark)

| City | Occupation | Estimated Rent Burden (%) | 95% Bootstrap CI | Affordable Listings (%) | 95% Bootstrap CI |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Montréal** | Data Engineer | **16.18%** | [14.38%, 18.45%] | **94.94%** | [88.61%, 100.00%] |
| **Montréal** | Data Scientist | **20.57%** | [18.75%, 22.83%] | **87.34%** | [77.22%, 94.94%] |
| **Montréal** | Data Analyst | **24.00%** | [22.38%, 26.44%] | **70.89%** | [60.76%, 81.01%] |
| **Toronto** | Data Engineer | **21.91%** | [19.86%, 24.52%] | **87.50%** | [72.12%, 94.23%] |
| **Toronto** | Data Scientist | **23.09%** | [20.88%, 25.65%] | **76.92%** | [68.27%, 86.54%] |
| **Toronto** | Data Analyst | **30.71%** ⚠️ | [27.43%, 34.09%] | **47.12%** | [37.50%, 59.62%] |
| **Vancouver** | Data Engineer | **26.18%** | [24.16%, 28.61%] | **62.50%** | [53.57%, 74.11%] |
| **Vancouver** | Data Scientist | **26.28%** | [24.00%, 29.74%] | **62.50%** | [50.89%, 75.00%] |
| **Vancouver** | Data Analyst | **34.29%** ⚠️ | [32.13%, 37.83%] | **33.93%** | [22.32%, 43.75%] |

* **Best Overall Affordability:** **Montréal** consistently offered the most favorable affordability across all three roles despite lower median advertised salaries.
* **Highest Rent Burden:** **Data Analysts in Vancouver** faced the steepest rent burden (**34.29%**, with the entire 95% CI above the 30% benchmark) and lowest rental accessibility (**33.93%**).

### 3. Shapley Decomposition (What Drives the Gap Relative to Toronto?)
Rental market differences dominated geographical affordability gaps across every occupation:
* **Montréal Data Analysts vs. Toronto:** Lower salaries increased rent burden by **+3.32 pp**, but lower rents reduced it by **-10.03 pp**, resulting in a net reduction of **-6.71 pp** (and **+23.77 pp** more affordable listings).
* **Vancouver Data Analysts & Scientists vs. Toronto:** Higher advertised salaries offset only **23.6%** (Analysts) and **10.2%** (Scientists) of Vancouver's higher rental cost contribution.
* **Vancouver Data Engineers vs. Toronto:** Both salary (**-8.41 pp**) and rental costs (**-16.59 pp**) negatively impacted accessibility, resulting in **25.00 pp** fewer affordable listings.

### 4. Threshold Sensitivity
Geographical affordability rankings persisted across all thresholds from 20% to 40%. To afford **75%** of sampled rental listings, a **Data Analyst** requires allocating:
* **31.33%** of gross salary in **Montréal**
* **37.83%** of gross salary in **Toronto**
* **48.00%** of gross salary in **Vancouver**

---

## 🛠️ Tech Stack & Tools

* **Language:** Python 3.11+
* **Data Processing & Analysis:** `pandas`, `numpy`, `scipy`, `statsmodels`, `scikit-posthocs`
* **Visualization & Dashboard:** `streamlit`, `plotly`, `matplotlib`, `seaborn`
* **APIs & Data Sources:** Adzuna API, Jooble API, Statistics Canada Open Data, CMHC, Canada Job Bank
* **Collaboration & Project Management:** Git, GitHub, Taiga

---

## 📁 Repository Structure

```text
canadian-tech-housing-affordability/
├── Jupyter Notebooks (for reference)/   # Exploratory, cleaning & statistical notebooks
├── data/                                # Raw, cleaned, and supporting benchmark datasets
├── demo/                                # Dashboard demo assets and Streamlit app files
├── output/                              # Generated figures, summary tables & statistical outputs
├── Report/                              # Report for the entire Project.
├── src/                                 # Modular Python scripts for ingestion, cleaning & analysis
├── INDICATORS.md                        # Mathematical definitions of affordability indicators
├── LICENSE                              # MIT License
├── README.md                            # Project overview and documentation
├── requirements.txt                     # Python dependencies
└── setup.py                             # Package setup configuration
```

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/rishitej09/canadian-tech-housing-affordability.git
cd canadian-tech-housing-affordability
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the Interactive Dashboard Locally
```bash
streamlit run demo/app.py
```
*(Or access the deployed version directly at [canadian-tech-housing-affordability.streamlit.app](https://canadian-tech-housing-affordability.streamlit.app/))*

---

## ⚠️ Limitations & Scope Notes

* **Non-Probability Sampling:** Job postings and manual rental listings were not probability-sampled; bootstrap confidence intervals reflect sampling variability within the collected data rather than total market guarantees.
* **Gross vs. Net Income:** Affordability indicators use gross advertised annual salaries (pre-tax) and do not account for provincial tax differences (ON, BC, QC), utilities, or other living expenses.
* **Keyword-Based Classification:** Job roles were assigned via API search keywords rather than standardized title taxonomies, and only postings disclosing salaries were included in compensation models.
* **Point-in-Time Snapshot:** Primary listings represent a cross-sectional snapshot rather than a longitudinal time series.

---

## 👥 Project Team (Group 1)

**Course:** `DAMO-699-1: Fall 2026 Capstone Project` — Master of Data Analytics  
**Instructor:** Professor Bilal Eltoufaili  

* **Rishi Tej Ramavath**
* **Nisarg Patel**
* **Manuel Quintero**
* **Manraj Singh**
* **Guillermo Reina**

---

## 📄 License

This project's source code is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details. Official supporting datasets from Statistics Canada and CMHC remain governed by the [Statistics Canada Open Licence](https://www.statcan.gc.ca/en/reference/licence).