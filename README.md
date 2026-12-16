# Interactive Sales Analytics Dashboard: Performance Tracking and Insights

An interactive Power BI dashboard that turns 1,000 supermarket invoices into one screen: how much was sold, where, to whom and how it was paid for. Four filters slice the whole page, and three extra touches (drill-through to the detail, a hover tooltip with a monthly trend, and filters that leave their own chart alone) take it from a static report to something you can explore.

![Interactive Sales Analytics Dashboard overview]
<img width="827" height="466" alt="Project 4 - Sales Dashboard" src="https://github.com/user-attachments/assets/188b2762-bf2a-465d-bcb1-ece92ae4c10e" />

<img width="815" height="438" alt="Project 4 - Sales Dashboard_Drill" src="https://github.com/user-attachments/assets/fe9bc07a-7c72-4fb4-8ec2-89fa8e65e260" />

<img width="257" height="201" alt="Project 4 - Sales Dashboard_Tool_Tip" src="https://github.com/user-attachments/assets/5e263567-15c0-42f3-8cf7-d16a9ca248c3" />

▶ **Demos:** two short screen recordings are in the repo: filters and drill-through, edit interactions, tooltip and filter


## Contents

- [The Story in 30 Seconds](#the-story-in-30-seconds)
- [Numbers to Remember](#numbers-to-remember)
- [The Story Behind the Project](#the-story-behind-the-project)
- [Three Features That Set This Dashboard Apart](#three-features-that-set-this-dashboard-apart)
- [What the Data Shows](#what-the-data-shows)
- [Dashboard Layout](#dashboard-layout)
- [How to Read and Explain This Dashboard](#how-to-read-and-explain-this-dashboard)
- [Data Model](#data-model-and-calculations)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Glossary](#glossary)
- [Author](#author)

## The Story in 30 Seconds

> I built an interactive Power BI dashboard on 1,000 supermarket invoices from three cities. The main page shows total sales, tax, quantity and customer ratings, then breaks sales down by city, product line, payment method and customer type. Four filters let anyone slice the whole page. Beyond the basics, you can right-click any chart to drill through to a detail page for that exact slice, and hover over a chart to see a small monthly trend for just that slice. A manager can go from "how are we doing?" to "where exactly?" in two clicks, without writing a formula.

## Numbers to Remember

| Item | Value |
|---|---|
| Data | **1,000 invoices**, 1 January to 30 March 2019 (89 days) |
| Branches | **3**: A (Yangon), B (Mandalay), C (Naypyitaw) |
| Product lines | **6** |
| Total Sales | **342.97K** (342,967): invoice totals including 5% tax (322,967) plus a flat 20 delivery charge on each invoice (20,000) |
| Total Tax | **15.38K** (15,379) |
| Total Quantity | **5,510** items |
| Customer Ratings | **6.975K**: the *sum* of all ratings, which is an average of **6.98 out of 10** |
| Top city | Naypyitaw, 34.15% of sales |
| Top product line | Food and beverages, 59.6K (17.4%) |
| Top payment method | Cash, 34.72% |
| Weakest month | February, 103K (January 123K, March 116K) |

Amounts are plain numbers with no currency. **K = thousand.**

## The Story Behind the Project

**The situation.** A supermarket chain with three branches (Yangon, Mandalay and Naypyitaw) records every sale on an invoice. Over three months that adds up to 1,000 rows, each with the product line, price, quantity, tax, payment method and customer details. A spreadsheet like that holds the answers, but nobody can read them at a glance.

**The goal.** Build one dashboard that a non-technical person, such as a store manager or an executive, can understand in under a minute. It had to answer four questions: *How big is the business? Where do sales come from? Who buys? How do they pay?* It also had to let that person dig into any slice, and reach the underlying rows, without leaving the report.

**What I built.** A three-page Power BI report:

1. **Dashboard:** the one-screen summary, with four KPI cards, six charts and four filters.
2. **Raw_Data:** a detail page, reached by drill-through, with a daily table and seven filters of its own.
3. **Tool_Tip_:** a small hidden page that appears as a tooltip when you hover over a chart.

**How I designed it.**

- **Size first, detail second.** The four KPI cards sit at the top, so the first thing a viewer reads is the size of the business. Each chart below answers one question: *where* (city), *what* (product line), *how they pay* (payment method), *who* (customer type and gender).
- **A chart that compares payment method with city.** The column chart *Sales by Payment vs City* shows how each city pays, which a single payment pie cannot.
- **Filters that don't flatten their own chart.** I set the Product line, City and Payment Mode filters so they do not filter their own chart. If you tick one product line and the product-line chart collapsed to a single point, you would lose the comparison. This way the chart keeps showing the full picture while everything else narrows. (Details below.)
- **Detail on demand.** Instead of putting a long table on the dashboard, I put it one right-click away, so the main page stays clean.
- **One tooltip, five charts.** A single tooltip page serves five charts, so every hover answers the same follow-up question: *how did this slice move month by month?*

**The result.** A report that reads in a minute and rewards exploration. The main finding is that this business is evenly balanced: no city, payment method or customer type dominates. The interesting differences are in the details, such as which payment method each city prefers. The findings are in [What the Data Shows](#what-the-data-shows).

## Three Features That Set This Dashboard Apart

### 1. Drill-through to the detail

Right-click any chart element, choose **Drill through → Raw_Data**, and Power BI opens the detail page already narrowed to what you clicked.

![Right-click menu with Drill through to Raw_Data](images/drill-through-menu.png)

*Right-clicking the Naypyitaw slice of the city donut offers Drill through → Raw_Data.*

![Raw_Data page after drilling through from Naypyitaw](images/drill-through-result.png)

*The Raw_Data page opens for Naypyitaw only. The Total row (117,128.71 in sales, 1,831 items) matches Naypyitaw's share on the dashboard.*

- The table lists **one row per day** with Total Sales, Tax, Quantity and Customer Ratings.
- Seven filters (Product line, Branch, City, Customer Type, Customer Ratings, Gender and Payment Mode) narrow it further.
- The drill-through filter is applied in the background, so the filters on that page still read "All". Check the **Total** row to see what is included.
- Use the page tabs at the bottom to return to the Dashboard.

Opened directly, with nothing drilled, the Raw_Data page shows every day:

![Raw_Data page without a drill-through filter](images/raw-data-page.png)

### 2. A custom tooltip page

Hover over a slice, bar or point and a small **Total Sales by Month** chart appears, showing January, February and March for just that slice. The tooltip is its own report page (`Tool_Tip_`), sized as a small card and linked to five charts: the city donut, the product-line chart, the payment pie and both column charts.

![Tooltip page design](images/tooltip-page.png)

*The tooltip page on its own: total sales by month for everything.*

![Tooltip shown while hovering over the Cash slice](images/tooltip-on-hover.png)

*Hovering over the Cash slice shows Cash by month: 44K, 38K and 37K, which adds up to Cash's 119K total.*

### 3. Filters that leave their own chart alone

By default, a filter changes every visual on the page. I used **Edit interactions** to switch that off in three places:

| Filter | Does **not** filter | Why |
|---|---|---|
| Product line | *Total Sales by Product line* | The chart keeps showing all six lines, so a chosen line stays visible against the others |
| City | *Total Sales by City* | The donut keeps showing all three cities as a share of the whole |
| Payment Mode | *Payment Mode* pie | The pie keeps showing all three methods |

Every other card, table and chart still responds to all four filters.

![Payment Mode filter set to Credit card and Ewallet](images/slicer-interaction.png)

*With Credit card and Ewallet ticked, the cards, table and other charts narrow to 223.88K. The Payment Mode pie still shows all three methods.*

**The basics, too:** the four filters on the dashboard (Product line, Customer Type, Payment Mode and City) combine, so you can tick several values or filter by more than one at once. Clicking a bar, slice or point also cross-filters the other charts, which is Power BI's default behaviour.

## What the Data Shows

These findings come from a public sample dataset and show the kind of insight the dashboard surfaces.

1. **Sales are spread evenly.** The three cities each take 32.9% to 34.2% of sales. The three payment methods sit between 31.2% and 34.7%. Members account for 50.8% of sales and Normal customers 49.2%. No single group dominates.
2. **Naypyitaw leads, with bigger invoices.** It has 117.1K in sales (34.15%) against 113.0K for Yangon and 112.8K for Mandalay. It has the *fewest* invoices (328 against 340 and 332), but each one is larger, averaging 357 against 332 and 340.
3. **Each city has a different favourite payment method.** Naypyitaw pays mostly in **cash** (45.6K), Yangon in **Ewallet** (41.8K) and Mandalay by **credit card** (39.5K). The overall payment split looks even, but the city view shows the pattern underneath.
4. **Food and beverages leads; Health and beauty trails.** Food and beverages brings in 59.6K (17.4%). The next four lines are within about 2.6K of it. Health and beauty stands apart at 52.2K (15.2%), about 7.4K below the leader.
5. **Female members are the strongest customer group.** They account for 93.4K, against 80.9K for male members. Among Normal customers, women and men spend almost the same (84.5K and 84.2K). Overall, female customers account for 51.9% of sales.
6. **February is the weakest month.** It brings in 103K against 123K in January and 116K in March. February is also the shortest month: per day it averages about 3.7K, against about 4.0K in January and 3.9K in March.
7. **Ratings are consistent.** The average rating is 6.98 out of 10, and every city and product line falls between 6.8 and 7.1.

## Dashboard Layout

| Area | Visual | What it shows | How to read it |
|---|---|---|---|
| Top left | **SALES DASHBOARD** | The report title | n/a |
| Top right | **Product line, Customer Type, Payment Mode** | Three dropdown filters | Tick values to filter the page |
| Second row, left | **KPI cards** | Total Sales, Total Tax, Total Quantity, Customer Ratings | Update with every filter |
| Second row, middle | **City** | A dropdown filter | Pick one or more cities |
| Right | **Sales by Payment vs City** (column) | Sales for each payment method, grouped by city | Compare payment methods within a city |
| Middle left | **Payment Mode table** | Total Sales, Tax and Quantity for Cash, Credit card and Ewallet, with a total row | Exact figures behind the pie |
| Middle | **Payment Mode** (pie) | Share of sales by payment method | A larger slice means more sales |
| Bottom left | **Total Sales by City** (donut) | Share of sales for Naypyitaw, Yangon and Mandalay | A larger slice means more sales |
| Bottom middle | **Total Sales by Product line** (line) | Sales for each of the six product lines, highest first | A higher point means more sales |
| Bottom right | **Sales by Customer Type & Gender** (column) | Sales for Member and Normal customers, split by Female and Male | Compare the bars within each group |

## How to Read and Explain This Dashboard

**In 60 seconds:** start with the four KPI cards for the size of the business. Then work through the charts in order: *where* (city donut), *what* (product-line chart), *how they pay* (payment pie and the payment-by-city columns) and *who* (customer type and gender). To dig in, tick a filter, hover for the monthly trend, or right-click and drill through.

| Question | Where to look | What to do |
|---|---|---|
| How big is the business? | KPI cards | Read Total Sales, Quantity and Tax |
| Which product line sells the most? | Total Sales by Product line | Read the highest point |
| Which city is ahead? | Total Sales by City | Compare the slices |
| How does each city pay? | Sales by Payment vs City | Compare the three bars in each city |
| Which month was weakest? | Any chart with a tooltip | Hover and read the Total Sales by Month trend |
| What are the underlying figures? | Any chart | Right-click, then Drill through, then Raw_Data |

## Data Model

The report uses one flat table, `D1`, with one row per invoice (1,000 rows), plus a small calendar table.

| Field | What it holds |
|---|---|
| Invoice ID, Branch, City | Which invoice, and which of the three branches and cities |
| Customer Type, Gender | Member or Normal; Female or Male |
| Product line, Unit price, Quantity | What was sold, at what price, and how many |
| Tax 5%, Total Amount | The 5% tax and the invoice total including tax |
| Payment Mode | Cash, Credit card or Ewallet |
| Date | Purchase date |
| Customer Ratings | The customer's rating, from 4 to 10 |
| cogs, gross margin percentage, gross income | Fields that come with the dataset (not used on this dashboard) |
| **Delivery Charge** | Calculated column: a flat 20 on every invoice |
| **Total Sales** | Calculated column: Total Amount plus Delivery Charge |

## Tech Stack

| Area | Tool |
|---|---|
| Business intelligence | Microsoft Power BI Desktop (a three-page report) |
| Data source | Excel workbook (`Excel_Data.xlsx`, sheet `D1`) |
| Data preparation | Power Query: promote headers, set types, rename columns, remove a column |
| Calculations | DAX: two calculated columns and a calendar table |
| Visuals | KPI cards, table, pie chart, donut chart, line chart, clustered column charts and dropdown slicers |
| Interactivity | Slicers, cross-filtering, drill-through, a report-page tooltip and edited interactions |
| Styling | Blue-bordered tiles on a white background |
| Version control | Git and GitHub |

## Getting Started

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Download or clone this repository:
   ```bash
   git clone https://github.com/radhapawarofficial/Sales-Analytics.git
   ```
3. Open the `.pbix` report file in Power BI Desktop.
4. If Power BI can't find the data, go to **Home → Transform data → Data source settings → Change Source** and point it at `Excel_Data.xlsx` from this repository, then click **Refresh**.
5. On the Dashboard page, tick the filters, hover over a chart for the tooltip, and right-click a chart element, then choose **Drill through → Raw_Data**.

## Glossary

- **Invoice:** one sales record (one row in the data).
- **Branch:** one of the three stores: A (Yangon), B (Mandalay) and C (Naypyitaw).
- **Member / Normal:** whether the customer has a membership. Normal customers do not.
- **Ewallet:** payment from a mobile wallet app.
- **Tax 5%:** the sales tax added to each pre-tax sale.
- **Delivery Charge:** the flat 20 added to every invoice in this report.
- **K:** thousand. 342.97K means 342,970 or so.
- **KPI (Key Performance Indicator):** a headline number that shows how the business is doing.
- **Slicer:** a filter control that updates the visuals on the page.
- **Cross-filtering:** clicking one chart filters the other charts to the same selection.
- **Drill-through:** right-clicking a chart element to jump to a detail page, filtered to that element.
- **Tooltip page:** a small report page that appears when you hover over a chart.
- **Edit interactions:** a Power BI setting that controls which visuals a filter affects.
- **Calculated column:** a new column created with a DAX formula, calculated for every row.
- **DAX:** the formula language Power BI uses for calculations.
- **Power Query:** Power BI's tool for cleaning and shaping raw data before analysis.

## Author

**Radha Pawar**
[GitHub](https://github.com/radhapawarofficial) · [LinkedIn](https://www.linkedin.com/in/radhapawar01)
