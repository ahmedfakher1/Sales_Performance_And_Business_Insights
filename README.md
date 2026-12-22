# Sales Performance & Business Insights

![Cover](cover.jpg)

**Sales grew 57% in two years. The biggest customer group had little to do with it: the growth came from the two smaller ones.**

[See the full project on my portfolio](https://ahmedfakher-analytics.vercel.app/#/projects/sales-performance-business-insights)

| Total sales | Orders | Customers | Average order value |
| --- | --- | --- | --- |
| **$2.26M** | **4,922** | **793** | **$459** |

## Overview

A Power BI dashboard for a US office supplies and furniture seller. It opens with five KPIs, then breaks sales down by year, category, customer segment, sub-category and product, with filters for date, region, category and segment.

**The problem:** A rising sales line feels like good news, but it does not say who is behind it or whether it will last.

**The goal:** Show the whole business on one screen, then find out where the growth really came from.

## Dashboard

![Dark Power BI dashboard with gold charts: five KPI cards, sales by year area chart, sales by category columns and sales by segment donut](Dashboard.png)
*KPIs, sales by year, category and segment.*

![Gold bar chart of total sales by sub-category, led by Phones at 328K and Chairs at 323K](Sub-categories.png)
*All 17 sub-categories, ranked by sales.*

## What the data says

* **The biggest segment did not drive the growth.** Consumer is half of all sales ($1.15M) but grew only 24% from 2016 to 2018. Corporate almost doubled (+97%) and Home Office more than doubled (+112%). Together they brought 76% of the increase.
* **More orders, smaller baskets.** Orders rose from 947 in 2015 to 1,661 in 2018, while the average order fell from $507 to $435. The business grew on volume.
* **The West led.** Sales there rose 86% in two years, which is 44% of all the growth. The Central region slipped slightly in 2018.
* **The year is made in its last months.** September, November and December bring in 43% of yearly sales. November alone brings 15%.
* **Phones and chairs carry the range.** $328K and $323K, almost 29% of sales between them, out of 17 sub-categories.

## Recommendations

* Give Corporate and Home Office their own offers. They are smaller today and growing about four times faster than Consumer.
* Work on basket size with bundles and add-ons, since each order is worth less every year.
* Plan stock and staffing around September, November and December.
* Add cost data next, to see whether the best sellers are also the most profitable.

## Good to know

The data has no cost or profit, so these findings say where sales come from and not where money is made.

## The data and how it was prepared

The public Superstore sales file: 9,800 order lines, 4,922 orders and 793 customers across the United States, from January 2015 to December 2018. It holds sales only, with no cost or profit.

* Prepared the order lines in Power Query and turned text dates into real dates.
* Counted orders and customers once each, since one order can fill several rows.
* Checked the totals against the source file: sales, orders, customers, categories, segments and years all match.

## Files

* `Dataset.csv`: order lines (the public Superstore sample)

## Tools

Power BI, Power Query, DAX, Data Modeling
