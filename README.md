# Box Office Revenue Forecasting

A machine learning and business analytics project exploring how production budgets, genres and release timing predict worldwide box office revenue.

## Project Overview

Analyzed 1,500 movie records from The Movie Database (TMDb), covering films released between 2010 and 2024. Following data cleaning and preprocessing, 1,230 films were retained for predictive modeling.

The objective was to translate data-driven insights into actionable investment recommendations for movie studios.

## Technologies

Python · Pandas · NumPy · Matplotlib · Scikit-learn · Jupyter Notebook

## Methodology

- Data cleaning, missing value treatment and outlier detection.
- Exploratory data analysis and feature engineering.
- Linear Regression and Random Forest Regression.
- Five-fold cross-validation and time-based validation.
- Model evaluation using R², MAE and RMSE.

## Model Performance

| Model | Test R² (Log Revenue) | Mean Absolute Error |
|-------|----------------------|---------------------|
| Baseline | -0.01 | $172M |
| Linear Regression | 0.52 | $102M |
| Random Forest | 0.48 | $103M |

Linear Regression reduced prediction error by approximately **41%** compared with the baseline on the random test set.

## Key Business Findings

- Production budget was the strongest predictor of revenue.
- Films with budgets up to $20M generated a median revenue-to-budget multiple of 4.6x.
- Genre and release timing provided limited additional predictive value.
- Linear Regression outperformed Random Forest on both evaluation sets.
- Seven business recommendations were developed to support investment decisions.

## How to Run

```bash
git clone https://github.com/HadiMosmar/box-office-revenue-forecasting.git
cd box-office-revenue-forecasting
python -m pip install -r requirements.txt
python -m jupyter lab forecasting.ipynb
```

## Project Background

Developed as part of the Business Data Analytics course at the American University of Beirut (AUB), Fall 2026.

**My contribution:** Data cleaning, preprocessing and dataset preparation using Python, Pandas and NumPy.

**Project team:** Hadi Mosmar, Rayya Moghrabi, Reem Abou Hamze and Celine Rashidi.

## Data Source

[The Movie Database (TMDb)](https://www.themoviedb.org/)

This product uses the TMDB API but is not endorsed or certified by TMDB.

## Contact

[LinkedIn](https://www.linkedin.com/in/hadi-mosmar/) | [GitHub](https://github.com/HadiMosmar)
