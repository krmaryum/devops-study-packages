# Observability Fundamentals — Study Notes

## 1. What is observability?

Observability is the ability to understand a system's internal state and behavior from the telemetry it produces. It helps answer questions that were not predicted when the system was built, such as:

- Why are only checkout requests in one region slow?
- Which dependency caused this transaction to fail?
- Did the latest deployment increase errors?
- Is the user-visible service healthy even when servers look healthy?

Observability is not simply owning monitoring tools. It requires useful instrumentation, consistent context, reliable collection, meaningful queries, service objectives, actionable alerts, dashboards, and an investigation process.

## 2. Monitoring vs observability

- **Monitoring** checks known conditions: CPU above 90%, process down, certificate near expiry, or error rate above a threshold.
- **Observability** supports exploration of known and unknown failure modes by connecting telemetry with system context.

Monitoring is part of observability. A strong platform supports both fast detection and open-ended diagnosis.

## 3. Telemetry signals

### Metrics

Metrics are numeric measurements recorded over time. They are efficient for trends, aggregates, dashboards, alerts, capacity planning, and SLO calculations.

Examples:

- requests per second;
- error rate;
- CPU utilization;
- queue depth;
- response-time distribution.

### Logs

Logs record events. A useful production log normally includes timestamp, severity, service, environment, message, operation, outcome, and correlation identifiers.

Prefer structured logs with a stable schema:

```json
{
  "timestamp": "2026-08-02T20:10:14Z",
  "severity": "ERROR",
  "service.name": "checkout",
  "trace_id": "abc123",
  "order_id": "o-481",
  "message": "payment authorization timed out"
}
```

JSON alone does not guarantee structure; downstream systems need consistent field names, types, and meanings.

### Traces

A trace represents the end-to-end path of a request through a distributed system. A trace contains **spans**. Each span represents an operation with start/end time, duration, status, attributes, events, and parent/child relationships.

Trace and span IDs connect operations across services. Distributed tracing is especially useful for dependency latency, fan-out, retries, and failure propagation.

### Profiles

Profiles show where CPU time, memory allocations, locks, or other resources are consumed at code level. Continuous profiling is useful when telemetry shows that a service is slow or expensive but deeper code-level evidence is required.

## 4. Correlation: the real power

Signals become much more useful when they share context:

- `service.name`
- `service.version`
- `deployment.environment.name`
- `cloud.region`
- `host.name`
- `k8s.pod.name`
- `trace_id` and `span_id`

Example investigation:

`Error-rate alert → dashboard identifies checkout v2.4 → trace finds slow payment span → trace ID opens matching error log → deployment metadata identifies the change`

Use standard semantic conventions where possible so different teams and backends interpret attributes consistently.

## 5. Four Golden Signals and RED/USE methods

### Four Golden Signals

- **Latency:** time required to serve requests; separate successful and failed requests where useful.
- **Traffic:** demand on the system, such as requests/second or messages/second.
- **Errors:** failed requests, incorrect results, timeouts, or degraded responses.
- **Saturation:** how close a constrained resource is to its limit, such as queue depth or thread-pool usage.

### RED method for services

- **Rate:** requests per unit of time.
- **Errors:** failed-request rate or ratio.
- **Duration:** latency distribution and percentiles.

### USE method for resources

- **Utilization:** percentage of time a resource is busy.
- **Saturation:** queued work that cannot be served immediately.
- **Errors:** resource-level failures.

Start with user-facing service symptoms, then use resource metrics to find causes.

## 6. Prometheus metric model

A Prometheus time series is identified by a metric name and label set:

```text
http_requests_total{service="checkout",method="POST",status="500"} 42
```

### Core metric types

- **Counter:** cumulative value that increases or resets, such as requests or errors. Use `rate()` or `increase()` over a time window.
- **Gauge:** current value that may rise or fall, such as temperature, memory, queue depth, or active requests.
- **Histogram:** counts observations in buckets and records count/sum. Useful for aggregatable latency distributions and percentile estimation.
- **Summary:** calculates configured client-side quantiles over a time window plus count/sum. Quantiles from different instances generally cannot be meaningfully aggregated.

