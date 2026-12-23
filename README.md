# LinkedIn Job Market Intelligence & Skills Demand Analytics

## Project Overview

An end-to-end data analytics project that explores job market demand, career opportunities, hiring geography, and technical skill requirements using a dataset of over 1.3 million LinkedIn job postings.

The project focuses on identifying demand patterns across Data Analyst, Business Analyst, Data Engineer, Data Scientist, BI Analyst, and other analytics-related roles. It combines Python-based data processing and exploratory analysis with an interactive Power BI dashboard to transform raw job-market data into meaningful insights.

## Business Objectives

- Analyse job posting distribution across countries, cities, and companies.
- Identify demand for analytics and data-related career roles.
- Understand the distribution of job levels and employment types.
- Identify frequently requested skills across different career roles.
- Compare Data Analyst and Business Analyst skill requirements.
- Build an interactive dashboard to communicate findings effectively.

## Dataset

**Source:** [1.3M LinkedIn Jobs & Skills (2024) – Kaggle](https://www.kaggle.com/datasets/asaniczka/1-3m-linkedin-jobs-and-skills-2024)

The dataset contains approximately:

- 1,348,454 job postings
- 1,296,381 job-skills records
- 90,000+ companies
- Job information covering four countries

The dataset includes job titles, company details, locations, job levels, employment types, and associated skills.

**Note:** The dataset is a public Kaggle dataset, not an official LinkedIn data release.

## Tools & Technologies

- **Python:** Data cleaning, transformation, analysis and visualization
- **Pandas & NumPy:** Data manipulation and processing
- **Matplotlib & Seaborn:** Exploratory data visualization
- **Power BI:** Interactive dashboard development
- **DAX:** Measures and calculated metrics
- **Jupyter Notebook:** Analysis and documentation
- **SQL:** Database and analytical query work

## Project Workflow

1. **Data Understanding:** Examined dataset structure, dimensions, missing values, and relationships between job postings and skills.
2. **Data Cleaning:** Standardized text fields, handled missing values, processed timestamps, and prepared location attributes.
3. **Skill Processing:** Cleaned skill names, removed duplicate job-skill combinations, and generated skill-frequency summaries.
4. **Role Classification:** Classified job postings into analytics and data-related career categories.
5. **Exploratory Data Analysis:** Analysed career demand, hiring geography, company distribution, and skill requirements.
6. **Power BI Development:** Created a three-page interactive dashboard to present job market and skills-demand insights.

## Key Findings

- Analysed **1,348,454 job postings** across four countries.
- Identified **10,000 unique postings** belonging to the selected analytics and data-related career categories.
- Business Analyst was the largest primary classified career category, with **4,535 postings**.
- Data Analyst accounted for **1,798 primary classified postings**.
- Standardized more than **26.7 million job-skill combinations**.
- Identified **2,772,105 unique normalized skill values** in the overall skill dataset.
- SQL appeared in 59.90% of Data Analyst postings and 22.69% of Business Analyst postings in the role-skill analysis.
- Python appeared in 43.38% of Data Analyst postings and 4.81% of Business Analyst postings.
- Data visualization appeared in 51.33% of Data Analyst postings and 7.19% of Business Analyst postings.

These findings show differences in the skill requirements associated with Data Analyst and Business Analyst positions.

## Power BI Dashboard

The interactive dashboard consists of three pages:

### 1. Job Market Overview

Provides an overview of job postings, company distribution, countries, job levels, and employment types.

![Job Market Overview](screenshots/page1_overview.png)

### 2. Career Demand & Hiring Geography

Explores demand across career roles, country-wise role distribution, top hiring cities, and companies.

![Career Demand](screenshots/page2_career_demand.png)

### 3. Skills & Competency Analysis

Compares Data Analyst and Business Analyst skill demand and highlights the differences in their required competencies.

![Skills Analysis](screenshots/page3_skills_analysis.png)

## Repository Structure

```text
LinkedIn_Job_Market_Analytics/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── PowerBi/
│
├── notebooks/
│   ├── 01_data_quality.ipynb
│   ├── 02_data_cleaning_skill_extraction.ipynb
│   ├── 03_exploratory_data_analysis.ipynb
│   ├── 04_data_visualization.ipynb
│   └── 05_powerbi_preparation.ipynb
│
├── visualizations/
├── powerbi/
├── screenshots/
├── documentation/
├── sql/
├── README.md
└── .gitignore
```

## How to Explore the Project

1. Clone or download this repository.
2. Download the original dataset from the Kaggle source linked above.
3. Place the raw CSV files in the `data/raw/` directory.
4. Install the required Python libraries.
5. Open the notebooks in Jupyter Notebook or VS Code.
6. Run the notebooks in sequence to explore the data preparation and analysis.
7. Open the Power BI `.pbix` file to interact with the dashboard.

## Limitations

- The dataset is predominantly US-based, so the findings should not be interpreted as a globally representative job-market analysis.
- Salary information is not available in the main postings dataset, so salary trends are not covered.
- The `first_seen` field covers a short period in January 2024 and is not suitable for long-term hiring trend analysis.
- Job-role classification is based on job-title keyword matching and may not capture every relevant position.

## Conclusion

This project demonstrates an end-to-end analytics workflow, from processing large datasets and extracting skill demand to developing an interactive Power BI dashboard.

It provides insights into career demand, hiring geography, and the skills associated with Data Analyst and Business Analyst roles, demonstrating practical applications of Python, data analysis, visualization, and business intelligence.

---

**Developed as a Data Analytics & Business Intelligence Portfolio Project.**