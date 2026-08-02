# Observability Fundamentals — Roman Urdu Notes

## 1. Observability kya hai?

Observability ka matlab hai system ke bahar milne wali telemetry se us ki andar ki halat aur behavior samajhna. Is se hum aise sawalon ka jawab bhi dhoond sakte hain jo system banate waqt predict nahi kiye gaye thay:

- Sirf aik region mein checkout slow kyun hai?
- Request kis dependency par fail hui?
- Kya latest deployment ke baad errors barh gaye?
- Server up hai, magar kya user ko service sahi mil rahi hai?

Sirf tools khareed lena observability nahi. Useful instrumentation, consistent context, collection, queries, dashboards, SLOs, alerts aur investigation process sab zaroori hain.

## 2. Monitoring aur observability ka farq

- **Monitoring:** pehle se maloom condition check karti hai, jaise CPU 90% se zyada, process down ya certificate expire hone wala hai.
- **Observability:** telemetry ko jor kar known aur unknown failures explore karne mein help karti hai.

Monitoring observability ka aik hissa hai.

## 3. Telemetry signals

### Metrics

Metrics waqt ke saath numeric measurements hoti hain. Trends, dashboards, alerts, capacity aur SLO calculation ke liye useful hain. Misal: request rate, error rate, CPU, queue depth aur latency distribution.

### Logs

Logs events ka record hain. Production log mein timestamp, severity, service, environment, operation, outcome aur correlation ID honi chahiye. Structured logs stable field names aur types use karte hain. Sirf JSON hona kafi nahi; schema consistent bhi hona chahiye.

### Traces

Trace aik request ka end-to-end safar dikhata hai. Trace ke andar **spans** hote hain. Har span aik operation ka start/end, duration, status, attributes aur parent/child relation batata hai. Trace ID aur span ID multiple services ko connect karte hain.

### Profiles

Profiles code level par CPU, memory allocation, locks ya doosre resource use dikhate hain. Jab service slow ho magar reason clear na ho to profiling deeper evidence deti hai.

## 4. Signals ko correlate karna

Telemetry tab zyada useful hoti hai jab signals mein same context ho:

- `service.name`
- `service.version`
- environment aur region
- host/pod name
- `trace_id` aur `span_id`

Flow:

`Error alert → dashboard par affected version → trace mein slow dependency → trace ID se matching log → deployment se root change`

Standard semantic conventions use karein taake teams aur tools attributes ko aik hi meaning dein.

## 5. Golden Signals, RED aur USE

### Four Golden Signals

- **Latency:** request complete hone ka time.
- **Traffic:** system par demand, jaise requests per second.
- **Errors:** failed, timed-out ya incorrect requests.
- **Saturation:** resource apni limit ke kitna qareeb hai, jaise queue depth.

### RED — services ke liye

- **Rate:** kitni requests aa rahi hain.
- **Errors:** kitni requests fail ho rahi hain.
- **Duration:** requests kitna time le rahi hain.

### USE — resources ke liye

- **Utilization:** resource kitna busy hai.
- **Saturation:** kitna work queue mein wait kar raha hai.
- **Errors:** resource failures.

Pehle user-facing symptom dekhein, phir resource cause dhoondein.

## 6. Prometheus metric types

Prometheus time series metric name aur labels se identify hoti hai:

```text
http_requests_total{service="checkout",status="500"} 42
```

- **Counter:** sirf increase hota ya restart par reset hota hai; requests/errors. Is par `rate()` ya `increase()` use hota hai.
- **Gauge:** up aur down dono ho sakta hai; memory, temperature, queue depth.
- **Histogram:** observations ko buckets mein count karta aur count/sum deta hai; latency distribution aur percentiles ke liye useful.
- **Summary:** client side par time-window quantiles banata hai; different instances ke quantiles ko aggregate karna aam tor par theek nahi.

Gauge par ordinary `rate()` na lagayein aur percentiles ko average na karein.

## 7. Labels aur cardinality

Har unique label combination aik nayi time series banata hai. Isi count ko cardinality kehte hain.

Achhay bounded labels: method, status class, service, region, environment.

Dangerous labels: user ID, request ID, trace ID, dynamic full URL, unbounded error message.

Unique IDs metrics ke labels mein nahi, logs ya traces mein rakhein. High cardinality memory, storage, query cost aur failure risk barhati hai.

## 8. Prometheus aur PromQL

Prometheus aam tor par HTTP `/metrics` endpoints ko schedule par **scrape** karta hai. Exporters OS ya applications ka data Prometheus format mein dete hain.

```promql
# Request rate
sum(rate(http_requests_total[5m]))

# Error ratio
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))

# P95 latency
histogram_quantile(
  0.95,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m]))
)
```

Instant query aik time point par evaluate hoti hai; range query interval ke multiple points par. Recording rule common ya expensive query ko pehle calculate karke save karti hai.

## 9. OpenTelemetry architecture

OpenTelemetry (OTel) vendor-neutral framework hai jo traces, metrics aur logs ko instrument, generate, collect aur export karta hai.

- **Automatic instrumentation:** common framework operations kam code change ke saath capture karti hai.
- **Manual instrumentation:** business-specific spans, metrics aur attributes add karti hai.

Collector flow:

`Application/Agent → Receiver → Processor → Exporter → Backend`

- **Receiver:** telemetry receive ya collect karta hai.
- **Processor:** batch, filter, sample, transform, redact ya enrich karta hai.
- **Exporter:** telemetry backend ko bhejta hai.
- **Connector:** do pipelines ko connect karta hai.
- **Extension:** health check jaisi operational facility deta hai.

Collector khud bhi monitor karein: dropped data, export failures, queue pressure aur saturation dekhein.

## 10. Trace context aur sampling

