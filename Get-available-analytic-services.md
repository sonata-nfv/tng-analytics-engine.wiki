#### 3. Get available analytic services

**Scope:** This functionality is used for fetching all available analytic services on behalf of the profiler

**REST - API:** <http://profiler_server_IP_address/list>

The result of such a call is a JSONArray that contains all information regarding the available analytic services
The fields to get back are: 

* **name**: the name of the analytic service 
* **uri**: the URI of the analytic service 
* **description**: description of what the analytic service offers
* **constraints**: constraints of the the analytic service (ex. the first metric to send will be considered as the dependent variable of the analysis)

A response example should be:

**Scope:** This functionality is used fetching all available analytic services from profiler.

**REST - API - GET:** <http://profiler_server_IP_address/list>

**Response - JSONArray**
```
[{
	"name": "ChordDiagram",
	"description": "provide chordDiagram",
	"id": "5cb0aa90c762a73b799736e9",
	"constraints": "no constraints. you can select as much metrics you wish. if metrics field is empty then all Prometheus available network service metrics will be participate at the analysis",
	"url": "/ocpu/library/Physiognomica/R/getChordDiagramFromPrometheusMetrics"
}, {
	"name": "TimeSeriesDecomposition",
	"description": "provide TimeSeriesDecomposition",
	"id": "5cb0aa90c762a73b799736ea",
	"constraints": "you should provide only one analytic metric",
	"url": "/ocpu/library/Physiognomica/R/timeSeriesDecomposition"
}, {
	"name": "LinearRegression",
	"description": "provide LinearRegression",
	"id": "5cb0aa90c762a73b799736eb",
	"constraints": "you should provide only two analytic metric",
	"url": "/ocpu/library/Physiognomica/R/combinePrometheusMetrics"
}]
```