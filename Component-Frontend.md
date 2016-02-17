## REST API

### Methods

| URL                           | Method | Request | Response | Description |
| ----------------------------- |:------:| ------- | -------- | ----------- |
| /api/v1/unpack?uri=           | GET    | - | Unpack pipeline on URI so it can be given to executor (monitor). | |
| /api/v1/execute?uri=          | POST   | - | Same as /api/v1/executions for Executor Monitor. | |

| URL                           | Method | Request | Response | Description |
| ----------------------------- |:------:| ------- | -------- | ----------- |
| /resources/components         | GET | - | 1) | |
| /resources/components/{id}    | GET | - | 2) | |
| /resources/components/{id}/configuration | GET | - | Component's configuration. | |
| /resources/components/{id}/dialog.js     | GET | - | Dialog's java script. | |
| /resources/components/{id}/dialog.html   | GET | - | Dialog's html. | |
| /resources/pipelines          | GET | - | 3) | |
| /resources/pipelines/{id}     | GET | - | 4) | |
| /resources/pipelines/{id}     | DELETE | - | - | Delete pipeline. |
| /resources/pipelines/{id}     | POST | - | 5)| Create a new pipeline. |
| /resources/pipelines/{id}     | PUT | 4) | - | Set pipeline. |
| /resources/executions         | GET |  | | See execution-monitor /api/v1/executions |
| /resources/executions/{id}    | GET |  | | See execution-monitor /api/v1/executions/{id} |
| /resources/executions/{id}    | DELETE |  |  | See execution-monitor /api/v1/executions/{id} |
| /resources/executions/{id}/messages| GET  |  |  | See execution-monitor /api/v1/executions/{id}/messages |
| /resources/executions/{id}/logs    | GET  |  |  | See execution-monitor /api/v1/executions/{id}/logs |
| /resources/executions/{id}/labels  | GET  |  |  | See execution-monitor /api/v1/executions/{id}/labels | 
| /resources/executions/{id}/debug   | GET  |  |  | See execution-monitor /api/v1/executions/{id}/debug |
| /resources/executions              | POST | |  | See execution-monitor /api/v1/executions |


### Data structures

1) List of a component.
* metadata
* payload []
 * inputs [] same as outputs
 * outputs []
  * label
  * binding
  * type []
 * dialog
  * js - URI of configuration dialog java script file.
  * html - URI of configuration dialog html file.
 * id
 * label
 * color
 * configurationUri - URI of default configuration.

2) Component definition in JSON-LD.

3) 
* metadata
* payload []
 * id
 * uri
 * label

4) Pipeline definition in JSON-LD.

5) Empty pipeline definition in JSON-LD.

