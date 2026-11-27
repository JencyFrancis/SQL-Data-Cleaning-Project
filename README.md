# World Layoffs: Data Cleaning with MySQL

A SQL data cleaning project on a real-world dataset of company layoffs (2021 onward). The cleaned data feeds a follow-up exploratory data analysis (EDA) project.

## Dataset

| Column | Description |
|--------|-------------|
| `company` | Company that did the layoffs |
| `location` | Company location |
| `industry` | Industry of the company |
| `total_laid_off` | Number of employees laid off |
| `percentage_laid_off` | Share of the company laid off |
| `date` | Date of the layoff |
| `stage` | Funding stage (e.g. Series B, Post-IPO) |
| `country` | Country |
| `funds_raised_millions` | Funds raised (in millions) |

## Cleaning Steps

The raw table is never modified. All work is done on staging copies (`layoffs_staging`, `layoffs_staging2`).

1. **Remove duplicates** using `ROW_NUMBER() OVER (PARTITION BY ...)` in a CTE
2. **Standardize data**: trim whitespace, merge `Crypto` variants, remove trailing periods from `country`, convert `date` to `DATE`
3. **Handle NULL and blank values**: convert blanks to NULLs, populate missing `industry` with a self-join
4. **Remove unneeded rows and columns**: delete rows with no layoff data, drop `row_num`

## Files

| File | Purpose |
|------|---------|
| `SQL Data Cleaning Project File.sql` | Full cleaning script |
| `layoffs (1).csv` | Raw dataset |
| `layoffs_insert.sql` | Loads the raw data |

## How to Run

1. Create a schema called `world_layoffs`.
2. Import the CSV into a table named `layoffs`, or run `layoffs_insert.sql`.
3. Run `SQL Data Cleaning Project File.sql` step by step.

> If updates or deletes fail, turn off **Safe Updates** in Workbench (Edit > Preferences > SQL Editor) and restart.

## Tools

MySQL, MySQL Workbench
