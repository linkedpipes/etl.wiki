# REST API

> An API update in progress (https://github.com/linkedpipes/etl/issues/98)

The LinkedPipes ELT consists of three components:
* Executor
* Executor-Monitor
* Frontend

### Executor
Executor is responsible for pipeline execution. It load pipeline definition from local machine and execute it. For the duration of the pipeline execution a status monitor is accessible. 

[Develop branch API Documentation](http://editor.swagger.io/#/?import=https://raw.githubusercontent.com/linkedpipes/etl/develop/documentation/api/executor.json)

### Executor-Monitor
Executor-Monitor can be seen as an instance manager. It accept pipeline for executions and execute them one a free executor is online. It can be used to access the information about executions, logs and debug data. 

[Develop branch API Documentation](http://editor.swagger.io/#/?import=https://raw.githubusercontent.com/linkedpipes/etl/develop/documentation/api/executor-monitor.json)

### Frontend
Frontend provide storage for the pipelines and components. It also host internal translation service that must transform pipeline prior to its execution. The web server is hosted in the frontend. This component is designed to be used as LinkedPipes ELT API gate.

[Develop branch  API Documentation](http://editor.swagger.io/#/?import=https://raw.githubusercontent.com/linkedpipes/etl/develop/documentation/api/frontend.json)
