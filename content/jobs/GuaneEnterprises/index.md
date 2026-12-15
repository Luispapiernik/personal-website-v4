---
date: '2022-06-14'
title: 'Backend Developer'
company: 'Guane Enterprises'
location: 'Medellín, CO'
range: 'Feb 2021 - Mar 2022'
url: 'https://guane.com.co/'
---

- Main developer of the Selenium bots (about 60% of their commits) that pulled live ocean-freight quotes from the CMA CGM, Hapag-Lloyd and MSC portals, part of a FastAPI/Celery/Redis microservice platform on Kubernetes (GCP) for a logistics-software client.
- Made quoting faster by reusing browser sessions instead of opening a browser and logging in per request (long-lived drivers, warm workers, saved cookies); fixed a race condition between the status-trigger service and the API; added multi-container quoting end to end.
- Built and automated PySpark ETL pipelines on GCP (Dataproc, BigQuery, Pub/Sub, Cloud Functions) that processed bank portfolio files for debt-collection campaigns; sole developer of one bank's pipeline, end to end.
- Ran Spark clusters on demand, recorded every generated file per run for traceability, and validated output with dataframe diffs against reference data.
