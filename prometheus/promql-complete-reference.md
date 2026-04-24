# PromQL Complete Reference Guide

Comprehensive documentation for PromQL (Prometheus Query Language) including functions, operators, best practices, and Grafana integration.

---

## Table of Contents

1. [Introduction](#introduction)
2. [Data Types](#data-types)
3. [Metric Types](#metric-types)
4. [Selectors](#selectors)
5. [Operators](#operators)
6. [Functions](#functions)
7. [Aggregation Operators](#aggregation-operators)
8. [Best Practices](#best-practices)
9. [Common Patterns](#common-patterns)
10. [Recording Rules](#recording-rules)
11. [Alerting](#alerting)
12. [Grafana Integration](#grafana-integration)
13. [Query Optimization](#query-optimization)

---

## Introduction

PromQL (Prometheus Query Language) is the query language for Prometheus, a functional query language that lets users select and aggregate time series data in real time.

### Query Types

- **Instant Query**: Evaluated at a single point in time
- **Range Query**: Evaluated at equally-spaced steps between start and end time

---

## Data Types

PromQL expressions can evaluate to one of four types:

### 1. Instant Vector
A set of time series containing a single sample for each time series, all sharing the same timestamp.

```promql
http_requests_total
```

### 2. Range Vector
A set of time series containing a range of data points over time for each time series.

```promql
http_requests_total[5m]
```

### 3. Scalar
A simple numeric floating point value.

```promql
123.45
```

### 4. String
A simple string value (currently unused in PromQL).

---

## Metric Types

### Counter
Cumulative metrics that only increase (or reset to zero). By convention, end with `_total`.

**Examples:**
- `http_requests_total` - total requests since start
- `errors_total` - total errors since start
- `bytes_sent_total` - total bytes sent

**Functions to use:** `rate()`, `increase()`, `irate()`

### Gauge
Metrics that can go up and down, measuring current state.

**Examples:**
- `cpu_used` - current CPU percentage
- `mem_used_bytes` - current memory usage
- `temperature` - current temperature

**Functions to use:** `delta()`, `deriv()`

### Histogram
Measures distribution of events across configurable buckets.

**Components:**
- `<metric>_bucket{le="<upper_bound>"}` - count of observations ≤ upper bound
- `<metric>_count` - total count of observations
- `<metric>_sum` - sum of all observed values

**Functions to use:** `histogram_quantile()`, `histogram_count()`, `histogram_sum()`

### Summary
Similar to histogram but calculates quantiles on the client side. Cannot be meaningfully aggregated across instances.

---

## Selectors

### Instant Vector Selectors

Select time series and a single sample value at a given timestamp.

```promql
# All time series with metric name
http_requests_total

# Filter by exact label match
http_requests_total{job="apiserver", handler="/api/comments"}

# Regex match
http_requests_total{job=~".*server"}

# Negative match
http_requests_total{method!="GET"}

# Regex negative match
http_requests_total{status!~"4.."}

# Multiple matchers for same label
http_requests_total{replica!="rep-a",replica=~"rep.*"}
```

### Range Vector Selectors

Select a range of samples back from the current instant.

```promql
# Last 5 minutes
http_requests_total[5m]

# With label filters
http_requests_total{job="prometheus"}[5m]
```

### Time Units

- `ms` - milliseconds
- `s` - seconds
- `m` - minutes
- `h` - hours
- `d` - days
- `w` - weeks
- `y` - years

### Offset Modifier

Change the time offset for instant and range vectors.

```promql
# Value from 5 minutes ago
http_requests_total offset 5m

# Rate from 1 week ago
rate(http_requests_total[5m] offset 1w)

# Negative offset (look ahead)
rate(http_requests_total[5m] offset -1w)
```

### @ Modifier

Change evaluation time to a specific Unix timestamp.

```promql
# Value at specific timestamp
http_requests_total @ 1609746000

# Rate at specific time
rate(http_requests_total[5m] @ 1609746000)

# Special values for range queries
http_requests_total @ start()
rate(http_requests_total[5m] @ end())
```

### Subqueries

Run instant queries for a given range and resolution.

**Syntax:** `<instant_query>[<range>:<resolution>]`

```promql
# 5-minute rate for past 30 minutes, 1-minute resolution
rate(http_requests_total[5m])[30m:1m]

# Nested subquery
max_over_time(deriv(rate(distance_covered_total[5s])[30s:5s])[10m:])
```

---

## Operators

### Unary Operators

- `-` (unary minus) - Inverts sign

```promql
-temperature
```

### Arithmetic Binary Operators

| Operator | Description |
|----------|-------------|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `%` | Modulo |
| `^` | Power/Exponentiation |

```promql
# Vector + Scalar
temperature + 5

# Vector / Vector (label matching)
memory_used_bytes / memory_limit_bytes

# Complex calculation
(instance_memory_limit_bytes - instance_memory_usage_bytes) / 1024 / 1024
```

### Comparison Binary Operators

| Operator | Description |
|----------|-------------|
| `==` | Equal |
| `!=` | Not equal |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater or equal |
| `<=` | Less or equal |

**With `bool` modifier:** Returns 0 or 1 instead of filtering.

```promql
# Filter (default)
temperature > 30

# Return 0/1
temperature > bool 30
```

### Logical/Set Operators

| Operator | Description |
|----------|-------------|
| `and` | Intersection |
| `or` | Union |
| `unless` | Complement |

```promql
# Elements in both vectors
up and on(job, instance) target_info

# All elements from both
vector1 or vector2

# Elements in vector1 not in vector2
up unless on(job, instance) maintenance_mode
```

### Vector Matching

#### One-to-One Matching

```promql
# Match on all labels
vector1 / vector2

# Ignore specific labels
vector1 / ignoring(code) vector2

# Match only on specific labels
vector1 / on(job, instance) vector2
```

#### Many-to-One / One-to-Many

```promql
# Many-to-one (left has higher cardinality)
method_code:http_errors:rate5m / ignoring(code) group_left method:http_requests:rate5m

# One-to-many (right has higher cardinality)
vector1 / on(labels) group_right(extra_labels) vector2
```

#### Fill Modifiers (Experimental)

```promql
# Fill missing with 0
vector1 / ignoring(code) fill(0) vector2

# Fill only left side
vector1 / ignoring(code) fill_left(0) vector2

# Fill only right side
vector1 / ignoring(code) fill_right(0) vector2
```

### Operator Precedence

1. `^`
2. `*`, `/`, `%`, `atan2`
3. `+`, `-`
4. `==`, `!=`, `<=`, `<`, `>=`, `>`
5. `and`, `unless`
6. `or`

---

## Aggregation Operators

Aggregate elements of a single instant vector.

### Basic Aggregations

| Operator | Description |
|----------|-------------|
| `sum(v)` | Calculate sum over dimensions |
| `avg(v)` | Calculate arithmetic average |
| `min(v)` | Select minimum value |
| `max(v)` | Select maximum value |
| `count(v)` | Count number of elements |
| `group(v)` | All values set to 1 |
| `stddev(v)` | Population standard deviation |
| `stdvar(v)` | Population variance |

### Top/Bottom K

| Operator | Description |
|----------|-------------|
| `topk(k, v)` | Largest k elements by value |
| `bottomk(k, v)` | Smallest k elements by value |

### Quantiles

| Operator | Description |
|----------|-------------|
| `quantile(φ, v)` | Calculate φ-quantile (0 ≤ φ ≤ 1) |
| `count_values(l, v)` | Count elements with same value |

### Experimental Functions

| Operator | Description |
|----------|-------------|
| `limitk(k, v)` | Sample k elements (deterministic) |
| `limit_ratio(r, v)` | Sample ratio r of elements |

### Aggregation Clauses

```promql
# Aggregate over all labels
sum(http_requests_total)

# Preserve specific labels
sum by (job, instance) (http_requests_total)

# Remove specific labels
sum without (instance) (http_requests_total)

# With parameters
topk(5, sum by (app, proc) (rate(instance_cpu_time_ns[5m])))
```

---

## Functions

### Rate Functions

#### `rate(v range-vector)`
Per-second average rate over time range. Use with counters.

```promql
rate(http_requests_total[5m])
```

#### `irate(v range-vector)`
Instant per-second rate (last 2 points). Use for volatile counters.

```promql
irate(http_requests_total[5m])
```

#### `increase(v range-vector)`
Total increase over time range. Counter equivalent of `rate() * seconds`.

```promql
increase(http_requests_total[1h])
```

#### `delta(v range-vector)`
Difference between first and last value. Use with gauges.

```promql
delta(cpu_temp_celsius[2h])
```

#### `idelta(v range-vector)`
Instant difference (last 2 points).

```promql
idelta(temperature[5m])
```

#### `resets(v range-vector)`
Count counter resets in time range.

```promql
resets(http_requests_total[1h])
```

#### `changes(v range-vector)`
Count value changes in time range.

```promql
changes(temperature[1h])
```

### Aggregation Over Time Functions

#### `sum_over_time(v range-vector)`
Sum of all values in range.

```promql
sum_over_time(temperature[1h])
```

#### `avg_over_time(v range-vector)`
Average of all values in range.

```promql
avg_over_time(cpu_usage[1h])
```

#### `min_over_time(v range-vector)`
Minimum value in range.

```promql
min_over_time(temperature[24h])
```

#### `max_over_time(v range-vector)`
Maximum value in range.

```promql
max_over_time(memory_usage[1h])
```

#### `count_over_time(v range-vector)`
Count of samples in range.

```promql
count_over_time(up[1h])
```

#### `quantile_over_time(φ, v range-vector)`
φ-quantile of values in range.

```promql
quantile_over_time(0.95, response_time[1h])
```

#### `stddev_over_time(v range-vector)`
Standard deviation over time.

```promql
stddev_over_time(cpu_usage[1h])
```

#### `stdvar_over_time(v range-vector)`
Variance over time.

```promql
stdvar_over_time(cpu_usage[1h])
```

#### `absent_over_time(v range-vector)`
Returns 1 if no samples in range, empty otherwise.

```promql
absent_over_time(up{job="critical"}[1h])
```

#### `present_over_time(v range-vector)`
Returns 1 if any samples in range.

```promql
present_over_time(up[1h])
```

### Histogram Functions

#### `histogram_quantile(φ, b instant-vector)`
Calculate φ-quantile from histogram buckets.

```promql
# Classic histogram
histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[10m])) by (le))

# Native histogram
histogram_quantile(0.95, sum(rate(http_request_duration_seconds[10m])) by (job))
```

#### `histogram_count(v instant-vector)`
Return count of observations in histogram.

```promql
histogram_count(rate(http_request_duration_seconds[10m]))
```

#### `histogram_sum(v instant-vector)`
Return sum of observations in histogram.

```promql
histogram_sum(rate(http_request_duration_seconds[10m]))
```

#### `histogram_avg(v instant-vector)`
Return average of observations in histogram.

```promql
histogram_avg(rate(http_request_duration_seconds[5m]))
```

#### `histogram_stddev(v instant-vector)`
Return estimated standard deviation.

```promql
histogram_stddev(request_size_bytes)
```

#### `histogram_stdvar(v instant-vector)`
Return estimated variance.

```promql
histogram_stdvar(request_size_bytes)
```

#### `histogram_fraction(lower, upper, b instant-vector)`
Return fraction of observations between bounds.

```promql
histogram_fraction(0, 0.2, rate(http_request_duration_seconds[1h]))
```

### Math Functions

| Function | Description | Example |
|----------|-------------|---------|
| `abs(v)` | Absolute value | `abs(temperature)` |
| `ceil(v)` | Round up | `ceil(memory_bytes / 1024)` |
| `floor(v)` | Round down | `floor(cpu_percent)` |
| `exp(v)` | Exponential | `exp(growth_rate)` |
| `ln(v)` | Natural logarithm | `ln(request_size)` |
| `log2(v)` | Base-2 logarithm | `log2(bytes)` |
| `log10(v)` | Base-10 logarithm | `log10(errors)` |
| `sqrt(v)` | Square root | `sqrt(variance)` |
| `round(v)` | Round to nearest | `round(temperature, 0.5)` |
| `clamp(v, min, max)` | Clamp to range | `clamp(cpu_percent, 0, 100)` |
| `clamp_min(v, min)` | Minimum clamp | `clamp_min(temperature, 0)` |
| `clamp_max(v, max)` | Maximum clamp | `clamp_max(pressure, 100)` |
| `sgn(v)` | Sign (-1, 0, 1) | `sgn(delta)` |

### Time Functions

| Function | Description | Returns |
|----------|-------------|---------|
| `time()` | Current Unix timestamp | Scalar |
| `timestamp(v)` | Timestamp of samples | Vector |
| `day_of_month(v)` | Day of month (1-31) | Vector |
| `day_of_week(v)` | Day of week (0-6) | Vector |
| `day_of_year(v)` | Day of year (1-366) | Vector |
| `days_in_month(v)` | Days in month (28-31) | Vector |
| `hour(v)` | Hour of day (0-23) | Vector |
| `minute(v)` | Minute of hour (0-59) | Vector |
| `month(v)` | Month of year (1-12) | Vector |
| `year(v)` | Year | Vector |

```promql
# Current time
time()

# Day of week for current time
day_of_week()

# Hour of day for metric
hour(timestamp(cpu_usage))
```

### Label Functions

#### `label_replace(v, dst_label, replacement, src_label, regex)`
Add/modify labels using regex.

```promql
label_replace(up, "datacenter", "$1", "instance", "([^.]+).*")
```

#### `label_join(v, dst_label, separator, src_label_1, ...)`
Join multiple labels into one.

```promql
label_join(up, "full_name", "-", "namespace", "pod")
```

### Prediction Functions

#### `predict_linear(v range-vector, t scalar)`
Predict value t seconds into future using linear regression.

```promql
# Predict disk space in 4 hours
predict_linear(node_filesystem_avail_bytes[6h], 4*60*60)
```

#### `double_exponential_smoothing(v, sf, tf)` (Experimental)
Double exponential smoothing with trend.

```promql
double_exponential_smoothing(cpu_usage[24h], 0.5, 0.3)
```

### Type Conversion Functions

#### `vector(s scalar)`
Convert scalar to single-element vector.

```promql
vector(100)
```

#### `scalar(v instant-vector)`
Convert single-element vector to scalar.

```promql
scalar(up{job="api"}) * 100
```

### Other Functions

#### `absent(v instant-vector)`
Returns 1 if no matching series, empty otherwise.

```promql
absent(up{job="critical_service"})
```

#### `info(v instant-vector, [data-label-selector])` (Experimental)
Join info metrics to add metadata labels.

```promql
info(rate(http_requests_total[2m]), {k8s_cluster_name=~".+"})
```

#### `sort(v instant-vector)`
Sort by value ascending.

```promql
sort(cpu_usage)
```

#### `sort_desc(v instant-vector)`
Sort by value descending.

```promql
sort_desc(memory_usage)
```

#### `sort_by_label(v, label1, ...)`
Sort by label values.

```promql
sort_by_label(up, "instance")
```

#### `sort_by_label_desc(v, label1, ...)`
Sort by label values descending.

```promql
sort_by_label_desc(up, "instance")
```

---

## Best Practices

### Query Performance

1. **Filter Early**: Use specific label matchers to reduce series count
2. **Prefer `=` over `=~`**: Equality matching is faster than regex
3. **Use Recording Rules**: Pre-compute expensive queries
4. **Avoid High Cardinality**: Don't use labels with unbounded values (user IDs, emails, IPs)
5. **Match Intervals to Scrape**: Use appropriate rate() intervals (2-3x scrape interval)

### Rate Functions

1. **Use `rate()` for counters**: Never query counters directly
2. **Use `irate()` for volatile metrics**: Quick changes at high resolution
3. **Rate before aggregation**: Calculate rate() first, then aggregate
4. **Choose appropriate time ranges**: At least 2-3x scrape interval

```promql
# Good
sum(rate(http_requests_total[5m])) by (job)

# Bad - aggregation before rate
rate(sum(http_requests_total)[5m])
```

### Alerting

1. **Use `for` clause**: Avoid flapping alerts (5m+ recommended)
2. **Include runbook links**: Help responders act quickly
3. **Use severity levels**: Route critical vs warning differently
4. **Test queries**: Validate in Prometheus UI before deploying

```promql
# Good alert expression
sum(rate(http_requests_total{status=~"5.."}[5m])) by (service)
/
sum(rate(http_requests_total[5m])) by (service)
> 0.05
for: 5m
```

### Histograms

1. **Use appropriate buckets**: Know your value distribution
2. **Aggregate before quantile**: Sum buckets, then calculate quantile
3. **Include `le` label**: Required for histogram_quantile()

```promql
# Correct
histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[10m])) by (le, job))
```

---

## Common Patterns

### Error Rate Calculation

```promql
# Error ratio
sum(rate(http_requests_total{status=~"5.."}[5m])) by (service)
/
sum(rate(http_requests_total[5m])) by (service)
```

### Availability (Uptime)

```promql
# Service availability percentage
avg_over_time(up{job="api"}[5m]) * 100
```

### Latency Percentiles

```promql
# P95 latency
histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service))

# P99 latency
histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service))
```

### Resource Utilization

```promql
# Memory usage percentage
container_memory_usage_bytes / container_spec_memory_limit_bytes * 100

# CPU usage percentage
rate(container_cpu_usage_seconds_total[5m]) * 100

# Disk usage percentage
(1 - node_filesystem_avail_bytes / node_filesystem_size_bytes) * 100
```

### Capacity Planning

```proql
# Predict disk exhaustion
predict_linear(node_filesystem_avail_bytes[6h], 4*60*60) < 0

# Growth rate
deriv(node_filesystem_size_bytes[7d])
```

### Instance Counting

```promql
# Count running instances
count(up{job="api"})

# Count by status
count by (status) (up)
```

### Top Consumers

```promql
# Top 5 CPU consumers
topk(5, sum by (pod) (rate(container_cpu_usage_seconds_total[5m])))

# Bottom 3 memory users
bottomk(3, container_memory_usage_bytes)
```

---

## Recording Rules

### Purpose

Pre-compute expensive PromQL expressions at regular intervals and store results as new time series.

**Benefits:**
- Dashboard performance: Load in milliseconds instead of seconds
- Reduced Prometheus load: Calculate once per evaluation cycle
- Faster queries: Single time series lookup
- Efficient high cardinality: Store only aggregated results

### Naming Convention

Format: `level:metric:operations`

- **level**: Aggregation level (instance, job, service, cluster)
- **metric**: Metric name (strip `_total` for rates)
- **operations**: Applied operations (newest first)

```yaml
groups:
  - name: http_recording_rules
    interval: 15s
    rules:
      # Pre-compute request rates
      - record: job:http_requests:rate5m
        expr: |
          sum by (job, status_code) (
            rate(http_requests_total[5m])
          )

      # Pre-compute error rates
      - record: job:http_errors:rate5m
        expr: |
          sum by (job) (
            rate(http_requests_total{status_code=~"5.."}[5m])
          )

      # Pre-compute latency percentiles
      - record: job:http_duration:p99
        expr: |
          histogram_quantile(0.99,
            sum by (job, le) (
              rate(http_request_duration_seconds_bucket[5m])
            )
          )

      # Error ratio
      - record: job:http_error_ratio:rate5m
        expr: |
          sum by (job) (
            rate(http_requests_total{status_code=~"5.."}[5m])
          )
          /
          sum by (job) (
            rate(http_requests_total[5m])
          )
```

### Usage in Alerts

```yaml
groups:
  - name: alerts
    rules:
      # Use recording rule instead of raw expression
      - alert: HighErrorRate
        expr: job:http_error_ratio:rate5m > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High error rate on {{ $labels.job }}"
```

### Best Practices

1. **Document rules**: Add comments explaining purpose
2. **Monitor rule performance**: Track evaluation duration
3. **Test thoroughly**: Validate with promtool before deploying
4. **Build hierarchies**: Aggregate from fine to coarse grain
5. **Match evaluation interval**: Faster for alerts, slower for dashboards
6. **Follow naming conventions**: Use `level:metric:operations` format

### When to Use

| Scenario | Use Recording Rule? |
|----------|-------------------|
| Dashboard query runs slowly | Yes |
| Query used by multiple alerts | Yes |
| Federation target metric | Yes |
| SLO calculations | Yes |
| One-off ad-hoc query | No |
| Simple metric lookup | No |

---

## Alerting

### Alert Rule Structure

```yaml
groups:
  - name: example_alerts
    rules:
      - alert: HighErrorRate
        expr: sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m])) > 0.05
        for: 5m
        labels:
          severity: critical
          team: backend
        annotations:
          summary: "High error rate detected"
          description: "Error rate is {{ $value }}% on {{ $labels.job }}"
          runbook_url: "https://wiki.example.com/runbooks/high-error-rate"
```

### Multi-Window Burn Rate Alerts

```yaml
groups:
  - name: slo_burn_rate
    rules:
      # Fast burn - 14.4x burn rate for 1 hour
      - alert: SLOFastBurn
        expr: |
          (
            sum(rate(http_errors_total[5m])) / sum(rate(http_requests_total[5m]))
          ) > (14.4 * (1 - 0.999))
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "High error budget burn rate"

      # Slow burn - 6x burn rate for 6 hours
      - alert: SLOSlowBurn
        expr: |
          (
            sum(rate(http_errors_total[30m])) / sum(rate(http_requests_total[30m]))
          ) > (6 * (1 - 0.999))
        for: 15m
        labels:
          severity: warning
```

### Alert Best Practices

1. **Symptom-based alerts**: Alert on user-visible symptoms
2. **Use `for` clause**: Prevent flapping (minimum 2-5m)
3. **Meaningful annotations**: Include context and runbooks
4. **Appropriate severity**: Critical vs Warning vs Info
5. **Test alerts**: Verify they fire correctly
6. **Use recording rules**: Pre-compute complex expressions

### Testing Alerts

Create synthetic metrics for testing:

```yaml
# test_metrics.yml
groups:
  - name: test_metrics
    rules:
      - record: http_requests_total{job="test", status="200"}
        expr: vector(1000)
      
      - record: http_requests_total{job="test", status="500"}
        expr: vector(50)
```

---

## Grafana Integration

### Template Variables

Grafana supports template variables to make dashboards dynamic.

#### Variable Types

| Query Type | Input | Description | API Endpoint |
|------------|-------|-------------|--------------|
| `Label names` | `metric` | Returns label names for metric | `/api/v1/labels` |
| `Label values` | `label`, `metric` | Returns label values | `/api/v1/label/{label}/values` |
| `Metrics` | `metric` | Returns metric names | `/api/v1/label/__name__/values` |
| `Query result` | `query` | Returns query results | `/api/v1/query` |
| `Series query` | `metric`, `label` | Returns time series | `/api/v1/series` |

#### Variable Syntax

```promql
# Dollar syntax (easier to read)
rate(http_requests_total{job=~"$job"}[$_rate_interval])

# Double bracket syntax (allows variables in middle of words)
rate(http_requests_total{job=~"[[job]]"}[$_rate_interval])
```

### Built-in Variables

#### `$__interval`

Automatically calculated interval based on time range and graph resolution.

```promql
# Group by calculated interval
sum by (time($__interval)) (metric)
```

#### `$__interval_ms`

Interval in milliseconds.

```promql
# Use in calculations
metric * $__interval_ms / 1000
```

#### `$__range`

Current dashboard time range.

```promql
# Use range in query
rate(http_requests_total[$__range])
```

#### `$__range_s`

Range in seconds.

```promql
query_result(max_over_time(metric[${__range_s}s]) != 0)
```

#### `$__range_ms`

Range in milliseconds.

### `$__rate_interval` (Recommended)

**Grafana recommends using `$__rate_interval` with `rate()` and `increase()` functions.**

#### Calculation

```
$__rate_interval = max($__interval + scrape_interval, 4 * scrape_interval)
```

Where `scrape_interval` is:
- The "Min step" setting per PromQL query (if set)
- Otherwise, the Prometheus data source's scrape interval setting

#### Why Use It?

- **Avoids gaps**: Always at least 4x scrape interval
- **Prevents inaccuracies**: Handles Prometheus-specific issues
- **Dynamic**: Adjusts to dashboard time range
- **Just works**: No manual tuning needed

#### Usage

```promql
# Recommended
rate(http_requests_total[$__rate_interval])

# Instead of hardcoded
rate(http_requests_total[5m])

# Instead of $__interval
rate(http_requests_total[$__interval])
```

#### Example Dashboard Query

```promql
# Request rate with dynamic interval
sum by (job) (
  rate(http_requests_total{job=~"$job"}[$__rate_interval])
)

# Error rate percentage
sum by (job) (
  rate(http_requests_total{job=~"$job", status=~"5.."}[$__rate_interval])
)
/
sum by (job) (
  rate(http_requests_total{job=~"$job"}[$__rate_interval])
)
* 100

# P95 latency
histogram_quantile(
  0.95,
  sum by (job, le) (
    rate(http_request_duration_seconds_bucket{job=~"$job"}[$__rate_interval])
  )
)
```

### Query Options

#### Min Step

Defines lower bound on interval between data points.

```json
{
  "minStep": "1m",
  "interval": "$__rate_interval"
}
```

#### Resolution

Affects how `$__interval` is calculated but not scrape interval.

### Filters Variable Type

Special variable type for dynamic label/value filters across all queries.

```json
{
  "type": "filters",
  "datasource": "prometheus",
  "name": "filters"
}
```

Automatically adds filters to all Prometheus queries:
```
{environment="production", region="us-east-1"}
```

### Query Editor Features

Grafana provides a visual query builder:

1. **Metric Selection**: Choose metric from dropdown
2. **Label Filtering**: Add label matchers
3. **Functions**: Add rate(), sum(), etc.
4. **Validation**: Verify selector validity
5. **Min Step**: Set query interval hint

### Exemplars

Grafana can display exemplars (specific traces) alongside metrics:

- Link metrics to traces
- Configure in data source settings
- Click on graph to view exemplar details

---

## Query Optimization

### Common Issues

#### Slow Queries

**Causes:**
- Too many time series (high cardinality)
- Long time ranges
- Complex aggregations
- Regex label matchers

**Solutions:**
```promql
# Bad - matches thousands of series
{__name__=~".*"}

# Good - specific metric
http_requests_total{job="api"}

# Bad - regex matching
{job=~"api.*server.*prod.*"}

# Good - equality matching
{job="api-server-prod"}
```

#### Cardinality Explosions

**Problem:** Labels with unbounded values

```promql
# Bad - user_id has millions of values
sum by (user_id) (requests_total)

# Good - aggregate to service level
sum by (service) (requests_total)
```

### Optimization Techniques

#### 1. Filter Early

```promql
# Bad - filter after aggregation
sum(http_requests_total){job="api"}

# Good - filter before aggregation
sum(http_requests_total{job="api"})
```

#### 2. Use Recording Rules

```yaml
# Pre-compute expensive query
- record: job:http_request_rate:rate5m
  expr: sum by (job) (rate(http_requests_total[5m]))
```

```promql
# Use pre-computed metric
job:http_request_rate:rate5m
```

#### 3. Appropriate Time Ranges

```promql
# Bad - too short for scrape interval
rate(http_requests_total[30s])  # if scrape is 30s

# Good - 2-3x scrape interval
rate(http_requests_total[2m])   # for 30s scrape
rate(http_requests_total[5m])   # for 60s scrape
```

#### 4. Avoid Unnecessary Aggregations

```promql
# Bad - double aggregation
sum(sum by (job) (http_requests_total))

# Good - single aggregation
sum by (job) (http_requests_total)
```

#### 5. Use `without` vs `by` Appropriately

```promql
# When keeping few labels
sum by (job, instance) (metric)

# When removing few labels
sum without (pod, container) (metric)
```

### Performance Comparison

| Query Type | Dashboard Load | Prometheus CPU |
|------------|---------------|----------------|
| Raw query (high cardinality) | 2-30 seconds | High per query |
| Recording rule | 50-200ms | Once per cycle |

### Monitoring Query Performance

```promql
# Slow query log
prometheus_engine_query_duration_seconds

# Query rate
rate(prometheus_engine_queries_total[5m])

# Rule evaluation duration
prometheus_rule_group_duration_seconds
```

---

## Appendix: Quick Reference

### Common Functions Cheat Sheet

```promql
# Rates (counters)
rate(metric[5m])           # Per-second rate
irate(metric[5m])          # Instant rate
increase(metric[1h])       # Total increase

# Changes (gauges)
delta(metric[1h])          # Difference
deriv(metric[1h])          # Per-second derivative

# Aggregations
sum by (label) (metric)    # Sum
avg by (label) (metric)    # Average
max by (label) (metric)    # Maximum
min by (label) (metric)    # Minimum
count by (label) (metric)  # Count
topk(5, metric)            # Top 5

# Histograms
histogram_quantile(0.95, buckets)  # P95
histogram_count(histogram)         # Count
histogram_avg(histogram)           # Average

# Time
time()                     # Current timestamp
hour()                     # Hour of day
day_of_week()              # Day of week

# Labels
label_replace(v, "new", "$1", "old", "(.*)")
label_join(v, "joined", "-", "label1", "label2")

# Absence
absent(metric)             # 1 if missing
absent_over_time(metric[1h])  # 1 if missing for 1h
```

### Grafana Variables Quick Reference

```promql
# Rate interval (RECOMMENDED)
rate(metric[$__rate_interval])

# Dynamic range
rate(metric[$__range])

# Interval-based grouping
sum by (time($__interval)) (metric)

# Template variables
metric{job=~"$job", instance=~"$instance"}
metric{job=~"[[job]]"}

# Range in seconds
query_result(max_over_time(metric[${__range_s}s]))
```

### Alert Templates

```yaml
# Basic threshold alert
- alert: HighUsage
  expr: metric > threshold
  for: 5m
  labels:
    severity: warning
  annotations:
    summary: "{{ $labels.instance }} usage high"
    description: "Value: {{ $value }}"

# Rate-based alert
- alert: HighErrorRate
  expr: sum(rate(errors[5m])) / sum(rate(requests[5m])) > 0.05
  for: 5m
  labels:
    severity: critical

# Absence alert
- alert: ServiceDown
  expr: absent(up{job="critical"})
  for: 1m
  labels:
    severity: critical
```

---

## Resources

- [Official Prometheus Documentation](https://prometheus.io/docs/)
- [PromQL Cheat Sheet](https://promlabs.com/promql-cheat-sheet/)
- [Grafana Prometheus Docs](https://grafana.com/docs/grafana/latest/datasources/prometheus/)
- [Prometheus Best Practices](https://prometheus.io/docs/practices/)
- [Recording Rules Guide](https://prometheus.io/docs/practices/rules/)
