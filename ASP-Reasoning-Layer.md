# 🧩 ASP Reasoning Layer

After raw anomalies are detected, ASP is applied to enforce consistency.

---

# Why ASP?

- Logical consistency  
- Explainability  
- Rule-based filtering  
- Multi-signal fusion  
- Persistent anomaly detection

---

# Rules Implemented

### **1. Persistence Rule**
```
An anomaly is valid if it persists ≥3 consecutive hours.
```

### **2. Ignore Public Holidays**
Holiday anomalies are removed due to abnormal grid patterns.

---

# Output
`anomalies_refined.csv` — high-confidence, filtered anomalies.

---

# Benefits
- Removes random noise  
- Removes calendar-driven artifacts  
- Produces interpretable anomaly explanations
