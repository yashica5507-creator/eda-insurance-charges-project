# eda-insurance-charges-project
#  Exploratory Data Analysis – What Drives Medical Insurance Charges?

A structured EDA report on the **Medical Cost Personal Dataset** using Python (Pandas, Matplotlib, Seaborn, SciPy).

![Key findings](images/00_summary.png)

---

## 1. Executive summary
- **Smoking is the dominant factor**: smokers pay on average **$32,050 vs $8,441** for non-smokers (**3.8×**).
- **Age** raises charges steadily (about **+$267 per year** for non-smokers).
- **High BMI only matters for smokers**: obesity (BMI ≥ 30) adds about **$20,200** for smokers but only **$880** for non-smokers – a clear *interaction effect*.
- **Sex, region and number of children** have little or no independent effect.
- The costliest group, **obese smokers**, averages **$41,558** – more than 5× the cheapest group (non-obese non-smokers, $7,977).

## 2. Data
| | |
|---|---|
| **Source** | *Medical Cost Personal Datasets* – https://www.kaggle.com/datasets/mirichoi0218/insurance (CSV taken from a public GitHub mirror of the same dataset) |
| **Size** | 1,338 rows × 7 columns → **1,337** after removing 1 duplicate |
| **Columns** | `age`, `sex`, `bmi`, `children`, `smoker`, `region`, **`charges`** (target of interest, US $) |
| **Quality** | no missing values; 1 exact duplicate removed |

Derived features: `bmi_category` (WHO bands), `obese` (BMI ≥ 30), `age_group`, `log_charges`, and a smoking × obesity `segment`.

## 3. Methodology
1. Data quality check (missing values, duplicates, types)
2. Statistical summaries (mean, median, skewness, kurtosis)
3. Univariate analysis (histograms, Q-Q plot, count plots) and IQR outlier detection
4. Bivariate analysis (box plots, scatter plots split by smoking)
5. Correlation analysis (Pearson and Spearman)
6. Hypothesis tests (Welch t-test, Kruskal-Wallis, Chi-square, Spearman) with effect sizes
7. Multivariate segment analysis and a permutation-importance ranking of factors

## 4. Findings

### 4.1 Distributions & outliers
- **Charges are right-skewed** (skewness 1.52; mean > median). A log transform reduces skewness to −0.09.
- Age is roughly uniform (18–64), BMI roughly bell-shaped (mean ≈ 30.7), ~20% are smokers and ~53% are obese.
- 139 charges (10%) are IQR outliers, but **136 of them are smokers** – they are genuine high-cost customers, not errors, so they were kept.

![Distributions](images/01_numeric_distributions.png)

### 4.2 Charges by category
Smokers' charges are far higher; differences between sexes and between regions are small.

![By category](images/04_charges_by_category.png)

### 4.3 Age and BMI (split by smoking)
Three visible bands in charges-vs-age; the BMI "jump" at 30 exists **only for smokers**.

![Age and BMI](images/05_age_bmi_scatter.png)

### 4.4 Correlation with charges (Pearson)
| Factor | r |
|---|---|
| Smoker | **+0.79** |
| Age | +0.30 |
| BMI | +0.20 |
| Children | +0.07 |
| Sex (male) | +0.06 |

![Correlation](images/06_correlation.png)

### 4.5 Statistical tests (α = 0.05)
| Question | Test | Result | Effect size |
|---|---|---|---|
| Smokers vs non-smokers | Welch t-test | p < 0.0001 | Cohen's d = 3.16 (very large) |
| Obese vs non-obese – smokers | Welch t-test | p < 0.0001 | d = 3.61 (very large) |
| Obese vs non-obese – non-smokers | Welch t-test | p = 0.017 | d = 0.15 (tiny) |
| Male vs female | Welch t-test | p = 0.034 | d = 0.12 (tiny) |
| Region differences | Kruskal-Wallis | p = 0.20 | not significant |
| Age vs charges | Spearman | p < 0.0001 | ρ = 0.53 |
| BMI vs charges | Spearman | p < 0.0001 | ρ = 0.12 |
| Children vs charges | Spearman | p < 0.0001 | ρ = 0.13 |
| Smoking by sex | Chi-square | p = 0.006 | 24% of men vs 17% of women smoke |

Statistical significance is not the same as practical importance – with 1,300+ rows even tiny effects can be significant, so effect sizes matter.

### 4.6 Segments
| Segment | Customers | Mean charges |
|---|---|---|
| Non-smoker, not obese | 502 | $7,977 |
| Non-smoker, obese | 561 | $8,856 |
| Smoker, not obese | 129 | $21,363 |
| **Smoker, obese** | 145 | **$41,558** |

![Segments](images/07_segments.png)

### 4.7 Key influencing factors
Permutation importance from a Random Forest (R² = 0.89 on held-out data): **smoker 76%**, **BMI 13%**, **age 10%**, children 1%, region and sex ≈ 0%.
BMI ranks above age here because it interacts with smoking, which the tree model exploits; simple correlation ranks age above BMI.

![Key factors](images/08_key_factors.png)

## 5. Recommendations
- Risk/pricing models should rely on **smoking status, age and the BMI × smoking interaction**; sex and region add little.
- **Smoking-cessation and weight-management programmes** target the most expensive segment (obese smokers).
- When modelling charges, use **log(charges)** and/or interaction terms because of the skew and the interaction.

## 6. Limitations
- Small sample (1,337 people) and only six factors – no health history, income or billing year.
- Results show **association, not causation**.
- The dataset is a sample and may not generalise to other populations.

## 7. Repository structure
```
├── data/insurance.csv
├── notebooks/eda_insurance_charges.ipynb   # full analysis with outputs
├── images/                                 # all charts
├── requirements.txt
└── README.md                               # this report
```

## 8. How to run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/eda_insurance_charges.ipynb
```

---
**Author:** Yashika
