# 🏛️ Politician Trade Tracker

## 🎯 Goal
Answer the question: **"Would copying politician stock trades be profitable?"**

Analyze US Congress members' stock transactions and backtest a strategy of mimicking their trades.

## 📊 Current Status
**Milestone 1:** Data Collection - IN PROGRESS  
**Started:** [WPISZ DZISIEJSZĄ DATĘ]

### Completed Tasks
- [x] Project setup
- [ ] Research data sources
- [ ] Build scraper
- [ ] Data validation
- [ ] Basic EDA

## 🗺️ Roadmap

### Milestone 1: "I Have Data" (Week 1-2)
- [ ] M1.T1: Setup ✅ (you're here!)
- [ ] M1.T2: Research & document data sources
- [ ] M1.T3: Build basic scraper for Senate data
- [ ] M1.T4: Build scraper for House data
- [ ] M1.T5: Data cleaning & validation
- [ ] M1.T6: Initial data exploration (Jupyter)

**Deliverable:** Clean dataset with 500+ transactions

### Milestone 2: "Basic Analytics" (Week 3)
- [ ] M2.T1: Calculate basic statistics
- [ ] M2.T2: Build Streamlit dashboard
- [ ] M2.T3: Visualizations (top traders, sectors, timeline)

**Deliverable:** Interactive dashboard

### Milestone 3: "Backtest" (Week 4-5)
- [ ] M3.T1: Get historical stock prices
- [ ] M3.T2: Calculate returns for politician trades
- [ ] M3.T3: Simulate "copy" strategy
- [ ] M3.T4: Compare with S&P 500 benchmark
- [ ] M3.T5: Calculate risk metrics (Sharpe, drawdown)

**Deliverable:** Jupyter notebook with analysis

### Milestone 4: "Insights" (Week 6)
- [ ] M4.T1: Best/worst performers
- [ ] M4.T2: Sector analysis
- [ ] M4.T3: Timing analysis (buy before news?)
- [ ] M4.T4: Statistical significance testing

**Deliverable:** Final report

### Milestone 5: "Automation" (Optional)
- [ ] M5.T1: Scheduled scraping
- [ ] M5.T2: Email alerts
- [ ] M5.T3: Auto-updating dashboard

## 🛠️ Tech Stack
- **Python 3.10** (WSL)
- **Data:** pandas, numpy
- **Scraping:** requests, beautifulsoup4
- **Visualization:** matplotlib, seaborn, plotly
- **Dashboard:** Streamlit
- **Analysis:** Jupyter notebooks
- **Database:** DuckDB (later)

## 📚 Resources
- [Senate Financial Disclosures](https://efdsearch.senate.gov/search/)
- [House Financial Disclosures](https://disclosures-clerk.house.gov/PublicDisclosure/FinancialDisclosure)

## 🔥 Quick Start
```bash
# Activate venv
source venv/bin/activate

# Run Jupyter
jupyter notebook

# Later: Run dashboard
streamlit run src/dashboard.py
```

## 📝 Learning Log
See [docs/LEARNINGS.md](docs/LEARNINGS.md)