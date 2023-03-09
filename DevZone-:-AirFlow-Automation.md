# Introduction

# Setting up an ETL Process
* An ETL process requires an _airflow_ `mydagfile.py` file in the `./airflow_home/dags` folder
* The dag file should be developed to invoke `module` specific class methods
* Any small text files can be stored in the `wrangler/data` folder for each module
* Unstructured larger files will be stored in either an S3 bucket or NoSQL DB
* Structured data files will be stored in a relational database such as Postgres