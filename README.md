---

# 📈 TSLIF: Dynamic Stock Investment Framework

### *Time-Series Linked Investment Framework with Dynamic S&P 500 Universe*

---

## 🚀 Overview

**TSLIF** is a **quantitative investment research framework** designed to build and evaluate portfolios using a **dynamic, year-wise evolving stock universe** derived from historical S&P 500 constituents.

Unlike traditional static-universe models, this framework:

* Eliminates **survivorship bias**
* Reflects **real-world index changes**
* Enables **robust backtesting across time**

The system integrates:

* 📊 Financial time-series data
* 🧠 Deep learning architecture (TSLIF encoder + Mixture-of-Experts)
* ⚖️ Rank-based portfolio optimization
* 🔁 Dynamic universe masking during training & inference

---

## 🧠 Core Concepts

### 1. Dynamic Investment Universe

* Each year has a **specific set of S&P 500 constituents**
* Stocks outside the current year are:

  * ❌ Excluded from ranking
  * ❌ Masked during portfolio construction

```python
YEARLY_UNIVERSE = {
    2016: [...],
    2017: [...],
    ...
    2025: [...]
}
```

👉 This ensures **realistic investment constraints**

---

### 2. Super Universe Construction

* All yearly tickers are combined into a **global superset**

```python
INVESTABLE_TICKERS = union(all yearly tickers)
```

👉 Used for:

* Data fetching
* Model training consistency

---

### 3. Rank-Based Portfolio Learning

Instead of predicting returns directly, the model:

* Learns to **rank stocks**
* Uses rankings to derive **portfolio weights**

#### Process:

1. Generate signals/features
2. Rank assets
3. Apply **softmax weighting**
4. Construct portfolio

---

### 4. Softmax Portfolio Allocation

Portfolio weights are computed as:

[
w_i = \frac{e^{z_i}}{\sum_j e^{z_j}}
]

Where:

* (z_i): model score for stock *i*

👉 Ensures:

* Fully invested portfolio
* Differentiable optimization

---

### 5. Hard Universe Masking

Stocks not in the current year are **forcefully excluded**:

```python
logits[invalid_assets] = -inf
```

👉 Guarantees:

* No leakage across time
* Strict adherence to historical universe

---

## 🏗️ Model Architecture

### 🔹 TSLIF Encoder (Two-Stage Learning Investment Framework)

* Captures **temporal dependencies**
* Learns **market dynamics over time**

### 🔹 Mixture-of-Experts (MoE)

* Multiple expert subnetworks
* Adaptive routing of financial signals

```bash
ENCODER_TYPE = tslif
BACKBONE_TYPE = moe
```

👉 Benefits:

* Better generalization
* Specialized feature learning

---

## ⚙️ Data Pipeline

### 📥 Data Sources

* Market data via **yfinance**
* Optional sentiment signals (Reddit integration enabled)

### 📊 Preprocessing Steps

* Price normalization
* Feature engineering
* Missing value handling
* Alignment across tickers

---

## 🔁 Training Workflow

1. **Fetch historical data**
2. **Construct yearly universe masks**
3. **Generate ranking targets**
4. **Train model (TSLIF + MoE)**
5. **Evaluate via backtesting**

---

## 📉 Backtesting Engine

### Function:

```python
backtest_rank_weighted_softmax(...)
```

### Features:

* Time-aware evaluation
* Universe masking per date
* Portfolio rebalancing
* Performance tracking

---

## 📊 Evaluation Metrics

Typical metrics include:

* 📈 Cumulative Returns
* 📉 Volatility
* ⚖️ Sharpe Ratio
* 📉 Drawdown

---

## 🧪 Experimental Controls

Environment variables:

```bash
RUN_PHASE=2                # Enables extended data features
ENCODER_TYPE=tslif        # Core architecture
BACKBONE_TYPE=moe         # Model backbone
FAST_DEV_RUN=0            # Full training mode
```

---

## 🛠️ Installation

```bash
pip install numpy pandas yfinance scipy
```

---

## ▶️ Execution

Run the notebook or script:

```bash
python tslif_snp500.py
```

Or in Jupyter:

```bash
jupyter notebook tslif_snp500.ipynb
```

---

## 📁 Project Structure

```
├── tslif_snp500.ipynb     # Main implementation
├── data/                  # (Optional) cached data
├── models/                # Saved models
├── results/               # Backtest outputs
└── README.md
```

---

## 🎯 Key Advantages

✔ Eliminates survivorship bias
✔ Realistic dynamic universe modeling
✔ Deep learning-driven ranking
✔ Scalable & modular design
✔ Suitable for research & production

---

## 🔮 Future Improvements

* Transaction cost modeling
* Risk constraints (CVaR, volatility caps)
* Multi-factor integration
* Live trading pipeline

---

## 📚 Use Cases

* Quantitative finance research
* Portfolio optimization studies
* Academic projects
* Algorithmic trading prototyping

---

