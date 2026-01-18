# Quantitative Trading System – NIFTY (5-Min)

This repository contains an end-to-end quantitative trading system built using **NIFTY 50 intraday 5-minute data**.  
The project covers the complete pipeline: **data engineering → feature engineering → regime detection → trading strategy → ML enhancement → outlier analysis**.

---

## 🚀 Project Objective
Build a complete quantitative trading system demonstrating:
- Data acquisition and cleaning
- Feature engineering (EMA + options-based features)
- Regime detection using Hidden Markov Model (HMM)
- Algorithmic trading strategy implementation (EMA crossover + regime filter)
- Backtesting and performance evaluation
- Machine learning enhancement using XGBoost
- Outlier trade analysis using statistical methods

---

## 📂 Dataset Used (5-Min Candles)

### 1) NIFTY Spot Data
Fields:
- timestamp, open, high, low, close, volume

### 2) NIFTY Futures Data (Continuous Current Month)
Fields:
- timestamp, open, high, low, close, volume, open_interest  
Includes monthly expiry rollover handling.

### 3) NIFTY Options Chain (ATM ±2, CE & PE)
Fields:
- timestamp, strike, type (CE/PE), ltp, iv, volume, open_interest  
ATM strike dynamically calculated:

```
ATM = round(spot_close / 50) * 50
```

---

## 🏗️ Repository Structure
```
Quant-Trading-System-NIFTY/
│
├── data/
│   ├── raw/
│   │   ├── nifty_spot_5min.csv
│   │   ├── nifty_futures_5min.csv
│   │   ├── nifty_options_5min.csv
│   │
│   ├── processed/
│   │   ├── nifty_merged_5min.csv
│   │   ├── nifty_features_5min.csv
│
├── notebooks/
│   ├── 01_data_acquisition.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_feature_engineering.ipynb
│   ├── 04_regime_detection_hmm.ipynb
│   ├── 05_baseline_strategy_backtest.ipynb
│   ├── 06_ml_models.ipynb
│   ├── 07_outlier_analysis.ipynb
│
├── src/
│   ├── data_utils.py
│   ├── features.py
│   ├── greeks.py
│   ├── regime.py
│   ├── strategy.py
│   ├── backtest.py
│   ├── ml_models.py
│
├── models/
│   ├── xgboost_model.pkl
│
├── results/
│   ├── results_metrics.csv
│   ├── data_cleaning_report.txt
│
├── plots/
│   ├── regime_overlay.png
│   ├── transition_matrix.png
│   ├── equity_curve.png
│
├── report/
│   ├── NIFTY_Quant_Project_Placement_Report.docx
│
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation
Clone the repository:
```bash
git clone https://github.com/<your-username>/Quant-Trading-System-NIFTY.git
cd Quant-Trading-System-NIFTY
```

Install dependencies:
```bash
pip install -r requirements.txt
```

---

## ▶️ How to Run
Run notebooks in order:

1. **01_data_acquisition.ipynb**  
2. **02_data_cleaning.ipynb**  
3. **03_feature_engineering.ipynb**  
4. **04_regime_detection_hmm.ipynb**  
5. **05_baseline_strategy_backtest.ipynb**  
6. **06_ml_models.ipynb**  
7. **07_outlier_analysis.ipynb**  

---

## 📊 Strategy Used (Baseline)
### EMA(5/15) Crossover with Regime Filter

**LONG Entry**
- EMA(5) crosses above EMA(15)
- Regime = +1
- Entry at next candle open

**SHORT Entry**
- EMA(5) crosses below EMA(15)
- Regime = -1
- Entry at next candle open

**Exit**
- Opposite crossover at next candle open

**No trades in Regime 0 (Sideways)**

---

## 🧠 Regime Detection (HMM)
Model: **Gaussian Hidden Markov Model (3 states)**  
Regimes:
- +1 → Uptrend  
- 0 → Sideways  
- -1 → Downtrend  

Input Features:
- Average IV
- IV Spread
- PCR (OI-based)
- ATM Delta, Gamma, Vega
- Futures Basis
- Spot Returns

---

## 🤖 Machine Learning Enhancement
Binary classifier to predict if a trade signal is profitable:
- **Model A:** XGBoost (time-series validation)
- **Model B:** LSTM (planned / optional)

ML Filter Rule:
- Execute trade only if predicted probability **> 0.5**

---

## 📈 Results Summary

### Baseline EMA + Regime Filter
| Split | Return (%) | Sharpe | Max DD (%) | Profit Factor |
|------|------------|--------|------------|--------------|
| Train (70%) | -2.35 | -0.69 | -3.96 | 0.954 |
| Test (30%)  | -0.63 | -0.471 | -1.38 | 0.967 |

### XGBoost Filtered Strategy
| Split | Return (%) | Trades |
|------|------------|--------|
| Train | 0.00 | 0 |
| Test  | 0.00 | 0 |

📌 Note: ML filter resulted in 0 trades in this run → threshold tuning and improved labeling are recommended.

---

## ✅ Key Learnings
- Built a complete quant pipeline using multi-instrument NIFTY data.
- Options-based features help in identifying volatility and sentiment.
- Regime filtering reduces trades during sideways/noise conditions.
- ML filtering requires proper target labeling and threshold tuning.

---

## 🔮 Future Improvements
- Add transaction costs and slippage
- ATR-based stop-loss and position sizing
- Improve trade-level labeling for ML models
- Tune ML confidence threshold (0.5 → 0.3/0.4)
- Validate across multiple market periods

---

## 📌 Author
**Mohan Yaduvanshi**  
Project: Quantitative Trading System – NIFTY (5-Min)
