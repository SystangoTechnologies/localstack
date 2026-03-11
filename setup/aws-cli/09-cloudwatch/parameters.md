# CloudWatch — Parameters Reference

## Single Source of Truth

All parameter values used in `cli.md` for CloudWatch are defined here.

---

## 1. Environment Defaults

| Parameter | Value | Description |
|---|---|---|
| `ENDPOINT` | `http://localhost:4566` | LocalStack gateway endpoint |
| `REGION` | `us-east-1` | Default AWS region |
| `ACCOUNT_ID` | `000000000000` | LocalStack default test account ID |

---

## 2. Log Groups

### Auto-Generated (by Lambda)

| Log Group | Created By | Retention |
|---|---|---|
| `/aws/lambda/order-processor` | Lambda runtime | 30 days (set manually) |
| `/aws/lambda/notification-sender` | Lambda runtime | 14 days (set manually) |
| `/aws/lambda/health-checker` | Lambda runtime | 7 days (set manually) |

### Custom Application Log Groups

| Log Group | Purpose | Retention |
|---|---|---|
| `/app/order-service/api` | Order service API request/response logs | 30 days |
| `/app/order-service/errors` | Order service error-only logs | 90 days |

---

## 3. Log Streams

### Custom Log Streams (for `/app/order-service/api`)

| Log Stream | Description |
|---|---|
| `instance-001` | First application instance |
| `instance-002` | Second application instance |

### Custom Log Streams (for `/app/order-service/errors`)

| Log Stream | Description |
|---|---|
| `2026/02/10` | Daily error stream |

---

## 4. Log Events (Test Data)

### API Request Logs (`/app/order-service/api` → `instance-001`)

```json
[
  {
    "timestamp": 1707555600000,
    "message": "{\"level\":\"INFO\",\"msg\":\"Server started\",\"port\":8080,\"environment\":\"local\"}"
  },
  {
    "timestamp": 1707555605000,
    "message": "{\"level\":\"INFO\",\"msg\":\"Request received\",\"method\":\"POST\",\"path\":\"/orders\",\"requestId\":\"req-001\"}"
  },
  {
    "timestamp": 1707555606000,
    "message": "{\"level\":\"INFO\",\"msg\":\"Order created\",\"orderId\":\"ORD-2026-001\",\"duration\":45,\"requestId\":\"req-001\"}"
  },
  {
    "timestamp": 1707555610000,
    "message": "{\"level\":\"INFO\",\"msg\":\"Request received\",\"method\":\"GET\",\"path\":\"/orders/ORD-2026-001\",\"requestId\":\"req-002\"}"
  },
  {
    "timestamp": 1707555611000,
    "message": "{\"level\":\"INFO\",\"msg\":\"Order retrieved\",\"orderId\":\"ORD-2026-001\",\"duration\":12,\"requestId\":\"req-002\"}"
  },
  {
    "timestamp": 1707555620000,
    "message": "{\"level\":\"WARN\",\"msg\":\"Slow query detected\",\"table\":\"orders\",\"duration\":1250,\"requestId\":\"req-003\"}"
  },
  {
    "timestamp": 1707555625000,
    "message": "{\"level\":\"ERROR\",\"msg\":\"Database connection timeout\",\"host\":\"localhost\",\"port\":5432,\"retries\":3,\"requestId\":\"req-004\"}"
  },
  {
    "timestamp": 1707555630000,
    "message": "{\"level\":\"ERROR\",\"msg\":\"Payment processing failed\",\"orderId\":\"ORD-2026-002\",\"error\":\"insufficient_funds\",\"requestId\":\"req-005\"}"
  }
]
```

### Error Logs (`/app/order-service/errors` → `2026/02/10`)

```json
[
  {
    "timestamp": 1707555625000,
    "message": "{\"level\":\"ERROR\",\"msg\":\"Database connection timeout\",\"host\":\"localhost\",\"port\":5432,\"retries\":3,\"requestId\":\"req-004\",\"stackTrace\":\"ConnectionError at pool.acquire()\"}"
  },
  {
    "timestamp": 1707555630000,
    "message": "{\"level\":\"ERROR\",\"msg\":\"Payment processing failed\",\"orderId\":\"ORD-2026-002\",\"error\":\"insufficient_funds\",\"requestId\":\"req-005\",\"provider\":\"stripe\"}"
  }
]
```

---

## 5. Custom Metrics

### Namespace: `App/OrderService`

