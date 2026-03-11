# CloudWatch — Service Flow & Architecture

---

## 1. Purpose of CloudWatch

Amazon CloudWatch is a fully managed **monitoring, observability, and logging service** that collects metrics, logs, and events from AWS resources and applications.

Its core responsibilities:

- **Logs** — Collect, store, search, and analyze log data from all services and applications.
- **Metrics** — Collect numeric time-series data points (CPU, memory, request count, latency, custom values).
- **Alarms** — Monitor metrics and trigger actions when thresholds are breached.
- **Dashboards** — Visualize metrics and logs in real-time dashboards.
- **Events/EventBridge** — React to state changes and schedule automated actions.

### CloudWatch's Three Pillars

```
┌────────────────────────────────────────────────────────────┐
│                    CLOUDWATCH                                │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │    LOGS      │  │   METRICS    │  │    ALARMS        │  │
│  │              │  │              │  │                   │  │
│  │  Log Groups  │  │  Namespaces  │  │  Threshold-based │  │
│  │  Log Streams │  │  Dimensions  │  │  State machine   │  │
│  │  Log Events  │  │  Statistics  │  │  Actions on      │  │
│  │              │  │  Periods     │  │  state change     │  │
│  │  "What       │  │  "How much   │  │  "When something │  │
│  │   happened"  │  │   of what"   │  │   goes wrong"    │  │
│  └──────────────┘  └──────────────┘  └──────────────────┘  │
│         │                  │                   │             │
│         ▼                  ▼                   ▼             │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                  DASHBOARDS                           │   │
│  │  Unified visualization of logs, metrics, and alarms   │   │
│  └──────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────┘
```

---

## 2. CloudWatch Logs — Deep Dive

### Log Hierarchy

```
┌─────────────────────────────────────────────────────────────┐
│  LOG GROUP: /aws/lambda/order-processor                      │
│  (container for related log streams)                         │
│  Retention: 30 days                                          │
│  Tags: { Service: order-service }                            │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  LOG STREAM: 2026/02/10/[$LATEST]abcdef1234            │  │
│  │  (one stream per function instance / container)         │  │
│  │                                                         │  │
│  │  ┌──────────────────────────────────────────────────┐   │  │
│  │  │  LOG EVENT  (timestamp + message)                │   │  │
│  │  │  2026-02-10T10:00:00.123Z  START RequestId...   │   │  │
│  │  │  2026-02-10T10:00:00.456Z  Processing order...  │   │  │
│  │  │  2026-02-10T10:00:01.789Z  END RequestId...     │   │  │
│  │  │  2026-02-10T10:00:01.790Z  REPORT Duration: ... │   │  │
│  │  └──────────────────────────────────────────────────┘   │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  LOG STREAM: 2026/02/10/[$LATEST]ghijkl5678            │  │
│  │  (another instance of the same function)                │  │
│  │  ...                                                    │  │
│  └────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘

NAMING CONVENTION:
  AWS-managed log groups:
    /aws/lambda/{function-name}         Lambda functions
    /aws/apigateway/{api-id}            API Gateway execution logs
    /aws/ecs/{cluster}/{service}        ECS containers

  Custom application log groups:
    /app/{service-name}/{component}     Your applications
    /custom/{team}/{project}            Team-specific logs
```

### How Logs Flow

```
Lambda Function                         CloudWatch Logs
┌──────────────┐                       ┌──────────────────────┐
│              │   print("hello")      │                      │
│  handler()   │ ─────────────────────►│  Log Group:          │
│              │   console.log("hi")   │  /aws/lambda/order-  │
│              │                       │  processor            │
│              │   AUTOMATIC           │                      │
│              │   (Lambda runtime     │  Log Stream:          │
│              │    sends logs to CW   │  2026/02/10/[...]     │
│              │    without any setup) │                      │
└──────────────┘                       │  Log Events:          │
                                       │  10:00:00 START...    │
Custom Application                     │  10:00:00 hello       │
┌──────────────┐                       │  10:00:01 END...      │
│              │   put-log-events      └──────────────────────┘
│  Your App    │ ─────────────────────►
│              │   (explicit API call)  You must create log
│              │                        group and stream first,
└──────────────┘                        then send events via API
```

### Log Retention

| Retention Period | Use Case |
|---|---|
| 1 day | Debug logs, short-term troubleshooting |
| 7 days | Development environments |
| 14 days | Staging environments |
| 30 days | Production (standard) |
| 90 days | Production (compliance-light) |
| 365 days | Audit and compliance |
| Never expire | Regulatory requirements |

