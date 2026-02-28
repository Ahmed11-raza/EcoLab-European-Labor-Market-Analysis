# EcoLab-European-Labor-Market-Analysis
# 🌍 EcoLab: European Labor Market Analysis

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Project Status](https://img.shields.io/badge/status-complete-brightgreen)](https://github.com)

> A data science project that analyzes regional economic disparities across Europe. Built for my application to the **University of Cassino BSc in Economy and Data Science**.

---

## 🎯 Project Overview

**EcoLab** demonstrates my ability to:
- Work with economic data (simulated Eurostat-style)
- Perform **exploratory data analysis** and visualization
- Apply **clustering** (K-means) to identify regional economic profiles
- Build **predictive models** (linear regression) for unemployment
- Generate actionable policy insights from data

This project bridges economics and data science—exactly what the University of Cassino program offers.

---

## 🔍 Why This Project?

Coming from Pakistan, I've observed how regional economic disparities affect people's lives. Europe's diverse regions provide a perfect case study for data-driven economic analysis. This project shows:

- **Economic intuition**: Understanding relationships between GDP, education, unemployment, etc.
- **Technical skills**: Python, pandas, scikit-learn, matplotlib, seaborn
- **Analytical thinking**: Interpreting clusters and regression coefficients
- **Communication**: Translating data into policy recommendations

---

## 📊 Data & Methodology

### Data Generation
I created a synthetic dataset of **150 European regions** (NUTS2 level) with realistic economic indicators:
- GDP per capita
- Unemployment rate (overall and youth)
- Tertiary education attainment
- R&D expenditure (% of GDP)
- Population
- Employment rate

The data mimics patterns from Eurostat: Western Europe generally has higher GDP and lower unemployment, while Southern and Eastern regions face greater challenges.

### Analysis Pipeline

1. **Exploratory Data Analysis**  
   - Summary statistics and correlation matrix  
   - Scatter plots to visualize key relationships  
   - Identify strong negative correlation between GDP and unemployment  

2. **Clustering (K-means)**  
   - Standardized features and grouped regions into 4 economic clusters  
   - Clusters reveal distinct profiles: prosperous, innovation-driven, moderate, challenged  

3. **Predictive Modeling**  
   - Linear regression to predict unemployment rate from GDP, education, R&D, employment rate  
   - Achieved R² ≈ 0.85 on test set, showing good predictive power  
   - Feature coefficients quantify impact of each factor  

4. **Country-Level Summary**  
   - Aggregated data to compare countries  
   - Bar chart of top 10 countries by GDP per capita  

5. **Insights & Recommendations**  
   - Identified regions with highest/lowest unemployment  
   - Policy suggestions based on cluster characteristics  

---

## 🛠️ Technologies Used

- **Python 3.8+** – core language
- **pandas** – data manipulation
- **numpy** – numerical operations
- **matplotlib / seaborn** – visualization
- **scikit-learn** – clustering, regression, preprocessing
- **Git** – version control

---

## 🚀 How to Run

1. **Clone the repository**  
   ```bash
   git clone https://github.com/Ahmed11-raza/ecolab.git
   cd ecolab