| Metric Name | Unit | Dimensions | Description |
|---|---|---|---|
| `OrdersProcessed` | `Count` | `ServiceName=order-processor`, `Environment=local` | Total orders processed |
| `OrderProcessingTime` | `Milliseconds` | `ServiceName=order-processor`, `Environment=local` | Processing duration |
| `FailedOrders` | `Count` | `ServiceName=order-processor`, `Environment=local` | Failed order count |
| `ActiveConnections` | `Count` | `ServiceName=order-processor`, `Environment=local` | DB connection pool size |

### Test Metric Datapoints

| Metric | Timestamp | Value |
|---|---|---|
| `OrdersProcessed` | 2026-02-10T10:00:00Z | 42 |
| `OrdersProcessed` | 2026-02-10T10:05:00Z | 38 |
| `OrdersProcessed` | 2026-02-10T10:10:00Z | 55 |
| `OrderProcessingTime` | 2026-02-10T10:00:00Z | 123.45 |
| `OrderProcessingTime` | 2026-02-10T10:05:00Z | 98.76 |
| `OrderProcessingTime` | 2026-02-10T10:10:00Z | 456.12 |
| `FailedOrders` | 2026-02-10T10:00:00Z | 2 |
| `FailedOrders` | 2026-02-10T10:05:00Z | 0 |
| `FailedOrders` | 2026-02-10T10:10:00Z | 5 |

---

## 6. Alarms

### Alarm 1 — High Error Rate

| Parameter | Value |
|---|---|
| Alarm Name | `high-error-rate` |
| Description | `Triggers when order processing errors exceed threshold` |
| Namespace | `App/OrderService` |
| Metric Name | `FailedOrders` |
| Statistic | `Sum` |
| Period | `300` (5 minutes) |
| Evaluation Periods | `2` |
| Threshold | `10` |
| Comparison | `GreaterThanThreshold` |
| Alarm Action | `arn:aws:sns:us-east-1:000000000000:notification-alerts` |
| OK Action | `arn:aws:sns:us-east-1:000000000000:notification-alerts` |

### Alarm 2 — High Latency

| Parameter | Value |
|---|---|
| Alarm Name | `high-processing-latency` |
| Description | `Triggers when order processing time exceeds 500ms` |
| Namespace | `App/OrderService` |
| Metric Name | `OrderProcessingTime` |
| Statistic | `Average` |
| Period | `300` (5 minutes) |
| Evaluation Periods | `3` |
| Threshold | `500` |
| Comparison | `GreaterThanThreshold` |
| Alarm Action | `arn:aws:sns:us-east-1:000000000000:notification-alerts` |

---

## 7. Metric Filters

### Filter 1 — Error Count

| Parameter | Value |
|---|---|
| Filter Name | `error-count-filter` |
| Log Group | `/app/order-service/api` |
| Pattern | `{ $.level = "ERROR" }` |
| Metric Namespace | `App/OrderService/Logs` |
| Metric Name | `ErrorCount` |
| Metric Value | `1` |
| Default Value | `0` |

### Filter 2 — Slow Queries

| Parameter | Value |
|---|---|
| Filter Name | `slow-query-filter` |
| Log Group | `/app/order-service/api` |
| Pattern | `{ $.duration > 1000 }` |
| Metric Namespace | `App/OrderService/Logs` |
| Metric Name | `SlowQueryCount` |
| Metric Value | `1` |
| Default Value | `0` |

---

## 8. Dashboard

### Dashboard Name: `order-service-monitoring`

Dashboard JSON body is defined in cli.md Step 22.

---

## 9. Tags

| Log Group | Tag Key | Tag Value |
|---|---|---|
| `/app/order-service/api` | `Environment` | `local` |
| `/app/order-service/api` | `Service` | `order-service` |
| `/app/order-service/errors` | `Environment` | `local` |
| `/app/order-service/errors` | `Service` | `order-service` |

---

## 10. Quick Reference — All CloudWatch Resource Names

| Resource Type | Name |
|---|---|
| Log Group (Lambda) | `/aws/lambda/order-processor` |
| Log Group (Lambda) | `/aws/lambda/notification-sender` |
| Log Group (Lambda) | `/aws/lambda/health-checker` |
| Log Group (Custom) | `/app/order-service/api` |
| Log Group (Custom) | `/app/order-service/errors` |
| Log Stream | `instance-001` |
| Log Stream | `instance-002` |
| Log Stream | `2026/02/10` |
| Custom Metric | `App/OrderService → OrdersProcessed` |
| Custom Metric | `App/OrderService → OrderProcessingTime` |
| Custom Metric | `App/OrderService → FailedOrders` |
| Alarm | `high-error-rate` |
| Alarm | `high-processing-latency` |
| Metric Filter | `error-count-filter` |
| Metric Filter | `slow-query-filter` |
| Dashboard | `order-service-monitoring` |

---

*All values in `cli.md` reference this file. Update here first, then align commands accordingly.*