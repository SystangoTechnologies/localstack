# CloudWatch — AWS CLI Commands for LocalStack

## Step-by-Step Execution Guide

> **Prerequisites:**
> - LocalStack is running
> - AWS CLI v2 is installed
> - All parameter values are defined in [`parameters.md`](./parameters.md)
>
> **Dependency Note:** CloudWatch is mostly independent. Log group creation and custom metrics require no other services. Alarm actions (Step 17–18) reference an SNS topic from the SNS section. Lambda log retrieval (Step 20) requires Lambda functions from the Lambda section to have been invoked at least once.

---

## PART A — Log Groups and Retention

---

### Step 1 — Create Custom Log Groups

```bash
awslocal logs create-log-group \
  --log-group-name /app/order-service/api
```

```bash
awslocal logs create-log-group \
  --log-group-name /app/order-service/errors
```

**What this does:**
Creates two custom log groups for the order service. The `/app/` prefix distinguishes application logs from AWS-managed logs (`/aws/`). Lambda log groups are auto-created — these are for custom application logging.

**Verification:**

```bash
awslocal logs describe-log-groups \
  --log-group-name-prefix /app/order-service
```

**Expected Output:**

```json
{
    "logGroups": [
        {
            "logGroupName": "/app/order-service/api",
            "creationTime": ...,
            "storedBytes": 0
        },
        {
            "logGroupName": "/app/order-service/errors",
            "creationTime": ...,
            "storedBytes": 0
        }
    ]
}
```

---

### Step 2 — Set Retention Policies

```bash
awslocal logs put-retention-policy \
  --log-group-name /app/order-service/api \
  --retention-in-days 30
```

```bash
awslocal logs put-retention-policy \
  --log-group-name /app/order-service/errors \
  --retention-in-days 90
```

**What this does:**
Sets retention policies on both log groups. API logs expire after 30 days. Error logs are retained for 90 days (longer for investigation). Without a retention policy, logs are stored indefinitely — this controls storage costs.

**Verification:**

```bash
awslocal logs describe-log-groups \
  --log-group-name-prefix /app/order-service
```

**Expected Output (partial):**

```json
{
    "logGroups": [
        {"logGroupName": "/app/order-service/api", "retentionInDays": 30},
        {"logGroupName": "/app/order-service/errors", "retentionInDays": 90}
    ]
}
```

---

### Step 3 — Set Retention on Lambda Log Groups

If Lambda functions have been invoked, their log groups exist. Set retention on them:

```bash
awslocal logs put-retention-policy \
  --log-group-name /aws/lambda/order-processor \
  --retention-in-days 30
```

```bash
awslocal logs put-retention-policy \
  --log-group-name /aws/lambda/notification-sender \
  --retention-in-days 14
```

```bash
awslocal logs put-retention-policy \
  --log-group-name /aws/lambda/health-checker \
  --retention-in-days 7
```

**What this does:**
Sets different retention periods based on criticality. Production functions get 30 days. Utility functions get shorter retention. If the log group doesn't exist yet (Lambda hasn't been invoked), this command will fail — that's expected.

---

### Step 4 — Tag Log Groups

```bash
awslocal logs tag-log-group \
  --log-group-name /app/order-service/api \
  --tags '{"Environment": "local", "Service": "order-service"}'
```

```bash
awslocal logs tag-log-group \
  --log-group-name /app/order-service/errors \
  --tags '{"Environment": "local", "Service": "order-service"}'
```

**What this does:**
Adds metadata tags to log groups for filtering and organization.

**Verification:**

```bash
awslocal logs list-tags-log-group \
  --log-group-name /app/order-service/api
```

**Expected Output:**

```json
{
    "tags": {
        "Environment": "local",
        "Service": "order-service"
    }
}
```

---

## PART B — Log Streams and Events

---

### Step 5 — Create Log Streams

```bash
awslocal logs create-log-stream \
  --log-group-name /app/order-service/api \
  --log-stream-name instance-001
```

```bash
awslocal logs create-log-stream \
  --log-group-name /app/order-service/api \
  --log-stream-name instance-002
```

```bash
awslocal logs create-log-stream \
  --log-group-name /app/order-service/errors \
  --log-stream-name "2026/02/10"
```

