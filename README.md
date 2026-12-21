# US Tornadoes: Does Time of Day Affect Fatality Likelyhood?

Python statistical analysis of 71,813 US tornadoes (1950–2024) investigating how time of day affects fatality likelihood and death toll severity using Chi-Square and Kruskal-Wallis tests.

## Data and Tools

Source: US Tornado Catalog (Kaggle), derived from NOAA's Storm Prediction Center (1950–2024)

Tools: Python, pandas, scipy.stats, matplotlib, seaborn, plotly

## Key Questions:

Which times of day experience the highest frequency of tornado occurrences and the highest proportion of fatal ("killer") tornadoes?

Is the likelihood of at least one fatality associated with time of day, and do death toll distributions among fatal tornadoes differ across time periods?

## Key Findings

Frequency vs. Lethality: Afternoon (49.60%, 35,620) and Evening (33.30%, 23,915) account for the vast majority of tornadoes, while Overnight represents just 7.44% (5,340). However, Overnight tornadoes carry the highest fatal rate (3.73%), more than double Morning (1.53%) and nearly double Afternoon (2.02%).

Overall Fatal Share: Across all 71,813 tornadoes, 97.74% caused zero fatalities and 2.26% (1,625) were fatal ("killer") tornadoes.

Statistical Testing ($\alpha = 0.05$): 

Chi-Square Test (Fatality Likelihood): $\chi^2 = 85.06$, $\text{df} = 3$, $p \approx 2.51 \times 10^{-18}$ — strong evidence that fatality likelihood is associated with time of day.

Kruskal-Wallis Test (Fatality Severity): $p \approx 0.0592$ — among fatal tornadoes, death toll distributions do not differ significantly across time periods (medians range from 1.0 to 2.0 deaths).
