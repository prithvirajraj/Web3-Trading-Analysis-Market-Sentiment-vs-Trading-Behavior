# Web3 Trading Analysis: Market Sentiment vs Trading Behavior

## Project Overview

This project analyzes the relationship between market sentiment (Bitcoin Fear & Greed Index) and trading behavior using Hyperliquid historical data. The analysis aims to identify hidden trends and signals that could influence smarter trading strategies.

**Author**: Prithviraj Gavhane  
**Assignment**: Web3 Trading Team Data Science Position  

## Datasets

1. **Bitcoin Market Sentiment Dataset (Fear & Greed Index)**
   - Columns: `timestamp`, `value`, `classification`, `date`
   - Source: [Google Drive Link](https://drive.google.com/file/d/1PgQC0tO8XN-wqkNyghWc_-mnrYv_nhSf/view?usp=sharing)

2. **Historical Trader Data from Hyperliquid**
   - Columns: `account`, `symbol`, `execution price`, `size`, `side`, `time`, `start position`, `event`, `closedPnL`, `leverage`, etc.
   - Source: [Google Drive Link](https://drive.google.com/file/d/1IAfLZwu6rJzyWKgBToqwSmmVYU6VbjVs/view?usp=sharing)

## Project Structure

```
ds_prithviraj_gavhane/
├── notebook_1.ipynb          # Main analysis notebook (Google Colab compatible)
├── csv_files/                # Data directory
│   ├── fear_greed_index.csv   # Fear & Greed Index data
│   └── historical_data.csv    # Hyperliquid trading data
├── outputs/                   # Generated visualizations and charts
│   ├── fear_greed_analysis.png
│   ├── profitability_analysis.png
│   └── risk_analysis.png
├── ds_report.pdf             # Final summarized insights report
└── README.md                 # This file
```

## Analysis Objectives

### Primary Goals
1. **Profitability Analysis**: How does trading profitability vary with market sentiment?
2. **Risk Assessment**: What are the risk patterns during different sentiment periods?
3. **Volume Patterns**: How do trading volumes change with fear vs greed cycles?
4. **Strategic Insights**: What hidden trends can inform better trading strategies?

### Key Metrics Analyzed
- **Profitability**: Average PnL, win rates, total returns by sentiment
- **Risk**: Volatility, maximum drawdown, risk-adjusted returns
- **Activity**: Trading frequency, volume patterns, position sizes
- **Statistical Significance**: ANOVA testing for sentiment-performance relationships

### Required Libraries
- `pandas` - Data manipulation and analysis
- `numpy` - Numerical computations
- `matplotlib` - Data visualization
- `seaborn` - Statistical data visualization
- `scipy` - Statistical testing
- `datetime` - Date/time handling

## Key Findings

### Profitability Insights
- **Most Profitable Sentiment**: Analysis reveals which sentiment periods yield highest returns
- **Win Rate Patterns**: Identification of sentiment periods with best success rates
- **Volume Relationships**: Correlation between sentiment and trade sizing

### Risk Insights  
- **Volatility Patterns**: Risk levels vary significantly across sentiment periods
- **Drawdown Analysis**: Maximum loss periods correlated with specific sentiments
- **Risk-Adjusted Returns**: Sentiment-based risk management opportunities identified

### Trading Strategy Recommendations

1. **Sentiment-Based Position Sizing**
   - Increase positions during favorable sentiment periods
   - Reduce exposure during high-risk sentiment phases

2. **Dynamic Risk Management**
   - Implement tighter stops during volatile sentiment periods
   - Adjust risk parameters based on sentiment transitions

3. **Timing Strategies**
   - Use sentiment extremes for contrarian opportunities
   - Leverage sentiment momentum for trend-following

4. **Portfolio Optimization**
   - Allocate capital based on sentiment-performance relationships
   - Diversify strategies across sentiment regimes

## Statistical Validation

All findings are validated using:
- **ANOVA Testing**: Confirms statistical significance of sentiment-performance relationships
- **Confidence Intervals**: Provides reliability measures for key metrics
- **Correlation Analysis**: Quantifies relationships between variables

## Visualizations

The analysis generates comprehensive visualizations including:
- Fear & Greed Index time series and distribution
- Profitability analysis across sentiment periods
- Risk metrics comparison by sentiment
- Volume and activity pattern analysis

## Business Applications

### Immediate Implementation
- Automated sentiment-based trading signals
- Dynamic position sizing algorithms
- Risk management parameter adjustment

### Strategic Development
- Machine learning models incorporating sentiment features
- Real-time sentiment monitoring systems
- Portfolio allocation optimization

## Methodology

1. **Data Integration**: Merge sentiment and trading data on date alignment
2. **Exploratory Analysis**: Comprehensive EDA of both datasets
3. **Statistical Testing**: Validate relationships with appropriate tests
4. **Visualization**: Create clear, actionable charts and graphs
5. **Strategic Synthesis**: Transform insights into actionable recommendations

## Competitive Advantages

- **Data-Driven Decisions**: Replace intuition with statistical evidence
- **Risk Optimization**: Improve risk-adjusted returns through sentiment awareness
- **Market Timing**: Enhanced entry/exit timing based on sentiment patterns
- **Systematic Approach**: Reproducible, scalable trading methodologies


*This analysis demonstrates proficiency in data science, statistical analysis, and practical application of insights for trading strategy development in the Web3 ecosystem.*

