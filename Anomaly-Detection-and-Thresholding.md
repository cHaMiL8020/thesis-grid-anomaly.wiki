# ⚠️ Anomaly Detection & Thresholding

## 1. Residual Computation
Residual = true − predicted for each target.

Absolute residuals determine anomaly magnitude.

---

# 2. Conformal Thresholding

Using validation set residuals:

```
threshold = quantile(|residuals|, α)
```

Where α = 0.90 by default.

Why conformal?

- No distribution assumptions  
- Robust under non-stationarity  
- Works with multivariate, noisy data  

---

# 3. Bucketing

Thresholds can be conditioned by:

- Hour of day  
- Holiday vs non-holiday  
- No grouping (default)

---

# 4. Combined Score

```
score = Σ max(0, |resid_i| / thr_i - 1)
```

This produces a **continuous anomaly intensity**.

---

# 5. Output
- anomalies_2022.csv
- Visual anomaly plot
