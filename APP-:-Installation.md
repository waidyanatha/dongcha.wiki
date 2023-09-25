# Getting Started

The section describes the basic steps for getting started. Given that rezaware is built on Apache Spark for structured and non-structured data platforms with Python supported libraries, the steps are:

1. Installing the **Prerequisites**
1. **Starting** a new rezaware project
1. Setting up the **app.cfg** configuration files 

# Prerequisites
Current rezaware, depending on the modules used, require [Apache Spark](https://spark.apache.org/), [MongoDB community edition](https://www.mongodb.com/try/download/community-edition), and 9PostgreSQL with PostGIS[(https://postgis.net/). Furthermore, rezaware supports working with localhost, [Amazon Web Services](https://aws.amazon.com/), and [Google Cloud Computing](https://cloud.google.com/) 

```git clone --recurse-submodules --remote-submodules <repo-URL>```

## Apache Spark

We specifically uses [pyspark](https://sparkbyexamples.com/pyspark-tutorial/). Pyspark is not included in the requirements.txt file because when you install Apache Spark and set ``findspark()``` library, it will automatically detect to run between python and py4j class functions for you. At the time of writing these instructions, rezaware was developed and tested with _**apache spark version 3.4**_. 

Follow these instructions to [install apache spark 3.4 with java openJDK](https://www.howtoforge.com/how-to-install-apache-spark-on-debian-11/). Optionally, you may follow the instructions below as well.

1. Follow the instructions to [download apache spark 3.4.1](https://spark.apache.org/downloads.html). Be sure to select version 3.4.1 in the** Choose a Spark release drop down**.
   * A more reliable download: ```wget https://dlcdn.apache.org/spark/spark-3.4.1/spark-3.4.1-bin-hadoop3.tgz``` 
   * You may try the latest version but then you will need to ensure the respective supporting jar files and drivers are installed.
1. Extract and move the entire folder to directory of choice. 
   * untar the compressed file: ```tar xvf spark-3.4.1-bin-hadoop3.tgz```
1. Also rename the folder to a shorted name like ```spark_hadoop_3.4```.
   * rename the folder ```mv spark-3.4.1-bin-hadoop3 spark_hadoop_3```
1. Typically, we place it in the ```/opt/``` folder.
   * move to _/opt/_ folder: ```sudo mv spark_hadoop_3 /opt/```
1. This would also be the value of your ```$SPARK_HOME``` environment variable ($SPARK_HOME='/opt/spark_hadoop_3/'). 
1. Since spark is built on Java, you will need Java running on your machine. 
   * To be safe, install Java sdk and jre ```java --version```. 
   * Current rezaware spark is working with openJDK version 16. [You can follow the same instructions written for openJDK version 17](https://linux.how2shout.com/steps-to-install-openjdk-17-ubuntu-linux-such-as-22-04-or-20-04/) on Unbuntu 22.04 but **change the digits 17 to 16** to get openJDK version 16 running. **CHANGE 17 to 16** to get rezaware tested version. 
1. Be sure to install ```findpyspark``` otherwise, the class functions will complain that the are unable to find pyspark. 
1. Additionally you may need ```postgresql-42.6.0.jar``` in your ```$SPARK_HOMe/jars/``` folder. You may copy from any jar file repository like [Maven JAR repo](https://mvnrepository.com/artifact/org.postgresql/postgresql/42.6.0)
   * copy essential jar files into $SPARK_HOME/jars/ ```cp HERO/defaults/jars/*.jar $SPARK_HOME/jars/

## MongoDB Community Edition

1. Install 4.4 community edition
   * follow these instructions [to install on ubuntu 20.04](https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-ubuntu-20-04)
   * may have to resolve [Depends: libssl1.1 (>= 1.1.0) but it is not installable error](https://stackoverflow.com/questions/73656873/unable-to-install-mongodb-in-ubuntu-22-04-mongodb-org-libssl1-1)
      * ```sudo wget http://archive.ubuntu.com/ubuntu/pool/main/o/openssl/libssl1.1_1.1.1f-1ubuntu2_amd64.deb```
      * ```sudo dpkg -i libssl1.1_1.1.1f-1ubuntu2_amd64.deb```

## Starting a New Project
1. Create an empty git repository with the a desired project name; e.g., __MyNewProj__ . 
   * Presupose that you have [git installed and initialized]([https://phoenixnap.com/kb/how-to-install-git-on-ubuntu](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)) on your computer.
1. Clone your _MyNewProj_ into a desired director location; for example
   * ```cd ~/all_rez_projects/```
   * ```git clone https://github.com/<my_git_user_name>/MyNewProj.git```
1. Move into the newly created project folder
   * ```cd ~/all_rez_projects/MyNewProj```
1. Now clone and initialize rezaware platform as a [submodule](https://github.blog/2016-02-01-working-with-submodules/)
   * ```git submodule add -b main https://github.com/waidyanatha/rezaware.git rezaware```
   * ```git submodule init```; will copy the mapping from the .gitmodules file into the local _./.git/config_ file
1. (Recommended) you may also consider [installing](https://linuxize.com/post/how-to-install-anaconda-on-ubuntu-20-04/) and [setting up an Anaconda environment](https://salishsea-meopar-docs.readthedocs.io/en/latest/work_env/python3_conda_environment.html) with __python-3.8.10__ to avoid any distutils issues.
   * create a new environment using the _requirements.txt_ file that is in the _rezaware_ folder:
      - ```conda create --name rezenv python=3.8.10 --file requirements.txt```
   * Thereafter, check if all packages, listed in requirements.txt was installed
      - ```conda list``` will print a list to stdout
   * Activate your conda environment;
      - e.g. ```conda activate rezenv```
1. Navigate into the rezaware folder and run setup to initialize the project with AI/ML functional app classes
   * ```cd rezaware```
   * In the next command run the setup for rezaware separately and the apps separately
      - ```python3 -m 000_setup --app=rezaware --with_ini_files```; it is important to use the _--with_ini_files_ directive_ flag because it instructs _000_setup.py_ to build the _rezaware_ app and python __init.py__ and __app.ini__ files necessary for the seamless package integration 
      - ```python3 -m 000_setup```; at the onset you would not have any _wrangler_, _mining_, and visuals code in the respective _modules_ folders; hence, you cannot build the python __init.py__ and __app.ini__ files. Without  the _--with_ini_files_ directive the process will simply generate the app folder structure and default _app.cfg_ file. 
   * You have now created your _MyNewProj_ with the _rezaware_ platform framework and can begin to start coding.
   * __Note__ you need to configure the _app.cfg_ in the _mining_,_wrangler_,and _visuals_ apps
      - each time you add new module packages; it needs to be added or removed from app.cfg
      - any other parameters, specific to the project must be changed.
1. Change back to the project director
   * ```cd ..``` or ```cd ~/all_rez_projects/MyNewProj```
1. Add the submodule and initialize
   * ```git add .gitmodules rezaware/```
   * ```git init```
1. (Optional) Include a _README.md_ file, if not already
   * ```echo "# Welcome to MyNewProj" >> README.md```
1. Add and commit all newly created files and folders in _MyNewProj_
   * ```git add .```
   * ```git commit -m "added rezaware submudle and setup project"```
1. Push the submodule and new commits to the repo
   * ```git push origin main```
   * Check your github project in the browser; you will see a folder ___rezaware @ xxxxxxx___; where xxxxxxx is the last 7 digits from the _rezaware.git_ repo commit code 

## Test the new Project
Run __pytest__ by executing the command in your terminal prompt
* ```pytest```

## Update rezaware from remote repo
From time to time you will need to update the _rezaware_ submodule, in your project. 
1. change your directory to _MyNewProj_ folder
   * ```cd ~/all_rez_projects/MyNewProj```
1. fetch latest changes from _rezaware.git_ repository, and merge them into current _MyNewProj_ branch.
   * ```git submodule update --remote --merge```
1. update the repo in github:
   * ```git commit -s -am "updating rezaware submodule with latest"```
   * ```git push origin main```

## Reconfiguring existing project

When you add a new module package into the _mining_, _wrangler_, and _visuals_ app folders; as well as defining them in the _app.cfg_ file, the ___init___ and ___app.ini___ framework files need to be updated. For such simply run the _000_setup.py_
* ```cd ~/all_rez_projects/MyNewProj/rezaware``` navigate into the _rezaware_ folder
* ```python3 -m 000_setup --with_ini_files``` will re-configure all the apps
* Alternatively ```python3 -m 000_setup --app=wrangler,mining``` will only re-configure the specific apps


## About the Post Setup Artifacts

1. _Mining_ - Arificial Intelligence (AI) and Machine Learning (ML) analytical methods
1. _Wrangler_- for processing data extract, transform, and load automated pipelines
1. _Visuals_ - interactive dashboards with visual analytics for Business Intelligence (BI)
1. _utils.py_- contains a set of framework functions useful for all apps
1. _app.cfg_ - defines the app specific config section-wise key/value pairs
1. _Folders_ - each of the mining, wrangler, and visuals folders will contain a set of subfolders 
   * _dags_ - organizing airflow or other scheduler pipelines scripts
   * _data_ - specific parametric data and tmp files
   * _db_ - database scripts for creating the schema, tables, and initial data
   * _logs_ - log files created by each module package
   * _modules_ - managing the package functional class libraries
   * _notebooks_ - jupyter notebooks for developing and testing pipeline scripts
   * _tests_ - pytest scripts for applying unit & functional tests for any of the packages
