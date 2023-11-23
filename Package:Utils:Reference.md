# Introduction

The _**reference**_ package is designed to handle domain specific system-wide static data; essentially taxonomical (or categorical) lookup data. It is designed to maintain reference data in any form such as in an RDBMS, NoSQL, or File forms.

# Functionality

* export/import reference data from and into structured or semi-structure data files (e.g. JSON, CSV)
* Read/write reference data to be used in the domain specific functionality (e.g. lookup and assign categorical data)

## Class Properties

### data
Set and Get reference data as a apache spark dataframe. A typical dataframe holds the following data elements:
```
    ref_pk   # system generated integer upon insert
    realm    # schema table entity the realm is associated with
    category # a category within the table the lookup is for
    code     # alternate code to the reference value
    value    # the used reference value for the specific category
    description # description about the reference value
    source_uuid # uuid or pk of the record from the data source
    data_source # storage data was taken e.g. S3 folder
    data_owner  # reference to the origin of the data
```

### realm


## Import into DB

## 