**What this does:**
Creates log streams within the log groups. Each stream represents a source (application instance, daily partition, etc.). Log events are written to streams.

**Verification:**

```bash
awslocal logs describe-log-streams \
  --log-group-name /app/order-service/api
```

**Expected Output:**

```json
{
    "logStreams": [
        {"logStreamName": "instance-001", "creationTime": ...},
        {"logStreamName": "instance-002", "creationTime": ...}
    ]
}
```

---

### Step 6 — Write Log Events (API Logs)

```bash
awslocal logs put-log-events \
  --log-group-name /app/order-service/api \
  --log-stream-name instance-001 \
  --log-events \
    'timestamp=1707555600000,message="{\"level\":\"INFO\",\"msg\":\"Server started\",\"port\":8080,\"environment\":\"local\"}"' \
    'timestamp=1707555605000,message="{\"level\":\"INFO\",\"msg\":\"Request received\",\"method\":\"POST\",\"path\":\"/orders\",\"requestId\":\"req-001\"}"' \
    'timestamp=1707555606000,message="{\"level\":\"INFO\",\"msg\":\"Order created\",\"orderId\":\"ORD-2026-001\",\"duration\":45,\"requestId\":\"req-001\"}"' \
    'timestamp=1707555610000,message="{\"level\":\"INFO\",\"msg\":\"Request received\",\"method\":\"GET\",\"path\":\"/orders/ORD-2026-001\",\"requestId\":\"req-002\"}"' \
    'timestamp=1707555611000,message="{\"level\":\"INFO\",\"msg\":\"Order retrieved\",\"orderId\":\"ORD-2026-001\",\"duration\":12,\"requestId\":\"req-002\"}"' \
    'timestamp=1707555620000,message="{\"level\":\"WARN\",\"msg\":\"Slow query detected\",\"table\":\"orders\",\"duration\":1250,\"requestId\":\"req-003\"}"' \
    'timestamp=1707555625000,message="{\"level\":\"ERROR\",\"msg\":\"Database connection timeout\",\"host\":\"localhost\",\"port\":5432,\"retries\":3,\"requestId\":\"req-004\"}"' \
    'timestamp=1707555630000,message="{\"level\":\"ERROR\",\"msg\":\"Payment processing failed\",\"orderId\":\"ORD-2026-002\",\"error\":\"insufficient_funds\",\"requestId\":\"req-005\"}"'
```

**What this does:**
Writes 8 structured JSON log events to the `instance-001` stream. Events include INFO, WARN, and ERROR levels with realistic application data — request IDs, durations, error details. Timestamps are in Unix milliseconds.

**Expected Output:**

```json
{
    "nextSequenceToken": "..."
}
```

---

### Step 7 — Write Error-Only Logs

```bash
awslocal logs put-log-events \
  --log-group-name /app/order-service/errors \
  --log-stream-name "2026/02/10" \
  --log-events \
    'timestamp=1707555625000,message="{\"level\":\"ERROR\",\"msg\":\"Database connection timeout\",\"host\":\"localhost\",\"port\":5432,\"retries\":3,\"requestId\":\"req-004\",\"stackTrace\":\"ConnectionError at pool.acquire()\"}"' \
    'timestamp=1707555630000,message="{\"level\":\"ERROR\",\"msg\":\"Payment processing failed\",\"orderId\":\"ORD-2026-002\",\"error\":\"insufficient_funds\",\"requestId\":\"req-005\",\"provider\":\"stripe\"}"'
```

**What this does:**
Writes the same errors to the dedicated error log group with additional detail (stack trace, provider). Maintaining a separate error-only log group simplifies monitoring and alerting.

---

### Step 8 — Retrieve Log Events

```bash
awslocal logs get-log-events \
  --log-group-name /app/order-service/api \
  --log-stream-name instance-001 \
  --start-from-head
```

**What this does:**
Retrieves all log events from the stream in chronological order (`--start-from-head`). Without this flag, events are returned starting from the most recent.

**Expected Output:**

