#### 3. Get Prometheus metrics per nsr_id

**Scope:** This functionality is used for fetching all available analytic services on behalf of the profiler

**REST - API:** <http://profiler_server_IP_address/service/{nsr_id}/metrics>

The result of such a call is a JSONArray that contains all Prometheus metrics of the specific network service record id

**nsr_id**: the network service record id

A response example should be:
```
{
        "name": "getCorrelogram",
        "description": "generation of correlogram with all high significant (positive and negative) correlation between the retrieved metrics from Prometheus for a specific network service",
        "constraints":"no constraints. you can select as much metrics you wish. if metrics field is empty then all Prometheus available network service metrics will be participate at the analysis"
}   
```