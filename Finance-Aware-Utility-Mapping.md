# 💶 Finance-Aware Utility Mapping

This layer evaluates **economic impact** of anomalies.

---

# 1. Predicted Price Direction

```
dPrice_pred = Price_pred[t] - Price_pred[t-1]
```

# 2. Predicted Load Direction

```
dLoad_pred = Load_pred[t] - Load_pred[t-1]
```

---

# 3. VRE Regime Classification
- Low CF conditions  
- High CF conditions  
- Mixed regimes  

---

# 4. Action Rule
```
action = +1  (dispatch/buy)
action = -1  (defer/sell)
action = 0   (hold)
```

---

# 5. Utility Function

```
utility = -price * action 
        + anomaly_bonus * score
        - imbalance_penalty * wrong_direction
```

---

# 6. Output

- finance_backtest_2022.csv  
- Utility over time plot  
