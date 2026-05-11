# NorthStar Urban Mobility and Logistics Analytics

This repository contains the notebook-based database and analytics work for the NorthStar Urban Mobility and Logistics coursework. The project analyses delivery performance, failed and delayed orders, complaints, app events, hub performance, vehicle status, incidents, data quality issues, MongoDB data modelling, PyMongo CRUD operations, aggregation pipelines, and query optimisation using indexes and explain plans.

## Project Purpose

NorthStar operates a mobility and logistics service where operational data is spread across customers, orders, deliveries, hubs, vehicles, incidents, complaints, and app events. This project uses Python, R, SQL in R, and MongoDB to convert those fragmented datasets into report-ready evidence for business decision-making.

The analysis focuses on:

1. identifying missing and inconsistent data;
2. measuring delivery, complaint, incident, vehicle, hub, and app performance;
3. using SQL inside R for grouped business queries;
4. applying R and Python visual analytics;
5. designing and using a MongoDB NoSQL database;
6. demonstrating PyMongo CRUD and aggregation;
7. testing query optimisation using indexes and explain plans.

## Assessment Evidence Map

| Coursework area | Main evidence |
|---|---|
| SQL in R | [notebooks/02_sql_in_r_and_r_analytics.ipynb](notebooks/02_sql_in_r_and_r_analytics.ipynb) |
| R analytics and visualisation | [notebooks/02_sql_in_r_and_r_analytics.ipynb](notebooks/02_sql_in_r_and_r_analytics.ipynb) |
| Python data processing and analytics | [notebooks/01_python_data_processing.ipynb](notebooks/01_python_data_processing.ipynb) |
| MongoDB development | [notebooks/03_mongodb_development.ipynb](notebooks/03_mongodb_development.ipynb) |
| PyMongo CRUD operations | [notebooks/03_mongodb_development.ipynb](notebooks/03_mongodb_development.ipynb) |
| MongoDB aggregation pipelines | [notebooks/03_mongodb_development.ipynb](notebooks/03_mongodb_development.ipynb) |
| Query optimisation and indexing | [notebooks/04_query_optimisation_indexes.ipynb](notebooks/04_query_optimisation_indexes.ipynb) |
| Report tables, charts, and summaries | [output](output/) |

## Repository Structure

```text
northstar-urban-mobility-analytics/
|
|-- README.md
|-- .gitignore
|
|-- data/
|   |-- northstar_dataset/
|       |-- app_events.csv
|       |-- complaints.csv
|       |-- customers.csv
|       |-- data_dictionary.csv
|       |-- deliveries.csv
|       |-- drivers.csv
|       |-- hubs.csv
|       |-- incidents.csv
|       |-- orders.csv
|       |-- vehicles.csv
|       |-- README.txt
|
|-- notebooks/
|   |-- 01_python_data_processing.ipynb
|   |-- 02_sql_in_r_and_r_analytics.ipynb
|   |-- 03_mongodb_development.ipynb
|   |-- 04_query_optimisation_indexes.ipynb
|
|-- output/
|   |-- chart_files_manifest.txt
|   |-- mongodb_01_collection_counts.csv
|   |-- mongodb_02_delivery_status_aggregation.csv
|   |-- mongodb_03_complaints_by_type_aggregation.csv
|   |-- mongodb_04_customer_case_sample.txt
|   |-- mongodb_findings_summary.txt
|   |-- optimisation_01_query_workload_and_indexes.csv
|   |-- optimisation_02_before_index_explain.txt
|   |-- optimisation_03_after_index_explain.txt
|   |-- optimisation_04_index_list.csv
|   |-- optimisation_05_hub_aggregation_result.csv
|   |-- optimisation_findings_summary.txt
|   |-- python_01_dataset_file_summary.csv
|   |-- python_02_missing_values.csv
|   |-- python_03_zone_cleaning_summary.csv
|   |-- python_04_kpi_summary.csv
|   |-- python_05_hub_performance.csv
|   |-- python_06_vehicle_maintenance_impact.csv
|   |-- python_07_app_event_performance.csv
|   |-- python_08_delivery_status_chart.png
|   |-- python_09_complaints_by_type_chart.png
|   |-- python_10_hub_not_ontime_chart.png
|   |-- python_11_vehicle_maintenance_chart.png
|   |-- python_12_app_event_success_chart.png
|   |-- python_chart_01_delivery_status.png
|   |-- python_chart_02_complaints_by_type.png
|   |-- python_chart_03_not_ontime_by_hub.png
|   |-- python_chart_04_vehicle_maintenance_impact.png
|   |-- python_chart_05_app_event_success_rate.png
|   |-- python_findings_summary.txt
|   |-- r_01_sql_service_query.csv
|   |-- r_02_sql_hub_status_query.csv
|   |-- r_03_sql_complaints_by_service.csv
|   |-- r_04_zone_complaint_rate.csv
|   |-- r_05_incident_summary.csv
|   |-- r_06_service_type_chart.png
|   |-- r_07_zone_complaint_rate_chart.png
|   |-- r_chart_01_orders_by_service_type.png
|   |-- r_chart_02_complaint_rate_by_pickup_zone.png
|   |-- r_findings_summary.txt
```

