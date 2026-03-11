# Lambda — Parameters Reference

## Single Source of Truth

All parameter values used in `cli.md` for Lambda are defined here.

---

## 1. Environment Defaults

| Parameter | Value | Description |
|---|---|---|
| `ENDPOINT` | `http://localhost:4566` | LocalStack gateway endpoint |
| `REGION` | `us-east-1` | Default AWS region |
| `ACCOUNT_ID` | `000000000000` | LocalStack default test account ID |

---

## 2. Lambda Functions

### Function 1 — Order Processor (Python)

| Parameter | Value | Description |
|---|---|---|
| Function Name | `order-processor` | Processes incoming order events |
| Runtime | `python3.11` | Python 3.11 runtime |
| Handler | `lambda_function.handler` | File: `lambda_function.py`, Function: `handler` |
| Timeout | `30` seconds | Max execution time |
| Memory | `256` MB | RAM allocation |
| ARN | `arn:aws:lambda:us-east-1:000000000000:function:order-processor` | Fully qualified ARN |
| Role ARN | `arn:aws:iam::000000000000:role/lambda-execution-role` | From IAM section |
| ZIP File | `order-processor.zip` | Deployment package |
| Source File | `lambda_function.py` | Handler source code |

#### Environment Variables

| Key | Value | Purpose |
|---|---|---|
| `TABLE_NAME` | `orders` | DynamoDB table name |
| `QUEUE_URL` | `http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue` | SQS queue for downstream messages |
| `ENVIRONMENT` | `local` | Runtime environment identifier |

### Function 2 — Notification Sender (Node.js)

| Parameter | Value | Description |
|---|---|---|
| Function Name | `notification-sender` | Sends notifications via SNS |
| Runtime | `nodejs18.x` | Node.js 18 runtime |
| Handler | `index.handler` | File: `index.js`, Function: `handler` |
| Timeout | `15` seconds | Max execution time |
| Memory | `128` MB | RAM allocation |
| ARN | `arn:aws:lambda:us-east-1:000000000000:function:notification-sender` | Fully qualified ARN |
| Role ARN | `arn:aws:iam::000000000000:role/lambda-execution-role` | From IAM section |
| ZIP File | `notification-sender.zip` | Deployment package |
| Source File | `index.js` | Handler source code |

#### Environment Variables

| Key | Value | Purpose |
|---|---|---|
| `TOPIC_ARN` | `arn:aws:sns:us-east-1:000000000000:order-events` | SNS topic for publishing |
| `ENVIRONMENT` | `local` | Runtime environment identifier |

### Function 3 — Health Checker (Python, Minimal)

| Parameter | Value | Description |
|---|---|---|
| Function Name | `health-checker` | Simple health check / smoke test function |
| Runtime | `python3.11` | Python 3.11 runtime |
| Handler | `lambda_function.handler` | File: `lambda_function.py`, Function: `handler` |
| Timeout | `5` seconds | Short timeout for health checks |
| Memory | `128` MB | Minimal memory |
| ARN | `arn:aws:lambda:us-east-1:000000000000:function:health-checker` | Fully qualified ARN |
| Role ARN | `arn:aws:iam::000000000000:role/lambda-execution-role` | From IAM section |
| ZIP File | `health-checker.zip` | Deployment package |

---

## 3. Lambda Layer

| Parameter | Value | Description |
|---|---|---|
| Layer Name | `common-utils` | Shared utility layer |
| Compatible Runtimes | `python3.11` | Runtime compatibility |
| Layer ARN | `arn:aws:lambda:us-east-1:000000000000:layer:common-utils:1` | ARN with version |
| ZIP File | `common-utils-layer.zip` | Layer package |
| Description | `Common utility functions shared across Lambda functions` | Layer description |

### Layer Package Structure

```
common-utils-layer.zip
 └── python/
     └── utils/
         ├── __init__.py
         └── helpers.py
```

---

## 4. Function Source Code

### order-processor — lambda_function.py

```python
import json
import os

def handler(event, context):
    """Process incoming order events."""
    print(f"Function: {context.function_name}")
    print(f"Request ID: {context.aws_request_id}")
    print(f"Event: {json.dumps(event)}")
    
    table_name = os.environ.get('TABLE_NAME', 'orders')
    environment = os.environ.get('ENVIRONMENT', 'unknown')
    
    # Process based on event source
    if 'Records' in event:
        # SQS trigger
        for record in event['Records']:
            body = json.loads(record['body'])
            print(f"Processing order from SQS: {body.get('orderId', 'unknown')}")
    elif 'httpMethod' in event:
        # API Gateway trigger
        body = json.loads(event.get('body', '{}'))
        return {
            'statusCode': 200,
            'headers': {'Content-Type': 'application/json'},
            'body': json.dumps({
                'message': 'Order received',
                'orderId': body.get('orderId', 'unknown'),
                'table': table_name,
                'environment': environment
            })
        }
    else:
        # Direct invocation
        return {
            'statusCode': 200,
            'body': json.dumps({
                'message': 'Order processed',
                'event': event,
                'environment': environment
            })
        }
    
    return {
        'statusCode': 200,
        'body': json.dumps({
            'message': f'Processed {len(event.get("Records", []))} records',
            'environment': environment
        })
    }
```

