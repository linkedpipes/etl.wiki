## REST API

### Methods

| URL                           | Method | Request | Response | Description |
| ----------------------------- |:------:| ------- | -------- | ----------- |
| /api/v1/executions/{id}/messages |GET   | - | 1) | Return list of messages created by running execution.  |
| /api/v1/executions/{id}/logs     |GET   | - | Log file. | Available only for finished pipelines. | 
| /api/v1/executions/{id}/debug    |GET   | - | 2) | Return list of debug resources. |
| /api/v1/executions/{id}/labels   |GET   | - | 3) | List of used labels. |
| /api/v1/executions/{id}          |GET   | - | 4) | Single execution detail. |
| /api/v1/executions/{id}          |DELETE| - | -  | Delete files of given execution. |
| /api/v1/executions?changedSince= |GET   | - | 5) | List of executions. |
| /api/v1/executions               |POST  | 6)| 7) | Create a new execution from given pipeline file. |

### Data structures

1) 
* exception - Exception in case of an error.
* metadata
    * count - Number of messages returned.
    * created - Time when the list was created.
* payload - Messages in form od JSON-LD.
* deleted - Will be removed.

2)
* executionId
* dataUnits {} - key is the name of data unit
 * types []
 * debugDirectory
 * binding
 * componentUri

3)
* resources {} - key is the resource
 * labels {} - key is the language (only empty value used for now)

4)
* exception
* metadata
 * count
 * created - Time of list creation.
* payload - List of 5).payload

5)
* exception
* payload
 * id
 * uri - Uri that can be used to access the execution.
 * pipelineUri - Uri of executed pipeline.
 * label - Pipeline label.
 * start
 * end
 * statusCode - See [definition](https://github.com/linkedpipes/etl/blob/master/commons-entities/src/main/java/com/linkedpipes/commons/entities/executor/ExecutionStatusCode.java).
 * lastUpdate - Time of last pipeline message, progress update.
 * pipelineProgress
  * current - Number of currently executed DPUs. 
  * total - Number of DPUs to execute.
  * lastChange - Time of last change in progress.
 * currentComponentLabel - Label of currently running DPU.
 * currentComponentProgress - Same as pipelineProgress but used to report progress in a single DPU.
 * running
 * executionDirectorySize
* deleted - List of removed executions URIs, since 'changedSince'.

6) Pipeline definition in form of json-ld.

7).Success
* executionId - ID of started execution.

7).Failure
* errorMessage
* systemMessage
* userMessage
* errorCode
* source

