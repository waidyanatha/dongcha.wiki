# Introduction
The extractor module is specific to data extraction from exterior data sources. It utilizes the sparkNoSQLwls to store and retrieve data feed information. An object may use the read and write functions to interact with the nosql database to:
1. write (insert or update) a new realm and context specific data feed URI to an module and entity specific NoSQL DB
1. read a realm and context specific data feed URI from the module and entity specific NoSQL DB
1. construct a list of data feeds using a dictionary of parameters to insert parametric values into the query placeholders
1. execute the data feeds to retrieve the data through scrapping, api calls, or direct url-based downloads

## Data Model
The data follows a structure of JSON or DICT. The data model builds on the concepts or a _**Source**_, **Realm**_, _**Context**_, _**URI**_, and _**Get**_ key/value pair elements. See Appendix A for an example.

### id

A UUID assigned by the NoSQL DB for the respective data feed. It is an [hexadecimal string constructed by the NoSQL engine](https://www.softwaretestinghelp.com/mongodb/objectid-mongodb/) using the ```ObjectID()``` feature. You may use the same method to define an ObjID; else will be **automatically created at the time of inserting the data feed into the NoSQL DB**.

### Source
Mainly defines information about the data source. One such is the data _owner_ and additional elements describing the effective dates of the valid data retrieved from the data feed. Use this section to include a dictionary of key value pairs to describe any qualifying and identifying information about the data source.

#### Example
```
        "source" : {
            "owner" : "kayak.com",   # data ownser unique identifier (i.e., legal entity name)
            "dates": {
                "activated" :'2023-07-07', # optional date the data source is active
                "expires":'2024-0706',     # and inactive period
            }},

```

### Realm
The realm is mandatory and optional key values. _**Note**_    all values are restricted to alpha numeric values and any special characters will be stripped off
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

# Appendix A - Example Feed Dictionary

```
[
    {
        "id" : 'ObjID(9876)',
        "source" : {
            "owner" : "kayak.com",   # data ownser unique identifier (i.e., legal entity name)
            "dates": {
                "activated" :'2023-07-07', # optional date the data source is active
                "expires":'2024-0706',     # and inactive period
            }},
        "context": {
            "summary":'scraping kayak.com airline booking data for HERO', # any set of key value pairs to
            "country":'canada',"scope" : 'national',   # describe, identify, and distinguish the data feed
            },
        "realm":{
            "module" : 'etl', # a unique realm name, db name prefix
            "entity" : 'loader', # db name second prefix
            "package" : 'Airline',   # collection prefix
            "function":'Booking',
        },
        "uri":
        [
            {
            "urn" : "", # urn:ota:transport:airline:booking (IANA)
            "protocol":'https',   # FTP, FTPS, HTTP, TELENET
            "domain" : 'kayak.com',  # https://kayak.com/flights/
            "port" : '',
            "path" : 'flights',
            "query": {
                "expression":'{arrivalPort}-{departurePort}/{flightDate}/1adults?a&fs=cfc=1;bfc=1;transportation=transportation_plane',
                "parameter" :{
                    "arrivalPort" : 'string',
                    "departurePort":'string',
                    "flightDate" : 'date'
                }
            },
            "fragment":''  # https://kayak.com/flights/#number
            },
            {
            "urn" : "", # urn:ota:transport:airline:booking (IANA)
            "protocol":'https',   # FTP, FTPS, HTTP, TELENET
            "domain" : 'kayak.com',  # https://kayak.com/flights/
            "port" : '',
            "path" : 'flights',
            "query": {
                "expression":'{arrivalPort}-{departurePort}/{flightDate}/1adults?a&fs=cfc=1;bfc=1;transportation=transportation_plane',
                "parameter" :{
                    "arrivalPort" : 'string',
                    "departurePort":'string',
                    "flightDate" : 'date'
                }
            },
            "fragments":[]             
            }
        ],
        "get":{
            "method":'download',
            "object":'json'
        } 

    }
]
```