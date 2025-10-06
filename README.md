# Central Bank Announcements and Cryptocurrency Impact Analysis

A comprehensive event study analysis examining the impact of Federal Reserve interest rate changes on Bitcoin prices using advanced econometric methods.

## 📊 Project Overview

This research project employs event study methodology to analyze how Federal Reserve interest rate announcements affect cryptocurrency markets, specifically Bitcoin. The analysis uses high-frequency data and statistical techniques to measure abnormal returns around central bank policy announcements.

## 🔬 Research Methodology

### Event Study Framework
- **Estimation Window**: 60 days for market model parameter estimation
- **Gap Period**: 15 days between estimation and event windows
- **Event Window**: ±1 day around announcement dates
- **Market Model**: OLS regression using S&P 500 as market benchmark

### Data Sources
- **Federal Reserve Data**: FRED API for interest rate changes
- **Cryptocurrency Data**: Yahoo Finance for Bitcoin prices
- **Market Data**: S&P 500 index for market benchmark
- **Time Period**: 2010-2025 (extensible)

## 🛠️ Technical Implementation

### Key Features
- **Automated Data Collection**: FRED API integration for Fed rate changes
- **Robust Statistical Analysis**: Event study with significance testing
- **Sensitivity Analysis**: Multiple window sizes and parameter testing
- **Regression Analysis**: Determinants of abnormal returns
- **Event Classification**: Analysis by rate change direction and magnitude

### Dependencies
- Python 3.8+
- pandas, numpy, matplotlib, seaborn
- statsmodels, scipy
- yfinance, requests
- jupyter notebook

## 📈 Analysis Components

### 1. Data Collection
- Automated retrieval of Federal Reserve rate change events
- Historical Bitcoin and S&P 500 price data
- Data alignment and preprocessing

### 2. Event Study Analysis
- Market model estimation
- Abnormal return calculation
- Cumulative abnormal return analysis
- Statistical significance testing

### 3. Categorical Analysis
- Separate analysis for rate increases vs. decreases
- Magnitude-based event classification
- Comparative analysis across event types

### 4. Robustness Testing
- Sensitivity analysis with different window sizes
- Regression analysis of determinants
- Model diagnostics and validation

## 🚀 Getting Started

### Prerequisites
```bash
pip install -r requirements.txt
```

### API Setup
1. Obtain a free FRED API key from [Federal Reserve Economic Data](https://fred.stlouisfed.org/docs/api/api_key.html)
2. Update the `api_key` in the configuration section of the notebook

### Running the Analysis
1. Open `Central_Bank_Announcements_Crypto_Impact_Analysis.ipynb`
2. Update the API key in the configuration cell
3. Run all cells to execute the complete analysis pipeline

## 📊 Key Results

The analysis provides insights into:
- **Market Reaction**: How Bitcoin prices respond to Fed rate changes
- **Timing Effects**: Pre-announcement vs. post-announcement impacts
- **Magnitude Effects**: Relationship between rate change size and market response
- **Statistical Significance**: Robustness of observed effects

## 🔧 Configuration

The analysis is highly configurable through the `config` dictionary:

```python
config = {
    'api_key': 'your_fred_api_key',
    'est_window': 60,           # Estimation window (days)
    'gap': 15,                 # Gap between windows (days)
    'evt_window': 1,           # Event window size (days)
    'start_date': '2010-01-01',
    'end_date': '2025-01-01',
    'alpha': 0.05,             # Significance level
    'btc_ticker': 'BTC-USD',
    'mkt_ticker': '^GSPC'
}
```

## 📚 Research Applications

This framework can be extended for:
- **Other Cryptocurrencies**: Ethereum, altcoins
- **Different Central Banks**: ECB, Bank of England, etc.
- **Alternative Assets**: Gold, commodities, forex
- **Extended Time Horizons**: Longer event windows
- **Additional Factors**: Volatility, volume, sentiment

## 🤝 Contributing

Contributions are welcome! Please feel free to:
- Report issues or bugs
- Suggest enhancements
- Submit pull requests
- Extend the analysis to other assets or time periods

## 📄 License

This project is open source and available under the MIT License.

## 📞 Contact

For questions about this research or collaboration opportunities, please open an issue in this repository.

## 🔗 Related Research

This analysis builds upon established event study methodology in finance and extends it to the cryptocurrency domain. The approach follows academic standards for event study research and provides a robust framework for analyzing central bank policy impacts on digital assets.

---

**Note**: This is a research project for academic purposes. The analysis and results should not be considered as financial advice.

