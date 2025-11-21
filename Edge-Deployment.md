# 🖥️ Edge Deployment

The pipeline exports a fully self-contained model bundle:

```
edge/model_bundle.npz
edge/runtime_infer.py
```

### Includes:
- dCeNN weights  
- Mask matrix  
- ELM weights  
- Standardization params  
- Feature order  
- Target mappings  

---

# Runtime Script

Portable Python script:

```
predict(features_dict, bundle)
```

Runs in:
- Raspberry Pi 4  
- Jetson Nano  
- Low-power x86 devices  

---

# Footprint
- <250 KB total  
- Zero PyTorch required  
- Pure NumPy inference  

Perfect for **real-time anomaly monitoring at the grid edge**.
