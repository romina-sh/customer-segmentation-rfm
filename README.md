# Online retail customer segmentation

Which customers account for the most sales, and which groups have gone quiet? This project explores purchase history using RFM, K-Means and Power BI.

[Analysis notebook](project.ipynb) · [Power BI dashboard](Power%20BI.pbix) · [Customer data](rfm_segments_Final.csv)

## Findings

From 1 December 2010 through 9 December 2011, 4,338 identified customers generated £8.91 million in positive sales. Just 13 customers in the Champions group accounted for 18.6% of that total.

| Segment | Customers | Mean days since purchase | Mean invoices | Sales share |
| --- | ---: | ---: | ---: | ---: |
| New Customers | 3,054 | 43.7 | 3.7 | 46.6% |
| At Risk | 204 | 15.5 | 22.3 | 29.1% |
| Champions | 13 | 7.4 | 82.5 | 18.6% |
| Lost Customers | 1,067 | 248.1 | 1.6 | 5.8% |

Treat dashboard labels as hypotheses. The At Risk group purchased more recently on average than New Customers. Check individual purchase intervals before targeting a win-back campaign.

## Reproduce the analysis

Use Python 3.11 in the repository root. On Windows, run these commands in PowerShell.

    python -m venv .venv
    .\.venv\Scripts\python.exe -m pip install -r requirements.txt
    .\.venv\Scripts\python.exe -m jupyter lab project.ipynb

Run the cells in order. The final cell overwrites the customer CSV. Check numeric cluster IDs against the profiles before exporting because IDs can change across library versions.

Open the PBIX file in Power BI Desktop. To refresh, use **Transform data → Data source settings → Change Source** and select the local rfm_segments_Final.csv file.

## Method and limitations

- Of 541,910 rows in [online_retail_II.csv](online_retail_II.csv), 397,885 have a customer ID, positive quantity and positive unit price. Sales exclude returns.
- Recency counts full days since the last purchase relative to one day after the last timestamp. Frequency counts distinct invoices. Monetary sums quantity times unit price.
- The exploratory cluster sweep uses log-transformed features. The four-cluster model uses standardized raw RFM. PCA provides a two-dimensional view. The exploratory scores cannot establish the optimal cluster count for the final model.
- The dashboard field CLV equals Monetary × Frequency. It gives repeat purchases extra weight and serves as a ranking score. It does not predict future profit.

## Author

Romina Shokouhyniaky

## Copyright

Copyright © 2026 Romina Shokouhyniaky. All rights reserved.

[Scope and third-party materials](COPYRIGHT.md)