## Notebook Workflow

Run the notebooks in the order below. The case study expects notebook-based analytical work, so Google Colab is the preferred environment.

| Order | Notebook | Runtime | Main work completed |
|---|---|---|---|
| 1 | [01_python_data_processing.ipynb](notebooks/01_python_data_processing.ipynb) | Python | CSV loading, data profiling, missing value checks, zone cleaning, joins, KPI analysis, and Python charts. |
| 2 | [02_sql_in_r_and_r_analytics.ipynb](notebooks/02_sql_in_r_and_r_analytics.ipynb) | R | SQL in R using `sqldf`, R grouped analysis, complaint and incident summaries, and R visualisations. |
| 3 | [03_mongodb_development.ipynb](notebooks/03_mongodb_development.ipynb) | Python | MongoDB Atlas connection, database creation, collection loading, PyMongo CRUD, and aggregation pipelines. |
| 4 | [04_query_optimisation_indexes.ipynb](notebooks/04_query_optimisation_indexes.ipynb) | Python | MongoDB indexes, explain plans, before/after query evidence, and optimisation justification. |

## Dataset Files

The supplied dataset is stored in [data/northstar_dataset](data/northstar_dataset/).

| File | Description |
|---|---|
| [app_events.csv](data/northstar_dataset/app_events.csv) | App event records used to analyse digital journey performance and event success. |
| [complaints.csv](data/northstar_dataset/complaints.csv) | Customer complaint records used to measure complaint type, complaint status, and service issues. |
| [customers.csv](data/northstar_dataset/customers.csv) | Customer master data used for customer-level joins and MongoDB customer case design. |
| [data_dictionary.csv](data/northstar_dataset/data_dictionary.csv) | Dataset field definitions and metadata. |
| [deliveries.csv](data/northstar_dataset/deliveries.csv) | Delivery records used for on-time, delayed, failed, hub, driver, and vehicle analysis. |
| [drivers.csv](data/northstar_dataset/drivers.csv) | Driver reference data used in operational joins. |
| [hubs.csv](data/northstar_dataset/hubs.csv) | Hub reference data used to analyse hub performance. |
| [incidents.csv](data/northstar_dataset/incidents.csv) | Incident records used to analyse operational disruption. |
| [orders.csv](data/northstar_dataset/orders.csv) | Order records used as the main transaction table. |
| [vehicles.csv](data/northstar_dataset/vehicles.csv) | Vehicle reference data used to analyse maintenance and repair impact. |
| [README.txt](data/northstar_dataset/README.txt) | Dataset notes supplied with the coursework data. |

## Output Evidence Index

The [output](output/) folder contains the generated evidence used for report writing. CSV files contain report-ready tables, PNG files contain charts, and TXT files contain selected text outputs from MongoDB and query optimisation work.

### Python Tables and Summaries

| Output | Evidence shown |
|---|---|
| [python_01_dataset_file_summary.csv](output/python_01_dataset_file_summary.csv) | Number of rows and columns in each source CSV file. |
| [python_02_missing_values.csv](output/python_02_missing_values.csv) | Missing value counts used for data quality assessment. |
| [python_03_zone_cleaning_summary.csv](output/python_03_zone_cleaning_summary.csv) | Raw zone labels and cleaned zone mapping evidence. |
| [python_04_kpi_summary.csv](output/python_04_kpi_summary.csv) | Main KPI table for orders, deliveries, late rate, complaints, incidents, and app success. |
| [python_05_hub_performance.csv](output/python_05_hub_performance.csv) | Hub-level delivery performance. |
| [python_06_vehicle_maintenance_impact.csv](output/python_06_vehicle_maintenance_impact.csv) | Vehicle status comparison, including maintenance and repair effect. |
| [python_07_app_event_performance.csv](output/python_07_app_event_performance.csv) | App event success by event type. |
| [python_findings_summary.txt](output/python_findings_summary.txt) | Short Python findings summary for report drafting. |

### Python Charts

| Chart | Evidence shown |
|---|---|
| [python_08_delivery_status_chart.png](output/python_08_delivery_status_chart.png) | Delivery status distribution. |
| [python_09_complaints_by_type_chart.png](output/python_09_complaints_by_type_chart.png) | Complaint type distribution. |
| [python_10_hub_not_ontime_chart.png](output/python_10_hub_not_ontime_chart.png) | Hub not-on-time comparison. |
| [python_11_vehicle_maintenance_chart.png](output/python_11_vehicle_maintenance_chart.png) | Vehicle maintenance and repair impact. |
| [python_12_app_event_success_chart.png](output/python_12_app_event_success_chart.png) | App event success rate by event type. |
| [python_chart_01_delivery_status.png](output/python_chart_01_delivery_status.png) | Alternate report export of delivery status. |
| [python_chart_02_complaints_by_type.png](output/python_chart_02_complaints_by_type.png) | Alternate report export of complaint types. |
| [python_chart_03_not_ontime_by_hub.png](output/python_chart_03_not_ontime_by_hub.png) | Alternate report export of hub performance. |
| [python_chart_04_vehicle_maintenance_impact.png](output/python_chart_04_vehicle_maintenance_impact.png) | Alternate report export of vehicle status effect. |
| [python_chart_05_app_event_success_rate.png](output/python_chart_05_app_event_success_rate.png) | Alternate report export of app event success. |