**Default:** Logs never expire (infinite retention). Always set a retention policy to control costs.

---

## 3. CloudWatch Metrics — Deep Dive

### Metric Anatomy

```
┌─────────────────────────────────────────────────────────────┐
│  METRIC                                                      │
│                                                              │
│  Namespace:   AWS/Lambda                                     │
│               (service or app that owns the metric)          │
│                                                              │
│  MetricName:  Duration                                       │
│               (what is being measured)                        │
│                                                              │
│  Dimensions:  FunctionName = "order-processor"               │
│               (key-value pairs that identify the source)      │
│                                                              │
│  Datapoints:                                                 │
│  ┌───────────────┬──────────┐                                │
│  │ Timestamp     │ Value    │                                │
│  ├───────────────┼──────────┤                                │
│  │ 10:00:00      │ 123.45   │  (milliseconds)               │
│  │ 10:01:00      │ 98.76    │                                │
│  │ 10:02:00      │ 456.12   │                                │
│  │ 10:03:00      │ 87.34    │                                │
│  └───────────────┴──────────┘                                │
│                                                              │
│  Unit:        Milliseconds                                   │
│  Period:      60 seconds (aggregation interval)              │
│  Statistics:  Average, Sum, Min, Max, SampleCount            │
└─────────────────────────────────────────────────────────────┘
```

### AWS Service Metrics (Auto-Generated)

| Service | Namespace | Key Metrics |
|---|---|---|
| **Lambda** | `AWS/Lambda` | `Invocations`, `Duration`, `Errors`, `Throttles`, `ConcurrentExecutions` |
| **API Gateway** | `AWS/ApiGateway` | `Count`, `Latency`, `4XXError`, `5XXError` |
| **SQS** | `AWS/SQS` | `NumberOfMessagesSent`, `NumberOfMessagesReceived`, `ApproximateAgeOfOldestMessage` |
| **DynamoDB** | `AWS/DynamoDB` | `ConsumedReadCapacityUnits`, `ConsumedWriteCapacityUnits`, `ThrottledRequests` |
| **S3** | `AWS/S3` | `NumberOfObjects`, `BucketSizeBytes`, `AllRequests` |

### Custom Metrics

```
Your application publishes custom metrics:

  aws cloudwatch put-metric-data \
    --namespace "App/OrderService" \
    --metric-name "OrdersProcessed" \
    --value 42 \
    --unit Count \
    --dimensions ServiceName=order-processor,Environment=local

Custom metric examples:
  OrdersProcessed     (Count)     — business KPI
  ProcessingTime      (Milliseconds) — performance
  FailedPayments      (Count)     — error tracking
  QueueBacklog        (Count)     — operational health
  CacheHitRate        (Percent)   — efficiency
```

### Metric Statistics

| Statistic | Meaning | Use Case |
|---|---|---|
| `Average` | Mean value over period | Typical latency |
| `Sum` | Total of all values | Total requests, total errors |
| `Minimum` | Lowest value in period | Best-case latency |
| `Maximum` | Highest value in period | Worst-case latency, peak load |
| `SampleCount` | Number of data points | Request count |
| `p50` | 50th percentile | Median latency |
| `p90` | 90th percentile | Tail latency (important for SLAs) |
| `p99` | 99th percentile | Worst-case user experience |

---

## 4. CloudWatch Alarms — Deep Dive

### Alarm State Machine

```
                    ┌──────────────┐
           ┌───────│ INSUFFICIENT │───────┐
           │       │    DATA      │       │
           │       └──────┬───────┘       │
           │              │               │
           │     enough datapoints        │
           │              │               │
           ▼              ▼               ▼
    ┌──────────┐   ┌──────────────┐   (stays in
    │    OK    │◄──│   ALARM      │    INSUFFICIENT
    │          │──►│              │    until data
    └──────────┘   └──────────────┘    arrives)
         │               │
    metric below    metric above
    threshold       threshold for
    for eval        eval periods
    periods

THREE STATES:
  OK                — Metric is within acceptable range
  ALARM             — Metric has breached the threshold
  INSUFFICIENT_DATA — Not enough data to evaluate
```

### Alarm Configuration

