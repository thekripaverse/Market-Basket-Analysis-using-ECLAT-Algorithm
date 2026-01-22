# Market Basket Optimization with ECLAT

## Project Overview

This project implements the Equivalence Class Transformation (ECLAT) algorithm for market basket analysis. Unlike the Apriori algorithm which uses a horizontal data format, ECLAT employs a vertical data format to efficiently discover frequent itemsets in large transaction datasets. The goal is to identify products that are frequently purchased together to optimize retail strategies.

## Technical Implementation

The analysis is performed using the `pyECLAT` library on a standard retail dataset:

* **Data Preparation**: Loading transactional data into a pandas DataFrame and initializing the ECLAT instance.
* **Frequent Itemset Mining**: Utilizing depth-first search to find itemsets that meet the minimum support threshold.
* **Parameter Configuration**:
* `min_support`: Set to 0.02 to capture items appearing in at least 2% of transactions.
* `min_combination`: Starting from individual items.
* `max_combination`: Limiting the search to combinations of up to 3 items.


* **Output Generation**: Extracting binary indexes and support values for all identified frequent patterns.

## Requirements

The following Python packages are required:

* numpy
* pandas
* matplotlib
* pyECLAT

## Methodology

The ECLAT algorithm focuses on the "Support" metric, identifying the frequency of itemsets. By mapping items to the set of transaction IDs in which they appear, the model quickly calculates the intersection of sets to find common occurrences without multiple passes over the entire database.

