## REST API
This component is not designed to be used directly, instead API of Executor Monitor should be used.

### Methods

| URL                   | Method | Request | Response | Description |
| --------------------- |:------:| ------- | -------- | ----------- |
| /executions           | POST   | 1) | 2) | If there is no pipeline running start new pipeline.   |
| /executions/messages  | GET    | -  | 3) | Return list of messages created by running execution. |

### Data structures

1)
* directory - Path to directory with execution to execute.
* executionId - ID of the execution.

2) Success
* executionId - ID of started execution.

2) Failure
* errorMessage
* systemMessage
* userMessage
* errorCode
* source

3) 
* exception - Exception in case of an error.
* metadata
    * count - Number of messages returned.
    * created - Time when the list was created.
* payload - Messages in form od JSON-LD.
* deleted - Will be removed.
