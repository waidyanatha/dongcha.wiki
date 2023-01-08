# Introduction
The package builds on [pyspark database read/write](https://medium.com/@usmanazhar4/how-to-read-and-write-from-database-in-spark-using-pyspark-150d39cdbb72) features. It supports any RDBMS such as Postgresql, MySQL, MS SQL Server, etc. It has been tested for _postgresql_. An implementation requires defining the:
1. database connection parameters in the _utils config_ file; namely, ```app.cfg``` ```[DATABASE]``` section
1. pyspark session parameters with the relevant _utils config_ file; i.e., ```app.cfg``` ```[SPARK]``` section
1. necessary JAR files for the respective RDBMS are made available in the ```$SPARK_HOME/jars/``` folder.
See below for more details.

The package features include
1. Function to CRUD a database using two ways
   a. _dbTable_ - defining the schema and table name
   a. _query_ - defining an SQL query; such as with multiple tables _join_ and _where_ statements
1. Data cleansing and enrichment functions
   a. imputation - to use mean, median, or mode to fill in missing data
   a. count nulls - column-wise count the number of null cells

# APP.CFG
The necessary parameters for the two config sections are discussed below.

## Database config settings
```
    [DATABASE]
    #--database types: mysql, postgresql (default: postgres)
    dbtype = PostgreSQL
    #--hostIP default 127.0.0.1
    dbhostip = 127.0.0.1
    #--port default 5432
    dbport = 5432
    #--database driver
    #  postgresql for apache spark: 'org.postgresql.Driver'
    dbdriver = org.postgresql.Driver
    #--database name
    dbname = mydbname
    #--schema name
    dbschema = mydbschema
    #--username and password to connect
    #  default db_user=postgres, db_pswd = postgres
    dbuser = mydbuser
    dbpswd = mydbpswd
```
## Spark config settings
### Prerequisits
* install and setup spark: https://computingforgeeks.com/how-to-install-apache-spark-on-ubuntu-debian/
* also install findspark by running >>> python3 -m pip install findspark

```
    [SPARK]
    #--settings to connect to the database to perform work loads '''
    # $SPARK_HOME directory
    homedir = /opt/spark/
    # $SPARK_HOME/bin directory
    bindir = /opt/spark/bin
    # spark config type; default spark.jars
    config = spark.jars
    #  to download Postgres JDBC drivers: https://jdbc.postgresql.org/
    jardir = /opt/spark/jars/postgresql-42.5.0.jar
    # master can be local[*], mesos, or yarn
    master = local[1]
    # partitions can be any number based on the number of clusters and cores
    partitions = 2
    # default format is jdbc
    format = jdbc
    # savemode can be append or overwrite
    savemode = Append
```

# Setting Class Properties
There are two ways to set the class properties
1. Passing the property values to the CRUD function as key value pairs
1. Simply using the _setter_ function of the property; e.g. ```clsDB.dbType = 'postgresql'```