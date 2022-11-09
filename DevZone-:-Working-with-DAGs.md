# Introduction
Directed Acyclic Graph (DAG) files define the scheduled tasks to be performed by [Apache Airflow](https://airflow.apache.org/). 

# How to write a DAG file 

## Standard practice
* Any of the Apps: Mining, Wrangler, and Visuals can have their own set of DAGs. 
   * The DAG files will be managed in each App's ```App/dags``` folder. For example ```wrangler/dags/ota/scraper```
* We will have a process that will:
   * copy each App's DAG files to the airflow dag folder, typically in ```~/airflow/dags```,
   * resembling the same folder structure as maintained in the ```App/dags``` folder structure
   * for example, ```wrangler/dags/ota/scraper/otaAirlineScraper.py``` will be copied to ```~/airflow/dags/ota/scraper/otaAirlineScraper.py```
* Ideally, each DAG file should perform a single module entity and functional package-related tasks.
* Complicated multiple-module entity and functional package-related scheduled tasks should be broken down to manageable smaller DAGs that are interlinked
* The DAG files are stored and managed the same way as module entities and functional package folder structure
``` app/dags/entity/function/somefile.dag```
* A DAG should only use class methods defined in a ```app/module/entity/function/package.py``` class
* Before creating a DAG file:
   * use a notebook to emulate the DAG functions,
   * thereafter, transfer the function calls to the DAG file
   * any modifications to the DAG file should be first tested using the associated Notebook

# Typical sections of a DAG

