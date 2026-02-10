## Project Objective
This project focuses on building an end-to-end **RFM (Recency, Frequency, Monetary) customer segmentation** analysis using **Power BI**.  
The main objective is to connect Power BI to multiple Excel data sources, perform data cleaning and transformation using **Power Query**, and build a structured **data model (schema map)** to connect customer, sales, and segmentation data.
The project applies **DAX calculations** to compute RFM metrics and customer scores, and uses interactive charts and visuals to analyze customer behavior and segmentation patterns effectively.

![Power BI Dashboard](RFM_Power_BI_Dashboard.png)

---

## Data set used
- **KPIM Mart Data.xlsx**  
  Contains detailed transactional data, including customer information, sales, revenue, discounts, shop details, and product attributes.

- **Segment.xlsx**  
  Contains customer segmentation data based on RFM scoring.

![RFM Segmentation Data](RFM_Data.png)

---

## Goals
- Calculate **Recency, Frequency, and Monetary (RFM) scores** for each customer using DAX  
- Group customers into **RFM segments** based on scoring logic  
- Build an **interactive Power BI dashboard** to visualize customer segmentation insights  
- Create **filters (Slicers)** to support dynamic and in-depth analysis  

---

## Project Description
1. Create a `dax` function to calculate the customer's most recent purchase date.

![Dax Date](Date_last_purchase_dax.png)

2. Based on the `dax` function, write a `total_recency` function to calculate the number of days since the customer's last purchase.

![Recency](Total_recency.png)

3. Calculate the number of purchases made by the customer.

![frequency](Total_frequency.png)

4. Use the `dax Sum` function to calculate the total amount spent by the customer.

![Monetary](Monetary.png)

5. Use the `PERCENTILE.EXC` function to calculate the quartile values ​​of the RFM metrics.

![Quartile](RFM_Score.png)

6. Link the `segment.xlsx` Excel file to the dataset, then create an additional column showing all three RFM metrics and link the newly created RFM column to the RFM column from the `segment.xlsx` table in the model view.

![Link RFM](RFM_link.png)

7. Create an additional `segment` column to show the customer classification rules, then create a measure to calculate the number of customers and create a pie chart to visualize this data.

![Segment_column](Segment_column.png)
![Pie](Pie.png)

8. Create additional `slicers` to support deeper data visualization based on different customer groups such as gender, membership tier, income, etc.

![Slices](Slices.png)

9. Create more charts and complete the dashboard. The chart includes a column showing the number of customers by segment. The table displays detailed information and three key metrics for each customer, and three other column charts are used to calculate each RFM metric separately.

![RFM_Power_BI_Dashboard](RFM_Power_BI_Dashboard.png)
