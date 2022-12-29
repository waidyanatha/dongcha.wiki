# Introduction

# Modules

## ETL

### Load

#### AWS S3 workloads
Work In Progress

#### Files Read/Write
The FilesRW gives two simple functions: 
1. Read_data function can read a set of files into the desired `as_type` specified dtype such as dict, dataframe, list, etc
1. Write_data function will write the data of dtype into a file of the desired file format; such as CSV, JSON, TXT, and so on
The file read and write can be from your local HDD or cloud storage. The `storeMode` defines where the data is physically located

The [FilesRW Abstraction](https://github.com/waidyanatha/rezaware/wiki/DevZone-:-Files-RW-Abstraction) describes the implementation details.

#### NoSQL worked loads

#### Spark workloads

### Transform

#### Clean

#### Enrish

## ML
Machine Learning (ML) utilities are common and reusable functional packages. They simply take a dataset and return the results as instructed by the ML class methods.

### Cluster

### DimReduc
Dimensionality Reduction (dimreduc)

### NatLang
Natural Language (NatLang) Processing (NLP) workloads.

### Statistics

### Timeseries


# Packages
1. app.cfg
1. clean
1. enrich
1. nlp
1. sparkwls
1. stat