Context propagation trace identity ko HTTP, messaging aur services ke darmiyan carry karti hai. Propagation toot jaye to trace disconnected nazar aati hai.

- **Head sampling:** request ke start par decision; efficient magar final outcome nahi janta.
- **Tail sampling:** trace dekhne ke baad decision; errors aur slow traces retain kar sakta hai magar zyada buffering/infrastructure chahta hai.

Sampling policy document karein taake responder ko maloom ho kya missing ho sakta hai.

## 11. Production logging

- Structured aur timestamped logs likhein.
- Severity levels consistent rakhein.
- Service, version, environment, outcome aur trace ID add karein.
- Har code line log na karein; meaningful boundaries par log karein.
- Central collection aur retention define karein.
- Multiline stack trace parsing verify karein.

Password, token, cookie, private key ya unnecessary personal data kabhi log na karein. Export se pehle redaction, encryption, role-based access aur audit controls lagayein.

## 12. Dashboards

Dashboard ko clear operational sawal ka jawab dena chahiye. Service overview mein yeh hon:

1. SLO aur remaining error budget;
2. traffic, errors, latency, saturation;
3. dependencies;
4. deployments/change events;
5. logs aur traces ke drill-down links.

Units, time windows, aggregation aur legends clear rakhein. Owner aur action ke baghair decorative dashboard se bachein.

## 13. SLI, SLO, SLA aur error budget

- **SLI:** measured reliability signal, jaise success ratio.
- **SLO:** SLI ka target aur window, jaise 30 din mein 99.9% successful requests.
- **SLA:** external agreement jisme consequences ho sakte hain.
- **Error budget:** allowed unreliability, yani `1 − SLO`.

99.9% SLO ka error budget 0.1% hota hai. Burn rate batata hai ke yeh budget kitni tezi se kharch ho raha hai. SLI user ke perspective se select karein aur numerator, denominator, exclusions, window aur data source clearly define karein.

## 14. Alerting

Insan ko sirf urgent, actionable aur user-impacting symptom par page karein. Non-urgent kaam ko ticket ya dashboard signal banayein.

Acha alert batata hai:

- service/environment;
- problem aur user impact;
- current value aur threshold/SLO;
- start time;
- dashboard/query/runbook links;
- owner aur escalation route.

Prometheus rule PromQL condition evaluate karta hai. Alertmanager alerts ko group, deduplicate, route, silence aur inhibit karta hai.

Har CPU spike par page na karein. Owner/action ke baghair alert aur permanently silenced noisy alert ko fix karein.

## 15. Incident investigation workflow

1. **Acknowledge:** user impact, scope, severity aur SLO burn confirm karein.
2. **Changes check:** deployment, config, feature flag, certificate aur dependency dekhein.
3. **Metrics:** kab, kahan aur kaunsa service/version abnormal hai.
4. **Traces:** slow/failed span aur dependency path dhoondein.
5. **Logs:** trace ID aur narrow filters se detailed event parhein.
6. **Mitigate:** rollback, feature off, scale, failover ya rate-limit.
7. **Verify:** user-facing SLI se recovery confirm karein.
8. **Learn:** timeline preserve aur code, telemetry, alert, runbook/tests improve karein.

Correlation ko automatically causation na samjhein; timestamps aur multiple signals se hypothesis test karein.

## 16. Common mistakes

- Question, owner ya retention ke baghair sab kuch collect karna.
- Sirf infrastructure causes par alert aur user symptoms miss karna.
- Average use karke tail latency hide karna.
- High-cardinality metric labels.
- Trace context ya time synchronization missing hona.
- Environments/versions ko ghalat aggregate karna.
- Rare failure traces sampling mein khona.
- Secrets log karna.
- Collector aur notification path ko monitor na karna.

## 17. Practical lab: Prometheus + Node Exporter

`compose.yaml`:

```yaml
services:
  prometheus:
    image: prom/prometheus:<PINNED_VERSION>
    ports: ["9090:9090"]
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
  node-exporter:
    image: prom/node-exporter:<PINNED_VERSION>
    ports: ["9100:9100"]
```

`prometheus.yml`:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: node
    static_configs:
      - targets: ["node-exporter:9100"]
```

Approved pinned versions/digests use karke:

```bash
docker compose up -d
docker compose ps
curl -fsS http://localhost:9100/metrics | head
curl -fsS http://localhost:9090/-/ready
```

Browser mein `http://localhost:9090` open karke `up`, `rate(node_cpu_seconds_total{mode!="idle"}[5m])` aur `node_memory_MemAvailable_bytes` try karein. Node Exporter stop karke `up` ko `0` hota dekhein, target error inspect karein, phir service restore karein. End par `docker compose down`.

## 18. Interview quick review

- Metrics trends, logs events, traces request path aur profiles code-level resource use dikhate hain.
- Signals ko resource attributes aur trace/span IDs se correlate karein.
- Golden Signals: latency, traffic, errors, saturation.
- RED services aur USE resources ke liye hai.
- Counter increase/reset; gauge up/down; histogram buckets mein observations.
- Unique IDs metric labels mein na rakhein.
- Prometheus scrape karta, PromQL query karta, Alertmanager notifications manage karta hai.
- OTel telemetry instrument, collect, process aur export karta hai.
- SLI measurement, SLO target, SLA agreement, error budget allowed failure hai.
- Actionable user impact par alert karein aur correlated evidence se diagnosis karein.

## Official references

- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- [OpenTelemetry signals](https://opentelemetry.io/docs/concepts/signals/)
- [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)
- [Prometheus metric types](https://prometheus.io/docs/concepts/metric_types/)
- [PromQL basics](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [Prometheus Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/)
- [Grafana Alerting](https://grafana.com/docs/grafana/latest/alerting/)

