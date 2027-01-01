# Group-A-Retail-Sales-Capstone
Group A Retail Sales Data Cleaning, Analysis, and Visualization Capstone Project

## Business Question
Which store city and product category generate the highest net revenue, and which underperforming cities and categories require targeted inventory or marketing intervention?

## Net Revenue Definition
Net Revenue = quantity × unit_price × (1 − discount_pct / 100)

## Key Findings
- Total net revenue was ₦9,993,185.50 from 383 transactions.
- Lagos earned the most (₦3,245,236) and Port Harcourt the least (₦1,311,042.50).
- Cooking Oil was the top category (₦2,741,314) and Condiments the lowest (₦280,117).
- Revenue peaked in October 2026 and fell in November.

## Recommendations
- Run targeted marketing in Port Harcourt and Ibadan.
- Review Condiments pricing, stock and display in all cities.
- Investigate the November drop.

## Tools
Python, pandas, Matplotlib, Seaborn, Google Colab

## Project Files
- `README.md`
- `capstone_retail_sales.csv` (raw data)
- `cleaned_capstone_retail_sales.csv` (cleaned data)
- `final_capstone_retail_sales.ipynb` (notebook)

## How to Run
Open the notebook in Google Colab, upload `capstone_retail_sales.csv` in the Files panel, then choose Runtime > Restart session and run all.

## Who Did What (Active Contribution Roster)
**Group Leader & Overall Supervisor:** Abdullahi Abubakar

| Sub-Team | Active Members | Key Contributions & Responsibilities |
| --- | --- | --- |
| Data Cleaning | Barakah Hammed, Hamman Adamu, Azeezat Olaitan, Abdullahi Abubakar | Inspected the raw dataset (412 rows), standardized text, converted dates, removed 12 duplicates, handled missing values, removed 3 quantity outliers, created the net revenue column, and exported the cleaned dataset (383 rows). |
| Analysis | Faith Sylvester, Fausat Ogunsanya, Mary Essien, Barakah Hammed, Abdullahi Abubakar | Used net revenue to analyse trends and totals, calculated KPIs and discounts, built pivot tables, and identified underperforming cities and categories. |
| Data Visualization | Iyanuoluwa Adeniyi, Akinbode Rofiat, Goodness Chukwujindu, Barakah Hammed, Abdullahi Abubakar | Created city and category bar charts, a monthly revenue trend line chart, a heatmap, a payment method pie chart, and a summary dashboard. |
| Documentation & GitHub | Joy Umanah, Idris Balogun, Temitope Damola, Barakah Hammed, Abdullahi Abubakar | Compiled and uploaded the README, organized the notebook cells, and verified relative file paths. |
| Presentation & Defence | All Active Members | Prepared the recommendations and defence presentation, and rehearsed Q&A for the defence. |
