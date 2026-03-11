# Lambda — AWS CLI Commands for LocalStack

## Step-by-Step Execution Guide

> **Prerequisites:**
> - LocalStack is running
> - AWS CLI v2 is installed
> - `zip` utility is installed
> - All parameter values are defined in [`parameters.md`](./parameters.md)
>
> **Dependency Note:** Lambda functions are self-contained for creation, packaging, and invocation. The Event Source Mapping (Step 19) references an SQS queue from the SQS section. The IAM role ARN is referenced but not enforced by LocalStack.

---

## PART A — Write and Package Function Code

---

### Step 1 — Write the Python Handler (Order Processor)

```bash
cat <<'EOF' > lambda_function.py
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
EOF
```

**What this does:**
Creates the Python handler file for the order processor function. This handler detects the event source (direct invocation, API Gateway, or SQS) and responds accordingly. Environment variables configure runtime behavior without code changes.

**Verification:**

```bash
cat lambda_function.py
```

---

### Step 2 — Package the Python Function

```bash
zip order-processor.zip lambda_function.py
```

**What this does:**
Creates a ZIP deployment package with the handler at the root level. Lambda requires the handler file to be at the top of the ZIP archive — not nested in subdirectories.

**Verification:**

```bash
zipinfo order-processor.zip
```

**Expected Output:**

```
Archive:  order-processor.zip
  Length      Date    Time    Name
---------  ---------- -----   ----
     xxxx  2026-02-10 00:00   lambda_function.py
---------                     -------
     xxxx                     1 file
```

---

### Step 3 — Write the Node.js Handler (Notification Sender)

```bash
cat <<'EOF' > index.js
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
EOF
```

**What this does:**
Creates the Node.js handler file for the notification sender function. It reads the `TOPIC_ARN` from environment variables and logs the incoming event.

---

### Step 4 — Package the Node.js Function

```bash
zip notification-sender.zip index.js
```

**What this does:**
Creates the deployment package for the Node.js function.

**Verification:**

```bash
zipinfo notification-sender.zip
```

---

### Step 5 — Write and Package the Health Checker

```bash
cat <<'EOF' > lambda_function_health.py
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
EOF
```

```bash
cp lambda_function_health.py lambda_function.py
zip health-checker.zip lambda_function.py
```

**What this does:**
Creates a minimal health check function and packages it. The `cp` step is necessary because the handler is configured as `lambda_function.handler`, so the file in the ZIP must be named `lambda_function.py`.

**Verification:**

```bash
zipinfo health-checker.zip
```

---

## PART B — Create Lambda Functions

---

### Step 6 — Create the Order Processor Function (Python)

```bash
awslocal lambda create-function \
  --function-name order-processor \
  --runtime python3.11 \
  --handler lambda_function.handler \
  --role arn:aws:iam::000000000000:role/lambda-execution-role \
  --zip-file fileb://order-processor.zip \
  --timeout 30 \
  --memory-size 256 \
  --environment '{"Variables": {"TABLE_NAME": "orders", "QUEUE_URL": "http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue", "ENVIRONMENT": "local"}}'
```

**What this does:**
Creates the `order-processor` Lambda function with:
- **Python 3.11 runtime** — the function runs in a Python 3.11 execution environment.
- **Handler** `lambda_function.handler` — Lambda loads `lambda_function.py` and calls the `handler` function.
- **30-second timeout** — generous timeout for order processing that may involve DB writes.
- **256 MB memory** — provides proportional CPU allocation.
- **3 environment variables** — injected into the runtime, accessible via `os.environ`.
- **Role ARN** — required by the CLI but not enforced by LocalStack.

**Verification:**

```bash
awslocal lambda get-function \
  --function-name order-processor
```

**Expected Output:**

