# Documentation - APIs and swagger support
Following table shows the API endpoints of the Profiler.
tng-profiler supports its own swagger endpoint at http://<ip_adress>/swagger-ui.html

| Action | HTTP Method | Endpoint |
| --------------- | ------- | -------------------------------------------- |
| Return all supported analytic services | `GET` |`/list`|
| Access all analytic results| `GET` |`/results/list`|
| Access one analytic result | `GET` |`/results/list?result_id={result_id}`|
| Delete result id | `DELETE` |`/{result_id}`|