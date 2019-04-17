#### Get available analytic Results

**Scope:** This functionality is used for fetching all available analytic services results 

**REST - API (GET):** <http://profiler_server_IP_address/results/list>

The result of such a call is a JSONArray that contains all information regarding the available analytic services results
The fields to get back are: 

* **analyticServiceName**: the name of the analytic service 
* **callbackid**: the callback id supported by the consumption service 
* **id**: the id of the analytic result record
* **results**: JSONArray with the analytics service result urls


A response example should be:

**Response - JSONArray**
```
[{
	"analyticServiceName": "LinearRegression",
	"callbackid": "124",
	"id": "5cb70d375c2d9d5271081138",
	"results": [{
		"result": "http://212.101.173.35/ocpu/tmp/x0b55046f9d6727/files/finaldata.csv",
		"type": "csv"
	}, {
		"result": "http://212.101.173.35/ocpu/tmp/x0b55046f9d6727/files/metricsCombination.html",
		"type": "html"
	}]
}, {
	"analyticServiceName": "TimeSeriesDecomposition",
	"callbackid": "343423",
	"id": "5cb70fb05c2d9d5552daa1a1",
	"results": [{
		"result": "http://212.101.173.35/ocpu/tmp/x0db17a1d1105ab/files/time_series_decomposition.html",
		"type": "html"
	}, {
		"result": "http://212.101.173.35/ocpu/tmp/x0db17a1d1105ab/files/tm_series_decomposition.jpg",
		"type": "img"
	}]
}, {
	"analyticServiceName": "ChordDiagram",
	"callbackid": "124",
	"id": "5cb70fc45c2d9d5552daa1a2",
	"results": [{
		"result": "http://212.101.173.35/ocpu/tmp/x0047071b305128/files/correlation_matrix.csv",
		"type": "csv"
	}, {
		"result": "http://212.101.173.35/ocpu/tmp/x0047071b305128/files/correlation_matrix.json",
		"type": "json"
	}, {
		"result": "http://212.101.173.35/ocpu/tmp/x0047071b305128/files/correlation_page.html",
		"type": "html"
	}, {
		"result": "http://212.101.173.35/ocpu/tmp/x0047071b305128/files/metrics_appendix.csv",
		"type": "csv"
	}]
}]
```