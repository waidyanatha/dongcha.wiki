# rezWARE APPs

## There are five key apps:
1. Utils - a standard and reusable set of abstract classes and methods that support other apps  
1. Mining - applies various AI/ML models on the curated data to generate warehouses
1. Visualization - analytic tools and objects for visualizing the curated data 
1. Wrangler - the leading ETL facilitator for retrieving and extending data for analytics
1. Datamart - for external entities to integrate into the rezaware offered curated data streams

### Additionally there are the:
* INSTALLER - that house the setup scripts
* README - with a quick intro to rezaware and installation instructions
* requirements.tx - with the necessary and sufficient libraries
* rezaware.py - the main set of classes for configuring and initializing an instance

## Each app follows a common structure with:
* Modules - that are domain and sector-specific packages with classes and methods
* Data - an associated folder structure that harmonizes with the modules for storing input, output, and temporary data
* DB (database) - stores all module-wise SQL scripts for creating database schemas, tables, views, and functions
* Dags - are module and workflow specific scheduler files for running various pipelines
* Logs - a folder structure that follows the modules hierarchy for storing package-wise logs
* Notebooks - are used for experimenting the workflows of the module and requirement-specific pipelines.

## Supplementary
*  

# Class authoring standards

## Setting environment variables
The developer should exercise three options for setting environment variables in a class
1. Default value defined the class header; for example `___logs___ = ~/myworkspace/wrangler/logs/modules/somemodule`
1. Passing the absolute path a `**kwargs``` when invoking the class `kwargs['LOGS_PATH'] = ~/myworkspace/wrangler/logs/modules/somemodule`
1. Defining in `apps.cfg` in the section `[LOGGER]` with two variables `logPath = logs/modules/ota/` and `logFile = app.log`

The order of preference for assigning the<br> 
`''' set default logs path '''` <br>
`self.logPath = os.path.join(self.rootDir,__logs_path__)` <br>
`''' try kwargs, replace logs path if defined '''` <br>
`if "LOGS_PATH" in kwargs.keys():` <be>
> `self.logPath = kwargs['LOGS_PATH']` <br>
`else:` <br>
> `''' next try app.cfg, if defined'''` <br>
> `try:` <br>
>> `self.logPath = os.path.join(self.rootDir,config.get('LOGGING','LOGPATH'))`<be>

> `except:`<br>
>> `pass`<br>


# Three core classes
1. [Data Wrangler](#/wrangler) for ETL
2. Data Mining (AI/ML) for BI
3. Visual Analytics for BI

