# 🚀 Pipeline Overview

This system contains **three major phases**:

---

# **Phase 1 — Learning (dCeNN + ELM)**

### 1. Preprocessing
- Weather + market data aligned to hourly resolution
- Missing data imputed
- Derived physics features (air density, wind proxy, PV proxy)

### 2. Feature Engineering
- Seasonal encodings
- Capacity factor conversions
- Lags + rolling means

### 3. Dataset Construction
Dataset built for forecasting horizon (default: 1 hour).

### 4. Tiny dCeNN Encoder
Learns short-range temporal/feature dependencies.

### 5. ELM Heads
Fast regression readout layer.

### 6. Conformal Threshold Calibration
Computes validated anomaly thresholds.

### 7. Anomaly Detection
Uses absolute residuals vs thresholds.

---

# **Phase 2 — Reasoning (ASP)**

### ASP Rules:
- **Persistence rule**: ≥3 consecutive anomalies
- **Holiday filtering**
- **Cross-signal logic pruning**

Produces **refined anomalies**.

---

# **Phase 3 — Finance Mapping**

Converts anomalies to market utility:

- Direction-based price/load analysis  
- Imbalance penalty  
- Anomaly premium  
- Strategy vs baseline comparison  

---

# **Edge Deployment**

Exports:

- dCeNN weights  
- ELM heads  
- Scaler  
- Mask matrix  
- Minimal Python runtime  

This enables real-time inference on small devices.

