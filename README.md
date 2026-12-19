# Applied Statistics Assignment - Iris Dataset
by Hugo van Zyl

This repository contains my Jupyter notebook `problems.ipynb` for the Applied Statistics assignment.
I use the Iris dataset (150 flowers, 3 species: setosa, versicolor and virginica) to explore petal length and petal width.

## What is in the notebook?

- Problem 1 - Exploring Petal Length: histograms with a normal distribution curve, for all flowers and for each species, with the mean and standard deviation.
- Problem 2 - Correlation Between Petal Length and Petal Width: Pearson correlation and scatter plots with a regression line, for all flowers and for each species.
- Problem 3 - Comparing Species Using t-Tests: independent samples t-tests for each pair of species, with a summary table.
- Problem 4 - Comparing the Species Using ANOVA: one-way ANOVA for petal length and petal width, and why ANOVA is better than many t-tests.

Each problem has a Resources section and a "My Answer" section where I explain the results and what resources helped me to get there.

## Data

The data is loaded straight from this link, so no data file needs to be downloaded:
https://raw.githubusercontent.com/mwaskom/seaborn-data/master/iris.csv

## How to run

1. Install Python 3.
2. Install the libraries used in the notebook:
   ```
   pip install -r requirements.txt
   ```
3. Open the notebook:
   ```
   jupyter notebook problems.ipynb
   ```
4. Run all cells from top to bottom (Kernel > Restart & Run All). 
Follow-on problems reuse variables made in earlier problems, so the cells must be run in order please.

## Libraries used

- pandas - to load and work with the data in a dataframe
- numpy - to work with arrays and create x values for lines
- matplotlib - to create the histograms and scatter plots
- scipy - for the normal distribution, Pearson correlation, t-tests and ANOVA
