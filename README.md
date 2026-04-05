# 🛒 Walmart — Black Friday Customer Purchase Behaviour Analysis
> Exploratory Data Analysis + Central Limit Theorem | Business Case | Scaler Data Science Program

---

## 📌 Project Overview

Walmart is an American multinational retail corporation with **100+ million customers worldwide**. The management team wants to analyse customer purchase behaviour on **Black Friday** — specifically understanding if spending habits differ between male and female customers.

**Core Business Question:**
> *Do women spend more on Black Friday than men?*
> *(Assuming 50 million male and 50 million female customers)*

This analysis uses the **Central Limit Theorem (CLT)** and **Confidence Intervals** to generalise from sample data to the entire 100 million customer population.

---

## 🗂️ Repository Structure

```
walmart-blackfriday-eda/
│
├── Walmart_data.csv              # Raw transactional dataset
├── walmart_eda.ipynb             # Main EDA + CLT notebook (clean)
├── walmart_eda_explained.ipynb   # Same notebook with code explanations
└── README.md                     # Project documentation (this file)
```

---

## 📊 Dataset Description

**Source:** Walmart store transactions — Black Friday  
**Scale:** 550,000+ transactions

| Column | Description |
|---|---|
| `User_ID` | Unique customer identifier |
| `Product_ID` | Unique product identifier |
| `Gender` | Sex of the customer — Male / Female |
| `Age` | Age in bins (0-17, 18-25, 26-35, 36-50, 51+) |
| `Occupation` | Occupation of customer (masked/anonymised) |
| `City_Category` | Category of city — A, B, or C |
| `StayInCurrentCityYears` | Number of years customer has stayed in current city |
| `Marital_Status` | 0 = Unmarried, 1 = Married |
| `ProductCategory` | Product category (masked/anonymised) |
| `Purchase` | Purchase amount in USD |

---

## 🎯 Business Problem

> *Analyse customer purchase behaviour (specifically purchase amount) against gender and other factors to help Walmart make better business decisions. Determine whether spending habits differ between male and female customers using statistical inference.*

---

## 🔍 Analysis Performed

### 1. Data Understanding & Basic Metrics
- Shape, data types, statistical summary
- Conversion of categorical columns to `category` dtype
- Missing value and null detection

### 2. Non-Graphical Analysis
- Value counts for Gender, Age, City Category, Marital Status
- Unique attributes per column
- Average purchase amount by gender, marital status, age group

### 3. Visual Analysis

**Univariate (Continuous Variables):**
- Purchase amount — Histogram + KDE (distplot)
- Distribution of purchase across all transactions

**Univariate (Categorical Variables):**
- Countplot for Gender, Age, City Category, Marital Status, Occupation

**Bivariate Analysis:**
- Purchase vs Gender — Boxplot
- Purchase vs Age — Boxplot
- Purchase vs City Category — Boxplot
- Purchase vs Marital Status — Boxplot
- Purchase vs StayInCurrentCityYears — Boxplot
- Gender × Age — Countplot with hue

**Correlation Analysis:**
- Heatmap of numeric features
- Pairplot coloured by Gender

### 4. Missing Value & Outlier Detection
- Null value check using `isnull()`
- Boxplot-based outlier detection for `Purchase`
- Mean vs Median comparison for skew detection

### 5. Central Limit Theorem & Confidence Intervals

**Gender Analysis:**
- Sample average spend — Male vs Female
- CLT: Distribution of sample means for Male and Female customers
- Confidence Intervals at 90%, 95%, 99%
- Check if CI of male and female spending **overlap or not**

**Marital Status Analysis:**
- Same CLT + CI analysis for Married vs Unmarried customers
- Overlap check and business interpretation

**Age Group Analysis:**
- Life stage bins: 0–17, 18–25, 26–35, 36–50, 51+
- CLT + CI for each age group
- Identifying highest and lowest spending age segments

