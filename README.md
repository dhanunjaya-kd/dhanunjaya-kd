# K Dhanunjaya

**Aspiring Data Analyst · Hyderabad, India**  
[LinkedIn](https://www.linkedin.com/in/dhanunjayak/) · [Email](mailto:dhanunjayak14@gmail.com) · [All repositories](https://github.com/dhanunjaya-kd?tab=repositories)

I use SQL to investigate business questions and Power BI and Tableau to show what I find. I’m especially interested in how the way we define a metric changes the story a dashboard tells.

## Railway demand and capacity

**What does overall seat occupancy miss about waitlisted passengers?** I explored this question by comparing occupancy across travel classes and seasons, then tracking what happened to passengers who started on the waitlist.

[![Tableau heatmap comparing seat occupancy by travel class and season](https://raw.githubusercontent.com/dhanunjaya-kd/irctc-analytics/main/tableau/screenshots/02_demand_capacity.png)](https://github.com/dhanunjaya-kd/irctc-analytics/blob/main/tableau/screenshots/README.md)

Across **768 simulated train runs**, weighted seat occupancy was **73.5%**. Of the **36,876** passengers initially on the waitlist, **7,087 (19.2%)** ended up with a confirmed booking or a Reservation Against Cancellation (RAC) ticket.

I counted an RAC passenger as half a seat for occupancy, but as a cleared waitlist entry when measuring passenger outcomes. I checked all **31 Tableau metrics** against the project’s reference values.

*This independent case study uses synthetic data. The figures describe the simulation only.*

[Explore the analysis](https://github.com/dhanunjaya-kd/irctc-analytics) · [Power BI report](https://github.com/dhanunjaya-kd/irctc-analytics/blob/main/power_bi/screenshots/IRCTC_Portfolio.pdf) · [Tableau dashboards](https://github.com/dhanunjaya-kd/irctc-analytics/blob/main/tableau/screenshots/README.md)

## More analytics projects

### [Pharma sales and prescriptions](https://github.com/dhanunjaya-kd/Pharma-Sales-Prescription-Analytics)

Which territories and medical specialities accounted for the most revenue? I used SQLite and Power BI to compare sales by product, territory and doctor speciality. Hyderabad led the territories in the dataset, and neurologists accounted for the most revenue among specialities. [View the dashboard](https://github.com/dhanunjaya-kd/Pharma-Sales-Prescription-Analytics/blob/main/05_Screenshots/DASHBOARD.png)

### E-commerce sales and customer behaviour

I analysed over 100,000 transactions from the Brazilian Olist dataset in PostgreSQL. The Power BI report lets readers compare monthly revenue, payment methods and customer growth across regions.

[SQL analysis](https://github.com/dhanunjaya-kd/ecommerce-sql-analysis) · [Power BI dashboard](https://github.com/dhanunjaya-kd/ecommerce-powerbi-dashboard)

### [MarketEdge · Backtest analysis](https://github.com/dhanunjaya-kd/marketedge-powerbi-dashboard)

I used Power Query and DAX to analyse 505 historical backtest outcomes and 590 signal records. The two sources overlap, so I kept their totals separate and flagged 119 potential repeats for review. The report covers historical simulations only.

## Tools I use

- **Data preparation and analysis** — SQL (PostgreSQL, SQLite), Excel, Power Query, Python
- **Reporting and validation** — Power BI, DAX, Tableau, dimensional modelling, KPI reconciliation

I’m also building [EquityLens](https://github.com/dhanunjaya-kd/equitylens), a desktop app for comparing companies and funds across Indian and US markets.