```json
{
    "Configuration": {
        "FunctionName": "order-processor",
        "FunctionArn": "arn:aws:lambda:us-east-1:000000000000:function:order-processor",
        "Runtime": "python3.11",
        "Handler": "lambda_function.handler",
        "Timeout": 30,
        "MemorySize": 256,
        "State": "Active",
        "LastModified": "2026-02-10T00:00:00.000+0000",
        "Environment": {
            "Variables": {
                "TABLE_NAME": "orders",
                "QUEUE_URL": "http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue",
                "ENVIRONMENT": "local"
            }
        }
    }
}
```

---

### Step 7 — Create the Notification Sender Function (Node.js)

```bash
awslocal lambda create-function \
  --function-name notification-sender \
  --runtime nodejs18.x \
  --handler index.handler \
  --role arn:aws:iam::000000000000:role/lambda-execution-role \
  --zip-file fileb://notification-sender.zip \
  --timeout 15 \
  --memory-size 128 \
  --environment '{"Variables": {"TOPIC_ARN": "arn:aws:sns:us-east-1:000000000000:order-events", "ENVIRONMENT": "local"}}'
```

**What this does:**
Creates the `notification-sender` function with Node.js 18 runtime. Handler path `index.handler` means Lambda loads `index.js` and calls `exports.handler`.

**Verification:**

```bash
awslocal lambda get-function \
  --function-name notification-sender
```

**Expected Output:**

```json
{
    "Configuration": {
        "FunctionName": "notification-sender",
        "Runtime": "nodejs18.x",
        "Handler": "index.handler",
        "Timeout": 15,
        "MemorySize": 128,
        "State": "Active"
    }
}
```

---

### Step 8 — Create the Health Checker Function

```bash
awslocal lambda create-function \
  --function-name health-checker \
  --runtime python3.11 \
  --handler lambda_function.handler \
  --role arn:aws:iam::000000000000:role/lambda-execution-role \
  --zip-file fileb://health-checker.zip \
  --timeout 5 \
  --memory-size 128
```

**What this does:**
Creates a minimal health check function with a short 5-second timeout and 128 MB memory. No environment variables — this function is intentionally simple.

**Verification:**

```bash
awslocal lambda get-function \
  --function-name health-checker
```

---

## PART C — Invoke Functions

---

### Step 9 — Synchronous Invocation (Direct — Simple Event)

```bash
awslocal lambda invoke \
  --function-name order-processor \
  --cli-binary-format raw-in-base64-out \
  --payload '{"orderId": "ORD-2026-100", "item": "Laptop Pro", "quantity": 1, "amount": 1299.99}' \
  /dev/stdout
```

**What this does:**
Invokes `order-processor` synchronously with a direct invocation event. The `--cli-binary-format raw-in-base64-out` flag tells AWS CLI v2 to send the payload as raw JSON (not base64-encoded). The response is printed to `/dev/stdout`.

**Expected Output:**

```json
{
    "statusCode": 200,
    "body": "{\"message\": \"Order processed\", \"event\": {\"orderId\": \"ORD-2026-100\", \"item\": \"Laptop Pro\", \"quantity\": 1, \"amount\": 1299.99}, \"environment\": \"local\"}"
}
```

---

### Step 10 — Synchronous Invocation (API Gateway Proxy Event)

```bash
awslocal lambda invoke \
  --function-name order-processor \
  --cli-binary-format raw-in-base64-out \
  --payload '{
    "httpMethod": "POST",
    "path": "/orders",
    "headers": {"Content-Type": "application/json"},
    "body": "{\"orderId\": \"ORD-2026-100\", \"item\": \"Laptop Pro\", \"quantity\": 1}",
    "queryStringParameters": null,
    "pathParameters": null
  }' \
  /dev/stdout
```

**What this does:**
Simulates an API Gateway proxy invocation by passing a structured event that matches the API Gateway event format. The handler detects `httpMethod` in the event and follows the API Gateway response path.

**Expected Output:**

