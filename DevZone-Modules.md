# Introduction
The app modules follow a strict structure. Developers must follow the structure to ensure coherence across the app as well as the rezaware platform. We describe the know how for managing app modules

# Hierarchy
App |<br>
------ Modules |<br>
----------------- Entities |<br>
---------------------------- Functions |<br>
---------------------------------------- -Packages<br>

The applicable module entities and functions must be defined in the _app.cfg_ file. They are defined in the [MODULES] section. 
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
