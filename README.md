# analisis_correlacional_de_comportamiento_para_novaretail
Behavioral Correlation Analysis for Novaretail

Correlational analysis of the relationship between the behavior of NovaRetail+ customers, an e-commerce platform in Latin America, and the annual revenue they generate for the company in 2024.

The tools used in Python are pandas, numpy, seaborn, matplotlib and scipy, within a Jupyter Notebook.

Executive summary

Context & objective:

Central question of the analysis: which customer behavior factors are most strongly associated with the annual revenue generated?

The analysis reveals positive associations of low to moderate strength between annual revenue and variables such as monthly visits and targeted advertising spend. However, this is an exploratory, correlational analysis, so it does not allow us to state that these variables cause higher revenue. The variables were selected to identify which behaviors distinguish higher-value customers.

Data coverage:

The analysis covers the behavior of 15,000 customers during 2024, with 12 variables: numerical (age, income level, monthly visits, monthly purchases, targeted advertising spend, satisfaction and annual revenue), binary (premium member and churn) and categorical (device type and region). The dataset has no null values.

Methodology:

A different coefficient was used depending on the variable type: Pearson and Spearman for numerical relationships, point-biserial for relationships between a binary and a numerical variable, and Cramér's V for relationships between categorical variables. The analysis was also supported by a correlation heatmap and scatterplots of the key variable pairs.

- visitas_mes (monthly visits) and ingreso_anual (annual revenue) have a positive association of moderate strength (Pearson = 0.337, Spearman = 0.320).
- gasto_publicidad_dirigida (targeted advertising spend) and ingreso_anual have a weak positive association (Pearson = 0.197, Spearman = 0.185).
- The associations between churn, device and region are practically null (Cramér's V between 0.007 and 0.020). The only relationship worth noting is between miembro_premium and abandono (V = 0.120), although it is weak.
- According to the notebook's heatmap, compras_mes (monthly purchases) is the variable most associated with ingreso_anual.

Recommendations

Monthly visits are a useful indicator for identifying higher-value customers, but they should not be considered a revenue driver on their own, so it is recommended to validate with an experiment before investing in strategies aimed only at increasing traffic. Since the association between advertising spend and revenue is weak, there is not enough evidence to increase the budget; it is advisable to evaluate efficiency by channel and validate the incremental impact through controlled experiments. 

As next steps, it is proposed to segment the analysis by premium membership, device type and region, and to carry out a cohort analysis.