```
Alarm: high-error-rate
  │
  ├── Metric:     AWS/Lambda → Errors
  ├── Dimension:  FunctionName = "order-processor"
  ├── Statistic:  Sum
  ├── Period:     300 seconds (5 minutes)
  ├── Threshold:  > 10 errors
  ├── EvalPeriods: 2 consecutive
  ├── Comparison: GreaterThanThreshold
  │
  └── Actions:
      ├── ALARM state → Publish to SNS topic (alert team)
      ├── OK state    → Publish to SNS topic (recovery notification)
      └── INSUFFICIENT_DATA → (no action)
```

### Alarm Evaluation Logic

```
Period = 5 minutes, Threshold = 10, EvaluationPeriods = 2

Time:    0:00-0:05  0:05-0:10  0:10-0:15  0:15-0:20  0:20-0:25
Errors:     3          15         12          4           2
Status:    OK        BREACH     BREACH       OK          OK
                        │          │
                        └── 2 consecutive breaches ──► ALARM state!
                                                       (action triggered)
                                    
Later:      4           2
            OK          OK
            │           │
            └── 2 consecutive OK ──► OK state
                                     (recovery action triggered)
```

---

## 5. Metric Filters — Extract Metrics from Logs

Metric filters scan log events and create CloudWatch metrics based on pattern matches.

```
Log Events (streaming in):
  "ERROR: Payment failed for order ORD-2026-001"      ◄── matches
  "INFO: Order ORD-2026-002 processed successfully"
  "ERROR: Database connection timeout"                 ◄── matches
  "INFO: Health check passed"
  "ERROR: Invalid request payload"                     ◄── matches

Metric Filter:
  Pattern: "ERROR"
  Metric: App/OrderService → ErrorCount
  Value: 1 (each match increments by 1)

Result:
  CloudWatch Metric "ErrorCount" = 3 (for this period)
  
  Can now create an alarm:
    "If ErrorCount > 5 in 5 minutes → trigger SNS alert"
```

### Filter Pattern Syntax

| Pattern | Matches | Example |
|---|---|---|
| `"ERROR"` | Lines containing "ERROR" | Simple keyword match |
| `"ERROR" - "timeout"` | ERROR but not timeout | Exclude specific errors |
| `[ip, user, timestamp, request, status_code = 5*, size]` | 5xx status codes | Space-delimited log format |
| `{ $.statusCode = 500 }` | JSON logs with statusCode 500 | JSON pattern match |
| `{ $.duration > 1000 }` | JSON logs where duration > 1000 | Numeric comparison |
| `{ $.level = "ERROR" && $.service = "payment" }` | JSON combined conditions | Multi-field match |

---

## 6. CloudWatch Logs Insights — Query Language

Logs Insights provides a SQL-like query language for searching and analyzing logs:

```
# Find the 10 most recent errors
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 10

# Average Lambda duration by function
fields @timestamp, @duration
| stats avg(@duration) as avgDuration by @logStream
| sort avgDuration desc

# Count errors per hour
fields @timestamp, @message
| filter @message like /ERROR/
| stats count(*) as errorCount by bin(1h)
| sort @timestamp

# Find slow Lambda invocations
fields @timestamp, @duration, @requestId
| filter @duration > 5000
| sort @duration desc
| limit 20
```

---

## 7. CloudWatch Dashboards

```
┌────────────────────────────────────────────────────────┐
│  Dashboard: "order-service-monitoring"                  │
│                                                         │
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │  Lambda          │  │  API Gateway    │              │
│  │  Invocations     │  │  Latency (p99)  │              │
│  │  ▓▓▓▓▓▓░░░░     │  │  ▓▓▓░░░░░░░    │              │
│  │  42/min          │  │  234ms          │              │
│  └─────────────────┘  └─────────────────┘              │
│                                                         │
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │  SQS Queue       │  │  DynamoDB       │              │
│  │  Messages        │  │  Consumed RCU   │              │
│  │  ▓▓▓▓░░░░░░     │  │  ▓▓░░░░░░░░    │              │
│  │  12 in queue     │  │  15 RCU/sec     │              │
│  └─────────────────┘  └─────────────────┘              │
│                                                         │
│  ┌────────────────────────────────────────────────┐     │
│  │  Error Log Stream (last 10 errors)              │     │
│  │  10:05:23  ERROR Payment timeout ORD-2026-015   │     │
│  │  10:03:12  ERROR DB connection refused           │     │
│  │  10:01:45  ERROR Invalid request body            │     │
│  └────────────────────────────────────────────────┘     │
└────────────────────────────────────────────────────────┘
```

---

