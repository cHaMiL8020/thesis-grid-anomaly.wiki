# System Architecture

This page provides a full breakdown of the end-to-end architecture of the **Finance-Aware, Weather-Informed Anomaly Detection System**.  
The system integrates **machine learning**, **logical reasoning**, and **finance-aware decision intelligence**, forming a cohesive, explainable, and edge-deployable pipeline.

---

## High-Level Architecture Diagram (Mermaid)

```mermaid
flowchart TD
    subgraph Data_Layer[Data Layer]
        A1[ENTSO-E Market Data\n(Load, Wind, Solar, Price)]
        A2[Open-Meteo Weather Data\n(Temp, Radiation, Wind, Humidity)]
        A3[Calendar & Holidays]
        A4[Physics-Based Features]
    end

    subgraph Processing[Preprocessing & Feature Engineering]
        B1[Align & Merge Datasets]
        B2[Handle Missing Values]
        B3[Compute CFs\n(Solar/Wind)]
        B4[Add Lags & Rolling Features]
        B5[Seasonality Encodings]
        B6[Winsorization\n(outlier trimming)]
    end

    subgraph Learning[Learning Layer\n(dCeNN + ELM)]
        C1[Tiny dCeNN Encoder\n(masked iterative linear blocks)]
        C2[ELM Regression Heads]
        C3[Forecasts:\nLoad, Price, CF_Solar, CF_Wind]
    end

    subgraph Anomaly_Detection[Anomaly Detection]
        D1[Residual Computation]
        D2[Conformal Threshold Calibration]
        D3[Bucketed Thresholds\n(hour/holiday)]
        D4[Combined Anomaly Score]
    end

    subgraph Reasoning[ASP Reasoning Layer]
        E1[Logical Rules]
        E2[Persistence ≥ 3h]
        E3[Holiday Filtering]
        E4[Refined Anomalies Output]
    end

    subgraph Finance[Finance-Aware Utility Mapping]
        F1[Price/Load Direction Prediction]
        F2[VRE Regime Classification]
        F3[Action Decision\n(buy/dispatch, sell/defer, hold)]
        F4[Utility Function\n(price impact, anomalies, penalties)]
    end

    subgraph Edge[Edge Deployment]
        G1[Export dCeNN Weights]
        G2[Export ELM Heads]
        G3[Export Scaler + Mask]
        G4[Standalone NumPy Inference]
    end

    A1 --> B1
    A2 --> B1
    A3 --> B5
    A4 --> B3

    B1 --> B2 --> B3 --> B4 --> B5 --> B6

    B6 --> C1 --> C2 --> C3

    C3 --> D1 --> D2 --> D3 --> D4

    D4 --> E1 --> E2 --> E3 --> E4

    E4 --> F1 --> F2 --> F3 --> F4

    C1 --> G1
    C2 --> G2
    B6 --> G3
    G1 --> G4
    G2 --> G4
    G3 --> G4