### notification-sender — index.js

```javascript
exports.handler = async (event, context) => {
    console.log(`Function: ${context.functionName}`);
    console.log(`Request ID: ${context.awsRequestId}`);
    console.log(`Event: ${JSON.stringify(event)}`);
    
    const topicArn = process.env.TOPIC_ARN || 'unknown';
    const environment = process.env.ENVIRONMENT || 'unknown';
    
    return {
        statusCode: 200,
        body: JSON.stringify({
            message: 'Notification processed',
            topicArn: topicArn,
            environment: environment,
            event: event
        })
    };
};
```

### health-checker — lambda_function.py

```python
import json
import datetime

def handler(event, context):
    """Simple health check function."""
    return {
        'statusCode': 200,
        'body': json.dumps({
            'status': 'healthy',
            'function': context.function_name,
            'requestId': context.aws_request_id,
            'timestamp': datetime.datetime.utcnow().isoformat(),
            'remainingTimeMs': context.get_remaining_time_in_millis()
        })
    }
```

### Layer — utils/helpers.py

```python
"""Common utility functions shared across Lambda functions."""

import json
import datetime

def format_response(status_code, body):
    """Standard API Gateway response formatter."""
    return {
        'statusCode': status_code,
        'headers': {
            'Content-Type': 'application/json',
            'X-Custom-Header': 'localstack'
        },
        'body': json.dumps(body)
    }

def get_timestamp():
    """Return current UTC timestamp in ISO format."""
    return datetime.datetime.utcnow().isoformat()
```

---

## 5. Test Event Payloads

### Direct Invocation Event

```json
{
  "orderId": "ORD-2026-100",
  "item": "Laptop Pro",
  "quantity": 1,
  "amount": 1299.99
}
```

### API Gateway Proxy Event

```json
{
  "httpMethod": "POST",
  "path": "/orders",
  "headers": {
    "Content-Type": "application/json"
  },
  "body": "{\"orderId\": \"ORD-2026-100\", \"item\": \"Laptop Pro\", \"quantity\": 1}",
  "queryStringParameters": null,
  "pathParameters": null
}
```

### SQS Trigger Event

```json
{
  "Records": [
    {
      "messageId": "msg-001",
      "receiptHandle": "handle-001",
      "body": "{\"orderId\": \"ORD-2026-101\", \"item\": \"Mouse\", \"quantity\": 2}",
      "attributes": {
        "ApproximateReceiveCount": "1",
        "SentTimestamp": "1707500000000"
      },
      "messageAttributes": {},
      "eventSource": "aws:sqs",
      "eventSourceARN": "arn:aws:sqs:us-east-1:000000000000:order-processing-queue"
    }
  ]
}
```

---

## 6. Event Source Mapping

| Parameter | Value | Description |
|---|---|---|
| Function | `order-processor` | Target function |
| Event Source ARN | `arn:aws:sqs:us-east-1:000000000000:order-processing-queue` | SQS queue to poll |
| Batch Size | `5` | Max messages per invocation |
| Enabled | `true` | Mapping is active |

---

## 7. Function Versions and Aliases

| Parameter | Value | Description |
|---|---|---|
| Published Version | `1` | First published version of `order-processor` |
| Alias Name | `live` | Points to the latest published version |
| Alias ARN | `arn:aws:lambda:us-east-1:000000000000:function:order-processor:live` | Alias ARN |

---

## 8. Tags

| Function | Tag Key | Tag Value |
|---|---|---|
| `order-processor` | `Environment` | `local` |
| `order-processor` | `Service` | `order-service` |
| `notification-sender` | `Environment` | `local` |
| `notification-sender` | `Service` | `notification-service` |
| `health-checker` | `Environment` | `local` |
| `health-checker` | `Service` | `platform` |

---

## 9. Quick Reference — All Lambda Resource Names

| Resource Type | Name |
|---|---|
| Function (Python) | `order-processor` |
| Function (Node.js) | `notification-sender` |
| Function (Python) | `health-checker` |
| Layer | `common-utils` |
| Alias | `order-processor:live` |
| Event Source Mapping | SQS → `order-processor` |

---

*All values in `cli.md` reference this file. Update here first, then align commands accordingly.*