# Enterprise Grid  Analysis

## Objective
This project builds a robust log-parsing pipeline that ingests raw, unstructured infrastructure logs, extracts structured events, cleans timestamps, flags malformed rows, semantically maps failure categories, and visualizes infrastructure instability patterns.

## Architecture / Workflow
- `Regex` is used for line-by-line ingestion and field extraction from the raw log stream.
- `Pandas` is used for timestamp parsing, time-series cleaning, malformed-row tracking, aggregation, and semantic mapping from raw proxy events into energy-style fault classes.
- `Matplotlib` is used to visualize alert clustering over time, root-cause fault concentration, and monthly severity drift.

## Proxy Data Note
Due to the restricted and often classified nature of real grid SCADA and telemetry logs, this pipeline was engineered using a proxy dataset of unstructured server logs. The raw server events were semantically mapped to simulate energy infrastructure faults such as sensor disconnects, telemetry access failures, gateway communication issues, and component boot failures.

Proxy dataset attribution: Nada Makram.

## Key Insights
- The pipeline parsed `52,004` structured rows and rejected `4,478` malformed rows, yielding a structured parse rate of `92.07%`.
- `error` was the dominant severity class across the dataset, indicating a fault-heavy operating profile rather than mostly low-risk warning noise.
- `ERR_SENSOR_DISCONNECT` was the dominant proxy fault category with `20,861` occurrences, making it the primary driver of simulated infrastructure instability.
- The next largest failure drivers were `WARN_TELEMETRY_ACCESS_BLOCKED` with `6,745` events and `WARN_EDGE_GATEWAY_COMMS` with `4,349` events.
- Operational pressure peaked on `2005-11-29`, and the busiest alert hour was `03:00`.

![Root Cause Analysis](images/root_cause_chart.png)

## Quick Start
To reproduce this analysis locally:
1. Clone the repository: `git clone [your-repo-link]`
2. Create a virtual environment: `python -m venv venv`
3. Install dependencies: `pip install -r requirements.txt`
4. Execute the Jupyter Notebook: `jupyter notebook notebooks/enterprise_log_analysis.ipynb`

## Repository Contents
- `data/Apache.log.csv`: raw proxy dataset used for the analysis.
- `images/root_cause_chart.png`: exported root-cause visualization embedded in the README.
- `notebooks/enterprise_log_analysis.ipynb`: end-to-end notebook for parsing, cleaning, semantic mapping, and visualization.