```json
{
    "events": [
        {"timestamp": 1707555600000, "message": "{\"level\":\"INFO\",\"msg\":\"Server started\",...}", "ingestionTime": ...},
        {"timestamp": 1707555605000, "message": "{\"level\":\"INFO\",\"msg\":\"Request received\",...}", "ingestionTime": ...},
        ...
    ],
    "nextForwardToken": "...",
    "nextBackwardToken": "..."
}
```

---

### Step 9 — Filter Log Events Across Streams

```bash
awslocal logs filter-log-events \
  --log-group-name /app/order-service/api \
  --filter-pattern "ERROR"
```

**What this does:**
Searches across ALL streams in the log group for events containing "ERROR". This is the primary log search operation — faster and more targeted than retrieving all events and filtering client-side.

**Expected Output:**

```json
{
    "events": [
        {
            "logStreamName": "instance-001",
            "timestamp": 1707555625000,
            "message": "{\"level\":\"ERROR\",\"msg\":\"Database connection timeout\",...}"
        },
        {
            "logStreamName": "instance-001",
            "timestamp": 1707555630000,
            "message": "{\"level\":\"ERROR\",\"msg\":\"Payment processing failed\",...}"
        }
    ]
}
```

---

### Step 10 — Filter with JSON Pattern

```bash
awslocal logs filter-log-events \
  --log-group-name /app/order-service/api \
  --filter-pattern '{ $.duration > 1000 }'
```

**What this does:**
Uses JSON pattern matching to find log events where the `duration` field exceeds 1000ms. This finds the slow query event (`duration: 1250`).

**Expected Output:**

```json
{
    "events": [
        {
            "logStreamName": "instance-001",
            "timestamp": 1707555620000,
            "message": "{\"level\":\"WARN\",\"msg\":\"Slow query detected\",\"table\":\"orders\",\"duration\":1250,...}"
        }
    ]
}
```

---

### Step 11 — Filter with Time Range

```bash
awslocal logs filter-log-events \
  --log-group-name /app/order-service/api \
  --start-time 1707555600000 \
  --end-time 1707555615000
```

**What this does:**
Retrieves log events within a specific time window (first 15 seconds of our test data). Time-bounded queries are essential for investigating incidents.

**Expected Output:** Returns only the first 5 log events (Server started through Order retrieved).

---

## PART C — Custom Metrics

---

### Step 12 — Publish Custom Metrics

```bash
awslocal cloudwatch put-metric-data \
  --namespace "App/OrderService" \
  --metric-data '[
    {
      "MetricName": "OrdersProcessed",
      "Value": 42,
      "Unit": "Count",
      "Timestamp": "2026-02-10T10:00:00Z",
      "Dimensions": [
        {"Name": "ServiceName", "Value": "order-processor"},
        {"Name": "Environment", "Value": "local"}
      ]
    },
    {
      "MetricName": "OrderProcessingTime",
      "Value": 123.45,
      "Unit": "Milliseconds",
      "Timestamp": "2026-02-10T10:00:00Z",
      "Dimensions": [
        {"Name": "ServiceName", "Value": "order-processor"},
        {"Name": "Environment", "Value": "local"}
      ]
    },
    {
      "MetricName": "FailedOrders",
      "Value": 2,
      "Unit": "Count",
      "Timestamp": "2026-02-10T10:00:00Z",
      "Dimensions": [
        {"Name": "ServiceName", "Value": "order-processor"},
        {"Name": "Environment", "Value": "local"}
      ]
    }
  ]'
```

**What this does:**
Publishes 3 custom metrics in a single API call. Each metric has a namespace (`App/OrderService`), dimensions (key-value pairs identifying the source), a unit, and a timestamp. Dimensions enable filtering — you can query metrics for a specific service or environment.

---

### Step 13 — Publish Additional Datapoints (Time Series)

