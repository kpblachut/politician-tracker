# Detailed Roadmap

## Milestone 1: Data Collection

### Task 1.1: Project Setup ✅
**Time:** 30 min  
**Status:** DONE

### Task 1.2: Research Data Sources 🔄
**Time:** 1-2 hours  
**Goal:** Understand where data comes from and what's available

**Subtasks:**
1. Explore Senate disclosure website
2. Explore House disclosure website  
3. Document data format
4. Check if APIs exist
5. Note any limitations (date ranges, rate limits)

**Questions to Answer:**
- What fields are available? (date, amount, ticker, politician name, etc.)
- How far back does data go?
- Is data machine-readable or do we need to scrape HTML?
- Are there any existing tools/datasets?

**Output:** Notes in LEARNINGS.md

### Task 1.3: Build Senate Scraper
**Time:** 2-3 hours

**Subtasks:**
1. Manual exploration (browser dev tools)
2. Write function to fetch one politician's data
3. Parse HTML/JSON to extract trades
4. Save to CSV
5. Add error handling
6. Test with 5 politicians

**Output:** `src/scrapers/senate_scraper.py`

### Task 1.4: Build House Scraper
**Time:** 2-3 hours  
Similar to 1.3 but for House data

### Task 1.5: Data Cleaning
**Time:** 1-2 hours

**Subtasks:**
1. Standardize date formats
2. Parse amount ranges ("$15,001-$50,000" → use midpoint)
3. Clean ticker symbols
4. Handle missing data
5. Deduplicate

**Output:** `src/analysis/data_cleaning.py`

### Task 1.6: Initial EDA (Jupyter)
**Time:** 1-2 hours

**Questions:**
- How many transactions?
- Date range?
- Most active traders?
- Most common stocks?
- Distribution of trade sizes?

**Output:** `notebooks/01_initial_eda.ipynb`

---

## Milestone 2: Basic Analytics
[Will fill in later]

---

## Milestone 3: Backtesting
[Will fill in later]