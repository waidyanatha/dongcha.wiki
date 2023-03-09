# Introduction
The **_wrangler_** app is instrumental to ETL tasks. 
* Extracts or streams data, of various formats, from any source; mainly using [utils/etl/load](https://github.com/waidyanatha/rezaware/tree/master/utils/modules/etl/load) apache spark workloads
   * spark file workloads (e.g., csv,txt,pdf,json)
   * spark RDBMS workloads (e.g., postgres,mysql,etc)
   * spark NoSQL workloads unstructured data (mongoDB,couchDB,etc)
* Transforms the data, using [utils/etl/transform](https://github.com/waidyanatha/rezaware/tree/master/utils/modules/etl/transform) into a format that makes domain and functional sense. 
   * The data is extracted and stored in a cleansed and raw form. 
   * raw data is further cleaned, transformed, cataloged, and historically achieved. 
   * historic data is available for further curation and use for [[data mining|App-:-Mining]] (AI/ML), [[visual analytics|App-:-Visuals]], and [[datamart|App-:-Datamart]] services.
* The ETL processes are, usually, [[automated with airflow|DevZone-:-AirFlow-Automation]] using [[dag files|DevZone-:-Working-with-DAGs]].
 
# Key Components
Wrangler is a containerized app that supports ETL jobs. For such it comprises:
1. [[app.cfg|App-:-Wrangler#appcfg]]
1. [[Modules|App-:-Wrangler#modules]]
1. [[Data|App-:-Wrangler#data]]
1. [[Database|App-:-Wrangler#db-database]]
1. [[Notebooks|App-:-Wrangler#notebooks]]
1. [[Logs|App-:-Wrangler#logs]]

## app.cfg
In the [wrangler app.cfg](https://github.com/waidyanatha/rezaware/blob/master/wrangler/app.cfg) the primarily associated requirements are setting the respective 
* [[modules and packages|DevZone-:-App-Structure#modules]]. 
* Storage configurations
   * [[file storage options|DevZone-:-Files-RW-Abstraction]]
   * [[RDBMS connection paramters|DevZone-:-SQL-DB-Abstraction]]
   * [[NoSQL connection parameters|DevZone-:-NoSQL-Abstraction]]
* [[logging|DevZone-:-Logs-Abstraction]].

## Modules
There are a few domain-specific modules supporting travel and asset management.

### OTA
Associate data ETL processes from OTA (Online Travel Agency) websites. These are either scraped, downloaded, or directly linked through API services. It differs from the processes of getting data directly from the OTA service owner such as a hotel chain or an airline.

### Assets
It's related to economic activities and the ETL processes are associated with financial and tradable items. They range from market trading information of various asset classes. 

#### Import
The import process retrieves data through available APIs offered through asset management and aggregator data portals.

### Events
An event can be either a social or official gathering such as a conference, music festival, interest group, and so on. Additionally, there are newsworthy events, such as natural hazards, political unrest, or market shocks that are relevant to the business. The data ETL processes are designed to support the situational awareness arising from such types of events for making business decisions.


### Property
These are ETL processes specific to property (hotel, BnB, rentals) data that belong to an entity. Therefore, associated functions are specific to a vendor such as a hotel owner or the entity that manages the data from the entity.

#### Scraper
The scraper function currently scrapes OTA data from
* Hotel room booking websites
* Airline booking websites

## Notebooks

## Data
### Sample data
The sample_data folder contains data that was tried with the template notebooks

## DB (database)

## Notebooks
The notebooks are templates that can be extended for any use case. Each notebook is designed to be used with the wrangler package classes.
## Logs


