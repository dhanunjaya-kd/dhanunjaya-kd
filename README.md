<p align="center">
  <img width="100%" src="assets/banner.svg" alt="K Dhanunjaya — Data, Dashboards, Discovery" />
</p>

<h3 align="center">Aspiring Data Analyst · SQL · Python · Power BI · Tableau · Excel</h3>

<p align="center">
  <img width="560" src="assets/focus.svg" alt="SQL and Python for railway demand and market analysis" />
</p>

<p align="center">
<a href="https://www.linkedin.com/in/dhanunjayak/"><img src="https://img.shields.io/badge/CONNECT_ON_LINKEDIN-0A66C2?style=for-the-badge" alt="Connect on LinkedIn" /></a>
<a href="mailto:dhanunjayak14@gmail.com"><img src="https://img.shields.io/badge/LET%27S_TALK-155E75?style=for-the-badge&amp;logo=gmail&amp;logoColor=white" alt="Email me" /></a>
<a href="https://github.com/dhanunjaya-kd?tab=repositories"><img src="https://img.shields.io/badge/EXPLORE_MY_WORK-21262D?style=for-the-badge&amp;logo=github&amp;logoColor=22D3EE" alt="Explore my repositories" /></a>
</p>

## About me

I’m **K Dhanunjaya** from Hyderabad, India. I write **SQL queries** to compare bookings by route and track waitlist clearance by travel class. I use **Python** to check the results. My dashboards explore how railway demand changes across seasons and how data quality affects the way we read trading results.

<table>
<tr>
<td width="50%" valign="top">
<strong>What I build</strong><br><br>
<a href="https://github.com/dhanunjaya-kd/irctc-analytics/tree/main/sql/analysis"><strong>SQL queries</strong></a> using joins, CTEs and window functions, plus relational data models, Python validation checks and interactive Power BI and Tableau dashboards.
</td>
<td width="50%" valign="top">
<strong>What I’m exploring</strong><br><br>
Advanced DAX, pandas and time-series analysis for market data.
</td>
</tr>
</table>

<p align="center"><strong>Featured dashboards</strong><br>
<a href="#irctc-railway-analytics">IRCTC Railway Analytics</a> &nbsp; · &nbsp; <a href="#marketedge-trading-performance">MarketEdge Trading Performance</a></p>

## [IRCTC Railway Analytics](https://github.com/dhanunjaya-kd/irctc-analytics)

**Where does demand put the most pressure on available seats?** I compared travel classes and seasons using PostgreSQL, Python, Power BI and Tableau. The analysis uses synthetic bookings for 768 simulated runs sampled from 19,708 scheduled runs.