```bash
awslocal cloudwatch put-metric-data \
  --namespace "App/OrderService" \
  --metric-data '[
    {"MetricName": "OrdersProcessed", "Value": 38, "Unit": "Count", "Timestamp": "2026-02-10T10:05:00Z", "Dimensions": [{"Name": "ServiceName", "Value": "order-processor"}, {"Name": "Environment", "Value": "local"}]},
    {"MetricName": "OrdersProcessed", "Value": 55, "Unit": "Count", "Timestamp": "2026-02-10T10:10:00Z", "Dimensions": [{"Name": "ServiceName", "Value": "order-processor"}, {"Name": "Environment", "Value": "local"}]},
    {"MetricName": "OrderProcessingTime", "Value": 98.76, "Unit": "Milliseconds", "Timestamp": "2026-02-10T10:05:00Z", "Dimensions": [{"Name": "ServiceName", "Value": "order-processor"}, {"Name": "Environment", "Value": "local"}]},
    {"MetricName": "OrderProcessingTime", "Value": 456.12, "Unit": "Milliseconds", "Timestamp": "2026-02-10T10:10:00Z", "Dimensions": [{"Name": "ServiceName", "Value": "order-processor"}, {"Name": "Environment", "Value": "local"}]},
    {"MetricName": "FailedOrders", "Value": 0, "Unit": "Count", "Timestamp": "2026-02-10T10:05:00Z", "Dimensions": [{"Name": "ServiceName", "Value": "order-processor"}, {"Name": "Environment", "Value": "local"}]},
    {"MetricName": "FailedOrders", "Value": 5, "Unit": "Count", "Timestamp": "2026-02-10T10:10:00Z", "Dimensions": [{"Name": "ServiceName", "Value": "order-processor"}, {"Name": "Environment", "Value": "local"}]}
  ]'
```

**What this does:**
Adds two more 5-minute datapoints for each metric, creating a time series with 3 points each. This enables meaningful statistics queries in the next steps.

---

### Step 14 — List Available Metrics

```bash
awslocal cloudwatch list-metrics \
  --namespace "App/OrderService"
```

**What this does:**
Lists all metrics published under the `App/OrderService` namespace with their dimensions.

**Expected Output:**

```json
{
    "Metrics": [
        {"Namespace": "App/OrderService", "MetricName": "OrdersProcessed", "Dimensions": [{"Name": "ServiceName", "Value": "order-processor"}, {"Name": "Environment", "Value": "local"}]},
        {"Namespace": "App/OrderService", "MetricName": "OrderProcessingTime", "Dimensions": [...]},
        {"Namespace": "App/OrderService", "MetricName": "FailedOrders", "Dimensions": [...]}
    ]
}
```

---

### Step 15 — Get Metric Statistics

```bash
awslocal cloudwatch get-metric-statistics \
  --namespace "App/OrderService" \
  --metric-name OrdersProcessed \
  --start-time 2026-02-10T09:55:00Z \
  --end-time 2026-02-10T10:15:00Z \
  --period 300 \
  --statistics Sum Average Maximum Minimum \
  --dimensions Name=ServiceName,Value=order-processor Name=Environment,Value=local
```

**What this does:**
Retrieves aggregated statistics for the `OrdersProcessed` metric over a time range. Period of 300 seconds means each datapoint is aggregated over 5-minute windows. Returns Sum, Average, Maximum, and Minimum for each period.

**Expected Output:**

```json
{
    "Label": "OrdersProcessed",
    "Datapoints": [
        {"Timestamp": "2026-02-10T10:00:00Z", "Sum": 42.0, "Average": 42.0, "Maximum": 42.0, "Minimum": 42.0, "Unit": "Count"},
        {"Timestamp": "2026-02-10T10:05:00Z", "Sum": 38.0, "Average": 38.0, "Maximum": 38.0, "Minimum": 38.0, "Unit": "Count"},
        {"Timestamp": "2026-02-10T10:10:00Z", "Sum": 55.0, "Average": 55.0, "Maximum": 55.0, "Minimum": 55.0, "Unit": "Count"}
    ]
}
```

---

### Step 16 — Get Latency Statistics

```bash
awslocal cloudwatch get-metric-statistics \
  --namespace "App/OrderService" \
  --metric-name OrderProcessingTime \
  --start-time 2026-02-10T09:55:00Z \
  --end-time 2026-02-10T10:15:00Z \
  --period 300 \
  --statistics Average Maximum \
  --dimensions Name=ServiceName,Value=order-processor Name=Environment,Value=local
```

**What this does:**
Retrieves average and maximum processing time. Maximum is critical for identifying worst-case latency spikes.

**Expected Output:**

