\# Supply Chain Performance \& Cost Dashboard (Power BI)



An interactive \*\*3-page Power BI dashboard\*\* analyzing product revenue, logistics costs, shipping carrier performance, and transportation defect rates across \*\*100 SKUs\*\* for a beauty \& cosmetics supply chain (`supply\_chain\_data.csv`).



\---



\## Dashboard Previews



\### 1. Executive Overview

!\[Overview](images/overview.png)



\### 2. Product Insights

!\[Product Insights](images/product\_insights.png)



\### 3. Supplier \& Logistics Insights

!\[Supplier Insights](images/supplier\_insights.png)



\---



\## Key Verified Metrics (from `supply\_chain\_data.csv`)



| Metric | Verified Value |

|---|---|

| \*\*Total SKUs Analyzed\*\* | 100 |

| \*\*Total Revenue Generated\*\* | $577,604.82 (\~$577.6K) |

| \*\*Total Units Sold\*\* | 46,099 |

| \*\*Total Logistics / Operational Costs\*\* | $52,924.58 (\~$52.9K) |

| \*\*Total Shipping Costs\*\* | $554.81 |



\---



\## Key Business Insights



\* \*\*Product Category Revenue:\*\* \*\*Skincare\*\* leads revenue at \*\*$241.6K (41.8%)\*\*, followed by \*\*Haircare\*\* at \*\*$174.5K (30.2%)\*\* and \*\*Cosmetics\*\* at \*\*$161.5K (28.0%)\*\*.

\* \*\*Shipping Carrier Performance:\*\* \*\*Carrier B\*\* generates the largest revenue share at \*\*$250.1K (43.3%)\*\*, followed by \*\*Carrier C\*\* (\*\*$184.9K / 32.0%\*\*) and \*\*Carrier A\*\* (\*\*$142.6K / 24.7%\*\*).

\* \*\*Transportation Mode Cost vs. Quality:\*\*

&#x20; \* \*\*Air\*\* delivers the \*\*lowest average defect rate (1.82%)\*\* at 27.6% of total costs.

&#x20; \* \*\*Road\*\* carries the \*\*highest average defect rate (2.62%)\*\* and the \*\*highest cost share ($16.0K / 30.3%)\*\*.

&#x20; \* \*\*Rail\*\* (2.32% avg defect, 28.7% cost share) and \*\*Sea\*\* (2.32% avg defect, 13.4% cost share) fall in between, with Sea being the most cost-efficient mode.



\---



\## Repository Structure



```text

Supply\_Chain\_Management/

â”œâ”€â”€ images/

â”‚   â”œâ”€â”€ overview.png

â”‚   â”œâ”€â”€ product\_insights.png

â”‚   â””â”€â”€ supplier\_insights.png

â”œâ”€â”€ Supply Chain Report.pbix     # Interactive 3-page Power BI report

â”œâ”€â”€ supply\_chain\_data.csv        # Raw dataset (100 SKUs, 24 columns)

â””â”€â”€ README.md

