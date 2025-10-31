# One-page report — Stock Volatility & Trading Volume Analysis

## Objective
To evaluate whether trading volume helps predict short-term volatility in the S&P 500 and identify actionable signals for risk management and trading strategy.

## Key outcomes (expected after running analysis)
- The OLS regression of absolute returns on contemporaneous and lagged log-volume shows the sign and significance of volume coefficients; positive coefficients suggest higher volume associates with larger price moves.
- GARCH modelling of returns quantifies conditional volatility dynamics; inclusion of volume as an explanatory variable in variance equation (if supported) highlights whether volume adds explanatory power beyond past volatility.
- Visuals: volatility time series, scatter plots of abs(return) vs volume, rolling correlation charts, and predicted volatility overlays.

## Business implications
- If volume precedes spikes in volatility, trading desks and risk teams can use volume thresholds to adjust risk limits or hedging strategies.  
- For consultants or analysts, findings can inform market microstructure studies and investor communications regarding liquidity-risk trade-offs.

## Next steps (once notebook is executed)
1. Save figures and key tables. 2. Create a short PPT (3 slides) summarising findings for interview discussion. 3. Convert report to PDF for sharing.