```json
{
    "Datapoints": [
        {"Timestamp": "2026-02-10T10:00:00Z", "Average": 123.45, "Maximum": 123.45},
        {"Timestamp": "2026-02-10T10:05:00Z", "Average": 98.76, "Maximum": 98.76},
        {"Timestamp": "2026-02-10T10:10:00Z", "Average": 456.12, "Maximum": 456.12}
    ]
}
```

---

## PART D — Alarms

---

### Step 17 — Create a High Error Rate Alarm

```bash
awslocal cloudwatch put-metric-alarm \
  --alarm-name high-error-rate \
  --alarm-description "Triggers when order processing errors exceed threshold" \
  --namespace "App/OrderService" \
  --metric-name FailedOrders \
  --statistic Sum \
  --period 300 \
  --evaluation-periods 2 \
  --threshold 10 \
  --comparison-operator GreaterThanThreshold \
  --dimensions Name=ServiceName,Value=order-processor Name=Environment,Value=local \
  --alarm-actions arn:aws:sns:us-east-1:000000000000:notification-alerts \
  --ok-actions arn:aws:sns:us-east-1:000000000000:notification-alerts \
  --treat-missing-data notBreaching
```

**What this does:**
Creates an alarm that triggers when the sum of `FailedOrders` exceeds 10 in two consecutive 5-minute periods. When the alarm enters ALARM state, it publishes to the `notification-alerts` SNS topic. When it recovers to OK, it also notifies. `treat-missing-data notBreaching` means missing datapoints are treated as OK (not alarm).

**Verification:**

```bash
awslocal cloudwatch describe-alarms \
  --alarm-names high-error-rate
```

**Expected Output:**

```json
{
    "MetricAlarms": [
        {
            "AlarmName": "high-error-rate",
            "AlarmDescription": "Triggers when order processing errors exceed threshold",
            "StateValue": "INSUFFICIENT_DATA",
            "MetricName": "FailedOrders",
            "Namespace": "App/OrderService",
            "Statistic": "Sum",
            "Period": 300,
            "EvaluationPeriods": 2,
            "Threshold": 10.0,
            "ComparisonOperator": "GreaterThanThreshold",
            "AlarmActions": ["arn:aws:sns:us-east-1:000000000000:notification-alerts"],
            "OKActions": ["arn:aws:sns:us-east-1:000000000000:notification-alerts"],
            "TreatMissingData": "notBreaching"
        }
    ]
}
```

---

### Step 18 — Create a High Latency Alarm

```bash
awslocal cloudwatch put-metric-alarm \
  --alarm-name high-processing-latency \
  --alarm-description "Triggers when order processing time exceeds 500ms" \
  --namespace "App/OrderService" \
  --metric-name OrderProcessingTime \
  --statistic Average \
  --period 300 \
  --evaluation-periods 3 \
  --threshold 500 \
  --comparison-operator GreaterThanThreshold \
  --dimensions Name=ServiceName,Value=order-processor Name=Environment,Value=local \
  --alarm-actions arn:aws:sns:us-east-1:000000000000:notification-alerts \
  --treat-missing-data missing
```

**What this does:**
Creates an alarm that triggers when average processing time exceeds 500ms for 3 consecutive periods (15 minutes total). This alarm requires a more sustained degradation before firing — reducing false positives from brief spikes.

**Verification:**

```bash
awslocal cloudwatch describe-alarms \
  --alarm-names high-processing-latency
```

---

### Step 19 — Manually Set Alarm State (Testing)

```bash
awslocal cloudwatch set-alarm-state \
  --alarm-name high-error-rate \
  --state-value ALARM \
  --state-reason "Manual test of alarm action"
```

**What this does:**
Manually forces the alarm into ALARM state. This is the standard way to test alarm actions (SNS notifications) without waiting for actual metric breaches. The alarm action fires immediately.

**Verification:**

```bash
awslocal cloudwatch describe-alarms \
  --alarm-names high-error-rate \
  --query 'MetricAlarms[0].StateValue' \
  --output text
```

**Expected Output:** `ALARM`

**Reset to OK:**

```bash
awslocal cloudwatch set-alarm-state \
  --alarm-name high-error-rate \
  --state-value OK \
  --state-reason "Manual reset after testing"
```

---

## PART E — Metric Filters

---

