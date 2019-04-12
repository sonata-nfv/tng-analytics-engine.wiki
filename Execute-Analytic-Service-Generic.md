## Profiler API's
**Scope:** This functionality is used for realizing an analysis upon any monitored Prometheus metrics.

**REST - API:** <http://profiler_server_IP_address/analytic_service>

**POST body parameters**
```
{
	"start": "The datetime the experiment(s) started to be executed. This timestamp should be synchronized (use the same clock with the Prometheus timestamps)",
        "end": "The datetime the experiment(s) stopped to be executed. This timestamp should be synchronized (use the same clock with the Prometheus timestamps)",
        "name": "String with the name of the analytic service",
        "step": "The frequency of getting data from Prometheus. This is an optional field",
	"metrics": "JSONArray. This is an optional field"
}
```
Some examples are:
## chord diagram
See via a chord diagram how all metrics coming from an application graph are related between them:
```
{"start":"2019-04-10T12:00:00.781Z",
	"end":"2019-04-10T13:00:00.781Z",
	"step":"3m",
    "name":"/ocpu/library/Physiognomica/R/getChordDiagramFromPrometheusMetrics",
    "vendor":"matilda",
	"enriched":true,
	"metrics":["netdata:jmSRafpAkY:Gi2E9NYbxy:X2eHHQdkBW_system_softirqs_softirqs_persec_average{chart='system.softirqs',dimension='BLOCK',family='softirqs',instance='[fca7:9e35:c403:630f:939a:ecb3:9cef:b487]:19999',job='netdata'}",..........,"netdata:jmSRafpAkY:Gi2E9NYbxy:X2eHHQdkBW_net_packets_packets_persec_average{chart='cgroup_x2ehhqdkbw.net_packets_eth0',dimension='multicast',family='net eth0',instance='[fca7:9e35:c403:630f:939a:ecb3:9cef:b487]:19999',job='netdata'}"]
```

A response example should be:
```
[
"http://opencpu_server/ocpu/tmp/x0bdf11b5f51959/files/correlation_page.html",
"http://opencpu_server/ocpu/tmp/x0bdf11b5f51959/files/correlation_matrix.csv` 
"http://opencpu_server/ocpu/tmp/x052365bdc6d09a/files/correlation_matrix.json ` 
"http://opencpu_server/ocpu/tmp/x0d8b61dcbe8022/files/metrics_appendix_simple.csv`
]
see specific example call: [ChordDiagramSampleCall.txt](http://google.gr)
      
```



