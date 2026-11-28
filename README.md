# Power BI Analytics Portfolio: E-Commerce Operations Dashboard

An end-to-end Power BI portfolio project built around the public [Brazilian E-Commerce dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). The goal is to demonstrate how I turn practical CSV data into a reliable model and a clear Power BI report using Power Query and DAX.

> **Status:** This repository currently contains the project brief and build plan. The pipeline, Power BI report, screenshots, and results are planned work and are not yet available.

## Portfolio positioning

I help small and midsize businesses turn operational data into Power BI reports they can use to make decisions. This case study is designed to show the full workflow: clarify the business question, prepare and validate data, define metrics, build a usable report, and explain findings in plain language.

**Potential client services**

- Power BI dashboards for sales, finance, and operations
- Data cleanup and Power Query transformations
- Data modeling and reusable DAX measures
- KPI definition and metric documentation
- Refresh setup, handoff documentation, and dashboard updates

Scope each engagement around the client's data sources, refresh needs, access controls, and reporting goals. Avoid promising a fixed delivery time or outcome before reviewing those details.

## Project brief

**Business question:** How do sales, delivery performance, customer reviews, and product categories change over time, and where are the main operational bottlenecks?

**Users:** E-commerce owners and operations managers who need trusted order, payment, customer, and delivery metrics.

**Data:** Olist's public, anonymized Brazilian marketplace data, covering roughly 100,000 orders from 2016–2018. The dataset is distributed as CSV files; it is historical data, so this project demonstrates batch analytics rather than real-time operations.

## Client-friendly workflow

The primary workflow is intentionally lightweight because many small businesses work from Excel exports, CSV files, or a simple accounting and sales system. A typical engagement can be completed without notebooks, Python, PostgreSQL, dbt, or Airflow:

```text
Excel / CSV exports
        │
        ▼
Power Query: clean, combine, and document transformations
        │
        ▼
Power BI model: relationships, calendar, and DAX measures
        │
        ▼
Power BI report, handoff guide, and refresh instructions
```

The report owner should receive a clear list of required columns, transformation assumptions, KPI definitions, and steps for replacing the source file and refreshing the report.

## Planned analytics

- Orders, gross payment value, and average order value over time
- Sales by product category, seller region, and payment type
- On-time delivery rate and delivery duration
- Review scores alongside delivery performance
- Customer repeat-order behavior, with customer identity caveats documented

Metric definitions and grain will be documented in the dbt marts. Payment value will be clearly distinguished from recognized revenue because the source does not provide accounting or refund data sufficient to establish revenue.

## Planned Power BI report

The first milestone is to build and validate the report directly from CSV files in Power BI Desktop. See the [Power BI build guide](./power-bi/BUILD_GUIDE.md) and [starter DAX measures](./power-bi/MEASURES.dax).

The report will be designed for an owner or operations manager who needs to answer “How are we doing, and where should we investigate?” Planned pages:

1. **Executive overview:** orders, payment value, average order value, delivery on-time rate, and review score trends.
2. **Sales analysis:** monthly trends, product category, seller state, and payment type, with drill-through to supporting details.
3. **Delivery operations:** delivery duration and lateness by seller/customer geography and order status.
4. **Customer experience:** review score trends alongside delivery performance, with caveats about historical and anonymized data.

The report should include clear date filters, descriptive titles, metric definitions, accessible color choices, and a compact “how to use this report” note. The final case study should include screenshots, a short walkthrough, the data model, and a few findings supported by the data. Do not present planned findings as results before analysis is complete.

## Portfolio roadmap

Use this project as the first of three focused case studies. Each should solve a distinct business problem and show the brief, data model, finished report, metric definitions, and a short explanation of decisions or findings.

1. **E-commerce operations (this project):** sales and delivery performance using Olist's public data.
2. **Sales pipeline:** lead conversion, pipeline value, and rep performance using a clearly labeled sample CRM dataset.
3. **Finance or service operations:** budget versus actuals, cash flow, or support response times using a synthetic or permissively licensed dataset.

For each, publish a concise case study with: business problem, audience, data sources, modeling and data-quality choices, report screenshots, key measures, insights, limitations, and a demo or downloadable sample where licensing allows. Never include client data or credentials in a public portfolio.

## Getting first client work

- Start with a narrow offer, such as “I build a Power BI sales dashboard from your existing Excel or CSV exports.”
- Show the finished report and explain the business decisions it supports; screenshots alone do not show how the data was prepared or whether the metrics are trustworthy.
- Use a short discovery checklist: business questions, data sources and sample files, metric definitions, report audience, refresh frequency, Power BI licensing/access, and who will maintain it.
- Agree on scope, assumptions, access, deliverables, revisions, and handoff before starting. Quote after reviewing sample data and requirements rather than relying on a generic rate estimate.
- Build credibility with a polished README, a brief demo video, and a one-page case study for each completed project.

## Build plan

1. **Project foundation (current):** define the use case, audience, source, scope, and KPIs.
2. **Data setup:** download the Olist CSV archive, inspect the files and schemas, and keep source data out of Git.
3. **Power Query:** clean, combine, type, and document the transformations inside Power BI.
4. **Model and measures:** create relationships, a calendar table, and validated DAX measures.
5. **Report design:** build the overview, sales, delivery, and customer experience pages.
6. **Delivery polish:** document refresh steps, data assumptions, metric definitions, screenshots, findings, and an accurate resume bullet.

## Definition of done

A reviewer can follow the setup guide, load the Olist files into Power BI, inspect the Power Query transformations and model, and review the resulting report. The repository explains where to obtain the dataset, how to refresh the report, what each published metric means, and which limitations apply. The public portfolio materials clearly distinguish completed work from planned work.

## Source and access

The dataset is available on [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). Kaggle may require an account and acceptance of its dataset terms. The archive is not committed to this repository; download it to the ignored `data/raw/` folder described in the [Power BI build guide](./power-bi/BUILD_GUIDE.md).
