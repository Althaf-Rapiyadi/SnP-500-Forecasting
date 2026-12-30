## S&P 500 Forecasting Using Deep Learning and Macroeconomic Indicators

### Project Overview
This project aims to forecast the S&P 500 Index (SPX) using historical stock market data and macroeconomic indicators. It explores the relationship between financial market movements and economic conditions to evaluate the effectiveness of deep learning models in financial time-series forecasting.

### Data Sources
The dataset combines historical S&P 500 data from Yahoo Finance with macroeconomic indicators from the Federal Reserve Economic Data (FRED), covering 2006–2025.

The macroeconomic features include:
- CPI Year-over-Year (Inflation)
- Federal Funds Rate
- Unemployment Rate
- VIX (Market Volatility Index)
- Broad U.S. Dollar Index

### Methodology
- Data collection, integration, and preprocessing.
- Exploratory Data Analysis (EDA) and correlation analysis.
- Feature scaling using MinMaxScaler.
- Time-series validation using TimeSeriesSplit.
- Developed and compared LSTM and GRU architectures.
- Hyperparameter tuning using Grid Search.
- Model evaluation using RMSE, MAE, MAPE, MASE, R², and MDA.
- Feature importance analysis using Permutation Feature Importance.

### Technologies Used
Python, Pandas, NumPy, TensorFlow/Keras, Scikit-learn, yfinance, pandas_datareader, Matplotlib, and Seaborn.

### Results
Both LSTM and GRU models were evaluated across three forecasting horizons: 1, 5, and 20 trading days.

### Model Evaluation Results

The LSTM and GRU models were evaluated across three forecasting horizons: 1, 5, and 20 trading days.

| Horizon | Model | RMSE | MAE | MAPE (%) | MASE | R² | MDA |
|:---:|:---:|---:|---:|---:|---:|---:|---:|
| 1 | LSTM | 53.8250 | 38.5693 | 0.8183 | 2.6827 | 0.9959 | 0.4946 |
| 1 | GRU | 53.8281 | 38.8950 | 0.8267 | 2.7054 | 0.9959 | 0.4989 |
| 5 | LSTM | 115.7220 | 85.3726 | 1.8108 | 5.9382 | 0.9809 | 0.5334 |
| 5 | GRU | 113.6830 | 85.6822 | 1.8198 | 5.9597 | 0.9816 | 0.5312 |
| 20 | LSTM | 230.5777 | 170.4793 | 3.6059 | 11.8579 | 0.9251 | 0.5323 |
| 20 | GRU | 215.6384 | 165.7167 | 3.5259 | 11.5266 | 0.9345 | 0.5323 |

**Evaluation Metrics:**
- **RMSE:** Root Mean Squared Error
- **MAE:** Mean Absolute Error
- **MAPE:** Mean Absolute Percentage Error
- **MASE:** Mean Absolute Scaled Error
- **R²:** Coefficient of Determination
- **MDA:** Mean Directional Accuracy

The results demonstrate strong model fit across different forecasting horizons, although directional accuracy (MDA) remained approximately 49–53%, indicating limitations in predicting the actual direction of market movements.

### Key Takeaways
This project provided practical experience in financial data engineering, deep learning, time-series forecasting, model optimization, and macroeconomic feature analysis. It also highlighted the importance of evaluating forecasting models using multiple metrics rather than relying solely on R².

### Disclaimer
This project is intended for educational and research purposes.
