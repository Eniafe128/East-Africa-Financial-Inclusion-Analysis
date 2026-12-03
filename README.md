Socio-Economic Drivers of Financial Inclusion in East Africa

Exploratory Data Analysis Using Python

"Python" (https://img.shields.io/badge/Python-3.x-blue?logo=python)
"Pandas" (https://img.shields.io/badge/Pandas-Data_Analysis-150458?logo=pandas)
"NumPy" (https://img.shields.io/badge/NumPy-Scientific_Computing-013243?logo=numpy)
"Matplotlib" (https://img.shields.io/badge/Matplotlib-Data_Visualization-11557c)
"Jupyter" (https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
"Project" (https://img.shields.io/badge/Project-Exploratory_Data_Analysis-success)

1. Project Overview

Financial inclusion plays a significant role in economic development by providing individuals and households with access to essential financial services.

However, access to formal banking services varies across geographical locations and socio-economic groups.

This project investigates the socio-economic drivers of financial inclusion in East Africa, using Python to explore patterns in bank-account ownership across Kenya, Rwanda, Tanzania, and Uganda.

The analysis focuses on understanding how education, employment, geographical location, and cellphone access relate to financial inclusion.

Through data cleaning, exploratory data analysis (EDA), statistical summaries, and visualisations, the project seeks to uncover patterns that can support informed decision-making and financial inclusion initiatives.

2. Project Objectives

The primary objective is to investigate how socio-economic characteristics influence observed patterns of formal financial inclusion in East Africa.

Specific objectives include:

- Examine bank-account ownership across the four selected countries.
- Identify education levels associated with higher bank-account ownership.
- Investigate differences in financial inclusion between urban and rural populations.
- Analyse bank-account ownership across different employment categories.
- Explore the relationship between cellphone access and financial inclusion.
- Examine how education and geographical location interact with bank-account ownership.
- Generate meaningful insights that can support financial inclusion strategies.

3. Key Research Questions

This project seeks to answer the following questions:

1. Which education levels have the highest bank-account ownership rates?
2. Which employment categories demonstrate higher levels of financial inclusion?
3. How does bank-account ownership differ across Kenya, Rwanda, Tanzania, and Uganda?
4. Is there a difference in financial inclusion between urban and rural respondents?
5. How does cellphone access relate to bank-account ownership?
6. What patterns emerge when education levels are examined alongside geographical location?

4. Dataset Description

The analysis uses the following dataset:

Dataset: "East_Africa_Financial_Inclusion_Survey.csv"

Geographical Coverage:

- Kenya
- Rwanda
- Tanzania
- Uganda

Survey Period: 2016–2018

The dataset contains demographic and socio-economic information about respondents, including:

Variable| Description
"country"| Country of the respondent
"year"| Survey year
"uniqueid"| Unique respondent identifier
"age_of_respondent"| Age of the respondent
"household_size"| Number of individuals in the household
"bank_account"| Whether the respondent owns a bank account
"location_type"| Urban or rural location
"cellphone_access"| Whether the respondent has cellphone access
"education_level"| Educational attainment
"job_type"| Employment category

The target variable for measuring formal financial inclusion is "bank_account".

5. Tools and Technologies

The project was implemented using Python and the following libraries:

Tool/Library| Application
Python| Data analysis and programming
Pandas| Data manipulation and analysis
NumPy| Numerical operations
Matplotlib| Data visualisation
Jupyter Notebook| Interactive analysis and documentation

6. Project Methodology

The project follows a structured Exploratory Data Analysis (EDA) workflow.

Step 1: Data Loading and Understanding

- Import the required Python libraries.
- Load the dataset using Pandas.
- Examine the first few records, columns, data types, and survey coverage.

Step 2: Data Quality Assessment

- Generate descriptive statistics.
- Identify missing values.
- Check for duplicate records.
- Examine numerical ranges and potential outliers.

Step 3: Data Cleaning and Preparation

- Standardise text values.
- Handle blank strings and missing values.
- Remove exact duplicate records.
- Check logical ranges for age, household size, and survey year.
- Convert bank-account ownership into a binary variable (Yes = 1, No = 0).

Step 4: Exploratory Data Analysis
Investigate financial inclusion across:

- Countries
- Urban and rural locations
- Education levels
- Employment categories
- Cellphone access

Step 5: Data Visualisation
Use charts and graphical representations to communicate patterns and differences in bank-account ownership.

Step 6: Validation

- Reconcile grouped respondent counts.
- Independently recalculate overall ownership rates.
- Validate consistency between the grouped results and overall figures.

Step 7: Interpretation and Recommendations
Interpret the findings, identify potential financial inclusion gaps, and develop practical recommendations.

7. Expected Analytical Outputs

The notebook generates:

- Bank-account ownership rates by country.
- Urban versus rural financial inclusion comparisons.
- Financial inclusion by education level.
- Bank-account ownership by employment category.
- Financial inclusion comparisons based on cellphone access.
- Education and location demographic heatmap.
- Cross-tabulations and descriptive statistics.
- Automated summaries of the highest and lowest observed ownership rates.

8. Key Insights and Business Relevance

The analysis provides a foundation for understanding financial inclusion gaps across different socio-economic groups.

The findings can help:

- Financial institutions identify underserved population groups.
- Policymakers understand differences in access to formal banking.
- Financial service providers develop more inclusive banking strategies.
- Researchers investigate socio-economic barriers to financial inclusion.
- Development organisations identify areas requiring further intervention.

Note: Specific numerical findings are generated when the notebook is executed with the dataset. They should be interpreted alongside respondent counts and the survey's limitations.

9. Project Structure

East-Africa-Financial-Inclusion/
│
├── East_Africa_Financial_Inclusion_Analysis.ipynb
│
├── East_Africa_Financial_Inclusion_Survey.csv
│
├── East_Africa_Financial_Inclusion_Cleaned.csv
│
├── East_Africa_Financial_Inclusion_Summary.xlsx
│
└── README.md

The cleaned CSV and Excel summary workbook are generated when the relevant export cell in the notebook is executed.

10. How to Run This Project

To reproduce the analysis locally:

1. Clone the repository

git clone https://github.com/your-username/your-repository-name.git

2. Navigate into the project directory

cd East-Africa-Financial-Inclusion

3. Install the required libraries

pip install pandas numpy matplotlib jupyter

4. Ensure the dataset is available

Place "East_Africa_Financial_Inclusion_Survey.csv" in the same directory as the notebook.

5. Launch Jupyter Notebook

jupyter notebook

6. Open and execute

Open "East_Africa_Financial_Inclusion_Analysis.ipynb" and run the notebook cells sequentially.

11. Limitations

The following limitations should be considered when interpreting the results:

- Time coverage: The dataset covers 2016–2018 and should not be interpreted as representing current financial inclusion rates.
- Causality: The analysis identifies associations rather than proving causal relationships.
- Survey representation: The findings depend on the survey's sampling design. Survey weights were not applied.
- Sample sizes: Smaller respondent groups may produce less stable ownership rates.
- Measurement scope: Bank-account ownership is used as the measure of formal financial inclusion; it does not capture every dimension of financial access, such as credit, insurance, savings, or mobile money.

12. Conclusion

This project demonstrates how Python-based exploratory data analysis can be used to investigate socio-economic patterns in financial inclusion.

By examining differences across countries, education levels, employment categories, geographical locations, and cellphone access, the analysis provides a structured approach to understanding disparities in bank-account ownership.

The project also highlights the importance of data quality, appropriate visualisation, analytical validation, and responsible interpretation when using data to support real-world decisions.

---

Project Contributors

Project Team: Aminu Ismaila Ainoko & Ayomide Eniafe Emmanuel

Learning Programme: SmartBizCrux Technologies

Coach: Timothy Amaefule

Project Category: Data Analytics | Exploratory Data Analysis | Financial Inclusion

---

Developed using Python, Pandas, NumPy, Matplotlib, and Jupyter Notebook.
