# Introduction

# Folder Structure

The logs folder structure follows the same as the modules. Simply replace the ___modules___ folder name with ___logs___. This makes it easy to manage and reference logs specific to module entities and functional packages. This level of abstraction allows for implementing a common framework across all apps, module-entity, and functional-package reads and writes. For example:
```
## folder path to entity = ota and function = scraper
wrangler/logs/ota/scaper
```