Do not calculate the rate of an ordinary gauge. Do not average percentiles. Prefer histograms when aggregation across instances is important.

## 7. Labels and cardinality

Each unique label-value combination creates a new time series. **Cardinality** is the number of distinct series.

Good bounded labels:

- HTTP method;
- status class;
- service;
- region;
- environment.

Dangerous high-cardinality labels:

- user ID;
- request ID;
- trace ID;
- full URL with dynamic IDs;
- unbounded error messages.

Keep unique identifiers in logs/traces, not metric labels. High cardinality increases memory, storage, query cost, and operational risk.

## 8. Prometheus collection and PromQL

Prometheus commonly **scrapes** HTTP metric endpoints on a schedule. Exporters translate system or application data into Prometheus metrics. Service discovery finds targets dynamically.

Useful PromQL examples:

```promql
# Per-second request rate during the last 5 minutes
sum(rate(http_requests_total[5m]))

# Error ratio
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))

# 95th-percentile latency from a classic histogram
histogram_quantile(
  0.95,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m]))
)

# Node filesystem space used percentage
100 * (1 - node_filesystem_avail_bytes / node_filesystem_size_bytes)
```

An instant query evaluates one point in time; a range query evaluates repeated points over an interval. Recording rules precompute frequently used or expensive expressions.

## 9. OpenTelemetry architecture

OpenTelemetry (OTel) is a vendor-neutral framework for instrumenting, generating, collecting, and exporting telemetry.

### Instrumentation

- **Automatic/zero-code instrumentation:** captures common framework and library operations with little code change.
- **Manual instrumentation:** adds business-specific spans, metrics, and attributes.

Use both: automatic instrumentation provides broad coverage, while manual instrumentation adds domain meaning.

### Collector pipeline

`Application/Agent → Receiver → Processor → Exporter → Backend`

- **Receiver:** accepts or collects telemetry, such as OTLP.
- **Processor:** batches, filters, samples, transforms, redacts, or enriches data.
- **Exporter:** sends telemetry to one or more backends.
- **Connector:** joins pipelines while acting as an exporter and receiver.
- **Extension:** adds operational features such as health checks.

The Collector can run as an agent near workloads, as a central gateway, or in a combined design. Monitor the telemetry pipeline itself for dropped data, queue pressure, export failures, and resource saturation.

## 10. Trace context and sampling

Context propagation carries trace identity across HTTP, messaging, and service boundaries. If a service fails to propagate context, traces become disconnected.

Sampling controls trace volume:

- **Head sampling:** decides near the start; efficient but cannot see the final result.
- **Tail sampling:** decides after more or all of the trace is observed; can retain errors or slow traces but needs more buffering and infrastructure.

Sampling reduces volume but does not replace careful instrumentation. Document sampling policy so responders understand what may be missing.

## 11. Logs in production

Useful practices:

- write structured, timestamped logs;
- use consistent severity levels;
- include service, version, environment, operation, outcome, trace ID, and safe identifiers;
- log at meaningful boundaries, not every line of code;
- centralize collection and define retention;
- prevent multiline stack traces from being incorrectly split;
- avoid duplicate logging at every layer.

Never log passwords, tokens, session cookies, private keys, or unnecessary personal data. Apply redaction before export and use role-based access, encryption, audit logging, and retention controls.

## 12. Dashboards

A dashboard should answer a clear operational question. A useful service overview typically shows:

1. SLI/SLO status and remaining error budget;
2. traffic, errors, latency, and saturation;
3. dependencies;
4. deployments and other change events;
5. drill-down links to logs and traces.

Avoid decorative dashboards with no owner or action. Use consistent units, meaningful time windows, correct aggregation, clear legends, and variables with bounded values. Version dashboards as code when practical.

## 13. SLI, SLO, SLA, and error budget

- **SLI (Service Level Indicator):** a measured reliability signal, such as successful-request ratio or latency compliance.
- **SLO (Service Level Objective):** the target for an SLI over a time window, such as 99.9% successful requests in 30 days.
- **SLA (Service Level Agreement):** an external commitment that may include consequences.
- **Error budget:** tolerated unreliability: `1 − SLO`.

