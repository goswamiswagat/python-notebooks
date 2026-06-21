# Python Data Analysis Notebooks

Exploratory data analysis notebooks applying Python to economics, labor markets, and financial data.

## Notebooks

### [`manufacturing_ai_labor.ipynb`](manufacturing_ai_labor.ipynb)
**Manufacturing Employment in the Age of Automation & AI**

Analyzes 50+ years of US manufacturing employment data from FRED (Federal Reserve Economic Data) to understand how automation has historically reshaped labor markets — and what AI-driven automation implies for the next decade of labor market policy.

**Key findings:**
- US manufacturing employment peaked at ~19.6M in 1979; now ~13M (-33%)
- Output and employment completely decoupled starting ~1987 (the automation effect)
- Manufacturing's share of nonfarm jobs fell from ~28% (1970) to ~8% today
- Each recession accelerated structural displacement, not just cyclical loss
- Policy consistently lagged the transition; AI-era policy needs to *lead* deployment

**Stack:** Python 3, pandas, matplotlib, requests, FRED public API (no key required)

**Run it:**
```bash
pip install pandas matplotlib requests jupyter
jupyter notebook manufacturing_ai_labor.ipynb
```

---

*Author: Swagat Goswami | goswami.swagat@gmail.com*  
*Background: 28+ years in automotive safety engineering (DaimlerChrysler → ZF Automotive → Zoox)*