```json
{
    "statusCode": 200,
    "headers": {"Content-Type": "application/json"},
    "body": "{\"message\": \"Order received\", \"orderId\": \"ORD-2026-100\", \"table\": \"orders\", \"environment\": \"local\"}"
}
```

---

### Step 11 — Synchronous Invocation (SQS Event Simulation)

```bash
awslocal lambda invoke \
  --function-name order-processor \
  --cli-binary-format raw-in-base64-out \
  --payload '{
    "Records": [
      {
        "messageId": "msg-001",
        "receiptHandle": "handle-001",
        "body": "{\"orderId\": \"ORD-2026-101\", \"item\": \"Mouse\", \"quantity\": 2}",
        "attributes": {"ApproximateReceiveCount": "1", "SentTimestamp": "1707500000000"},
        "messageAttributes": {},
        "eventSource": "aws:sqs",
        "eventSourceARN": "arn:aws:sqs:us-east-1:000000000000:order-processing-queue"
      }
    ]
  }' \
  /dev/stdout
```

**What this does:**
Simulates an SQS trigger event. This is how you test Lambda's SQS integration without actually configuring the Event Source Mapping. The handler detects `Records` in the event and processes each SQS message.

**Expected Output:**

```json
{
    "statusCode": 200,
    "body": "{\"message\": \"Processed 1 records\", \"environment\": \"local\"}"
}
```

---

### Step 12 — Asynchronous Invocation

```bash
awslocal lambda invoke \
  --function-name notification-sender \
  --invocation-type Event \
  --cli-binary-format raw-in-base64-out \
  --payload '{"type": "order_created", "orderId": "ORD-2026-100"}' \
  /dev/stdout
```

**What this does:**
Invokes `notification-sender` asynchronously. The `--invocation-type Event` flag tells Lambda to accept the event and return immediately with HTTP 202. The function processes the event in the background.

**Expected Output:**

```
{"StatusCode": 202}
```

No function response is returned — the caller only gets confirmation that the event was accepted.

---

### Step 13 — Invoke the Health Checker

```bash
awslocal lambda invoke \
  --function-name health-checker \
  --cli-binary-format raw-in-base64-out \
  --payload '{}' \
  /dev/stdout
```

**What this does:**
Invokes the health checker with an empty event. Useful as a smoke test to verify the Lambda runtime is working correctly.

**Expected Output:**

```json
{
    "statusCode": 200,
    "body": "{\"status\": \"healthy\", \"function\": \"health-checker\", \"requestId\": \"...\", \"timestamp\": \"2026-02-10T00:00:00.000000\", \"remainingTimeMs\": ...}"
}
```

---

## PART D — Layers

---

### Step 14 — Create the Layer Source Code

```bash
mkdir -p python/utils

cat <<'EOF' > python/utils/__init__.py
from .helpers import format_response, get_timestamp
EOF

cat <<'EOF' > python/utils/helpers.py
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
EOF
```

**What this does:**
Creates the layer directory structure. Lambda layers for Python must follow the path `python/` — Lambda adds `/opt` as a root, so libraries in `python/` are importable as regular packages.

---

### Step 15 — Package and Publish the Layer

```bash
zip -r common-utils-layer.zip python/
```

```bash
awslocal lambda publish-layer-version \
  --layer-name common-utils \
  --description "Common utility functions shared across Lambda functions" \
  --compatible-runtimes python3.11 \
  --zip-file fileb://common-utils-layer.zip
```

**What this does:**
Publishes version 1 of the `common-utils` layer. Each `publish-layer-version` call creates a new immutable version. The layer is now available for any Python 3.11 function to attach.

**Verification:**

```bash
awslocal lambda list-layer-versions \
  --layer-name common-utils
```

**Expected Output:**

```json
{
    "LayerVersions": [
        {
            "LayerVersionArn": "arn:aws:lambda:us-east-1:000000000000:layer:common-utils:1",
            "Version": 1,
            "Description": "Common utility functions shared across Lambda functions",
            "CompatibleRuntimes": ["python3.11"]
        }
    ]
}
```

