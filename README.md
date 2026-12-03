# East Africa Financial Inclusion Analysis

An exploratory data analysis of formal financial account ownership across East Africa, examining how geography, technology access, and demographic and socioeconomic factors relate to access to banking services.

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## Table of Contents

- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Objective](#objective)
- [Key Business Questions](#key-business-questions)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Key Findings](#key-findings)
- [Tools and Technologies](#tools-and-technologies)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Recommendations](#recommendations)
- [Author](#author)

---

## Project Overview

Financial inclusion is a driver of economic development, giving individuals access to savings, payments, credit, and formal banking. Despite growth in financial technology and banking services across Africa, a large share of the population still lacks access to formal financial services.

This project analyses survey data from East Africa to identify the demographic, socioeconomic, and geographic factors associated with owning a formal bank account.

## Business Problem

Financial institutions and policymakers need reliable evidence to understand what drives financial exclusion. Without it, underserved populations are hard to identify, barriers to access remain unclear, and inclusion strategies risk being poorly targeted.

## Objective

To analyse financial inclusion patterns across East Africa, identify the factors associated with formal account ownership, and generate actionable insights that support financial institutions and policymakers in improving access to financial services.

## Key Business Questions

1. What percentage of individuals have access to formal financial accounts?
2. Which countries have the highest and lowest financial inclusion rates?
3. Do rural residents have lower account ownership than urban residents, and how does cellphone access relate to ownership?
4. Is there a relationship between gender and account ownership?
5. How do education level and job type affect financial inclusion?
6. How does age influence access to formal financial services?
7. Which demographic groups are the most financially excluded?

## Dataset

| Attribute | Detail |
|---|---|
| Source | East Africa Financial Inclusion Survey |
| File | `East_Africa_Financial_Inclusion_Survey.csv` |
| Records | 23,524 respondents |
| Features | 13 columns |
| Target variable | `bank_account` (Yes / No) |

**Fields analysed include:** `country`, `location_type`, `cellphone_access`, `education_level`, `job_type`, `gender_of_respondent`, and `age_of_respondent`.

## Methodology

1. **Data loading and inspection**: shape, data types, summary statistics, missing values, and duplicate checks.
2. **Exploratory data analysis**: percentage-based breakdowns of account ownership by:
   - Overall access
   - Country
   - Location type (rural vs. urban)
   - Cellphone access
   - Education level
   - Job type
   - Gender
   - Age group (Youth 16–25, Young Adult 26–35, Adult 36–50, Senior 51+)
3. **Visualisation**: bar charts built with Matplotlib to communicate each comparison, with account ownership rates plotted on a common 0–100% scale.

## Key Findings

- **Only 14.08% of respondents own a formal bank account**, while **85.92% do not**, indicating a substantial financial inclusion gap across the surveyed population.

> Detailed breakdowns by country, location, education, employment, gender, and age are produced and charted in the notebook. Add the headline figures from your outputs here (for example, the highest and lowest country rates and the most excluded demographic groups).

## Tools and Technologies

- **Python**
- **Pandas** and **NumPy** for data manipulation
- **Matplotlib** and **Seaborn** for visualisation
- **Jupyter Notebook** as the analysis environment

## Repository Structure

```
.
├── East_Africa_Financial_Inclusion_Analysis.ipynb   # Main analysis notebook
├── East_Africa_Financial_Inclusion_Survey.csv       # Dataset (add if licensing permits)
└── README.md
```

## Getting Started

**1. Clone the repository**

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

**2. Install dependencies**

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**3. Launch the notebook**

```bash
jupyter notebook East_Africa_Financial_Inclusion_Analysis.ipynb
```

Ensure the dataset CSV is in the same directory as the notebook before running.

## Recommendations

The analysis supports the following directions for institutions and policymakers:

- Investigate the barriers that keep most respondents outside the formal banking system.
- Target outreach at the demographic and geographic groups shown to have the lowest account ownership.
- Use cellphone access, where it is associated with higher ownership, as a channel for delivering financial services.

## Author

**IEniafe Ayomide Emmanuel and smaila Ainoko Aminu**
Learning Programme: SmartBizCrux Technologies
Coach: Timothy Amaefule
Project Category: Data Analytics | Exploratory Data Analysis | Financial Inclusion
