# Key Components
Wrangler has ___five___ key classes and affiliated methods:
1. Import
1. Stats
1. Clean
1. Enrich
1. Export

## Notebooks
The notebooks are templates that can be extended for any use case. Each notebook is designed to be used with the wrangler package classes.

## Sample data
The sample_data folder contains data that was tried with the template notebooks


# Setting up an ETL Process
* An ETL process requires an _airflow_ `mydagfile.py` file in the `./airflow_home/dags` folder
* The dag file should be developed to invoke `module` specific class methods
* Any small text files can be stored in the `wrangler/data` folder for each module
* Unstructured larger files will be stored in either an S3 bucket or NoSQL DB
* Structured data files will be stored in a relational database such as Postgres
