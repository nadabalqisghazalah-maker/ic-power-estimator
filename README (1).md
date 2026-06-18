# IC Power Estimator — ML-based Chip Power Prediction

> Predicting integrated circuit power consumption from structural netlist features using machine learning.  
> Built as an independent research project targeting AI semiconductor research at Seoul National University.

---

## Results

| Metric | Score |
|--------|-------|
| R² (accuracy) | **0.9475** |
| MAPE (error) | **5.20%** |
| Training samples | 240 |
| Test samples | 60 |

**Key finding:** `num_gates` is the dominant predictor of chip power — consistent with the physical reality that dynamic power scales linearly with switching transistor count. `toggle_rate` and `avg_fanout` are secondary contributors.

![Predicted vs Actual & Feature Importance](results.png)

---

## What This Project Does

Traditional chip power estimation requires heavy EDA simulation tools (e.g. Synopsys PrimeTime) that are slow and expensive. This project trains a **Random Forest regression model** to predict power consumption (mW) directly from structural features extracted from a netlist — without full simulation.

This approach mirrors active research directions in AI-hardware co-design, where ML models are used to accelerate the chip design loop.

---

## Input Features

| Feature | Description |
|---------|-------------|
| `num_gates` | Total number of logic gates in the circuit |
| `max_depth` | Maximum logic depth (critical path length) |
| `avg_fanout` | Average fanout per gate node |
| `num_ff` | Number of flip-flops (sequential elements) |
| `toggle_rate` | Switching activity ratio (0–1) |

**Target:** `power_mw` — estimated dynamic power consumption in milliwatts.

---

## Model Pipeline

```
Raw netlist features
        ↓
Feature engineering (pandas)
        ↓
Train/test split (80/20)
        ↓
Random Forest Regressor (n=100 trees)
        ↓
Evaluation: R², MAPE
        ↓
Feature importance analysis
```

---

## How to Run

```bash
# 1. Clone the repo
git clone https://github.com/[your-username]/ic-power-estimator
cd ic-power-estimator

# 2. Install dependencies
pip install numpy pandas scikit-learn matplotlib

# 3. Run the notebook
jupyter notebook ic_power_estimator.ipynb
```

Or open directly in Google Colab:  
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)

---

## Next Steps

- [ ] Replace synthetic data with real EPFL combinational benchmark circuits
- [ ] Extract features from actual `.v` netlist files using Yosys
- [ ] Implement MLP (PyTorch) and compare against Random Forest
- [ ] Benchmark inference speed vs traditional simulation tools

---

## Background & Motivation

This project was built independently as part of my preparation for graduate research in AI semiconductor design. The intersection of machine learning and physical chip design — where software-level decisions directly impact hardware-level power and performance — is the research direction I want to pursue, particularly in the context of next-generation AI accelerator chips.

---

## Author

**Nada Balqis Ghazalah**  
Independent researcher · Indonesia  
Interested in AI semiconductor, hardware-software co-design, neuromorphic computing  

*Built as a research portfolio project · 2026*
