# Introduction
A package is a file consisting of classes and methods. A package can be imported and inherited to make use of the methods and properties.

# Standard class elements
1. Default property values
1. Default import packages
1. Properties
1. init() method

## Default property values
There is a mandatory set and you may add any default value
```
##
## Mandatory default environment variables '''
__name__ = "scraperUtils"
__package__ = "scraper"
__module__ = "ota"
__app__ = "wrangler"
__conf_fname__ = "app.ini"
##
## Additional package-specific default values
__bookings_data__ = "hospitality/bookings/"

```

## Default import packages
```
    import os
    import sys
    import logging
    import traceback
    import configparser

```