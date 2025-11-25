# System Architecture

This page describes the end-to-end architecture of the **finance-aware, weather-informed anomaly detection framework** implemented in the `thesis-grid-anomaly` repository. The system combines lightweight machine learning (Tiny dCeNN + ELM), conformal anomaly detection, logic-based refinement (ASP), and finance-aware evaluation, with an eye toward efficient edge deployment.

---

## 1. High-Level Architecture Diagram (Mermaid)

The diagram below shows the main processing stages as a vertical pipeline.

```mermaid
flowchart TD

    A[Data Layer<br/>Market Data • Weather Data • Holidays • Physics Features]

    B[Preprocessing & Feature Engineering<br/>Alignment • CFs • Lags/Rolls • Seasonality • Winsorization]

    C[Learning Layer (Tiny dCeNN + ELM)<br/>Encoder → ELM Heads → Multi-Target Forecasts]

    D[Anomaly Detection<br/>Residuals → Conformal Thresholds → Combined Score]

    E[ASP Reasoning & Finance Mapping<br/>Rules • Persistence • Holiday Filtering • Utility Function]

    A --> B --> C --> D --> E
```

This abstract view aligns with the script sequence:

- `00_make_holidays.py`
- `01_preprocess_build_features.py`
- `02_split_and_scale.py`
- `03_train_dcenn_elm.py`
- `04_calibrate_thresholds.py`
- `05_detect_anomalies.py`
- `06_finance_mapping.py`
- `07_apply_asp.py`
- `08_eval_metrics.py`
- `09_edge_export.py`

---

## 2. Layer-by-Layer Description

### 2.1 Data Layer

The system integrates multiple heterogeneous data sources to build a context-rich multivariate time series:

- **Market Data (ENTSO-E)**  
  - Actual load (MW)  
  - Wind and solar generation  
  - Day-ahead prices (EUR/MWh)

- **Weather Data (Open-Meteo)**  
  - Temperature  
  - Wind speeds (10 m and 100 m)  
  - Solar radiation  
  - Humidity, pressure, precipitation

- **Calendar & Events**  
  - Public holidays for Austria  
  - Weekends and special days  
  - Encodings for hour-of-day, day-of-week, and month

- **Physics-Based Proxies**  
  - Air density  
  - Wind power proxy  
  - PV power proxy

These inputs are merged into a unified, hourly-indexed time series.

---

### 2.2 Preprocessing & Feature Engineering

Preprocessing converts raw data into learning-ready features:

- **Temporal Alignment & Merging**  
  - Join market, weather, and calendar data on the hourly timestamp.

- **Capacity Factor (CF) Computation**  
  - Convert wind and solar generation into capacity factors using installed capacity.

- **Lag and Rolling Features**  
  - Multiple lags (e.g. 1, 2, 3, 6, 12, 24, 48, 72 hours)  
  - Rolling means over multiple windows (e.g. 3, 6, 12, 24, 48 hours)

- **Seasonality Encodings**  
  - Hour-of-day, day-of-week, and month mapped to sinusoidal features.

- **Outlier Control (Winsorization)**  
  - Robust clipping of extreme values for selected variables.

The result is a rich feature matrix combined with supervised targets (future CFs, load, and price).

---

### 2.3 Learning Layer (Tiny dCeNN + ELM)

The learning layer consists of a compact encoder and fast regression heads:

- **Tiny dCeNN Encoder**  
  - A discrete Cellular Neural Network–style encoder implemented as a masked linear recurrent block.  
  - Captures local dependencies across features and short temporal structure.  
  - Designed for efficiency and edge deployment.

- **ELM Regression Heads (Extreme Learning Machine)**  
  - Randomized linear readout on top of the encoder representation.  
  - Predicts multiple targets simultaneously:
    - Solar capacity factor  
    - Wind capacity factor  
    - Load (MW)  
    - Price (EUR/MWh)

- **Training Strategy**  
  - Encoder is trained as an autoencoder on feature space.  
  - ELM heads are then fit on the encoder’s representation for forecasting.