### 6. Business Insights & Recommendations
- Population-level inferences from sample statistics
- Actionable items for Walmart's marketing and pricing teams

---

## 💡 Key Findings

| Analysis | Finding |
|---|---|
| **Gender** | Male customers have higher average purchase per transaction than female customers |
| **CLT — Gender** | Even with changing sample sizes, male average spend consistently higher |
| **Confidence Intervals** | Male and female CI ranges do not overlap — the difference is statistically significant |
| **Marital Status** | Unmarried customers tend to spend slightly more per transaction |
| **Age Group** | 26–35 age group has the highest purchase volume and spend |
| **City Category** | City B has the most transactions; City C customers spend the most per transaction |

---

## 📐 Central Limit Theorem — Key Concept

> The CLT states that the distribution of **sample means** approaches a **normal distribution** as sample size increases — regardless of the original population distribution.

**How we use it here:**
1. Take repeated samples from male and female customers
2. Calculate the mean purchase for each sample
3. Plot the distribution of these means → forms a bell curve
4. Build a **Confidence Interval** around the sample mean
5. Use the CI to estimate where the **true population mean** lies

**Confidence Interval Interpretation:**
- **90% CI** → Wider, less precise, less certain
- **95% CI** → Standard business threshold
- **99% CI** → Narrower certainty band, most conservative

---

## ✅ Recommendations

1. **Target male customers with premium Black Friday deals** — they spend significantly more per transaction
2. **Design separate marketing campaigns for female customers** — focus on volume and bundling rather than high-ticket items
3. **Focus Black Friday promotions on the 26–35 age group** — highest spend and transaction volume
4. **Invest more in City B infrastructure** — highest customer traffic during Black Friday
5. **Create special offers for unmarried customers** — they show higher per-transaction spend
6. **Use confidence intervals for inventory planning** — stock premium products based on male spend CI, affordable bundles based on female spend CI
7. **Personalise recommendations by age group** — 51+ customers have different product preferences vs 18–25 segment

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.10 | Core programming language |
| Pandas | Data loading, groupby, aggregations |
| NumPy | CLT simulation, confidence interval calculations |
| Matplotlib | Base plotting, CI visualisation |
| Seaborn | Boxplot, KDE, countplot, heatmap, pairplot |
| SciPy (stats) | `norm.ppf()` for confidence interval z-scores |
| Jupyter Notebook | Interactive analysis environment |

---

## ▶️ How to Run

1. **Clone or download** this repository
2. Keep `Walmart_data.csv` in the same folder as the notebooks
3. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scipy jupyter
   ```
4. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
5. Open `walmart_eda.ipynb` and **Run All Cells**

> 💡 For beginners: Open `walmart_eda_explained.ipynb` — every code block has a `📦 Why this code block?` explanation.

---

## 📁 Notebooks

| Notebook | Description |
|---|---|
| `walmart_eda.ipynb` | Clean analysis — EDA + CLT + Confidence Intervals |
| `walmart_eda_explained.ipynb` | Same with `📦 Why this code block?` before every cell |

---

## 🌟 What Makes This Case Study Unique

- **Central Limit Theorem applied to real business data** — rare in EDA portfolios
- **Confidence Interval analysis** — statistical inference beyond just plotting
- **Population generalisation** — using 550K sample to draw conclusions about 100M customers
- **Multi-group comparison** — Gender, Marital Status, and Age all analysed with same CLT framework
- **550,000+ transaction dataset** — demonstrates ability to handle large datasets

---

## 👤 Author

**Alkendra Singh**
Quality Engineering Analyst → Data Analytics Transition
Scaler Data Science & Business Analytics Program

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://linkedin.com/in/your-profile)
[![GitHub](https://img.shields.io/badge/GitHub-Portfolio-black)](https://github.com/your-username)

---

## 📄 License

This project is for educational purposes as part of the Scaler Data Science curriculum.
Dataset credit: Walmart / Scaler Academy.
