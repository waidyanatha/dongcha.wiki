# Class authoring standards

## Setting environment variables
The developer should exercise three options for setting environment variables in a class
1. Default value defined the class header; for example `___logs___ = ~/myworkspace/wrangler/logs/modules/somemodule`
1. Passing the absolute path a `**kwargs``` when invoking the class `kwargs['LOGS_PATH'] = ~/myworkspace/wrangler/logs/modules/somemodule`
1. Defining in `apps.cfg` in the section `[LOGGER]` with two variables `logPath = logs/modules/ota/` and `logFile = app.log`

The order of preference for assigning the 
        `''' set default logs path '''`
        `self.logPath = os.path.join(self.rootDir,__logs_path__)`
        `''' try kwargs, replace logs path if defined '''`
        `if "LOGS_PATH" in kwargs.keys():`
            `self.logPath = kwargs['LOGS_PATH']`
        `else:`
            `''' next try app.cfg, if defined'''`
            `try:`
                `self.logPath = os.path.join(self.rootDir,config.get('LOGGING','LOGPATH'))`
            `except:`
                `pass`


# Three core classes
1. [Data Wrangler](#/wrangler) for ETL
2. Data Mining (AI/ML) for BI
3. Visual Analytics for BI