## 8. CloudWatch in LocalStack

| Aspect | LocalStack Behavior |
|---|---|
| **Log Groups** | Fully supported — create, delete, set retention |
| **Log Streams** | Fully supported — create, put events, get events |
| **Log Events** | Fully supported — put and retrieve with time filters |
| **Lambda Auto-Logging** | Lambda functions automatically write to `/aws/lambda/{name}` |
| **Custom Metrics** | `put-metric-data` supported, `get-metric-statistics` supported |
| **Alarms** | Create and describe supported. Actual alarm evaluation and state transitions may be limited. |
| **Metric Filters** | Stored. Pattern matching may have limited enforcement. |
| **Dashboards** | JSON definition stored. No visual rendering in LocalStack. |
| **Logs Insights** | Limited support depending on LocalStack version |
| **Tags** | Fully supported on log groups |
| **Retention Policies** | Stored and honored for new log events |
| **Subscription Filters** | Stored. Delivery to Lambda/Kinesis may vary. |

> **Key Note:** CloudWatch Logs is fully functional in LocalStack. Lambda functions automatically generate logs, `put-log-events` writes custom logs, and `get-log-events` / `filter-log-events` retrieves them. Metrics can be published and queried. Alarms and dashboards are stored as configuration but may not actively evaluate or render.

---

## 9. Request / Response Flow

### 9.1 — Lambda Automatic Logging

```
Lambda invoked
    │
    ▼
Lambda Runtime
    │
    ├── print("Processing order ORD-001")
    ├── print("Database query took 45ms")
    ├── print("Order processed successfully")
    │
    ▼
Lambda Runtime automatically sends logs to CloudWatch
    │
    ▼
CloudWatch Logs
    │
    ├── Log Group:  /aws/lambda/order-processor  (auto-created)
    ├── Log Stream: 2026/02/10/[$LATEST]abc123   (auto-created)
    └── Log Events:
        ├── START RequestId: xxx
        ├── Processing order ORD-001
        ├── Database query took 45ms
        ├── Order processed successfully
        ├── END RequestId: xxx
        └── REPORT Duration: 123.45 ms  Memory: 256 MB  Used: 89 MB
```

### 9.2 — Custom Application Logging

```
Application
    │
    │  Step 1: create-log-group
    │  Step 2: create-log-stream
    │  Step 3: put-log-events (with sequence token)
    ▼
CloudWatch Logs
    │
    ├── Log Group:  /app/order-service/api
    ├── Log Stream: instance-001
    └── Log Events:
        ├── 10:00:00 {"level":"INFO","msg":"Server started","port":8080}
        ├── 10:00:05 {"level":"INFO","msg":"Request received","path":"/orders"}
        └── 10:00:06 {"level":"ERROR","msg":"DB timeout","retries":3}
```

### 9.3 — Metric + Alarm + SNS Flow

```
Custom App or AWS Service
    │
    │  put-metric-data (ErrorCount = 15)
    ▼
CloudWatch Metrics
    │
    │  Alarm evaluates: ErrorCount > 10 for 2 periods?
    │  YES → State changes from OK to ALARM
    ▼
CloudWatch Alarm Action
    │
    │  Publish to SNS topic
    ▼
SNS Topic
    │
    ├──► Email: "ALARM: ErrorCount exceeded threshold"
    ├──► SQS:  Alert message queued for processing
    └──► Lambda: Automated remediation function triggered
```

---

## 10. Integration with Other AWS Services

| Service | Direction | How It Connects |
|---|---|---|
| **Lambda** | Lambda → CloudWatch Logs | Automatic — all function output goes to CloudWatch Logs. |
| **Lambda** | Lambda → CloudWatch Metrics | Automatic — Invocations, Duration, Errors metrics published. |
| **API Gateway** | API GW → CloudWatch Logs | Execution logs and access logs (when enabled). |
| **API Gateway** | API GW → CloudWatch Metrics | Count, Latency, 4XX/5XX metrics auto-published. |
| **SQS** | SQS → CloudWatch Metrics | Queue depth, message age, send/receive counts. |
| **DynamoDB** | DynamoDB → CloudWatch Metrics | Consumed capacity, throttled requests, latency. |
| **S3** | S3 → CloudWatch Metrics | Request counts, bucket size (daily). |
| **SNS** | CloudWatch Alarms → SNS | Alarm state changes trigger SNS notifications. |
| **Secrets Manager** | SM → CloudWatch | Rotation failure events. |

---
