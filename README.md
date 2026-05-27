# Portfolio Optimization Model

Mean-Variance portfolio optimization with practical constraints, cache-based market data, and multi-approach comparison in a notebook workflow.

## Project Scope

This repository focuses on S&P 500 portfolio construction with:

1. PSO baseline optimization
2. Filter + PSO optimization
3. GA + PSO optimization
4. Walk-forward filtering and ranking
5. Out-of-sample comparison across multiple random seeds

Core objective:

```text
Z = lambda * variance - (1 - lambda) * expected_return + penalties
```

Penalties enforce realistic constraints such as no shorting, weight bounds, cardinality, sector cap, lot-size handling, and transaction-cost effects.

## Repository Layout

```text
PortfolioOptimizationModel/
  portfolio_sp500_2022_2025_3approach_comparison.ipynb   # main analysis notebook
  portfolio_optimization.py                              # reusable optimizer/data classes
  build_sp500_cache.py                                   # rebuild local S&P 500 cache files
  test_setup.py                                          # environment and basic pipeline check
  TRADING_PARAMETERS.md
  QUICKSTART.md
  README.md
  requirements.txt

  # data/cache artifacts
  sp500_daily_prices_10y.csv
  sp500_asset_metadata.csv
  sp500_trading_costs.csv
  sp500_lot_sizes.csv
  sp500_tickers.csv

  # experiment result tables
  constraint_combination_results.csv
  lambda_sweep_results.csv

  # experiment figures
  artifacts/figures/
    comparison_main.png
    cumulative_returns.png
    drawdown_series.png
    sector_bar.png
    sector_pie.png
    sharpe_by_stock.png
    universe_reduction_comparison.png
```

## Main Workflow

1. Prepare environment and dependencies
2. Reuse local cache data, or regenerate via cache builder
3. Run the comparison notebook
4. Review summary metrics and holdings by seed
5. Export or reuse result CSV/figure artifacts

## Key Outputs

1. Performance table for each approach (return, volatility, Sharpe, drawdown)
2. Holdings by seed with stock-level weights
3. Visual diagnostics in `artifacts/figures/`
4. Reusable market cache CSV files for faster reruns

## Rebuild Cache Data

Use this when cache CSV files are missing or outdated:

```bash
python build_sp500_cache.py
```

This script writes:

1. `sp500_daily_prices_10y.csv`
2. `sp500_asset_metadata.csv`
3. `sp500_trading_costs.csv`
4. `sp500_lot_sizes.csv`
5. `sp500_tickers.csv`

## Run Validation

```bash
python test_setup.py
```

## Notes

1. The notebook is the primary execution surface for model comparison.
2. Internet is required only when refreshing data from Yahoo Finance.
3. This project is for research/education, not investment advice.
