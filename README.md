**World Layoffs: SQL Data Cleaning Project**

This is a data cleaning project in MySQL using a dataset of company layoffs from around the world, starting in 2021. I will use the cleaned table for exploratory data analysis in my next project.

**Dataset**

The dataset has about 2,360 rows. The columns are company, location, industry, total_laid_off, percentage_laid_off, date, stage, country and funds_raised_millions.

**Steps**

I worked on a copy of the table (`layoffs_staging`) so the raw data stayed as it was.

I started by removing duplicates. The table has no ID column, so I used `ROW_NUMBER()` over all of the columns to find them. MySQL does not allow deleting from a CTE, so I made a second table (`layoffs_staging2`) with a `row_num` column and deleted from that instead.

Next I standardized the data. I trimmed extra spaces in company names and fixed the industry names, so Crypto, CryptoCurrency and similar variants all became Crypto. I removed the extra period in "United States." and changed the date column from text to DATE.

After that I dealt with nulls and blanks. I changed blanks to NULL, then filled in missing industries using other rows for the same company, which worked for Airbnb, Carvana and Juul.

Finally, I removed the rows and columns I did not need. I deleted rows where both total_laid_off and percentage_laid_off were null, and dropped the `row_num` column.

I could not fill in the missing layoff numbers or funds raised, because the data needed to work them out is not in the table.

**Files**

The file `SQL Data Cleaning Project File.sql` is the cleaning script, `layoffs (1).csv` is the raw data and `layoffs_insert.sql` loads the raw data.

**How to run**

First create a schema called `world_layoffs`. Then import the CSV into a table called `layoffs`, or run `layoffs_insert.sql`. Once the data is loaded, run the cleaning script.

If your updates or deletes do not work, turn off Safe Updates in MySQL Workbench under Edit, then Preferences, then SQL Editor, and restart it.
