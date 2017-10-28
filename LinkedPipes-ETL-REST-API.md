# REST API

The LinkedPipes ELT consists of three components:
* Executor
* Executor-Monitor
* Storage
* Frontend

All APIs are documented using Swagger, the files can be opened in Swagger [editor](http://editor.swagger.io/) (or [older version of editor](http://editor2.swagger.io/)).

If you are interested only in a pipeline execution you can take a look at [example using curl](/linkedpipes/etl/wiki/Pipeline-execution-with-curl)

### Executor
Executor is responsible for execution of a single pipeline, only one pipeline can be executed by executor at a time. 
Executor loads pipeline definition from local machine and executes it. For the duration of the pipeline execution a status monitor is accessible. 

[Develop branch API Documentation](https://raw.githubusercontent.com/linkedpipes/etl/develop/documentation/api/executor.yaml)

### Executor-Monitor
Executor-Monitor can be seen as an instance manager. It accepts pipelines for executions and execute them using Executor. It is also responsible for providing access to logs, debug data and pipeline status.

[Develop branch API Documentation](https://raw.githubusercontent.com/linkedpipes/etl/develop/documentation/api/executor-monitor.yaml)

### Storage
Storage manages pipelines and components. It is also responsible for converting pipelines to form in which they can be executed.

[Develop branch API Documentation](https://raw.githubusercontent.com/linkedpipes/etl/develop/documentation/api/storage.yaml)

### Frontend
Host LP ETL web-client and serve as a API gate. For now also takes responsibility for managing process before the pipeline execution, ie. retrieve pipeline definition, unpack pipeline and submit it for executor to Executor-Monitor. 

[Develop branch API Documentation](https://raw.githubusercontent.com/linkedpipes/etl/develop/documentation/api/frontend.yaml)
