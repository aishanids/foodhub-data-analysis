# FoodHub order analysis

FoodHub received more orders on weekends, yet weekday deliveries took **5.87 minutes longer** on average. The [Python notebook](FoodHub.ipynb) explores order volume, cuisine preferences, restaurant ratings, revenue, and delivery times.

| Day group | Mean delivery time |
| --- | ---: |
| Weekdays | 28.34 minutes |
| Weekends | 22.47 minutes |

The averages describe the orders in this dataset. Investigating weekday delays would require more information about factors such as distance, traffic, and driver availability.

## Run the analysis

The saved charts and results are available in the notebook. To reproduce them, obtain the original course dataset and place `foodhub_order.csv` in the repository root. The data file is excluded from version control.

From the repository root, run these commands with Python 3.11 on macOS or Linux.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab FoodHub.ipynb
```

Select the virtual environment's Python kernel and run the cells in order.

## Project history

This Python Foundations course project was originally completed in Google Colab. The [original notebook](https://github.com/aishanids/foodhub-data-analysis/blob/88a2643021900506cb1af42438be5f561af6c92d/FoodHub.ipynb) preserves the submitted work. The current version uses a local CSV and corrects the weekday comparison to match the saved output in question 16.