---

### Step 16 — Attach the Layer to a Function

```bash
awslocal lambda update-function-configuration \
  --function-name order-processor \
  --layers arn:aws:lambda:us-east-1:000000000000:layer:common-utils:1
```

**What this does:**
Attaches the `common-utils` layer (version 1) to the `order-processor` function. The function can now `from utils.helpers import format_response, get_timestamp` without including these files in its deployment package.

**Verification:**

```bash
awslocal lambda get-function-configuration \
  --function-name order-processor
```

**Expected Output (partial):**

```json
{
    "Layers": [
        {
            "Arn": "arn:aws:lambda:us-east-1:000000000000:layer:common-utils:1",
            "CodeSize": ...
        }
    ]
}
```

---

## PART E — Versioning and Aliases

---

### Step 17 — Publish a Function Version

```bash
awslocal lambda publish-version \
  --function-name order-processor \
  --description "Initial stable release"
```

**What this does:**
Creates an immutable snapshot (version 1) of the current function code and configuration. The `$LATEST` version continues to be mutable, but version 1 is frozen.

**Verification:**

```bash
awslocal lambda list-versions-by-function \
  --function-name order-processor
```

**Expected Output:**

```json
{
    "Versions": [
        {
            "FunctionName": "order-processor",
            "Version": "$LATEST",
            "State": "Active"
        },
        {
            "FunctionName": "order-processor",
            "Version": "1",
            "Description": "Initial stable release",
            "State": "Active"
        }
    ]
}
```

---

### Step 18 — Create an Alias

```bash
awslocal lambda create-alias \
  --function-name order-processor \
  --name live \
  --function-version 1 \
  --description "Production traffic alias"
```

**What this does:**
Creates the `live` alias pointing to version 1. Aliases are pointers — you can update `live` to point to version 2 later without changing any consumer configuration. API Gateway, Event Source Mappings, and other triggers reference the alias instead of a specific version.

**Verification:**

```bash
awslocal lambda get-alias \
  --function-name order-processor \
  --name live
```

**Expected Output:**

```json
{
    "AliasArn": "arn:aws:lambda:us-east-1:000000000000:function:order-processor:live",
    "Name": "live",
    "FunctionVersion": "1",
    "Description": "Production traffic alias"
}
```

---

## PART F — Event Source Mapping

---

### Step 19 — Create an SQS Event Source Mapping

```bash
awslocal lambda create-event-source-mapping \
  --function-name order-processor \
  --event-source-arn arn:aws:sqs:us-east-1:000000000000:order-processing-queue \
  --batch-size 5 \
  --enabled
```
# Create queue (safe to run even if already exists)
awslocal sqs create-queue \
  --queue-name order-processing-queue

# Verify queue URL
awslocal sqs list-queues

# Get exact Queue ARN (recommended)
awslocal sqs get-queue-attributes \
  --queue-url http://localhost:4566/000000000000/order-processing-queue \
  --attribute-names QueueArn

**What this does:**
Creates a polling integration between SQS and Lambda. Lambda will automatically:
1. Poll `order-processing-queue` for new messages.
2. Receive up to 5 messages per batch.
3. Invoke `order-processor` with the batch as the event.
4. Delete messages from SQS on successful processing.
5. Leave messages in queue (for retry/DLQ) on failure.

This is the **real integration** — sending a message to the SQS queue will now automatically trigger the Lambda function.

**Verification:**

```bash
awslocal lambda list-event-source-mappings \
  --function-name order-processor
```

**Expected Output:**

```json
{
    "EventSourceMappings": [
        {
            "UUID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "EventSourceArn": "arn:aws:sqs:us-east-1:000000000000:order-processing-queue",
            "FunctionArn": "arn:aws:lambda:us-east-1:000000000000:function:order-processor",
            "BatchSize": 5,
            "State": "Enabled",
            "LastModified": "2026-02-10T00:00:00.000+0000"
        }
    ]
}
```

