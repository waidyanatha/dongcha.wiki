# Introduction

The **_wrangler_** app is instrumental to ETL tasks. 
* Extracts or streams data, of various formats, from any source; mainly using [[utils/etl/loads|App-:-Utilities#load]] apache spark workloads
   * spark file workloads (e.g., csv,txt,pdf,json)
   * spark RDBMS workloads (e.g., postgres,mysql,etc)
   * spark NoSQL workloads unstructured data (mongoDB,couchDB,etc)
* Transforms the data, using [[utils/etl/transform|App-:-Utilities#transform]] into a format that makes domain and functional sense. 
   * The data is extracted and stored in a cleansed and raw form. 
   * raw data is further cleaned, transformed, cataloged, and historically achieved. 
   * historic data is available for further curation and use for [[data mining|App-:-Mining]] (AI/ML), [[visual analytics|App-:-Visuals]], and [[datamart|App-:-Datamart]] services.
* The ETL processes are, usually, [[automated with airflow|DevZone-:-AirFlow-Automation]] using [[dag files|DevZone-:-Working-with-DAGs]].