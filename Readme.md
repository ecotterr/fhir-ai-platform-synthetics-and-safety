# FHIR as an AI Platform

Classification algorithms on structured and time-series data:
* Readmissions predictions
* Diabetes onset predictions
* Mortality risk stratification

Unsupervised learning for clustering:
* Clustering phenotypes

RAG based architectures for vectorized or unstructured data
* Clinical trial cohort builder

# 1. Simulating patient universes

Build a 1000 patient dataset with Synthea:
` java -jar .\synthea-with-dependencies.jar --exporter.fhir.use_us_core_ig true -p 1000 -s 21 Massachusetts`


python -m venv .venv
.\.venv\Scripts\Activate.ps1
python.exe -m pip install -U pip
