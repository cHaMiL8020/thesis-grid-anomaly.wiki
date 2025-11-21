# 🧠 Model Architecture: dCeNN + ELM

The system uses a two-stage hybrid learning architecture.

---

# 1. Tiny dCeNN Encoder

A lightweight masked recurrent linear block:
- Input → projection → iterative masked update
- Inspired by **Chua CNNs** and **discrete cellular neural networks**
- Preserves local spatial structure in the feature dimension

### Key Characteristics:
- Extremely small parameter count
- Masked connectivity (block-local)
- Tanh activations
- Steps: 2–5 iterative updates
- Suitable for **edge inference**

---

# 2. ELM (Extreme Learning Machine) Heads

After encoding:

```
H @ W → predictions
```

Where:
- `H`: encoder output
- `W`: randomized linear readout weights
- Targets: CF_Solar, CF_Wind, Load_MW, Price

Benefits:
- Fast training
- Strong regularization
- Good generalization

---

# 3. Forecasting Horizon

Default horizon:
```
H = 1 hour ahead
```

But easily extendable.

