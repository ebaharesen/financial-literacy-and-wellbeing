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
- Final analytical sample: 6389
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

- Financial knowledge and financial well-being demonstrated a weighted correlation of 0.301.
- The difference in weighted mean financial well-being between the lowest and highest household income groups was 16.0 points.
- After controlling for household income and age, financial knowledge had an estimated regression coefficient of 1.777.
- Sensitivity analysis demonstrated that the positive and statistically significant association persisted across both financial knowledge measures, indicating that the principal finding was relatively robust to the choice of measurement instrument, although the magnitude of the association varied.

These findings identify statistical associations rather than causal relationships.

## Data Visualisations

Financial Well-Being Distribution

<img width="2959" height="1759" alt="01_wellbeing_distribution" src="https://github.com/user-attachments/assets/cd417f30-ce21-40cb-ad1e-4cc7b94f5960" />

Financial Knowledge Distribution

<img width="2959" height="1759" alt="02_knowledge_distribution" src="https://github.com/user-attachments/assets/6d299384-d1bb-4f74-9fe9-8b5be8bee060" />

Financial Well-Being by Household Income

<img width="3259" height="1758" alt="03_wellbeing_by_income" src="https://github.com/user-attachments/assets/86e81c67-7b41-4e5d-a215-7fdf7eda3397" />

Financial Knowledge and Financial Well-Being

<img width="2959" height="1759" alt="04_knowledge_and_wellbeing" src="https://github.com/user-attachments/assets/3d455b39-be98-49e7-bbb0-059bb0cf57eb" />

Regression Results

<img width="2660" height="1459" alt="05_regression_coefficients" src="https://github.com/user-attachments/assets/2100c5a8-7d8a-4b12-8b82-a0f4b396f04c" />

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

## Author

Eylul Bahar Esen

Neuroscience BSc | University College London

Independent research project exploring the intersection of behavioural science, finance and data analytics.
