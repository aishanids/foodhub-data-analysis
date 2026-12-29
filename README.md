# FoodHub order analysis

FoodHub received more orders on weekends, yet weekday deliveries took **5.87 minutes longer** on average. The [Python notebook](FoodHub.ipynb) explores order volume, cuisine preferences, restaurant ratings, revenue, and delivery times.

| Day group | Mean delivery time |
| --- | ---: |
| Weekdays | 28.34 minutes |
| Weekends | 22.47 minutes |

The averages describe the orders in this dataset. Investigating weekday delays would require more information about factors such as distance, traffic, and driver availability.

## How do cost and timing relate?

![FoodHub correlation heatmap comparing order cost, preparation time, and delivery time. All three pairwise correlations are close to zero.](images/foodhub-heatmap.png)

Preparation time and delivery time had a correlation of **0.011**. In this dataset, a longer wait in the kitchen gave little indication of how long delivery would take. Order cost also had weak correlations with preparation time (0.042) and delivery time (−0.030).

## How does order cost vary by cuisine?

Each panel shows order cost on the horizontal axis and the number of orders on the vertical axis. The panels share the same scale, so you can see how much more data is available for American and Japanese food than for Spanish or Vietnamese food.

[![Fourteen order-cost histograms arranged in three columns. American and Japanese orders have the tallest peaks, while Spanish and Vietnamese orders are sparse.](images/order-cost-by-cuisine.png)](images/order-cost-by-cuisine.png)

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
