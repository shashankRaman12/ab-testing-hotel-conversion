# ab-testing-hotel-conversion
End-to-end A/B testing analysis for hotel booking conversion optimisation using Python, SciPy and Pandas

# 🧪 A/B Testing — Hotel Booking Conversion Optimisation

## 📌 Business Context
Simulating an A/B test for a hotel metasearch platform 
(inspired by trivago) to determine whether a new search 
results UI increases booking conversion rates.

## 🎯 Hypothesis
- **H0:** No difference in conversion rate between groups  
- **H1:** Treatment group has a higher conversion rate  
- **Significance level:** α = 0.05  
- **Statistical Power:** 80%

## 📊 Results
| Group | Users | Conversions | Rate |
|-------|-------|-------------|------|
| Control | 5,076 | 519 | 10.22% |
| Treatment | 4,924 | 648 | 13.16% |

**Relative lift:** +28.77%  
**P-value:** < 0.0001  
**Statistically Significant:** ✅ Yes  
**Projected additional revenue:** €6,615,000/year  

## 🔬 Methodology
- Z-Test for proportions
- Chi-Square Test
- 95% Confidence Intervals
- Sample size calculation
- Business impact projection

## 📈 Visualisations
![Conversion Rates](images/conversion_rates.png)
![Daily Trend](images/daily_trend.png)
![Confidence Intervals](images/confidence_intervals.png)

## 🛠️ Tools Used
Python · Pandas · NumPy · SciPy · Matplotlib · Seaborn

## 📂 Files
- `notebooks/ab_testing_analysis.ipynb` — full analysis notebook
- `data/ab_test_data.csv` — dataset (10,000 users, 30 days)
- `images/` — all visualisation outputs

## 💡 Key Takeaway
The new search UI significantly outperforms the current 
version. Rolling out to 100% of users is recommended, 
projecting €6.6M in additional annual revenue.
