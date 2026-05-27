# Quick Start

This guide gets the project running with the current notebook-first workflow.

## 1) Create and Activate Virtual Environment

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

## 2) Install Dependencies

```bash
pip install -r requirements.txt
```

## 3) Verify Setup

```bash
python test_setup.py
```

If all checks pass, continue.

## 4) Prepare Cache Data (Optional but Recommended)

If cache CSV files are missing or outdated:

```bash
python build_sp500_cache.py
```

This regenerates S&P 500 cache files used by the optimizer and notebook.

## 5) Run Main Analysis Notebook

Open and run all cells in:

`portfolio_sp500_2022_2025_3approach_comparison.ipynb`

Expected outputs include:

1. Approach comparison table across multiple seeds
2. Holdings-by-seed table (stock + weight)
3. Portfolio performance charts

## 6) Where Results Are Stored

1. Figure files: `artifacts/figures/`
2. Result tables: root-level CSV files (for example `lambda_sweep_results.csv`)
3. Notebook outputs: embedded in notebook cells

## Common Commands

```bash
# run setup checks
python test_setup.py

# rebuild market cache
python build_sp500_cache.py
```

## Troubleshooting

1. `ModuleNotFoundError`: re-run `pip install -r requirements.txt`
2. Missing data: check internet connection, then rebuild cache
3. Slow optimization: reduce particles/iterations in notebook parameter cells
- **PSO Algorithm**: https://github.com/ljvmiranda921/pyswarms
- **Yahoo Finance**: https://finance.yahoo.com
- **Mean-Variance Model**: Markowitz, H. M. (1952). Portfolio Selection

---

## Support

For issues:
1. Check test output: `python test_setup.py`
2. Review console error messages
3. Verify data is available for your stocks
4. Check constraint parameters are reasonable

---

**Happy optimizing!** 📈

