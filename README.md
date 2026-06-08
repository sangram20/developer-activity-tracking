# Developer Activity Tracking with ETL Pipelines

## Overview

Developer Activity Tracking with ETL Pipelines is an end-to-end data engineering solution built using GitHub APIs, Databricks, PySpark, and Delta Lake to track developer activities, repositories, commits, pull requests, and contributions.

The project implements a **Bronze-Silver-Gold Medallion Architecture** for scalable data processing and analytics. Automated Databricks Jobs and ETL Pipelines ingest and transform GitHub activity data, while interactive dashboards provide actionable insights into developer productivity, repository performance, contribution trends, and engineering metrics.

---

## Architecture

### Technology Stack

- **GitHub REST APIs** – Data Source
- **Databricks** – Data Processing Platform
- **PySpark** – Distributed Data Processing
- **Delta Lake** – Lakehouse Storage
- **Unity Catalog** – Data Governance
- **Databricks Jobs & Pipelines** – Workflow Automation
- **Databricks SQL Dashboards** – Data Visualization

### Medallion Architecture

```text
GitHub API
     │
     ▼
 Bronze Layer (Raw Data)
     │
     ▼
 Silver Layer (Cleaned & Transformed Data)
     │
     ▼
 Gold Layer (Business KPIs & Analytics)
     │
     ▼
 Dashboards & Reports
```

---

## Project Features

### Developer Activity Analytics
- Track commits by developer
- Monitor merged pull requests
- Calculate developer productivity scores
- Analyze active contribution days
- Categorize engineering work types

### Repository Analytics
- Repository activity trends
- Contributor analysis
- Open pull request tracking
- Bus factor analysis
- Repository performance monitoring

### Data Engineering Features
- Automated GitHub API ingestion
- Incremental ETL processing
- Bronze-Silver-Gold data modeling
- Delta Lake storage optimization
- Scheduled Databricks workflows

---

## Data Pipeline Workflow

The solution automates data ingestion and processing using Databricks Jobs and Pipelines.

### Pipeline Tasks

![Pipeline Tasks](images/Scheduled%20Tasks.png)

**Figure 1:** Databricks ETL workflow consisting of:
- **Github_Ingestion** task for collecting GitHub activity data.
- **Pyspark_processing** task for transforming and enriching data using PySpark.

---

## Data Storage Structure

The project follows a Medallion architecture using Delta Lake tables.

![Catalog Storage](images/Catlog%20DB%20Storage.png)

**Figure 2:** Unity Catalog storage organization showing Bronze, Silver, and Gold layers for structured data management.

---

## Pipeline Execution Monitoring

Pipeline runs are scheduled and monitored through Databricks Jobs.

![Pipeline Runs](images/Pipeline%20Runs.png)

**Figure 3:** Successful scheduled pipeline executions with runtime monitoring and task status tracking.

---

## SQL Transformation & KPI Generation

Business KPIs and analytical datasets are generated using SQL transformations.

![Visualization Queries](images/Visualization%20Queries.png)

**Figure 4:** SQL query used to calculate developer productivity metrics and generate dashboard-ready datasets.

---

## Dashboard 1: Developer Activity Dashboard

The Developer Activity Dashboard provides detailed insights into individual contributor performance and productivity.

![Developer Activity Dashboard](images/Developer%20Activity%20Dashboard.png)

**Figure 5:** Developer analytics dashboard displaying:
- Developer Score Leaderboard
- Productivity Metrics
- Commit Activity Trends
- Work Category Distribution
- Repository Contribution Analysis

### Key Metrics
- Developer Score
- Total Commits
- Merged Pull Requests
- Active Days
- Work Type Distribution

---

## Dashboard 2: Repository Behaviour Dashboard

The Repository Behaviour Dashboard focuses on repository-level analytics and engineering health metrics.

![Repository Behaviour Dashboard](images/Repository%20Behaviour%20Dashboard.png)

**Figure 6:** Repository analytics dashboard displaying:
- Trending Repositories
- Total Commits
- Active Contributors
- Open Pull Requests
- Activity Trends
- Bus Factor Analysis
- Work Category Breakdown

### Key Metrics
- Repository Commit Volume
- Active Contributors
- Open PR Count
- Contributor Dependency Risk
- Repository Activity Trends

---