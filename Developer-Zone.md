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
`if "LOGS_PATH" in kwargs.keys():` <br>
&nbsp;&nbsp;&nbsp;`self.logPath = kwargs['LOGS_PATH']` <br>
`else:` <br>
&nbsp;&nbsp;&nbsp;`''' next try app.cfg, if defined'''` <br>
&nbsp;&nbsp;&nbsp;`try:` <br>'
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`self.logPath = os.path.join(self.rootDir,config.get('LOGGING','LOGPATH'))`<br>
&nbsp;&nbsp;&nbsp;`except:`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`pass`<br>


# Three core classes
1. [Data Wrangler](#/wrangler) for ETL
2. Data Mining (AI/ML) for BI
3. Visual Analytics for BI

