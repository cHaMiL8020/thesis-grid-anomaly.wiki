# 📊 Data Sources & Feature Engineering

## 🇦🇹 Region: Austria (2017–2022)

### **Market Data (ENTSO-E)**
- Load (MW)
- Solar generation
- Wind generation
- Day-ahead electricity price

### **Weather Data (Open-Meteo)**
- Temperature
- Relative humidity
- Wind speed (10m/100m)
- Air pressure
- Shortwave radiation
- Precipitation

### **Capacity Factor Derivation**
CF = actual generation / installed capacity.

### **Physics-Based Features**
- **Air density**
- **Wind power proxy**  
- **PV power proxy**

### **Calendar Features**
- Hour-of-day (sin/cos)
- Day-of-week (sin/cos)
- Month (sin/cos)
- Weekend flag
- Public holiday flag
- Special day flag

### **Lag + Rolling Features**
For each core variable:
- Lag {1, 2, 3, 6, 12, 24, 48, 72}
- Rolling mean {3, 6, 12, 24, 48}

These features greatly improve forecasting accuracy.
