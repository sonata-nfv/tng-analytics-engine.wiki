#### 3. Get available analytic services

**Scope:** This functionality is used for fetching all available analytic services on behalf of the profiler

**REST - API:** <http://profiler_server_IP_address/list>

The result of such a call is a JSONArray that contains all information regarding the available analytic services
The fields to get back are: 

* **name**: the name of the analytic service 
* **uri**: the URI of the analytic service 
* **description**: description of what the analytic service offers
* **constraints**: constraints of the the analytic service (ex. the first metric to send will be considered as the dependent variable of the analysis)
* **results**: JSONArray with the analytics service result files


A response example should be:

**Scope:** This functionality is used fetching all available analytic services from profiler.

**REST - API - GET:** <http://profiler_server_IP_address/list>

**Response - JSONArray**
```
[{
	"name": "ChordDiagram",
	"description": "Provide a correlogram in the form of an interactive Chord diagram",
	"id": "5cb6f6cb5c2d9d32d860fd6c",
	"constraints": "Select the set of metrics (more than one) to be used for the calculation of the correlation matrix",
	"results": ["correlation_page.html", "correlation_matrix.csv", "correlation_matrix.json", "metrics_appendix_simple.csv"],
	"url": "/ocpu/library/Physiognomica/R/getChordDiagramFromPrometheusMetrics"
}, {
	"name": "TimeSeriesDecomposition",
	"description": "Provide a decomposition of a time series in seasonal, trend, and remainder parts",
	"id": "5cb6f6cb5c2d9d32d860fd6d",
	"constraints": "Select one metric to be used for time series decomposition",
	"results": ["time_series_decomposition.html", "tm_series_decomposition.jpg"],
	"url": "/ocpu/library/Physiognomica/R/timeSeriesDecomposition"
}, {
	"name": "LinearRegression",
	"description": "Provide a linear regression model along with a scatterplot",
	"id": "5cb6f6cb5c2d9d32d860fd6e",
	"constraints": "Select the dependent and intenpendent variable for the linear regression model",
	"results": ["finaldata.csv", "metricsCombination.html"],
	"url": "/ocpu/library/Physiognomica/R/combinePrometheusMetrics"
}]
```