### R, SQL, and R Chart Outputs

| Output | Evidence shown |
|---|---|
| [r_01_sql_service_query.csv](output/r_01_sql_service_query.csv) | SQL in R service-type query result. |
| [r_02_sql_hub_status_query.csv](output/r_02_sql_hub_status_query.csv) | SQL in R hub and delivery status query result. |
| [r_03_sql_complaints_by_service.csv](output/r_03_sql_complaints_by_service.csv) | SQL in R complaint counts by service. |
| [r_04_zone_complaint_rate.csv](output/r_04_zone_complaint_rate.csv) | Complaint rate by pickup zone. |
| [r_05_incident_summary.csv](output/r_05_incident_summary.csv) | Incident summary by type or severity. |
| [r_06_service_type_chart.png](output/r_06_service_type_chart.png) | R chart showing orders by service type. |
| [r_07_zone_complaint_rate_chart.png](output/r_07_zone_complaint_rate_chart.png) | R chart showing complaint rate by zone. |
| [r_chart_01_orders_by_service_type.png](output/r_chart_01_orders_by_service_type.png) | Alternate report export of service-type chart. |
| [r_chart_02_complaint_rate_by_pickup_zone.png](output/r_chart_02_complaint_rate_by_pickup_zone.png) | Alternate report export of complaint-rate chart. |
| [r_findings_summary.txt](output/r_findings_summary.txt) | Short R findings summary for report drafting. |

### MongoDB Outputs

| Output | Evidence shown |
|---|---|
| [mongodb_01_collection_counts.csv](output/mongodb_01_collection_counts.csv) | MongoDB collection counts after loading data. |
| [mongodb_02_delivery_status_aggregation.csv](output/mongodb_02_delivery_status_aggregation.csv) | Aggregation output for delivery status. |
| [mongodb_03_complaints_by_type_aggregation.csv](output/mongodb_03_complaints_by_type_aggregation.csv) | Aggregation output for complaints by type. |
| [mongodb_04_customer_case_sample.txt](output/mongodb_04_customer_case_sample.txt) | Example customer case document/output. |
| [mongodb_findings_summary.txt](output/mongodb_findings_summary.txt) | Short MongoDB findings summary for report drafting. |

### Query Optimisation Outputs

| Output | Evidence shown |
|---|---|
| [optimisation_01_query_workload_and_indexes.csv](output/optimisation_01_query_workload_and_indexes.csv) | Query workload and index design table. |
| [optimisation_02_before_index_explain.txt](output/optimisation_02_before_index_explain.txt) | Explain-plan output before indexing. |
| [optimisation_03_after_index_explain.txt](output/optimisation_03_after_index_explain.txt) | Explain-plan output after indexing. |
| [optimisation_04_index_list.csv](output/optimisation_04_index_list.csv) | Created index list. |
| [optimisation_05_hub_aggregation_result.csv](output/optimisation_05_hub_aggregation_result.csv) | Hub aggregation result used for optimisation discussion. |
| [optimisation_findings_summary.txt](output/optimisation_findings_summary.txt) | Short optimisation findings summary for report drafting. |
| [chart_files_manifest.txt](output/chart_files_manifest.txt) | Manifest of chart files generated for the report. |

## Chart Preview

### Delivery Status

![Delivery status chart](output/python_08_delivery_status_chart.png)

### Complaints By Type

![Complaints by type chart](output/python_09_complaints_by_type_chart.png)

### Hub Not-On-Time Performance

![Hub not-on-time chart](output/python_10_hub_not_ontime_chart.png)

### R Zone Complaint Rate

![Zone complaint rate chart](output/r_07_zone_complaint_rate_chart.png)

## Google Colab Setup

Use Python runtime for these notebooks:

```text
notebooks/01_python_data_processing.ipynb
notebooks/03_mongodb_development.ipynb
notebooks/04_query_optimisation_indexes.ipynb
```

Install Python packages:

```python
%pip install pandas numpy matplotlib seaborn pymongo dnspython
```

Use R runtime for this notebook:

```text
notebooks/02_sql_in_r_and_r_analytics.ipynb
```

Install R packages:

```r
install.packages(c("sqldf", "dplyr", "ggplot2", "readr"), repos = "https://cloud.r-project.org")
```

Load R packages:

```r
library(sqldf)
library(dplyr)
library(ggplot2)
library(readr)
```

## MongoDB Atlas Configuration

The MongoDB notebooks are designed for a MongoDB Atlas cluster. The database used in the notebook is:

```text
northstar_db
```

For security, MongoDB Atlas credentials should be entered at runtime or stored using Colab Secrets. The repository should not store a real database password.

Recommended runtime password input:

```python
import getpass
ATLAS_PASSWORD = getpass.getpass("Enter MongoDB Atlas password: ")
```