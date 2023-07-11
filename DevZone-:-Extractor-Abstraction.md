# Introduction
The extractor module is specific to data extraction from exterior data sources. It utilizes the sparkNoSQLwls to store and retrieve data source information. An object may use the read and write functions to interact with the nosql database to:
1. read a realm specific data feed URI
1. write (insert or update) a new realm specific data feed URI
1. build a list of data feeds using a dictionary of parameters

## Data Model
The data follows a structure of JSON or DICT. The data model builds on the concepts or a _**Realm**_ and _**URI**_. 

### Realm
The realm has mandatory and optional key values. _**Note**_    all values are restricted to alpha numeric values and any special characters will be stripped off
1. _name_ - [mandatory] a unique identifier that may relate to a functional class or module
   * e.g., "name" : 'OTA'. 
   * The lowercase value is used as the leading prefix of the NoSQL database name; unless otherwise, specified with an alternate database name
1. _sector_ - [optional] a unique identifier that may relate to the sector the or class of data 
   * e.g., "sector" : 'Transport'
   * The lowercase value is used as the subsequent prefix to the leading prefix of the NoSQL database name; unless otherwise, specified.
1. _entity_ - [mandatory] a unique identifier that may relate to a functional entity of the class or module
   * e.g., "entity" : 'Airline',
   * The lowercase value is used as leading prefix of the NoSQL database collection name.
1. _function_ - [optional] a unique identifier that may relate to the function (scope) the data realm offers
   * e.g., "function":'Booking',
1. _supplier_ - [optional] a unique identifier that relates to the name of the data supplier
   * e.g., "supplier":'kayak'
   * The lowercase value is used as the subsequent prefix to the leading prefix of the NoSQL database collection


