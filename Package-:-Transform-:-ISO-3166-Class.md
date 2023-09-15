```from rezaware.modules.etl.transform import isoAlphaCodes as iso```

# Introduction

The transformation package offers functions to find and reverse engineer [ISO 3166 country and subdivision codes](https://www.iso.org/iso-3166-country-codes.html).

# Functions

## Get ISO Country Codes

Augments columns with the requested ISO codes.
```
   get_iso_3166(
      data : any,    # any dataset that can be transformed into pyspark DataFrame
      t_iso: dict,   # dictionary defining the transformation
   )
```
* The input dataset must be one that can be converted to a pyspark DataFrame
* The Transformation dictionary must indicate
   * whether it is _**COUNTRY**_ (3166-1) or _**SUBDIV**_ (3166-2) transformation
   * specify the attribute name key: _**ATTRNAME**_ along with the column name
   * indicate the the requested _**TRANSFORMATION**_ with a dictionary; where the _key_: _**ALPHA2**_, _**ALPHA2**_, _**UN**_, _**CODE**_ is the transformation and the _value_ is the return results column name 
* Example:
```
  t_iso={   
     "COUNTRY": {
         "ATTRNAME" : 'the_country',
         "TRANSFORM" : {
             "ALPHA2" : 'country_3166_alpha2',
             "ALPHA3" : 'country_3166_alpha3',
             "UN" : 'country_un_code'
         }
     },
  }
```
* Return the results in the columns (if specified, else in default columns)
```
     the_country | country_3661_alpha2 | country_3661_alpha3 | country_un_code
     Egypt       | EG                  | EGY                 | 818
```
