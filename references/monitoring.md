# Monitoring & Observability Reference — Junior DevOps Survival Guide

## Table of Contents
1. Mental Model
2. Prometheus
3. Grafana
4. Alerting
5. Logging
6. The Three Pillars of Observability
7. Real-World Scenarios

---

## 1. Mental Model

Monitoring answers: "Is everything working?" and "What broke and why?"

Think of it like a car dashboard:
- **Metrics** = speedometer, fuel gauge, RPM (numbers over time)
- **Logs** = the trip computer history (detailed events)
- **Traces** = GPS tracking (follow a single request through the system)

**Prometheus** = collects and stores metrics (the data collector)
**Grafana** = visualizes metrics in dashboards (the display screen)
**Alertmanager** = sends notifications when something goes wrong (the warning light)

## 2. Prometheus

### How it works
Prometheus *pulls* metrics from your applications on a schedule (scraping). Your app exposes
a `/metrics` endpoint that returns data in Prometheus format.

### PromQL basics (querying metrics)
```promql
# Current value of a metric
up                                           # is the target alive? (1=yes, 0=no)

# Filter by labels
http_requests_total{method="GET", status="200"}

# Rate of change per second (for counters)
rate(http_requests_total[5m])                # requests per second over last 5 min

# Average over time
avg_over_time(node_cpu_seconds_total[1h])

# Aggregation
sum(rate(http_requests_total[5m])) by (service)  # total request rate per service
avg(node_memory_MemAvailable_bytes) by (instance)

# Math
(node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) / node_memory_MemTotal_bytes * 100
# → memory usage percentage

# Histogram quantiles (response time percentiles)
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))
# → 95th percentile response time
```

### Metric types
- **Counter** — only goes up (request count, error count, bytes sent). Use `rate()` to make it useful.
- **Gauge** — goes up and down (temperature, memory usage, active connections)
- **Histogram** — distribution of values (request duration buckets)
- **Summary** — like histogram but calculates percentiles on the client side

### Key metrics to watch

**Infrastructure:**
- CPU usage: `100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)`
- Memory usage: `(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100`
- Disk usage: `(1 - node_filesystem_avail_bytes / node_filesystem_size_bytes) * 100`
- Network: `rate(node_network_receive_bytes_total[5m])`

**Kubernetes:**
- Pod restarts: `kube_pod_container_status_restarts_total`
- Pod status: `kube_pod_status_phase`
- Deployment replicas: `kube_deployment_status_replicas_available`
- Resource requests vs limits vs actual usage

**Application (RED method):**
- **R**ate: `rate(http_requests_total[5m])` — how many requests per second?
- **E**rrors: `rate(http_requests_total{status=~"5.."}[5m])` — how many errors?
- **D**uration: `histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))` — how slow?

## 3. Grafana

### Navigation basics
- **Dashboards** — collections of panels (charts, tables, stats)
- **Panels** — individual visualizations
- **Data sources** — where Grafana gets data (Prometheus, Loki, etc.)
- **Variables** — dropdowns at the top of dashboards (select namespace, environment, etc.)
- **Time range** — top right corner, controls the time window

### Dashboard tips for beginners
- Start with pre-built dashboards (import by ID from grafana.com)
- Useful dashboard IDs: 1860 (Node Exporter), 315 (Kubernetes cluster), 13770 (Kube overview)
- Learn to read existing dashboards before building your own
- Use the "Explore" view to test PromQL queries before adding them to dashboards

### Building a basic dashboard
1. Click "+" → "New Dashboard" → "Add new panel"
2. Select Prometheus as the data source
3. Enter your PromQL query
4. Choose visualization type (time series, gauge, stat, table)
5. Set thresholds (green/yellow/red ranges)
6. Give it a meaningful title
7. Save the dashboard

## 4. Alerting

### Alert structure
```yaml
# Prometheus alerting rules
groups:
  - name: application-alerts
    rules:
      - alert: HighErrorRate
        expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.1
        for: 5m                     # must be true for 5 minutes
        labels:
          severity: critical
        annotations:
          summary: "High error rate on {{ $labels.instance }}"
          description: "Error rate is {{ $value }} errors/sec for the last 5 minutes."

      - alert: PodCrashLooping
        expr: rate(kube_pod_container_status_restarts_total[15m]) > 0
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Pod {{ $labels.pod }} is crash looping"
```

### Alert best practices
- **Always use `for` duration** — prevents alerts on brief spikes
- **Use meaningful severity labels** — critical (wake someone up), warning (fix tomorrow), info (FYI)
- **Include useful annotations** — what broke, how to fix it, link to runbook
- **Don't alert on everything** — alert fatigue is real. Alert on symptoms, not causes.
- **Route alerts properly** — critical → PagerDuty/phone, warning → Slack, info → email

### Golden signals (what to alert on)
1. **Latency** — is the service slow?
2. **Traffic** — are we getting expected request volume?
3. **Errors** — is the error rate abnormal?
4. **Saturation** — are we running out of CPU/memory/disk?

## 5. Logging

### Log aggregation tools
- **Loki** (by Grafana) — lightweight, integrates with Grafana
- **ELK/EFK Stack** — Elasticsearch + Logstash/Fluentd + Kibana (more powerful, more complex)
- **Cloud-native** — Azure Monitor, AWS CloudWatch

### Structured logging
```json
{
  "timestamp": "2025-03-11T10:30:00Z",
  "level": "error",
  "service": "user-api",
  "message": "Database connection timeout",
  "request_id": "abc-123",
  "duration_ms": 5000,
  "user_id": "user-456"
}
```

Structured logs (JSON) are much easier to search and filter than plain text logs.

### Log levels
- **DEBUG** — detailed dev info (never in production)
- **INFO** — normal operation events
- **WARN** — something unexpected but not broken
- **ERROR** — something failed, needs attention
- **FATAL** — the application is crashing

## 6. The Three Pillars of Observability

| Pillar | What | Tools | When to use |
|--------|------|-------|-------------|
| Metrics | Numbers over time | Prometheus, CloudWatch | "Is it broken? How broken?" |
| Logs | Detailed event records | Loki, ELK, CloudWatch | "What exactly happened?" |
| Traces | Request flow across services | Jaeger, Zipkin, X-Ray | "Where is the bottleneck?" |

Start with metrics and logs. Add tracing when you have microservices and need to follow
requests across multiple services.

## 7. Real-World Scenarios

### "Something is slow — where do I look?"
1. Check Grafana dashboards for the affected service
2. Look at the RED metrics: Rate, Errors, Duration
3. Check if CPU/memory is saturated
4. Check database query times
5. If microservices: use tracing to find the slow service
6. Check logs for errors or warnings around the time it got slow

### "Set up monitoring for a new service"
1. Add Prometheus metrics to your app (use a client library)
2. Expose `/metrics` endpoint
3. Add a scrape target in Prometheus config
4. Import or create a Grafana dashboard
5. Set up alerts for error rate, latency, and resource usage
6. Test the alerts by intentionally breaking something in dev

### "I got paged — what do I do?"
1. Read the alert — what metric triggered it? What's the severity?
2. Check the dashboard linked in the alert
3. Check logs for the affected service
4. If critical: mitigate first (rollback, scale up, restart), investigate later
5. Communicate in the incident channel
6. Write a postmortem after it's resolved