For a 99.9% availability SLO, the error budget is 0.1% during the measurement window. Error-budget burn rate shows how quickly that budget is being consumed. Multi-window burn-rate alerts can detect both fast severe incidents and slower sustained degradation.

Choose SLIs from the user's perspective and define numerator, denominator, valid events, exclusions, window, and data source precisely.

## 14. Alerting principles

Page for urgent, actionable symptoms that require human response. Create tickets or dashboard signals for non-urgent work.

A good alert includes:

- service and environment;
- what is wrong and user impact;
- current value and threshold/SLO;
- start time and useful labels;
- dashboard and query links;
- runbook link;
- owner and escalation route.

Prometheus alerting rules evaluate PromQL expressions. Alertmanager groups, deduplicates, routes, silences, and inhibits notifications.

Avoid:

- paging on every CPU spike;
- alerts without an owner or response;
- duplicate symptom and cause pages;
- thresholds copied without testing;
- permanently silenced noisy alerts.

## 15. Incident investigation workflow

1. **Acknowledge and assess:** verify user impact, scope, severity, and current SLO burn.
2. **Check changes:** deployments, feature flags, configuration, infrastructure, certificates, and dependencies.
3. **Use metrics:** identify when, where, and which service/version is abnormal.
4. **Use traces:** locate the slow or failed span and dependency path.
5. **Use logs:** inspect detailed events using trace IDs and bounded filters.
6. **Mitigate:** rollback, disable a feature, scale, fail over, rate-limit, or isolate.
7. **Verify recovery:** confirm user-facing SLIs, not only host health.
8. **Learn:** preserve timeline/evidence and improve code, telemetry, alerts, runbooks, and tests.

Correlation does not prove causation. Test hypotheses against timestamps, control groups, deployment versions, and multiple signals.

## 16. Common observability mistakes

- Collecting everything without a question, owner, or retention plan.
- Alerting only on infrastructure causes and missing user symptoms.
- Using averages that hide tail latency.
- High-cardinality metric labels.
- Missing timestamps, time synchronization, or trace propagation.
- Dashboards that aggregate different environments or versions incorrectly.
- Sampling away the traces needed for rare failures.
- Logging secrets or excessive personal data.
- Failing to monitor collectors, agents, rules, and notification paths.

## 17. Practical lab: Prometheus + Node Exporter

This Docker Compose lab exposes host-style metrics from Node Exporter and scrapes them with Prometheus.

Create:

```text
observability-lab/
├── compose.yaml
└── prometheus.yml
```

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

Replace placeholders with approved immutable versions or digests, then run:

```bash
docker compose up -d
docker compose ps
curl -fsS http://localhost:9100/metrics | head
curl -fsS http://localhost:9090/-/ready
```

Open `http://localhost:9090`, then try:

```promql
up
rate(node_cpu_seconds_total{mode!="idle"}[5m])
node_memory_MemAvailable_bytes
```

Verify target health under **Status → Targets**. Stop Node Exporter, observe `up` become `0`, inspect the target error, then restore it. Clean up with `docker compose down`.

## 18. Interview quick review

- Metrics show trends; logs explain events; traces show request paths; profiles show code-level resource use.
- Correlate signals using consistent resource attributes and trace/span IDs.
- Golden Signals: latency, traffic, errors, saturation.
- RED is service-focused; USE is resource-focused.
- Counter rises/resets; gauge rises/falls; histogram groups observations into buckets.
- Keep unique IDs out of metric labels to control cardinality.
- Prometheus scrapes and PromQL queries time series; Alertmanager handles notifications.
- OpenTelemetry instruments, collects, processes, and exports telemetry.
- SLI is a measurement, SLO is a target, SLA is an agreement, and error budget is tolerated unreliability.
- Alert on actionable user impact and investigate by moving from symptoms to correlated evidence.

## Official references

- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- [OpenTelemetry signals](https://opentelemetry.io/docs/concepts/signals/)
- [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)
- [Prometheus metric types](https://prometheus.io/docs/concepts/metric_types/)
- [PromQL basics](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [Prometheus Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/)
- [Grafana Alerting](https://grafana.com/docs/grafana/latest/alerting/)
- [Google SRE: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)

