# Zomato Bangalore Restaurants: area and online-ordering analysis (pandas)

Exploratory analysis of the Zomato Bangalore Restaurants dataset with pandas.
Notebook: [Kaggle](https://www.kaggle.com/code/sreevatsavsaravanan/zomato-bangalore-restaurants-area-analysis) ·
Data: [Kaggle dataset](https://www.kaggle.com/datasets/himanshupoddar/zomato-bangalore-restaurants) (not included here)

## Cleaning
- Each raw row is a restaurant × listing category × listing area, so 51,717 rows were deduplicated on name + address to 12,499 restaurants.
- Ratings ("4.1/5", "NEW", "-") converted to numbers; about 25% of restaurants are unrated and left as missing, not filled.
- Cost for two converted to numbers (commas removed).

## Q1. Where's the competition?
Crowded areas = top quarter by restaurant count (151+ restaurants, 23 areas). Only Indiranagar, Kalyan Nagar and Koramangala 5th Block are both crowded and above the median area cost, and they rate highest (3.8–4.0). The biggest areas (Whitefield, Electronic City, BTM, HSR) are mid-priced and rate 3.5–3.7.

## Q2. Does online ordering go with better ratings?
Online-order restaurants rate slightly higher (median 3.7 vs 3.6). The gap holds within price bands (set at the cost quartiles) and within 21 of the 23 crowded areas (equal in 2, lower in none), at about 0.1. Price goes with rating more strongly. This is a consistent link, not proof of cause.
