# Introduction

# Key Components
Wrangler is a containerized app that supports ETL jobs. For such it comprises:
1. app.cfg
1. Data
1. DB
1. Logs
1. Modules
1. Notebooks

## app.cfg

## Data
### Sample data
The sample_data folder contains data that was tried with the template notebooks

## DB (database)

## Logs

## modules

### OTA (Online Travel Agency)

## Notebooks
The notebooks are templates that can be extended for any use case. Each notebook is designed to be used with the wrangler package classes.

# Setting up an ETL Process
* An ETL process requires an _airflow_ `mydagfile.py` file in the `./airflow_home/dags` folder
* The dag file should be developed to invoke `module` specific class methods
* Any small text files can be stored in the `wrangler/data` folder for each module
* Unstructured larger files will be stored in either an S3 bucket or NoSQL DB
* Structured data files will be stored in a relational database such as Postgres
