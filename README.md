# Customer Segmentation (RFM + K-means) and Data Story

VirtualWorks Data Science internship, Task 5.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/littlepasluv/customer-segmentation/blob/main/Customer_Segmentation.ipynb)

**Data:** `online_store_transactions.csv` (29,045 invoice lines from 2025) and `customers_profile.csv` (2,400 customers), from the Task 5 project files. Synthetic data from a fictional online store, made by VirtualWorks for practice.

**Method:** RFM per customer (returns are not counted as orders but are subtracted from spend) → log transform + standard scaling → K-means, k chosen with elbow + silhouette → segment profiles → PCA 2D plot.

---

## One-page data story

### Headline
**13% of customers bring in 57% of revenue, while 30% have not bought for about 8 months.**

### Why 4 segments
The elbow curve flattens after k = 3–4, and the silhouette score is best at k = 3 (0.418) and k = 4 (0.416), essentially tied. k = 4 was chosen because it keeps the same cluster quality and separates the top spenders from ordinary regulars, which needs a different action.

### The segments

| Segment name | Customers (%) | Recency (days) | Orders | Spend (₹) | Revenue share | In one line |
|---|---|---|---|---|---|---|
| Loyal high spenders | 314 (13.1%) | 48 | 13.9 | 68,738 | 57.1% | Buy often, recently, and spend the most by far |
| Regular mid spenders | 985 (41.0%) | 105 | 7.5 | 11,504 | 30.0% | The backbone: steady orders, medium spend |
| Recent first-timers | 372 (15.5%) | 26 | 1.6 | 2,816 | 2.8% | New customers who bought once or twice |
| Lapsed low spenders | 729 (30.4%) | 248 | 2.9 | 5,295 | 10.2% | Have not bought for about 8 months |

Averages per customer. Channel, age group and category mix are almost the same across segments, so the segments differ in buying behaviour, not in who the customers are.

### 3 recommendations

| Segment | Action | Why (number) | How to measure it |
|---|---|---|---|
| Loyal high spenders | Start a VIP programme: free delivery, early access to sales, a personal thank-you | 13% of customers make 57% of revenue; losing a few of them costs a lot | Retention and orders per VIP over 6 months vs a held-out control group |
| Recent first-timers | Send a second-order coupon (e.g. 10% off) 7–14 days after the first purchase | 372 new customers with only 1.6 orders and ₹2,816 spend; turning them into regulars is the main growth lever | % placing a 2nd order within 30 days, coupon vs no-coupon group |
| Lapsed low spenders | One low-cost win-back email/app push with a time-limited offer; stop paid ads to those who do not respond | 729 customers (30%) with 248 days since last order, but only 10% of revenue, so keep the spend small | Reactivation rate and revenue per ₹ spent, vs a control group |

### Limitations
- Only one year of **synthetic** data; real customers and seasons may behave differently.
- Spend is revenue, not profit: a high spender with heavy discounts may not be the most valuable.
- k = 4 is a judgement call (k = 3 scores almost the same), and K-means assumes round, similar-sized groups.
- Segments describe behaviour; they do not explain *why* customers act this way, so each action should be tested (A/B) before full roll-out.
- Returns are few (60 lines, ₹1 lakh) and were netted from spend; a different choice could move some customers between segments.

---

## Files
- `Customer_Segmentation.ipynb`: notebook with outputs
- `online_store_transactions.csv`, `customers_profile.csv`: data
- `requirements.txt`

## Run it
Click the Colab badge, then **Runtime → Run all**. The notebook downloads the CSVs from this repo if they are missing.
