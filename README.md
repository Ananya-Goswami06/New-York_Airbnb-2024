# Airbnb New York City Data Analysis

## Project Overview

This project analyzes Airbnb listings in New York City using Python and Pandas. The objective was to clean the dataset, remove unnecessary information, filter listings according to business requirements, and identify potential premium properties that Airbnb could promote.

## Tools Used

* Python
* Pandas
* Jupyter Notebook

## Dataset

The dataset contains Airbnb listings from New York City, including information about hosts, neighborhoods, prices, reviews, ratings, availability, and property details.

## Data Cleaning Process

### Task 1: Import and Explore Data

* Imported the dataset using `pd.read_csv()`
* Examined the first records using `head()`
* Inspected dataset structure using `info()`

### Task 2: Remove Unnecessary Data

* Dropped the following columns:

  * `latitude`
  * `longitude`
  * `reviews_per_month`
* Removed rows containing missing values using `dropna()`

### Task 3: Filter Data

* Removed duplicate records using `drop_duplicates()`
* Applied business rules to retain relevant listings
* Saved the cleaned dataset using `to_csv()`

### Task 4: Rank Listings

* Sorted listings by price in descending order
* Identified premium listings with the highest prices

### Task 5: Borough Analysis

* Sorted listings by borough (`neighbourhood_group`) and price
* Counted listings within each borough
* Saved the final ranked dataset

## Key Findings

### 1. Highest Airbnb Listing Prices by Borough

A bar chart was used to compare the highest Airbnb listing prices across New York City boroughs. This visualization helped identify which boroughs contain the most expensive listings and highlighted the presence of premium properties beyond Manhattan. The analysis showed that high-value listings exist across multiple boroughs, making them potential targets for Airbnb promotional campaigns.

### 2. Number of Airbnb Listings by Borough

A bar chart was created to compare the total number of Airbnb listings in each borough. The analysis revealed that Brooklyn had the highest number of listings (6,662), followed closely by Manhattan (6,533). Queens contained 3,291 listings, while the Bronx and Staten Island had significantly fewer listings. This demonstrates that Airbnb activity is concentrated primarily in Brooklyn and Manhattan.

### 3. Distribution of Airbnb Listings by Borough

A pie chart was used to visualize the proportion of listings contributed by each borough. The chart clearly showed that Brooklyn and Manhattan account for the majority of Airbnb listings in New York City, while Queens represents a moderate share and the Bronx and Staten Island contribute relatively small portions of the market.

### 4. Top Premium Airbnb Listings

A bar chart was used to rank the top premium Airbnb listings based on price. This visualization made it easier to identify properties that command the highest nightly rates. Listings with high prices, strong ratings, and substantial review counts were identified as ideal candidates for Airbnb promotional efforts, as they combine premium pricing with proven guest satisfaction.
ibution and help identify premium properties that could be targeted for promotional efforts.
