# Heineken Power Apps Data Quality Workflow

Synthetic-data learning project for interview preparation. Domain focus: Power Apps approval workflow, data quality checks and stakeholder reporting. Built to practise industry structure: ingestion, validation, KPI modelling, forecasting or scoring, anomaly detection, monitoring, tests and documentation. No real company data is used and no production claim is made.

## Architecture

```mermaid
flowchart LR
  A[Synthetic source records] --> B[Schema and quality gate]
  B --> C[Clean validated dataset]
  C --> D[KPI and domain metrics]
  C --> E[Forecast or scoring layer]
  C --> F[Anomaly and drift monitoring]
  D --> G[Stakeholder report]
  E --> G
  F --> H[Alert review queue]
```

## Features and KPIs

- Features: submissions, approved, errors, cycle_hours, stakeholders
- KPIs: approval_rate, error_rate, cycle_time, adoption
- Validation rejects duplicate ids, missing values and negative measures.
- Exponential smoothing forecast with mean absolute error band.
- Z-score anomaly detection and split-half drift monitoring with alert threshold.

## Demo metrics (synthetic)

| Metric | Value |
|---|---|
| Valid records | 240 |
| Completeness | 1.0 |
| Forecast MAE | 5.51 |
| Drift | 0.0087 |
| Anomalies flagged | 0 |

## Run

```bash
python3 main.py
python3 -m unittest -v
```

## Monitoring and next steps

Track completeness, KPI movement, forecast error and drift weekly. In production this design maps to scheduled pipelines, warehouse tables, dashboard semantic models, alerting and human review of flagged cases. Next steps would be real source connectors, backtesting on held-out periods and stakeholder KPI sign-off.
