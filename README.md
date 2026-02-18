# Customer Segmentation in the United States
## Project Overview

In this project, I worked with U.S. consumer finance data from the Federal Reserve Board to build an unsupervised machine learning model for customer segmentation.

The objective was to identify and group households that fear they may be unable to obtain credit. Using clustering techniques, I uncovered distinct financial profiles among these credit-constrained households.

This project was completed as part of Applied Data Science Lab (ADSL 06) at WorldQuant University.

## Business Problem

Many households avoid applying for credit because they believe they will be denied. Understanding the financial structure of these households can help:

Identify patterns of financial vulnerability

Support risk-based segmentation

Inform financial inclusion strategies

Improve credit access policy decisions

## Dataset

The dataset is based on U.S. consumer finance survey data similar to the Survey of Consumer Finances (SCF) conducted by the Federal Reserve Board.

The data includes:

Household assets

Liabilities and debt

Home value

Credit access indicators

For this analysis:

The data was filtered to include only households that fear credit denial

Relevant numerical financial features were selected for modeling

## Methodology
## Data Preparation

Cleaned and filtered the dataset

Isolated credit-fearful households

Selected key financial variables

Standardized features for clustering

## Exploratory Data Analysis

Analyzed the relationship between debt and home value

Visualized distributions and correlations

Assessed cluster suitability

## Model Development

Implemented K-Means Clustering to segment households.

To determine the optimal number of clusters, I used:

Inertia (Elbow Method)

Silhouette Score

The final model grouped households into distinct financial segments based on structural similarities.

## Key Insights

Credit-fearful households are not homogeneous

Clear financial subgroups exist based on debt levels and asset ownership

Some clusters show high leverage relative to home value

Others display lower debt burdens but possible liquidity constraints

The clustering model revealed patterns that were not immediately visible through basic descriptive statistics.

### Tools & Technologies

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

Jupyter Notebook

## Skills Demonstrated

Unsupervised Machine Learning

K-Means Clustering

Cluster Evaluation (Silhouette Analysis)

Feature Scaling & Preprocessing

Financial Data Analysis

Insight Translation from Model Output
