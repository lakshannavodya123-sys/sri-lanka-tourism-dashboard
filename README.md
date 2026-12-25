# Sri Lanka Tourism Story Dashboard (1990 to 2025)

A Power BI storytelling dashboard that shows how tourism in Sri Lanka grew, fell during hard years and recovered to a record in 2025.

![Home page](screenshots/1-home.png)

## Pages

### 1. How has tourism changed over 35 years?
Arrivals, earnings, length of stay and hotel occupancy from 1990 to 2025, with major events marked on the timeline.

![Evolution page](screenshots/2-evolution.png)

### 2. When do tourists visit?
The busiest and quietest months, a monthly heatmap, and whether the seasonal pattern changed after COVID-19.

![Seasonality page](screenshots/3-seasonality.png)

### 3. Where do tourists come from?
The top countries, a world map, regional shares and the change between 2018 and 2025.

![Source markets page](screenshots/4-source-markets.png)

### 4. Who visits, and why?
2025 visitors by region, purpose of visit, age and gender, and how long they stay.

![Visitors page](screenshots/5-visitors.png)

## Main findings

- Arrivals grew from about 298,000 in 1990 to 2.33 million in 2018.
- The 2019 Easter attacks and COVID-19 in 2020 caused big falls. 2021 had only about 194,000 visitors.
- Tourism recovered to a record 2.36 million visitors in 2025, but earnings (USD 3,219 million) were still below 2018 (USD 4,381 million).
- December is the busiest month on average and May the quietest. December to March brings 43.8% of the year's arrivals.
- India was the top source country in 2025. Visitors from Russia almost tripled since 2018, while visitors from China halved.
- Europe (48.8%) and Asia (44.0%) supplied most 2025 visitors, and most came for a holiday (58.8%).

## How it was built

- **Power Query:** loaded and cleaned 4 tables; added year, month and country tables and an events table with sources
- **Data model:** star schema with year and month tables
- **DAX:** 101 measures in one measure table, grouped into folders
- **Features:** page navigation buttons, year and region slicers, world map, tooltip pages, event timeline, reset filters button

## How to open it

1. Download this repository (green **Code** button > **Download ZIP**) and unzip it.
2. Open the `.pbip` file inside `power-bi-project` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
3. If Power BI asks about custom visuals, click **Enable**.
4. Click **Refresh**. If the data file is not found, go to **Home > Transform data > Edit parameters** and set `ExcelFilePath` to the Excel file in the `data` folder.

## Data sources

Sri Lanka Tourism Development Authority (Annual Statistical Report 2023, Year in Review 2025), Central Bank of Sri Lanka annual reports, and World Bank and Asian Development Bank reports for event dates.

## More Power BI projects

- [Sri Lanka Tourism Story Dashboard](https://github.com/lakshannavodya123-sys/sri-lanka-tourism-dashboard)
- [PearlMove HR Analytics Dashboard](https://github.com/lakshannavodya123-sys/pearlmove-hr-analytics-dashboard)
- [Agro Company Sales Dashboard](https://github.com/lakshannavodya123-sys/agro-company-sales-dashboard)
- [Sample Sales Dashboard](https://github.com/lakshannavodya123-sys/power-bi-sample-sales-dashboard)
