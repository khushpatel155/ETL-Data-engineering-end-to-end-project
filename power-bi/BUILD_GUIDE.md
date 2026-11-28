# Olist Power BI Case Study: Build Guide

## Goal

Build a portfolio-ready report for an e-commerce owner or operations manager. The report should explain order activity, payment value, delivery performance, and customer reviews using Olist's public historical data.

**Current status:** planning and starter measures. No report or analyzed findings have been produced yet.

**Completed:** Step 1 — all nine CSV files are present under `data/raw/` and their headers have been checked.

**Current step:** Step 2 — load each CSV into Power Query and set the correct data types.

For the first table, follow [Step 2 — products](./STEP_02_PRODUCTS.md).

## First milestone: a working report in Power BI Desktop

1. Download the Olist CSV dataset from the Kaggle page linked in the root README and extract it locally. Do not commit the source CSVs.
2. Open Power BI Desktop and use **Get data → Text/CSV** to load all nine CSV files: orders, customers, order items, payments, reviews, products, sellers, geolocation, and product-category translation.
3. In Power Query, set data types, trim text, handle null timestamps, remove or flag invalid rows, and inspect duplicate keys. Keep a note of every cleanup decision. This is the same approach we can use for a small-business Excel or CSV engagement.
4. Create the model described below. Keep each fact table at its stated grain; do not join raw order items and raw payments into one table because that multiplies rows and inflates totals.
5. Add the starter measures from `MEASURES.dax`. Check several totals against the source tables before designing visuals.
6. Build the overview page first, then add the sales, delivery, and customer experience pages.
7. Save screenshots and write findings only after checking the results. Label the report as a historical public-data case study.

## Starter semantic model

Use a small star schema with shared dimensions and separate facts:

| Table | Grain | Key fields / purpose |
| --- | --- | --- |
| `FactOrders` | One row per order | `order_id`, customer key, status, purchase/approval/carrier/delivery timestamps, review score (after validating review grain) |
| `FactOrderItems` | One row per order item | `order_id`, `product_id`, `seller_id`, item number, price, freight value |
| `FactPayments` | One row per payment record | `order_id`, payment type, installments, payment value |
| `DimDate` | One row per date | Calendar fields; initially relate to order purchase date |
| `DimProduct` | One row per product | Product category and product attributes |
| `DimSeller` | One row per seller | Seller location attributes |
| `DimCustomer` | One row per customer | Customer location attributes |
| `DimGeolocation` | Many coordinate rows per zip-code prefix | Latitude, longitude, city, and state lookup; aggregate or deduplicate by prefix before relating it |
| `DimCategoryTranslation` | One row per Portuguese category | English category label for product reporting |

Create one-to-many relationships from dimensions to facts, with single-direction filtering. Connect `FactOrders[order_id]` to each order-level fact's `order_id` only if you use a deliberate bridge/order dimension to avoid ambiguous paths. For the first report, a practical alternative is to leave the facts separate and write measures that use the appropriate fact table; create a distinct `DimOrder` (one row per order) if cross-fact filtering is needed. Avoid bidirectional relationships as a quick fix.

Create a proper calendar table, mark it as the date table, and relate it to `FactOrders` by purchase date. Delivery-date analysis can use a second inactive relationship or a separate role-playing date table if needed later.

The reviews file is not guaranteed to be one row per order in every downloaded version. Validate its grain before relating it. If the report needs one review score per order, group reviews by `order_id` in Power Query and document the rule used for multiple reviews. The geolocation file contains many rows for a zip-code prefix, so do not connect it directly as a one-to-many dimension until it has been reduced to a unique prefix lookup.

## First page: Executive overview

Suggested layout:

- KPI cards: orders, payment value, average payment per order, on-time delivery rate, average review score.
- Line chart: monthly orders and payment value.
- Bar chart: payment value by product category.
- Bar chart: on-time delivery rate by seller state or customer state.
- Slicers: purchase date, order status, and state.
- Footer note: payment value is not accounting revenue; this dataset covers historical Brazilian marketplace activity from 2016–2018.

Use meaningful titles, consistent currency/number formats, accessible contrast, and tooltips that define the metrics. Keep the first page uncluttered; add detail pages only when their questions are clear.

## Quality checks before sharing

- Compare distinct order count to the source order table.
- Compare payment value to the sum of `order_payments.payment_value`.
- Compare item price and freight totals to the source order-items table.
- Check that adding a product or seller field does not unexpectedly change a total.
- Validate on-time logic against rows with missing or invalid delivery timestamps.
- Confirm every visual responds to the intended slicers.
- Do not publish client or private data publicly. For this public-data portfolio, screenshots or a narrated screen recording are suitable sharing formats.

## Client delivery checklist

- Confirm the business questions and intended audience before transforming data.
- Request a small representative sample before agreeing to final scope.
- Keep source files separate from the report and never overwrite the client's original export.
- Name Power Query steps clearly so another person can maintain them.
- Document expected columns, file location, refresh steps, KPI definitions, and known limitations.
- Deliver the `.pbix` file, a short handoff guide, and a walkthrough recording or call.

## Optional later milestones

1. Finish and document the Power BI report using the CSVs.
2. Add findings and limitations to a portfolio case study.
3. Add the PostgreSQL/dbt pipeline from the root project plan only if you want a separate data engineering demonstration.
4. Record a short walkthrough and prepare a client-facing service description.