[![768 simulated runs, 73.5% weighted seat occupancy and 19.2% waitlist clearance](assets/railway-kpis.svg)](https://github.com/dhanunjaya-kd/irctc-analytics)

### Power BI · Operations overview

Of the 36,876 passengers who started on the waitlist, **7,087** ended up with a confirmed ticket or a Reservation Against Cancellation (RAC) ticket.

[![Power BI overview of bookings, passenger demand, occupancy and cancellations](https://raw.githubusercontent.com/dhanunjaya-kd/irctc-analytics/main/power_bi/screenshots/01_overview.png)](https://github.com/dhanunjaya-kd/irctc-analytics/blob/main/power_bi/screenshots/README.md)

### Tableau · Demand and capacity

In summer, **AC 3-tier occupancy reached 85.8%** while AC Chair Car occupancy was **60.0%**. The heatmap shows how that gap changed across seasons.

[![Tableau dashboard comparing seat occupancy by season and travel class](https://raw.githubusercontent.com/dhanunjaya-kd/irctc-analytics/main/tableau/screenshots/02_demand_capacity.png)](https://github.com/dhanunjaya-kd/irctc-analytics/blob/main/tableau/screenshots/README.md)

**Validation** · All 31 Tableau KPIs and all 11 table row counts matched the project’s reference values.

[Power BI gallery](https://github.com/dhanunjaya-kd/irctc-analytics/blob/main/power_bi/screenshots/README.md) · [Power BI setup](https://github.com/dhanunjaya-kd/irctc-analytics/blob/main/power_bi/README.md) · [Tableau gallery](https://github.com/dhanunjaya-kd/irctc-analytics/blob/main/tableau/screenshots/README.md) · [Tableau workbook (.twbx)](https://github.com/dhanunjaya-kd/irctc-analytics/blob/main/tableau/portfolio_dashboard/IRCTC_Portfolio_KPI_View.twbx)

## [MarketEdge Trading Performance](https://github.com/dhanunjaya-kd/marketedge-powerbi-dashboard)

**How reliable are the reported trading results?** I used Power Query to separate historical backtest outcomes from overlapping signal logs, then built DAX measures to compare performance by month, sector and exit type.

[![505 backtest outcomes, 590 signal records and 119 repeat-key flags](assets/market-kpis.svg)](https://github.com/dhanunjaya-kd/marketedge-powerbi-dashboard)

### Power BI · Dashboard gallery

<table>
<tr>
<td width="50%" valign="top"><strong>Performance overview</strong><br><br><a href="https://raw.githubusercontent.com/dhanunjaya-kd/marketedge-powerbi-dashboard/main/screenshots/01-executive-overview.png"><img src="https://raw.githubusercontent.com/dhanunjaya-kd/marketedge-powerbi-dashboard/main/screenshots/01-executive-overview.png" width="100%" alt="MarketEdge Power BI report showing performance overview" /></a></td>
<td width="50%" valign="top"><strong>Sector comparisons</strong><br><br><a href="https://raw.githubusercontent.com/dhanunjaya-kd/marketedge-powerbi-dashboard/main/screenshots/02-sector-intelligence.png"><img src="https://raw.githubusercontent.com/dhanunjaya-kd/marketedge-powerbi-dashboard/main/screenshots/02-sector-intelligence.png" width="100%" alt="MarketEdge Power BI report showing sector comparisons" /></a></td>
</tr>
<tr>
<td width="50%" valign="top"><strong>Exits and risk</strong><br><br><a href="https://raw.githubusercontent.com/dhanunjaya-kd/marketedge-powerbi-dashboard/main/screenshots/03-target-risk.png"><img src="https://raw.githubusercontent.com/dhanunjaya-kd/marketedge-powerbi-dashboard/main/screenshots/03-target-risk.png" width="100%" alt="MarketEdge Power BI report showing exits and risk" /></a></td>
<td width="50%" valign="top"><strong>Data quality</strong><br><br><a href="https://raw.githubusercontent.com/dhanunjaya-kd/marketedge-powerbi-dashboard/main/screenshots/04-data-quality.png"><img src="https://raw.githubusercontent.com/dhanunjaya-kd/marketedge-powerbi-dashboard/main/screenshots/04-data-quality.png" width="100%" alt="MarketEdge Power BI report showing data quality" /></a></td>
</tr>
</table>

**Data quality** · I flagged 119 records with repeated keys for review. A repeated key alone doesn’t prove a trade was duplicated. The dashboard shows historical backtest results, not verified live returns.

[Explore the project](https://github.com/dhanunjaya-kd/marketedge-powerbi-dashboard) · [Power BI project](https://github.com/dhanunjaya-kd/marketedge-powerbi-dashboard/tree/main/PowerBI_Project/MarketEdge_Interview_Portfolio_Ready) · [Full-size screenshots](https://github.com/dhanunjaya-kd/marketedge-powerbi-dashboard/tree/main/screenshots)

## Toolkit

<p><strong>Analyse &amp; model</strong></p>
<p>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&amp;logo=postgresql&amp;logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&amp;logo=python&amp;logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&amp;logo=sqlite&amp;logoColor=white" alt="SQLite" />
<img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge" alt="Excel" />
<img src="https://img.shields.io/badge/Data_Modeling-164E63?style=for-the-badge" alt="Data modeling" />
</p>
<p><strong>Visualise &amp; explain</strong></p>
<p>
<img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge" alt="Power BI" />
<img src="https://img.shields.io/badge/Tableau-1F77B4?style=for-the-badge" alt="Tableau" />
<img src="https://img.shields.io/badge/DAX-155E75?style=for-the-badge" alt="DAX" />
<img src="https://img.shields.io/badge/KPI_Dashboards-0E7490?style=for-the-badge" alt="KPI dashboards" />
</p>
<p><strong>Build &amp; document</strong></p>
<p>
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&amp;logo=git&amp;logoColor=white" alt="Git" />
<img src="https://img.shields.io/badge/GitHub-21262D?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="GitHub" />
</p>

<details>
<summary><strong>Currently learning</strong></summary>
<br>
<p>
<img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&amp;logo=pandas&amp;logoColor=white" alt="Learning pandas" />
<img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&amp;logo=jupyter&amp;logoColor=white" alt="Learning Jupyter" />
<img src="https://img.shields.io/badge/Advanced_DAX-155E75?style=for-the-badge" alt="Learning advanced DAX" />
</p>
<p>Deepening my skills in data preparation, exploratory analysis, and DAX calculations.</p>
</details>

<h3 align="center">Let's talk data.</h3>
<p align="center">I’d love to hear from teams working on reporting, data quality or business intelligence.</p>
<p align="center">
<a href="https://www.linkedin.com/in/dhanunjayak/"><img src="https://img.shields.io/badge/LINKEDIN-0A66C2?style=for-the-badge" alt="LinkedIn" /></a>
<a href="mailto:dhanunjayak14@gmail.com"><img src="https://img.shields.io/badge/EMAIL_ME-155E75?style=for-the-badge&amp;logo=gmail&amp;logoColor=white" alt="Email me" /></a>
</p>

<h3 align="center">GitHub contribution streak</h3>
<p align="center">
  <img src="https://streak-stats.demolab.com/?user=dhanunjaya-kd&amp;theme=transparent&amp;hide_border=true&amp;ring=22D3EE&amp;fire=22D3EE&amp;currStreakNum=22D3EE&amp;sideNums=60A5FA&amp;currStreakLabel=22D3EE&amp;dates=8B949E&amp;sideLabels=8B949E&amp;stroke=30363D&amp;card_width=550&amp;disable_animations=true" alt="Dhanunjaya’s current and longest GitHub contribution streaks" />
</p>

<p align="center">
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:0D1117,50:164E63,100:06B6D4&amp;height=90&amp;section=footer" alt="" />
</p>

