## Python
https://colab.research.google.com/drive/12BvPylOf7N-HJH1EkrBA9cPrxeOeyUbd?usp=sharing

## R
https://colab.research.google.com/drive/15_KtG1BugQGPScbF_FX4A8139WJWFb40?usp=sharing

# Question 1:
## There was a clear association between marital status and education. Among those not married, 27.2% held a bachelor’s degree or higher (990/3,638), compared with 39.5% among those married (1,631/4,134). A chi-square test confirmed this difference was statistically significant, χ²(1)=129.17, p<.001, with a small effect size (Cramér’s V=0.13). Interpretation: being married is associated with higher odds of having a BA+, though the magnitude of the association is modest.

# Question 2:
## Married and non-married adults differed in average sedentary time, but only by a little. Non-married participants reported ~372 min/day (SD≈220; n=3,603), while married participants reported ~353 min/day (SD≈204; n=4,106)—about 18.7 minutes less. A Welch’s t-test showed this difference is statistically significant (t=−3.85, p=0.00012), yet the effect size is tiny (Hedges g=−0.09). In short: married adults sit a bit less on average, but the practical difference is minimal.

# Question 3:
## Age and marital status jointly predicted systolic blood pressure. In a linear model with HC3-robust SEs, age was positively associated with SBP (β = 0.395 mmHg per year, SE = 0.013, p < .001), while being married was associated with lower SBP (β = −1.34 mmHg, SE = 0.45, p = .003), controlling for age. The model was statistically significant overall, F ≈ 481, p < .001, with R² = .134, indicating about 13% of the variance in SBP is explained by age and marital status. In practical terms: blood pressure rises modestly with age, and married participants have ~1–2 mmHg lower SBP on average than non-married peers.

# Question 4: 
## There was a small but significant positive correlation between self-reported weight and sedentary minutes: r = 0.156, 95% CI [0.134, 0.177], p < .001 (n = 7,954). Heavier participants tended to report more sedentary time, but the association is modest—about 2.4% of the variance in sedentary minutes is explained by weight (r² ≈ 0.024).

# Question 5:
## Sedentary minutes varied slightly by age group, but the differences were tiny. A one-way ANOVA was statistically significant, F(2, 8062) = 3.31, p = .0367, yet the effect size was η² = .001 (trivial). Means were 371.3 min/day for ages 18–39 (n=2,410), 357.4 for 40–59 (n=2,198), and 358.9 for 60+ (n=3,457). Tukey HSD found no pairwise differences after multiple-comparison adjustment (all p-adj > .05). Conclusion: although the omnibus test flags a small difference, sedentary time is practically similar across these age groups.