# Introduction
The app modules follow a strict structure. Developers must follow the structure to ensure coherence across the app as well as the rezaware platform. We describe the know-how for managing app modules

# App Hierarchy

| app | -- has -- | modules | -- have -- | entities | -- have -- | functions | -- have -- | packages |

App |<br>
------ Modules |<br>
------------------ Entities |<br>
----------------------------- Functions |<br>
--------------------------------------------Packages<br>

## APP.CFG
The ___app.cfg___ file follows the python [ConfigParser](https://docs.python.org/3/library/configparser.html) taxonomy. Each app's (datamart, mining, utils, visuals, & wrangler) configuration information is described in this file. Information from the app.cfg will be copied into individual module functions ___app.ini___ files. Thereby, bringing deployment-independent coherence for all the packages to function easily. The relevant sections are discussed in the section below.  

#### [MODULES]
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

#### [DATASTORE]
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

#### [LOGGER]
All logging parameters are defined here. 
```
#--directory path to store logs
#  defaulat logs/
Path = logs/
File = app.log
#--logging level to set DEBUG, ERROR, WARNING, INFO
Level = DEBUG
#--append or write over the logs
#  default: 'a' to append, 'w+' to overwrite 
Mode = w+
#--loggin format
#  default: %(asctime)s - %(name)s - %(levelname)s - %(message)s'
# logFormat = %(asctime)s - %(name)s - %(levelname)s - %(message)s
Format = asctime,name,levelname,message
```