> **Save** the `UUID` for updating or deleting the mapping later.

---

## PART G — Update and Manage Functions

---

### Step 20 — Update Function Code

Write updated code and redeploy:

```bash
cat <<'EOF' > lambda_function.py
import json
import os

def handler(event, context):
    """Process incoming order events — v2 with enhanced logging."""
    print(f"[v2] Function: {context.function_name}")
    print(f"[v2] Request ID: {context.aws_request_id}")
    print(f"[v2] Memory Limit: {context.memory_limit_in_mb} MB")
    print(f"[v2] Event: {json.dumps(event)}")
    
    table_name = os.environ.get('TABLE_NAME', 'orders')
    environment = os.environ.get('ENVIRONMENT', 'unknown')
    
    return {
        'statusCode': 200,
        'body': json.dumps({
            'message': 'Order processed (v2)',
            'event': event,
            'environment': environment,
            'version': '2.0.0'
        })
    }
EOF
```

```bash
zip order-processor.zip lambda_function.py
```

```bash
awslocal lambda update-function-code \
  --function-name order-processor \
  --zip-file fileb://order-processor.zip
```

**What this does:**
Replaces the function code for `$LATEST` with the updated version. Published versions (version 1) are **not affected** — the `live` alias still points to the original code. This enables safe deployments.

**Verification:**

```bash
awslocal lambda invoke \
  --function-name order-processor \
  --cli-binary-format raw-in-base64-out \
  --payload '{"test": true}' \
  /dev/stdout
```

**Expected Output:** Response includes `"version": "2.0.0"`.

---

### Step 21 — Update Function Configuration (Environment Variables)

```bash
awslocal lambda update-function-configuration \
  --function-name order-processor \
  --environment '{"Variables": {"TABLE_NAME": "orders-v2", "QUEUE_URL": "http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue", "ENVIRONMENT": "local", "LOG_LEVEL": "DEBUG"}}'
```

**What this does:**
Updates the environment variables for the function. Note that `--environment` replaces **all** variables — you must include existing ones plus new ones. Here, `LOG_LEVEL=DEBUG` is added while retaining the original variables.

**Verification:**

```bash
awslocal lambda get-function-configuration \
  --function-name order-processor
```

**Expected Output (partial):**

```json
{
    "Environment": {
        "Variables": {
            "TABLE_NAME": "orders-v2",
            "QUEUE_URL": "http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue",
            "ENVIRONMENT": "local",
            "LOG_LEVEL": "DEBUG"
        }
    }
}
```

---

### Step 22 — Update the Alias to New Version

Publish the updated code as version 2, then shift the alias:

```bash
awslocal lambda publish-version \
  --function-name order-processor \
  --description "Enhanced logging release"
```

```bash
awslocal lambda update-alias \
  --function-name order-processor \
  --name live \
  --function-version 2
```

**What this does:**
Publishes the current `$LATEST` code as version 2, then updates the `live` alias to point to it. Any consumer referencing `order-processor:live` now runs the v2 code. Instant rollback is possible by pointing `live` back to version 1.

**Verification:**

```bash
awslocal lambda get-alias \
  --function-name order-processor \
  --name live
```

**Expected Output:**

```json
{
    "Name": "live",
    "FunctionVersion": "2"
}
```

---

### Step 23 — Tag the Functions

```bash
awslocal lambda tag-resource \
  --resource arn:aws:lambda:us-east-1:000000000000:function:order-processor \
  --tags '{"Environment": "local", "Service": "order-service"}'
```

```bash
awslocal lambda tag-resource \
  --resource arn:aws:lambda:us-east-1:000000000000:function:notification-sender \
  --tags '{"Environment": "local", "Service": "notification-service"}'
```

```bash
awslocal lambda tag-resource \
  --resource arn:aws:lambda:us-east-1:000000000000:function:health-checker \
  --tags '{"Environment": "local", "Service": "platform"}'
```