This yields a lightweight model capable of producing short-horizon forecasts over the full test period.

---

### 2.4 Anomaly Detection

Anomaly detection is performed on the forecasting residuals:

- **Residual Computation**  
  - For each target:  
    \[
    \text{residual} = y_{\text{true}} - y_{\text{pred}}
    \]

- **Conformal Threshold Calibration**  
  - Residual distributions on the validation set are used to derive thresholds.  
  - Optional conditioning (bucketed thresholds) by:
    - Hour-of-day  
    - Holiday vs non-holiday

- **Target-Level Anomaly Flags**  
  - An anomaly flag is set when the absolute residual exceeds the calibrated threshold.

- **Combined Anomaly Score**  
  - A normalized exceedance-based score aggregates across targets, producing a single anomaly intensity per timestamp.

This step converts raw forecasts into statistically sound anomaly indicators.

---

### 2.5 ASP Reasoning Layer

Answer Set Programming (ASP) is used to refine anomalies via logical rules:

- **Input Facts**  
  - Encoded anomaly events for each target and hour index.  
  - Holiday information propagated to the reasoning layer.

- **Logical Rules**  
  - **Persistence rule:** anomalies must persist for at least three consecutive hours to be considered significant.  
  - **Holiday filtering:** anomalies that occur entirely on public holidays may be filtered out or treated differently.

- **Output**  
  - Refined anomaly set that is more stable, interpretable, and aligned with domain expectations.

This reasoning layer explicitly encodes temporal and contextual structure that is difficult to enforce with purely statistical models.

---

### 2.6 Finance-Aware Mapping

The final stage maps anomalies into an economic perspective:

- **Direction and Regime Analysis**  
  - Predicted and realized changes in price and load.  
  - Classification of low/high renewable regimes via CFs.

- **Action Rules (Conceptual)**  
  - Possible actions such as dispatching, deferring, or holding are defined as functions of:
    - Predicted market direction  
    - Renewable regime  
    - Anomaly intensity

- **Utility Function**  
  - A simple utility model combines:
    - Price impact relative to action  
    - Anomaly-based bonus  
    - Penalties for misaligned predictions (wrong sign of price change)

This demonstrates that anomalies have both statistical and financial relevance.

---

### 2.7 Edge Deployment (Link to Edge Page)

Although not fully elaborated within this figure, the system exports a compact model bundle (encoder weights, ELM heads, scaler statistics, and feature order) together with a small NumPy-based runtime for execution on embedded devices.

For details, see the **[Edge Deployment](Edge-Deployment)** page.

---

## 3. System Architecture – PDF Version

A typeset, printable PDF version of the system architecture (suitable for thesis inclusion and reviews) is available here:

- [Download System Architecture PDF](https://github.com/user-attachments/files/23724534/System.Architecture.pdf)

### 3.1 Inline PDF Preview

If your browser and GitHub rendering allow it, the PDF is also embedded below for quick inspection:

<iframe 
    src="https://github.com/user-attachments/files/23724534/System.Architecture.pdf#toolbar=1"
    width="100%"
    height="900px"
    style="border: 1px solid #aaa;">
</iframe>

---

## 4. Relation to Repository Structure

The components in this architecture map directly to concrete artifacts in the repository:

- **Configs:** `configs/base.yaml`, `configs/features.yaml`, `configs/dcenn.yaml`, `configs/thresholds.yaml`  
- **Data & Features:** `data/AT_engineered_hourly.csv`, `data/AT_public_holidays_2017_2022.csv`  
- **Learning & Detection:** scripts `03_train_dcenn_elm.py`, `04_calibrate_thresholds.py`, `05_detect_anomalies.py`  
- **Reasoning & Finance Mapping:** `06_finance_mapping.py`, `07_apply_asp.py`  
- **Reports & Artifacts:** `reports/tables/`, `reports/figures/`, `artifacts/`, `edge/`

This alignment ensures that the architecture is not only conceptual but also fully implemented and reproducible from the codebase.
