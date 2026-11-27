# World Layoffs: SQL Data Cleaning

I cleaned a real dataset of company layoffs from around the world (2021 onward) using MySQL. This is the first project in my MySQL series, and I'll use the cleaned data for an exploratory analysis in the next one.

## The data

The raw file has about 2,360 rows with these columns:

| Column | What it holds |
|--------|---------------|
| `company` | Company that had the layoffs |
| `location` | Where the company is based |
| `industry` | Industry the company is in |
| `total_laid_off` | How many people were laid off |
| `percentage_laid_off` | Share of the company laid off |
| `date` | Date of the layoff |
| `stage` | Funding stage, like Series B or Post-IPO |
| `country` | Country |
| `funds_raised_millions` | Funds raised, in millions |

## What I did

I didn't touch the raw table. I copied it into a staging table first, so if I broke something I could start over.

1. **Duplicates:** There's no unique ID in this data, so I used `ROW_NUMBER()` partitioned over every column to spot repeats. MySQL won't delete from a CTE, so I put the results in a second staging table and deleted from there.
2. **Standardizing:** Trimmed extra spaces in company names, merged the different spellings of "Crypto", removed a stray period from "United States.", and changed `date` from text to a real `DATE` column.
3. **Nulls and blanks:** Turned blanks into NULLs, then filled in missing industries (like Airbnb) using other rows for the same company.
4. **Cleanup:** Deleted rows with no layoff numbers at all, since they weren't useful for analysis, and dropped the helper `row_num` column.

## Files

- `SQL Data Cleaning Project File.sql`: the full cleaning script
- `layoffs (1).csv`: the raw data
- `layoffs_insert.sql`: loads the raw data into MySQL

## Running it yourself

1. Create a schema called `world_layoffs`.
2. Import the CSV into a table called `layoffs` (or run `layoffs_insert.sql`).
3. Run the cleaning script a step at a time.

If your updates or deletes get blocked, turn off Safe Updates in Workbench (Edit > Preferences > SQL Editor) and restart it.

## Built with

MySQL and MySQL Workbench