**What this does:**
Adds metadata tags to all three functions for organization and filtering.

**Verification:**

```bash
awslocal lambda list-tags \
  --resource arn:aws:lambda:us-east-1:000000000000:function:order-processor
```

**Expected Output:**

```json
{
    "Tags": {
        "Environment": "local",
        "Service": "order-service"
    }
}
```

---

## PART H — Logs and Audit

---

### Step 24 — Retrieve Function Logs (via CloudWatch)

After invoking a function, its logs appear in CloudWatch. Retrieve them:

```bash
awslocal logs describe-log-groups \
  --log-group-name-prefix /aws/lambda/order-processor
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
  --log-stream-name "{log-stream-name}"
```

**What this does:**
Retrieves the execution logs for `order-processor`. Every `print()` or `console.log()` statement in the handler appears here. Replace `{log-stream-name}` with the actual stream name from the previous command.

**Expected Output (log events):**

```json
{
    "events": [
        {
            "timestamp": 1707500000000,
            "message": "[v2] Function: order-processor\n",
            "ingestionTime": 1707500000000
        },
        {
            "timestamp": 1707500000001,
            "message": "[v2] Request ID: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx\n",
            "ingestionTime": 1707500000001
        }
    ]
}
```

---

### Step 25 — Full Audit

### 25a — List All Functions

```bash
awslocal lambda list-functions
```

**Expected Output:**

```json
{
    "Functions": [
        { "FunctionName": "order-processor", "Runtime": "python3.11", "State": "Active" },
        { "FunctionName": "notification-sender", "Runtime": "nodejs18.x", "State": "Active" },
        { "FunctionName": "health-checker", "Runtime": "python3.11", "State": "Active" }
    ]
}
```

### 25b — List All Layers

```bash
awslocal lambda list-layers
```

### 25c — List All Event Source Mappings

```bash
awslocal lambda list-event-source-mappings
```

### 25d — List All Aliases for a Function

```bash
awslocal lambda list-aliases \
  --function-name order-processor
```

---

## Execution Summary

| Step | Part | Action | Resource / Operation |
|---|---|---|---|
| 1 | A | Write Python handler | `lambda_function.py` (order-processor) |
| 2 | A | Package Python function | `order-processor.zip` |
| 3 | A | Write Node.js handler | `index.js` (notification-sender) |
| 4 | A | Package Node.js function | `notification-sender.zip` |
| 5 | A | Write + package health checker | `health-checker.zip` |
| 6 | B | Create function | `order-processor` (Python, 256MB, 30s) |
| 7 | B | Create function | `notification-sender` (Node.js, 128MB, 15s) |
| 8 | B | Create function | `health-checker` (Python, 128MB, 5s) |
| 9 | C | Invoke sync | Direct event → `order-processor` |
| 10 | C | Invoke sync | API Gateway event → `order-processor` |
| 11 | C | Invoke sync | SQS event simulation → `order-processor` |
| 12 | C | Invoke async | Event type → `notification-sender` |
| 13 | C | Invoke sync | Health check → `health-checker` |
| 14 | D | Write layer code | `python/utils/helpers.py` |
| 15 | D | Package + publish layer | `common-utils` (version 1) |
| 16 | D | Attach layer | `common-utils` → `order-processor` |
| 17 | E | Publish version | `order-processor` version 1 |
| 18 | E | Create alias | `live` → version 1 |
| 19 | F | Event Source Mapping | SQS → `order-processor` (batch 5) |
| 20 | G | Update code | `order-processor` v2 deploy |
| 21 | G | Update config | Add `LOG_LEVEL` env var |
| 22 | G | Publish + shift alias | Version 2, `live` → version 2 |
| 23 | G | Tag functions | All 3 functions tagged |
| 24 | H | Retrieve logs | CloudWatch log retrieval |
| 25 | H | Full audit | List functions, layers, mappings, aliases |

---