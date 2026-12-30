# Retail Demand Forecasting: Store-Item Sales

Business question: how much of each item will each store sell next quarter, and how accurately can we forecast it?

## Sales patterns

![Total monthly sales across all stores and items](images/monthly-sales.png)

Monthly sales from the notebook's exploratory analysis (2013–2017).

Built in Python (pandas, matplotlib) in Google Colab. AI assisted with the code and analysis; my independent checks have not yet been documented.

## Data

Kaggle Store Item Demand Forecasting Challenge: five years (2013 to 2017) of daily sales for 50 items across 10 stores, 913,000 rows. Completeness check: 10 stores x 50 items x 1,826 days = 913,000, so no days are missing.

## What the data shows

Sales grow about 3.5% a year (Jan-Sep 2017 vs Jan-Sep 2016). There is strong yearly seasonality, lowest in January and peaking in July. There is also a weekly cycle: Monday is the slowest day (index 0.79) and Sunday the busiest (1.19), about 50% more than Monday.

## Approach

Hold-out test: the models only saw January 2013 to September 2017, forecast October to December 2017 (46,000 store-item-days), and were compared with actual sales.

| Method | How it works | Error % (WAPE) | Bias % |
|---|---|---|---|
| 1. Long-run average | Average daily sales per store-item | 18.6 | -4.7 |
| 2. Same day last year | Sales 364 days earlier (same weekday) | 15.3 | -4.1 |
| 3. Seasonal model | Last year's Oct-Dec level x 3.5% growth x weekday index | 15.9 | -0.2 |

WAPE = total absolute error / total actual sales. Bias = (total forecast - total actual) / total actual; negative means under-forecasting.

## From forecast error to inventory

Safety stock = z x standard deviation of daily forecast error x square root of lead time, per store-item. Assumptions: 95% service level (z = 1.65) and a 7-day lead time.

| Method | Total safety stock (units) |
|---|---|
| 1. Long-run average | 27,087 |
| 2. Same day last year | 22,408 |
| 3. Seasonal model | 23,169 |

## Recommendation

The seasonal model is the most balanced choice. It needs 14.5% less safety stock than the long-run average (3,918 fewer units) and is almost unbiased, so it does not systematically under-order. Same day last year needs slightly less safety stock, but it under-forecasts by about 4% because it ignores growth, which could increase stockout risk.

## Limitations and next steps

Lead time and service level are assumptions, and safety stock uses forecast error from the test period itself. Next steps: test exponential smoothing and a machine-learning model, add holiday effects, and rerun on the larger M5 (Walmart) dataset.

## How to run

Open the notebook in Colab, upload demand-forecasting-kernels-only.zip from Kaggle, then choose Run all.