### Step 20 — Create an Error Count Metric Filter

```bash
awslocal logs put-metric-filter \
  --log-group-name /app/order-service/api \
  --filter-name error-count-filter \
  --filter-pattern '{ $.level = "ERROR" }' \
  --metric-transformations '[
    {
      "metricName": "ErrorCount",
      "metricNamespace": "App/OrderService/Logs",
      "metricValue": "1",
      "defaultValue": 0
    }
  ]'
```

**What this does:**
Creates a metric filter that scans every log event in `/app/order-service/api` for JSON events where `level` equals `"ERROR"`. Each match increments the `ErrorCount` metric by 1. This bridges logs and metrics — errors in logs automatically become CloudWatch metrics that can trigger alarms.

**Verification:**

```bash
awslocal logs describe-metric-filters \
  --log-group-name /app/order-service/api
```

**Expected Output:**

```json
{
    "metricFilters": [
        {
            "filterName": "error-count-filter",
            "filterPattern": "{ $.level = \"ERROR\" }",
            "metricTransformations": [
                {
                    "metricName": "ErrorCount",
                    "metricNamespace": "App/OrderService/Logs",
                    "metricValue": "1",
                    "defaultValue": 0.0
                }
            ]
        }
    ]
}
```

---

### Step 21 — Create a Slow Query Metric Filter

```bash
awslocal logs put-metric-filter \
  --log-group-name /app/order-service/api \
  --filter-name slow-query-filter \
  --filter-pattern '{ $.duration > 1000 }' \
  --metric-transformations '[
    {
      "metricName": "SlowQueryCount",
      "metricNamespace": "App/OrderService/Logs",
      "metricValue": "1",
      "defaultValue": 0
    }
  ]'
```

**What this does:**
Creates a metric filter that detects log events where `duration` exceeds 1000ms. Each match increments the `SlowQueryCount` metric. Combined with an alarm, this enables proactive performance monitoring.

---

## PART F — Dashboard

---

### Step 22 — Create a Monitoring Dashboard

```bash
awslocal cloudwatch put-dashboard \
  --dashboard-name order-service-monitoring \
  --dashboard-body '{
    "widgets": [
      {
        "type": "metric",
        "x": 0, "y": 0, "width": 12, "height": 6,
        "properties": {
          "title": "Orders Processed (5-min)",
          "metrics": [
            ["App/OrderService", "OrdersProcessed", "ServiceName", "order-processor", "Environment", "local", {"stat": "Sum", "period": 300}]
          ],
          "region": "us-east-1",
          "view": "timeSeries"
        }
      },
      {
        "type": "metric",
        "x": 12, "y": 0, "width": 12, "height": 6,
        "properties": {
          "title": "Processing Latency (Avg + Max)",
          "metrics": [
            ["App/OrderService", "OrderProcessingTime", "ServiceName", "order-processor", "Environment", "local", {"stat": "Average", "period": 300}],
            ["App/OrderService", "OrderProcessingTime", "ServiceName", "order-processor", "Environment", "local", {"stat": "Maximum", "period": 300}]
          ],
          "region": "us-east-1",
          "view": "timeSeries"
        }
      },
      {
        "type": "metric",
        "x": 0, "y": 6, "width": 12, "height": 6,
        "properties": {
          "title": "Failed Orders",
          "metrics": [
            ["App/OrderService", "FailedOrders", "ServiceName", "order-processor", "Environment", "local", {"stat": "Sum", "period": 300}]
          ],
          "region": "us-east-1",
          "view": "timeSeries",
          "annotations": {
            "horizontal": [{"label": "Alarm Threshold", "value": 10, "color": "#ff0000"}]
          }
        }
      },
      {
        "type": "alarm",
        "x": 12, "y": 6, "width": 12, "height": 6,
        "properties": {
          "title": "Alarm Status",
          "alarms": [
            "arn:aws:cloudwatch:us-east-1:000000000000:alarm:high-error-rate",
            "arn:aws:cloudwatch:us-east-1:000000000000:alarm:high-processing-latency"
          ]
        }
      }
    ]
  }'
```

