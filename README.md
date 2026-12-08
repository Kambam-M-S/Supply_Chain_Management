# Supply Chain Performance & Cost Dashboard (Power BI)

An end-to-end **interactive 3-page Power BI dashboard** built to analyze revenue drivers, inventory levels, shipping carrier performance, and supplier/transport defect rates across **100 SKUs** (`supply_chain_data.csv`). It transforms raw beauty & cosmetics supply chain records via Power Query and DAX measures into executive-ready analytical views.

---

## Dashboard Previews

![Executive Overview](images/overview.png)

![Product Insights](images/product_insights.png)

![Supplier Insights](images/supplier_insights.png)

---

## Dashboard Pages Implemented

| Page | Purpose | Key Visuals & Verified Findings |
|---|---|---|
| **1. Executive Overview** | High-level KPIs, revenue split & category quality check | KPI cards (**$578K** revenue, **46,099** units sold, **~$58K** combined costs, **86.1%** avg profit margin, **4,777** stock level); Skincare leads revenue (**$241.6K / 41.8%**); Carrier B leads shipping revenue (**$250.1K / 43.3%**); Avg Defect Rate by product type (**Haircare 2.48%**, **Skincare 2.33%**, **Cosmetics 1.92%**) |
| **2. Product Insights** | SKU-level inventory, order volume, lead-time & margin tracking | Order quantity, stock levels, and manufacturing vs. shipping lead times by SKU; Avg Profit Margin % by product type (Clustered Bar Chart); Price vs. Units Sold scatter analysis across all 100 SKUs |
| **3. Supplier & Logistics Insights** | Transport mode cost vs. defect trade-offs & supplier benchmarking | **Air** delivers the lowest average defect rate (**1.82%** at 27.6% logistics cost); **Road** has the highest average defect rate (**2.62%**) and highest cost share (**30.3%**); **Sea** is the most cost-efficient (**13.4%** cost share, 2.32% avg defect); Supplier cost breakdown (logistics + manufacturing + shipping) & profit vs. average defect scatter plot |

---

## Repository Structure

    Supply_Chain_Management/
    |-- images/
    |   |-- overview.png                  # Page 1: Executive Overview screenshot
    |   |-- product_insights.png          # Page 2: Product Insights screenshot
    |   `-- supplier_insights.png         # Page 3: Supplier & Logistics Insights screenshot
    |-- Supply Chain Report.pbix          # Interactive 3-page Power BI Desktop report
    |-- supply_chain_data.csv             # Raw dataset (100 SKUs, 24 columns)
    `-- README.md                         # Project documentation & verified findings

---

## Tech Stack

* **BI & Visualization:** Microsoft Power BI Desktop (Power Query, DAX Measures, Interactive Navigation, Cross-Page Slicers for SKU, Supplier & Location)
* **Data Source:** CSV (`supply_chain_data.csv` - 100 SKUs, 24 attributes)
* **Data Quality & Visual Standards:** Bar charts used for all averages (avoiding part-to-whole Donut distortion), properly scaled percentage DAX measures, and average aggregation on supplier defect comparisons

---

## How to Run (Execution Order)

1. **Clone the repository**

       git clone [https://github.com/Kambam-M-S/Supply_Chain_Management.git](https://github.com/Kambam-M-S/Supply_Chain_Management.git)
       cd Supply_Chain_Management

2. **Open the Power BI report**
   Launch `Supply Chain Report.pbix` in **Microsoft Power BI Desktop**.

3. **Connect local data source (if prompted)**
   Go to **Transform Data -> Data source settings -> Change Source**, point to your local `supply_chain_data.csv`, and click **Apply Changes / Refresh**.

4. **Explore interactively**
   Use the left-side page buttons (**Overview**, **Products**, **Suppliers**) and slicers (**SKU**, **Supplier name**, **Location**) to filter metrics dynamically.
