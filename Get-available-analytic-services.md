#### 3. Get available analytic services

**Scope:** This functionality is used for fetching all available analytic services on behalf of the profiler

**REST - API:** <http://profiler_server_IP_address/service>

The result of such a call is a JSONArray that contains all information regarding the available analytic services
The fields to get back are: 

* **name**: the name of the analytic service 
* **URI**: the URI of the analytic service 
* **description**: description of what the analytic service offers
* **constraints**: constraints of the the analytic service (ex. the first metric to send will be considered as the dependent variable of the analysis)

A response example should be:
```
{
        "name": "getCorrelogram",
        "URI": "/ocpu/library/Physiognomica/R/getCorrelogram",
        "description": "generation of correlogram with all high significant (positive and negative) correlation between the retrieved metrics from Prometheus for a specific network service",
        "constraints":"no constraints. you can select as much metrics you wish. if metrics field is empty then all Prometheus available network service metrics will be participate at the analysis"
}   
```