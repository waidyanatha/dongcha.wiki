# Introduction
The app modules follow a strict structure. Developers must follow the structure to ensure coherence across the app as well as the rezaware platform. We describe the know how for managing app modules

# App Hierarchy
App |<br>
------ Modules |<br>
------------------ Entities |<br>
----------------------------- Functions |<br>
--------------------------------------------Packages<br>

## app.cfg
The ___app.cfg___ file follows the python [ConfigParser](https://docs.python.org/3/library/configparser.html) taxonomy. each app's (datamart, mining, utils, visuals, & wrangler) configuration information is described in this file. In the section below the relevant sections are discussed.  

### [MODULES]
The applicable module entities and functions must be defined in the _app.cfg_ file. They are defined in the ___[MODULES]___ section. 
```
##
## e.g. wrangler/app.cfg
## [MODULES]
## ota = scraper
##
[MODULES]
entity_X = function_X1, function_X2, function_X3
entity_Y = function_Y1
```

### [DATASTORE]
Set the default data storage mode; i.e. local or cloud file system. Furthermore, specifies
the root directory, which is also used to define the AWS Bucket name.
```
#   e.g., mode = AWS-S3-BUCKET & root = rezaware-wrangler-source-code (bucket name)
#   e.g., mode = LOCAL-FS & root = rezaware (directory name rezaware app is in)
mode = local-fs
root = rezaware
```

#### [HOSTS]
Defines the server IP. Required for establishing database and web connections. 
The application hosting location can be replaced with deployed URL.
```
#  default localhost
hostIP = 127.0.0.1
```

#### [DATABASE]
Defines the database connectivity information
```
#--database types: mysql, postgresql (default: postgres)
dbType = postgresql
#--port default 5432
dbPort = 5432
#--database driver
#  postgresql: 'org.postgresql.Driver'
dbDriver = org.postgresql.Driver
#--database name
dbName = rezstage
#--schema name
dbSchema = lakehouse
#--username and password to connect
#  default db_user=postgres, db_pswd = postgres
dbUser = postgres
dbPswd = postgres
```

## Data & Logs
The folder structure for data and logs follows the same as the modules. Simply replace the ___modules___ folder with ___data___ or ___logs___. This makes it easy to manage the data and logs. Moreover, the abstraction allows for implementing a common framework for reading and writing data and logs. For example:
```
## data path
wrangler/data/ota/scaper
## log path
wrangler/logs/ota/scraper
```

