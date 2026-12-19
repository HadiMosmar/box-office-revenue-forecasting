# Box office revenue forecasting

How much can a studio learn about worldwide box office revenue from a film’s budget, genre and release date?

A four-person team at the American University of Beirut analyzed TMDb data for films released from 2010 to 2024. We cleaned 1,500 film records and retained 1,230 for modeling. Budget was the strongest predictor. Genre and release month added little once we accounted for budget.

## How well did the forecasts work?

Mean absolute error in millions of US dollars, rounded. Lower is better.

| Evaluation | Constant baseline | Linear regression | Random forest |
|---|---:|---:|---:|
| Random 20% test set | $172M | $102M | $103M |
| Train through 2021, test on 2022–2024 | $189M | $127M | $141M |

Linear regression reduced error by about 41% on the random test set and 33% on newer releases. We trained on log revenue and converted predictions back to dollars for the error calculation. The baseline uses the training set’s mean log revenue. The notebook reports R² on the log scale.

## What a studio could do

Use these estimates to screen projects, then review individual costs and market conditions. Films with budgets up to $20M had median gross revenue of 4.6 times budget, compared with 2.5–2.9 times in higher budget groups. Revenue multiples exclude marketing and distribution costs. The sample favors well-known films, and excluding missing financial records may bias the results.

## Run locally

Use Python 3.11 or 3.12. Keep both CSV files next to the notebook. From this folder, run the following commands in a virtual environment.

```sh
python -m pip install -r requirements.txt
python -m jupyter lab forecasting.ipynb
```

Run all cells in order. The notebook uses a deliberately corrupted course dataset and saved franchise indicators. It creates cleaned_data.csv and engineered_data.csv locally. No API key is needed. Random forest results may vary slightly by library version.

## Credits

AUB DCSN/INFO 250N, Fall 2026. Team members were Rayya Moghrabi, Reem Abou Hamze, Celine Rashidi and Hadi Mosmar. Hadi’s individual contribution included data cleaning in Python. Modeling and recommendations are team results.

This private study copy was adapted with AI assistance from the group submission. It omits live API collection, the course AI log and saved outputs. Keep the original submission for the full record. Confirm team, course and data redistribution permissions before publishing.

This product uses the TMDB API but is not endorsed or certified by TMDB.
