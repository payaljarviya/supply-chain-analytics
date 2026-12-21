# Supply Chain Analytics

**Kaggle Supply Chain Analysis** · 100 SKUs · Python · Pandas

---

A fashion and beauty startup's supply chain for makeup products: 100 SKUs across 24 columns covering price, revenue, defect rates, supplier lead times, shipping costs and inspection outcomes. The dataset is CC0 public domain and is committed in this repo, so the script runs the moment you clone it.

```
pip install -r requirements.txt
python supply_chain_analysis.py
```

---

## Findings

Every number below is either printed by the script or computed directly from the committed CSV. Run it and you get these.

### Quality

| | |
|---|---|
| Average defect rate, all 100 SKUs | **2.28%** |
| Highest category | haircare, **2.48%** |
| Middle | skincare, **2.33%** |
| Lowest category | cosmetics, **1.92%** |

Two averages are easy to confuse here. The SKU-level mean across all 100 rows is 2.28%. The script's chart prints 2.25%, which is the unweighted mean of the three category averages. They differ because the categories have different numbers of SKUs. Both are correct, they answer different questions, and quoting one as the other is the kind of small slip that is hard to spot later.

The honest read is that **defect rates are not concentrated anywhere**. The spread between worst and best category is 0.56 percentage points. An earlier version of this README claimed defects were concentrated in one or two categories and that targeting them could cut company-wide defects by about 30%. Neither survives contact with the data. Nothing here supports a category-targeted quality programme.

The inspection column is the more interesting quality signal:

| Inspection result | Count |
|---|---|
| Pending | 41 |
| **Fail** | **36** |
| Pass | 23 |

More SKUs fail inspection than pass, and 41 are still pending. If anything in this dataset warrants attention, it is that, not the defect rate spread.

### Revenue

| Category | Revenue | Share |
|---|---|---|
| skincare | $241,628 | 41.8% |
| haircare | $174,455 | 30.2% |
| cosmetics | $161,521 | 28.0% |
| **Total** | **$577,605** | |

Revenue is reasonably balanced across the three categories, so the usual "asymmetric revenue dependence" framing does not apply here either.

### Shipping cost

Mean **$5.55**, median **$5.32**, range $1.01 to $9.93. **Zero IQR outliers** across all 100 rows, and the top decile accounts for 17.3% of total shipping cost.

That is a mild right skew and nothing more. An earlier version of this README recommended auditing outlier shipments on the theory that a few expedited or misrouted ones were inflating the average. There are no such shipments in this data.

### Lead times, and a trap in the data

This dataset carries **three** columns with "lead" in the name: `lead_times` (order lead time), `lead_time` (supplier production lead time) and `manufacturing_lead_time`. The first two are effectively uncorrelated, r = -0.003, and they rank the suppliers completely differently:

| Supplier | Order lead time | Production lead time |
|---|---|---|
| Supplier 1 | 16.8 | 14.8 |
| Supplier 2 | 16.2 | 18.5 |
| Supplier 3 | 14.3 | **20.1** |
| Supplier 4 | **17.0** | 15.2 |
| Supplier 5 | 14.7 | 18.1 |

The slowest supplier to produce is the fastest to deliver an order, and vice versa. A column matcher that grabs the first field containing "lead" picks one of these at random and reports it as *the* lead time. The script now selects `lead_times` deliberately and prints which column it used.

### Supplier scorecard

Composite across quality, cost and speed: best is **Supplier 3 at 74/100**, worst is **Supplier 4 at 14/100**, a 60 point spread.

Note the tension with the table above. Supplier 3 scores best overall while having the longest production lead time, and Supplier 4 scores worst while producing quickly. The composite is doing real work, but it is a weighting choice, not an objective ranking.

---

## Two bugs this analysis had

Worth recording, because both produced plausible-looking output.

**Defect rates were multiplied by 100 twice.** The column is already expressed as a percentage, values from 0.02 to 4.94. The chart and console reported the average defect rate as **224.6%**. A defect rate above 100% is impossible, which is exactly the kind of thing that should stop you.

**The revenue analysis was summing the wrong column.** It picked the first column matching `revenue` or `sales` or `price`, and because `price` sits earlier in the file than `revenue_generated`, it summed unit prices. Total "revenue" came out as **$4,946** instead of $577,605, and the category shares were wrong with it. The output looked fine. It was off by two orders of magnitude.

---

## Caveats worth stating

100 rows from one fashion and beauty startup. This is a methods exercise, not an industry benchmark, and none of these figures should be quoted as representative of anything beyond this file.

---

## Files
```
├── supply_chain_analysis.py   # Full analysis
├── supply_chain_data.csv      # Source data (CC0, from Kaggle)
├── requirements.txt
└── README.md

Running the script creates output/ with five charts.
```

**Dataset:** [Supply Chain Analysis — Kaggle](https://www.kaggle.com/datasets/harshsingh2209/supply-chain-analysis) · CC0 Public Domain

**Tools:** Python · Pandas · Matplotlib · Seaborn

---

*Part of my analytics portfolio — [github.com/payaljarviya](https://github.com/payaljarviya)*
