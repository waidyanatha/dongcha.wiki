# Introduction

# Folder Structure

The folder structure for data follows the same as the modules. Simply replace the ___modules___ folder with ___data___. This makes it easy to manage and reference module-entity and function-package specific the data. This level of abstraction allows for implementing a common framework across all apps, module-entity, and function-package reads and writes. For example:
```
## folder path to entity = ota and function = scraper
wrangler/data/ota/scaper
```

# filesRW.py
Central to data read and write is the ```utils/modules/etl/load/dataio.py```. It is designed to offer transparency to data read/write from folders and files that are stored in the cloud or local/remote machine's file system.