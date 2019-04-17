#### Get Analytic Results

**Scope:** This functionality is used for fetching all available analytic services results 

**REST - API (GET):** <http://profiler_server_IP_address/results/list>

The result of such a call is a JSONObject that contains all information regarding the available analytic services result
The fields to get back are: 

* **status**: can be SUCCESS or ERROR 
* **executionMessage**: the message on behalf of the profiler
* **analyticServiceName**: the name of the analytic service 
* **callbackid**: the callback id supported by the consumption service 
* **id**: the id of the analytic result record
* **results**: JSONArray with the analytics service result urls


A response example should be:

**Response - JSONArray**
```
{
	"id": "5cb70d375c2d9d5271081138",
	"callbackid": "124",
	"analyticServiceName": "LinearRegression",
	"results": [{
		"result": "http://opencpu_server/ocpu/tmp/x0b55046f9d6727/files/finaldata.csv",
		"type": "csv"
	}, {
		"result": "http://opencpu_server/ocpu/tmp/x0b55046f9d6727/files/metricsCombination.html",
		"type": "html"
	}]
}
```