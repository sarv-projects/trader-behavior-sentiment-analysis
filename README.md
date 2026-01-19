# Trader Behavior vs Market Sentiment

## Objective
Analyze how Bitcoin market sentiment (Fear & Greed Index) impacts trader behavior and profitability using historical trading data.

## Datasets
- Bitcoin Fear & Greed Index
- Historical Hyperliquid trader data

## Methodology
- Cleaned and standardized timestamps across datasets
- Merged trader activity with daily sentiment classification
- Analyzed profitability, trade size, and risk patterns across sentiment regimes
- Validated findings using statistical testing

## Key Findings
- Extreme Greed periods show the highest average profitability but also the highest volatility
- Fear regimes outperform Greed on a risk-adjusted basis
- Large trade sizes increase risk without guaranteeing higher returns
- Extreme Fear results in the weakest trader performance

## Tools Used
Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy

## How to Run
1. Install dependencies: `pip install -r requirements.txt`
2. Open `analysis.ipynb`
3. Run all cells top to bottom
