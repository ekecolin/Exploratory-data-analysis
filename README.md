# Exploratory Data Analysis

Three exploratory data analysis (EDA) notebooks, each taking a raw dataset from messy to analysis-ready and pulling out insights.

| Notebook | Dataset | Highlights |
|---|---|---|
| [`1_EDA_insurancedata.ipynb`](1_EDA_insurancedata.ipynb) | Medical insurance charges | Encodes categorical data and uses correlation analysis to show smoking is the strongest driver of higher charges |
| [`1_EDA_movieprofit.ipynb`](1_EDA_movieprofit.ipynb) | Movie budgets and profits | Full cleaning pipeline, then single-variable and multi-variable analysis of what drives profit |
| [`1_EDA_weather.ipynb`](1_EDA_weather.ipynb) | Daily weather readings | Removes duplicates, fills missing values, fixes inconsistent data and builds a date column for time-series analysis |

## The process used in each notebook

1. **Understand the data:** shape, types, summary statistics
2. **Clean it:** remove duplicate rows and columns, rename columns, handle missing values, detect outliers
3. **Univariate analysis:** the distribution of each feature
4. **Bivariate and multivariate analysis:** how features relate, using correlations and visualisations

Datasets are in [`datasets/`](datasets).

## Tools

Python · pandas · NumPy · Matplotlib · seaborn · scikit-learn · Google Colab


## Author

Built by **Colin Ekedigwe**: [LinkedIn](https://linkedin.com/in/colin-ekedigwe) · [GitHub](https://github.com/ekecolin)