**What this does:**
Creates a dashboard with 4 widgets arranged in a 2x2 grid: orders processed (count), processing latency (avg + max), failed orders (with alarm threshold line), and alarm status overview. In LocalStack, the JSON is stored but not visually rendered.

**Verification:**

```bash
awslocal cloudwatch get-dashboard \
  --dashboard-name order-service-monitoring
```

**Expected Output:**

```json
{
    "DashboardArn": "arn:aws:cloudwatch:us-east-1:000000000000:dashboard/order-service-monitoring",
    "DashboardBody": "{...}",
    "DashboardName": "order-service-monitoring"
}
```

---

## PART G — Lambda Log Retrieval

---

### Step 23 — Retrieve Lambda Function Logs

If Lambda functions have been invoked (from the Lambda section), retrieve their logs:

```bash
awslocal logs describe-log-groups \
  --log-group-name-prefix /aws/lambda/
```

```bash
awslocal logs describe-log-streams \
  --log-group-name /aws/lambda/order-processor \
  --order-by LastEventTime \
  --descending
```

```bash
awslocal logs get-log-events \
  --log-group-name /aws/lambda/order-processor \
  --log-stream-name "{latest-stream-name}" \
  --start-from-head
```

**What this does:**
Retrieves Lambda execution logs. Replace `{latest-stream-name}` with the most recent stream name from the `describe-log-streams` output. Lambda logs include START, END, and REPORT lines plus all `print()` / `console.log()` output.

---

### Step 24 — Search Lambda Logs for Errors

```bash
awslocal logs filter-log-events \
  --log-group-name /aws/lambda/order-processor \
  --filter-pattern "ERROR"
```

**What this does:**
Searches across all Lambda log streams for error messages. Essential for debugging failed invocations.

---

## PART H — Full Audit

---

### Step 25 — Complete Resource Audit

### 25a — List All Log Groups

```bash
awslocal logs describe-log-groups
```

### 25b — List All Custom Metrics

```bash
awslocal cloudwatch list-metrics \
  --namespace "App/OrderService"
```

### 25c — List All Alarms

```bash
awslocal cloudwatch describe-alarms
```

### 25d — List All Metric Filters

```bash
awslocal logs describe-metric-filters \
  --log-group-name /app/order-service/api
```

### 25e — List All Dashboards

```bash
awslocal cloudwatch list-dashboards
```

---

## Execution Summary

| Step | Part | Action | Resource / Operation |
|---|---|---|---|
| 1 | A | Create log groups | `/app/order-service/api`, `/app/order-service/errors` |
| 2 | A | Set retention | 30 days (api), 90 days (errors) |
| 3 | A | Set Lambda retention | 30/14/7 days by criticality |
| 4 | A | Tag log groups | Environment + Service tags |
| 5 | B | Create log streams | `instance-001`, `instance-002`, `2026/02/10` |
| 6 | B | Put log events | 8 structured JSON events (INFO/WARN/ERROR) |
| 7 | B | Put error logs | 2 error events with stack traces |
| 8 | B | Get log events | Retrieve chronological events |
| 9 | B | Filter by keyword | Search for "ERROR" across streams |
| 10 | B | Filter by JSON | Find events where `duration > 1000` |
| 11 | B | Filter by time | Time-bounded event retrieval |
| 12 | C | Publish metrics | 3 custom metrics (orders, latency, failures) |
| 13 | C | Publish more data | Additional datapoints for time series |
| 14 | C | List metrics | Discover available metrics |
| 15 | C | Get statistics | Sum, Average, Max, Min for orders |
| 16 | C | Get latency stats | Average + Maximum processing time |
| 17 | D | Create alarm | `high-error-rate` (Sum > 10, 2 periods, SNS action) |
| 18 | D | Create alarm | `high-processing-latency` (Avg > 500ms, 3 periods) |
| 19 | D | Test alarm | Manual state change → ALARM → OK |
| 20 | E | Metric filter | Error count from JSON logs |
| 21 | E | Metric filter | Slow query count from duration field |
| 22 | F | Dashboard | 4-widget monitoring dashboard |
| 23 | G | Lambda logs | Retrieve Lambda execution logs |
| 24 | G | Lambda errors | Search Lambda logs for errors |
| 25 | H | Full audit | All log groups, metrics, alarms, filters, dashboards |

---