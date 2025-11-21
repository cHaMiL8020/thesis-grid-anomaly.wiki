# Finance-Aware, Weather-Informed Anomaly Detection for Electricity Markets & Grid Operations

Welcome to the official Wiki of the dCeNN–ELM–ASP anomaly detection system, developed as part of the Master's Thesis at the University of Klagenfurt.

**Author:** Chamil Oshan Abeysekara (2025)  
**Program:** MSc Autonomous Systems & Robotics  
**Institution:** University of Klagenfurt

This Wiki provides complete documentation of the system, including:

- Full pipeline architecture  
- System architecture and interactions between components  
- Learning and forecasting modules  
- Reasoning using Answer Set Programming (ASP)  
- Anomaly detection methodology and calibration  
- Finance-aware evaluation framework  
- Edge deployment design for low-power devices  

---

## Quick Navigation

- [Pipeline Overview](Pipeline-Overview)
- [System Architecture](System-Architecture)
- [Data Sources & Feature Engineering](Data-Sources-and-Feature-Engineering)
- [Model Architecture (dCeNN–ELM)](Model-Architecture-dCeNN-ELM)
- [Anomaly Detection & Thresholding](Anomaly-Detection-and-Thresholding)
- [ASP Reasoning Layer](ASP-Reasoning-Layer)
- [Finance-Aware Utility Mapping](Finance-Aware-Utility-Mapping)
- [Edge Deployment](Edge-Deployment)

---

## Project Objective

This project develops an interpretable, finance-aware anomaly detection framework tailored for electricity markets and grid operations. The system integrates multiple complementary layers:

### 1. Learning (dCeNN + ELM)
A lightweight forecasting model that captures multivariate dependencies across load, renewable generation, prices, and weather signals.

### 2. Reasoning (ASP Logic Layer)
Formal logic rules refine detected anomalies, enforce temporal consistency, and eliminate noise caused by holidays or non-representative events.

### 3. Finance-Aware Evaluation
A utility-driven assessment maps anomaly behaviour into economically meaningful insights, enabling practical market relevance.

### 4. Edge Deployment
A compact model bundle supports efficient real-time inference on embedded platforms such as Raspberry Pi and Nvidia Jetson.

---

## Repository

The complete implementation is available at:

https://github.com/cHaMiL8020/thesis-grid-anomaly

---

## Contact

**Chamil Oshan Abeysekara**  
Master of Science in Autonomous Systems & Robotics  
University of Klagenfurt (2025)
