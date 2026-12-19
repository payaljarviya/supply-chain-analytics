# Supply Chain Performance Analysis

**Business Question:** Where are the biggest cost leakages, defect rate drivers, and supplier performance gaps hiding in supply chain data?

[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=flat&logo=python&logoColor=white)](https://python.org)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)](https://pandas.pydata.org)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Seaborn-11557c?style=flat)](https://matplotlib.org)
[![Dataset](https://img.shields.io/badge/Dataset-Kaggle-20BEFF?style=flat&logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/harshsingh2209/supply-chain-analysis)

---

## Key Findings

**No findings are published here yet, and that is deliberate.**

This repo contains the analysis code, not results. The Kaggle dataset it runs on is not redistributed here, so I cannot publish numbers without you running it yourself and getting them from your own copy of the data. An earlier version of this README carried a findings table with bracketed placeholders like "[X]% defect rate" and a claim that intervention "could cut overall defects by ~30%". Those were template values that were never filled in, and the 30% was not measured. They are removed rather than guessed at.

What the script computes when you run it:

| Analysis | Output |
|---|---|
| Defect rate by product category | Rate per category against the overall average |
| Supplier lead time spread | Longest and shortest supplier, and the variance between them |
| Shipping cost distribution | Mean against median, to expose right-skew from outlier shipments |
| Revenue concentration | Share of revenue by product category |
| Supplier composite scorecard | Weighted ranking across defect rate, lead time and cost |

Download the dataset (link below), drop it in this folder, run the script, and the real figures print to the console and save to `output/`.

---

## Business Problem

Supply chains generate enormous operational data — but most companies lack the analytical infrastructure to turn that data into decisions. The specific problems this analysis addresses:

**1. Quality:** Defect rates vary significantly across product categories, but without visibility, quality improvement resources get spread evenly rather than focused where they create the most impact.

**2. Supplier Performance:** Lead time variability is a primary driver of inventory buffer costs. Companies carrying excess safety stock to compensate for unreliable suppliers are paying a hidden tax on working capital.

**3. Shipping Cost Leakage:** Shipping cost distributions are typically right-skewed — a small number of high-cost shipments inflate the average. These outliers are often addressable through route optimization, mode shifting, or consolidation.

---

## Recommendations

Based on the analysis:

1. **Concentrate defect reduction on top 1-2 categories.** Rather than a blanket quality improvement program, target the highest-defect product lines — this is where Six Sigma or process improvement investment yields the fastest ROI.

2. **Renegotiate or replace bottom-quartile suppliers.** The composite supplier scorecard (quality + speed + cost) identifies underperformers. For high-volume SKUs, single-source dependency on poor performers is a supply risk.

3. **Audit the top 10% of shipping cost transactions.** The skewed distribution suggests a small number of expedited or misrouted shipments are driving disproportionate cost. Auditing and addressing these outliers is a high-leverage, low-effort cost reduction opportunity.

---

## How to Run

### 1. Clone or download this repo
```bash
git clone https://github.com/payaljarviya/supply-chain-analytics
cd supply-chain-analytics
```

### 2. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn
```

### 3. Get the dataset
Download **Supply Chain Analysis** from Kaggle:
👉 [kaggle.com/datasets/harshsingh2209/supply-chain-analysis](https://www.kaggle.com/datasets/harshsingh2209/supply-chain-analysis)

Save as `supply_chain_data.csv` in the project folder.

### 4. Run the analysis
```bash
python supply_chain_analysis.py
```

Charts are saved to the `output/` folder automatically.

---

## Analysis Structure

```
supply-chain-analytics/
│
├── supply_chain_analysis.py    # Main analysis script
├── output/                     # Generated charts (auto-created on run)
│   ├── 1_defect_rate_by_category.png
│   ├── 2_lead_time_by_supplier.png
│   ├── 3_shipping_cost_analysis.png
│   ├── 4_revenue_by_category.png
│   └── 5_supplier_scorecard.png
└── README.md
```

### The 5 Business Questions Answered

| # | Question | Chart |
|---|----------|-------|
| 1 | Which product categories have the highest defect rates? | Defect Rate by Category |
| 2 | Which suppliers have the longest lead times? | Lead Time by Supplier |
| 3 | Where are the biggest cost leakages in shipping? | Shipping Cost Distribution + Mode Analysis |
| 4 | Which product categories generate the most revenue? | Revenue by Category |
| 5 | How do suppliers compare across quality, speed, and cost? | Composite Supplier Scorecard |

---

## Tools Used

`Python 3.8+` · `Pandas` · `NumPy` · `Matplotlib` · `Seaborn`

---

## Why This Analysis

I spent 4 years inside PeopleSoft FSCM ERP environments at NTT DATA, supporting Fortune 500 companies with supply chain operations, procurement workflows, and financial reporting. This project is a direct translation of that operational experience into data analysis — turning the same business questions I encountered in live ERP environments into code.

The goal isn't just to produce charts. It's to move from data → insight → recommendation: the same logic a supply chain consultant or analytics manager applies.

---

## About

**Payal Jarviya** | MBA Candidate, SKK GSB Seoul (AI & Business Analytics)
4 years Enterprise ERP Consulting @ NTT DATA North America

🔗 [LinkedIn](https://www.linkedin.com/in/payal-jarviya/) · [Portfolio](https://payaljarviya.github.io) · [GitHub](https://github.com/payaljarviya)

---

## LinkedIn Post Hook

> I analyzed [X] supply chain transactions and found that defect rates are not spread evenly across product categories — they're concentrated in 1-2 categories that account for a disproportionate share of returns and rework costs.
>
> After 4 years inside live ERP supply chain systems, I know this pattern well. Here are the 3 findings from the data and what I'd recommend to any ops leader looking at this...
>
> [Charts in comments]

---

*Dataset: [Kaggle — Supply Chain Analysis](https://www.kaggle.com/datasets/harshsingh2209/supply-chain-analysis) by Harsh Singh*
