# Predicting Bad Reviews at Olist (Brazilian E-Commerce)

B141 Data Mining
Name: Muhammad Ahsan Tahir
Roll no : GH1050837

In this project i used data mining on around 100,000 orders from Olist, a brazilian online shop, to find out which orders get a bad review (1 or 2 stars) and why.

## why i chose this topic

i chose this topic because the dataset is real and messy, it has missing dates, missing categories, orders with many items and many payments, and some orders have more than one review. it is split into 9 different csv files, so i had to merge them into one table. bad reviews are a real problem for online shops, so if the company knows which orders are at risk it can fix the problem before the customer gets unhappy.

## Dataset

-- Olist Brazilian E-Commerce (Kaggle): https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

-- the data is not in this repo, download it from kaggle and put the csv files in a `data` folder

## Notebooks
1. 1_loading_data - loads 8 csv files and merges them into one table, one row per order
2. 2_cleaning_data - keeps delivered orders, fixes missing values and adds new columns like delivery days and days late
3. 3_exploring_data - charts and a chi-square test to see what goes together with bad reviews
4. 4_predicting_reviews - compares 4 models: logistic regression, decision tree, knn and random forest
5. 5_grouping_orders - k-means clustering to find groups of orders


## Cleaning
started with 98,673 merged orders and ended with 95,823 after keeping only delivered orders and removing orders with no delivery date or payment info.


## What i found
- only 8% of orders are late, but 54% of late orders get a bad review, compared to 9% of orders that came on time
- more than 5 days late means around 78% bad reviews
- orders with more items or more than one seller get more bad reviews
- the best model was random forest (F1 0.448, ROC AUC 0.755)
- k-means found 4 groups, the "slow and late" group is only 9% of orders but has 47% bad reviews


## Charts
![Review scores](charts/review_scores.png)
![Late vs bad reviews](charts/late_vs_bad_reviews.png)
![Days late](charts/days_late_bad_rate.png)
![Feature importance](charts/feature_importance.png)
![Groups](charts/cluster_bad_rate.png)


## How to run
1- download the data from kaggle into the data folder
2- make a python environment and install the libraries: `pip install -r requirements.txt`
3- open the notebooks in vs code or jupyter
4- run the notebooks in order from 1 to 5
