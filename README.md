# Supply Chain Delivery Analysis (KNIME)

🇹🇷 [Türkçe versiyon](README.tr.md)

## Goal

Many orders in a supply chain arrive late. In this project, I want to answer two questions:

- How many orders are delivered late?
- Why are they late? Is it the region, the product category or the shipping mode?

I also build a monthly report in Excel. The workflow is reusable: when new data comes, I run it again and the report updates.

**Tool:** KNIME Analytics Platform 5.12 (LTS)

![Workflow](images/workflow.png)

## Dataset

- **Name:** DataCo Smart Supply Chain for Big Data Analysis
- **Source:** [Kaggle](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) (original: [Mendeley Data](https://data.mendeley.com/datasets/8gx2fvg2k6))
- **Authors:** Fabian Constante, Fernando Silva, António Pereira (2019)
- **License:** CC0 on Kaggle. The original dataset on Mendeley Data is CC BY 4.0, so I give credit to the authors.
- **Size:** 180,519 rows, 53 columns. Each row is one order item (one order can have many items).

The CSV file is not in this repository. Download it and put it in the `data/` folder.

## Workflow Steps

1. **Load data:** Read the CSV with the correct encoding (ISO-8859-1). Check the data with Statistics.
2. **Clean data:**
   - Keep 21 useful columns. Remove empty columns and personal data (name, email, password).
   - Remove 7,754 cancelled and suspected fraud orders. These orders were never delivered, but they had `Late_delivery_risk = 0`. This made the late rate look lower than it really is.
   - Convert date text (`1/31/2018 22:56`) to real dates with the format `M/d/yyyy H:mm`.
3. **New columns:**
   - `delay_days` = real shipping days − scheduled shipping days
   - `is_late` = "Yes" if `delay_days` > 0
   - `order_month` = order month, like `2017-03`
4. **Analysis:** Average delay and late rate by shipping mode, region and category (GroupBy). Region × shipping mode table (Pivot).
5. **Monthly report:** Orders, revenue and late rate for each month (37 months, 2015-01 to 2018-01).
6. **Charts and Excel:** Line chart, bar charts and an Excel file with 6 sheets.

## Key Findings

**1. 57.3% of orders are delivered late.**
Before cleaning, the rate was 54.8%. Cancelled orders looked like "on time", so they made the rate lower. After removing them, we see the real rate.

**2. Shipping mode is the main reason for late delivery. Region is not.**

![Late rate by shipping mode](images/late_rate_by_shipping_mode.png)

| Shipping Mode | Late Rate |
|---|---|
| First Class | 100% |
| Second Class | 79.8% |
| Same Day | 47.9% |
| Standard Class | 39.8% |

The late rate is almost the same in all regions (52%–60%):

![Late rate by region](images/late_rate_by_region.png)

**3. First Class promises 1 day, but it always takes 2 days.**
So 100% of First Class orders look late. But 2 days is actually a good time: Standard Class takes 4 days on average. The problem is not the shipping. The problem is the promise. If the promise was 2 days, the late rate would be zero.

Also, Second Class and Standard Class have the same real delivery time (2–6 days). Only the promise is different (2 days vs. 4 days). This is why Standard Class looks better.

**4. The late rate is stable over time (about 57% every month).**

![Monthly late rate](images/late_rate_trend.png)

## Data Quality Note

From October 2017, each order has only 1 item. Before that, each order had about 3 items. Because of this, revenue drops by about 70% in the last 4 months, but the number of orders goes up. This is a data problem, not a real business problem. I did not delete these months. I added a note to the Excel report. The late rate is not affected.

## Limitations

- The data looks simulated. For example, real delivery days are spread perfectly evenly between 2 and 6 days.
- There is no warehouse or distance data. So I cannot explain *why* First Class always takes 2 days. This is only a hypothesis.
- There is no inventory (stock) data in this dataset.

## How to Run

1. Install [KNIME Analytics Platform](https://www.knime.com/downloads) (5.12 or newer).
2. Download this repository, or download only `supply_chain_delivery_analysis.knwf` and import it into KNIME (File → Import KNIME Workflow).
3. Download the CSV from Kaggle and put it in the `data/` folder.
4. Open the workflow and click **Execute all** (Shift+F10).
5. The Excel report is saved to `output/supply_chain_report.xlsx`.

## Project Structure

```
supply-chain-delivery-analysis/
├── data/                               # put the CSV here (not in the repo)
├── images/                             # charts and workflow screenshot
├── output/supply_chain_report.xlsx     # Excel report (6 sheets)
├── supply_chain_delivery_analysis/     # KNIME workflow
└── supply_chain_delivery_analysis.knwf # workflow export file
```
