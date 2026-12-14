# Netflix Titles: Cleaning and Exploring a Messy Dataset

A practice project in Python data analysis. It covers data preparation, descriptive statistics and visualization on a real, messy dataset of Netflix movies and TV shows.

## Goal

Find out what the Netflix catalogue looks like and how messy the data is, then show how to prepare it and describe it with simple statistics and charts.

## Dataset

* Source: TidyTuesday, 2021-04-20 (Netflix titles), originally from a public Kaggle dataset.
* Size: 7,787 rows and 12 columns (title, type, director, cast, country, date added, release year, rating, duration, genres, description).
* Check the original source for its license before reusing the file. Credit the source if you share results.

## Why this data is messy

* Many missing values: director is missing in 2,389 rows (30.7%), cast in 718, country in 507, date added in 10 and rating in 7.
* Dates are stored as text, not as real dates.
* The duration column mixes minutes ("93 min") and seasons ("4 Seasons").
* Some cells hold several values at once, such as country and genres.
* One hidden duplicate title appears only after extra spaces are stripped.
* Only one column, release year, is truly numeric.

## What I did

1. Loaded the data with pandas and lowercased the column names.
2. Audited it with shape, info, describe and missing value counts.
3. Handled missing values with `dropna` and `fillna`, and compared what each choice costs.
4. Built 0/1 flag columns with `np.where` (has director, has cast, has country, is movie) so categories could be analysed numerically.
5. Calculated mean, median, mode, variance, standard deviation and range.
6. Grouped and sorted the data with `groupby` to compare movies and TV shows.
7. Checked relationships with a correlation matrix, `unstack` and sorting.
8. Visualized the results with matplotlib and seaborn: line, bar, histogram, pie, scatter, box plot, subplots and a heatmap.

## Key findings

* Release year has a mean of about 2013.9, a median of 2017 and a mode of 2018. The mean sits below the median because old titles pull it down, so the distribution is skewed to the left.
* The standard deviation of release year is about 8.8 and the range is 96 years.
* The box plot shows the middle half of titles released between about 2013 and 2018. Titles before about 2006 are flagged as outliers, but they are real data, not errors.
* Missing directors are far more common for TV shows than for movies. As a result, the strongest correlation in the flag columns is between has director and is movie (about 0.90).
* Dropping every row with a missing value would remove about 2,600 rows, so filling gaps with "Unknown" is better for text columns here.

## Tools

Python, NumPy, pandas, matplotlib, seaborn.

## How to run

1. Open `netflix.ipynb` in Jupyter or Google Colab.
2. Put `netflix_titles.csv` in the same folder, or leave it out and the notebook will download it from the TidyTuesday link.
3. Run all cells from the top.

## Notes

Built as a learning exercise to practise data preparation and analysis, with AI assistance for planning and explanations.
