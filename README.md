# Cloud-Native Retail Analytics Platform using BigQuery & Cloud Run

This project demonstrates an end-to-end cloud analytics workflow using Google Cloud Platform. It uses BigQuery for SQL-based analysis, Looker Studio for dashboards, and a Flask web service deployed on Cloud Run to display query results through a simple web interface.

## Business Problem

Retail teams need quick access to profitability and product return insights. This project answers two business questions:

1. Which product categories generate the highest revenue and profit?
2. Which products have the highest return rates and may require further review?

## Solution Overview

The solution follows this workflow:

Raw retail data → BigQuery SQL queries → Looker Studio dashboards → Flask API → Docker container → Cloud Run deployment

## Tools & Technologies

- Google Cloud Platform
- BigQuery
- Cloud Run
- Cloud Build
- Cloud Storage
- Looker Studio
- Python
- Flask
- SQL
- Docker

## Key Features

- Product category revenue and profit analysis
- Product return-rate analysis
- Interactive Looker Studio dashboards
- Flask routes for `/`, `/profit`, and `/returns`
- Dockerized application deployment
- Serverless hosting using Google Cloud Run

## Project Outputs

The repository includes:

- Final coursework report in `report/`
- Dashboard PDF in `dashboard/`
- Screenshots of BigQuery, Looker Studio, Flask app, Dockerfile, and Cloud Run deployment in `screenshots/`
- Project summary in `docs/`

## Screenshots

### Revenue & Profit Dashboard

![Revenue and Profit Dashboard](screenshots/retail-dashboard-profit.png)

### Return Rate Dashboard

![Return Rate Dashboard](screenshots/return-rate-dashboard.png)

### Cloud Run Home Page

![Cloud Run Home](screenshots/cloud-run-home.png)

### Product Profit API Output

![Product Profit API](screenshots/product-profit-api.png)

### Product Return API Output

![Product Return API](screenshots/product-return-api.png)

## Skills Demonstrated

- Cloud analytics engineering
- SQL query design
- Dashboard development
- API development with Flask
- Docker containerization
- Cloud Run deployment
- Business intelligence reporting
- Translating data outputs into business insights

## Note

The original implementation was completed in Google Cloud Shell as part of MSc Data Science coursework. This repository contains the final report, dashboard output, deployment evidence, API screenshots, and project documentation.