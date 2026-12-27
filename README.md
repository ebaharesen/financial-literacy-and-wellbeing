# financial-literacy-and-wellbeing
Survey-weighted analysis of financial literacy and financial well-being using Python, behavioural science and regression modelling.
# Beyond Income: Financial Literacy and Financial Well-Being

An independent behavioural finance research project combining behavioural science, quantitative data analysis and commercial reasoning.

## Project Overview

Does financial literacy remain associated with financial well-being after accounting for household income and age?

This project investigates the relationship between financial knowledge and financial well-being using the Consumer Financial Protection Bureau's National Financial Well-Being Survey.

The objective is to explore the implications of financial knowledge for consumer financial outcomes and customer-focused financial services.

## Dataset

- Source: Consumer Financial Protection Bureau (CFPB)
- Survey year: 2016
- Original sample: 6,394 respondents
- Final analytical sample: [insert sample size]
- Geography: United States

## Methodology

- Data cleaning and preprocessing
- Survey-weighted descriptive statistics
- Exploratory data analysis
- Weighted Pearson correlation
- Weighted least squares regression
- Heteroskedasticity-robust standard errors
- Sensitivity analysis using alternative financial knowledge measures

Household income and age were incorporated as categorical control variables.

## Key Findings

- Financial knowledge and financial well-being demonstrated a weighted correlation of [value].
- The difference in financial well-being between the lowest and highest household income groups was [value] points.
- After controlling for household income and age, financial knowledge had an estimated regression coefficient of [value].
- Sensitivity analysis demonstrated [insert finding].

These findings identify statistical associations rather than causal relationships.

## Data Visualisations

### Financial Well-Being Distribution

![Financial well-being distribution](figures/01_wellbeing_distribution.png)

### Financial Well-Being by Household Income

![Income analysis](figures/03_wellbeing_by_income.png)

### Financial Knowledge and Financial Well-Being

![Knowledge analysis](figures/04_knowledge_and_wellbeing.png)

### Regression Results

![Regression coefficients](figures/05_regression_coefficients.png)

## Commercial Implications

The findings provide a basis for investigating:

- Accessible financial education
- Customer decision-support tools
- Financial product communication
- Socioeconomic differences in financial outcomes
- Evidence-based customer experience design

## Behavioural Science Perspective

The project draws on concepts from behavioural economics and neuroeconomics, including bounded rationality, cognitive control, reward processing and financial decision-making.

These concepts provide a theoretical framework rather than directly measured neural mechanisms.

## Technical Skills

- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Statistical modelling
- Data visualisation
- Research interpretation

## Limitations

The cross-sectional nature of the dataset prevents causal inference. Additional limitations include potential unobserved confounding, approximate survey-adjusted inference and the historical and geographical context of the data.

## Project Files

- [Full analytical notebook](financial_wellbeing_analysis.ipynb)
- [Data visualisations](figures/)
- [Statistical results](results/)

## Data Source

[CFPB National Financial Well-Being Survey](https://www.consumerfinance.gov/data-research/financial-well-being-survey-data/)

## Author

Bahar Esen

Neuroscience BSc | University College London

Independent research project exploring the intersection of behavioural science, finance and data analytics.
