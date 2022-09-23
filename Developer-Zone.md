# Class authoring standards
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

