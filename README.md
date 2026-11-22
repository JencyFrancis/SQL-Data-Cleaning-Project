World Layoffs: Data Cleaning with MySQL

A SQL data cleaning project using a real-world dataset of company layoffs from around the world (starting 2021). The cleaned data is intended for a follow-up exploratory data analysis (EDA) project.

Dataset

The raw data (layoffs.csv, ~2,360 rows) includes:

Column	Description
company	Company that did the layoffs
location	Company location
industry	Industry the company belongs to
total_laid_off	Number of employees laid off
percentage_laid_off	Share of the company laid off
date	Date of the layoff
stage	Funding stage (e.g. Series B, Post-IPO)
country	Country
funds_raised_millions	Funds raised (in millions)
Tools
MySQL
MySQL Workbench (Table Data Import Wizard)
Approach

The raw table is never modified. All work is done on a staging copy (layoffs_staging / layoffs_staging2) so mistakes can be undone.

Remove duplicates: used ROW_NUMBER() OVER (PARTITION BY ...) across all columns in a CTE to find duplicates, then copied results into layoffs_staging2 with an extra row_num column so the duplicates could be deleted (MySQL can't delete from a CTE).
Standardize data:
Trimmed whitespace in company
Merged variants (Crypto, CryptoCurrency, etc.) into a single Crypto industry
Removed trailing periods from country (United States.)
Converted date from text to a DATE type using STR_TO_DATE() and ALTER TABLE
Handle NULL and blank values: converted blanks to NULLs, then populated missing industry values with a self-join on company and location.
Remove unnecessary rows and columns: deleted rows where both total_laid_off and percentage_laid_off were NULL, and dropped the helper row_num column.
SQL Concepts Used

CTEs, window functions, self-joins, UPDATE with JOIN, TRIM, STR_TO_DATE, ALTER TABLE, DELETE.

How to Run
Create a schema called world_layoffs.
Import layoffs.csv into a table named layoffs with the Table Data Import Wizard.
Run the cleaning script step by step.
