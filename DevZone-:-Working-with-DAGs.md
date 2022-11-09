# Introduction
Directed Acyclic Graph (DAG) files define the scheduled tasks to be performed by [Apache Airflow](https://airflow.apache.org/). 

# How to write a DAG file 

## Standard practice
* Ideally, each DAG file should perform a single module entity and functional package-related tasks.
* Complicated multiple-module entity and functional package-related scheduled tasks should be broken down to manageable smaller DAGs that are interlinked
* The DAG files are stored and managed the same way as module entities and functional package folder structure
``` app/dags/entity/function/somefile.dag```
* A DAG should only use class methods defined in a ```app/module/entity/function/package.py``` class
* Before creating a DAG file:
   * use a notebook to emulate the DAG functions,
   * thereafter, transfer the function calls to the DAG file
   * any modifications to the DAG file should be first tested using the associated Notebook

