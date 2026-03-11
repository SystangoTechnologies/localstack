# Lambda — Service Flow & Architecture

---

## 1. Purpose of Lambda

AWS Lambda is a **serverless compute service** that runs your code in response to events without provisioning or managing servers.

Its core responsibilities:

- **Event-driven execution** — Code runs only when triggered by an event (HTTP request, queue message, file upload, schedule, etc.).
- **Automatic scaling** — Lambda spawns as many instances as needed to handle concurrent events. No capacity planning required.
- **Pay-per-use** — You pay only for the compute time consumed (billed per millisecond).
- **Zero administration** — No servers to patch, no OS to manage, no infrastructure to maintain.

### What Lambda Replaces

```
Traditional Server                          Lambda
───────────────────                         ──────

┌──────────────────┐                       No server.
│   EC2 Instance   │                       No OS.
│                  │                       No idle cost.
│  OS + Runtime    │                       
│  Your Code       │                       ┌──────────────┐
│  Always running  │         ──►           │ Your Code    │
│  Paying 24/7     │                       │ Runs on      │
│  You manage it   │                       │ demand only  │
└──────────────────┘                       └──────────────┘
```

---

## 2. Lambda Execution Model — Deep Dive

### The Execution Environment Lifecycle

Every Lambda invocation happens inside an **execution environment** — an isolated container that Lambda manages.

```
┌────────────────────────────────────────────────────────────────────┐
│                  EXECUTION ENVIRONMENT LIFECYCLE                    │
│                                                                    │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    │
│  │   INIT   │───►│  INVOKE  │───►│  INVOKE  │───►│ SHUTDOWN │    │
│  │          │    │  (1st)   │    │  (2nd+)  │    │          │    │
│  └──────────┘    └──────────┘    └──────────┘    └──────────┘    │
│       │                │               │               │          │
│  Cold Start        Warm Start      Warm Start     Cleanup         │
│  (slow)            (fast)          (fast)         (teardown)      │
│                                                                    │
│  INIT phase:                                                       │
│  1. Download code / container image                                │
│  2. Create execution environment                                   │
│  3. Initialize runtime (Node.js, Python, etc.)                     │
│  4. Run initialization code (outside handler)                      │
│  5. Freeze environment                                             │
│                                                                    │
│  INVOKE phase:                                                     │
│  1. Thaw frozen environment                                        │
│  2. Execute handler function                                       │
│  3. Return response                                                │
│  4. Freeze environment (kept warm for reuse)                       │
└────────────────────────────────────────────────────────────────────┘
```

### Cold Start vs Warm Start

```
COLD START (first invocation or after idle timeout):
┌─────────────────────────────────────────────────────────────┐
│ Download │ Create │ Init    │ Init Code │ Handler │ Return  │
│ Code     │ Env    │ Runtime │ (global)  │ (main)  │ Result  │
│ ~100ms   │ ~50ms  │ ~100ms  │ ~varies   │ ~varies │         │
└─────────────────────────────────────────────────────────────┘
 ◄──────── Lambda manages this ──────────►◄── your code ────►

WARM START (subsequent invocations):
┌───────────────────────┐
│ Handler │ Return      │
│ (main)  │ Result      │
│ ~varies │             │
└───────────────────────┘
 ◄──── your code only ──►

Warm starts skip ALL initialization — 10x to 100x faster.
```

### Initialization Code vs Handler Code

```python
# ──── INITIALIZATION CODE (runs once per cold start) ────
import json
import boto3

# These run ONCE and persist across warm invocations
dynamodb = boto3.resource('dynamodb')           # Connection reused!
table = dynamodb.Table('orders')                 # Table reference cached!
print("Cold start: initializing connections")

# ──── HANDLER CODE (runs every invocation) ────
def handler(event, context):
    # This runs on EVERY invocation (cold and warm)
    order_id = event.get('orderId')
    result = table.get_item(Key={'orderId': order_id})
    return {
        'statusCode': 200,
        'body': json.dumps(result.get('Item', {}))
    }
```

**Best practice:** Put expensive operations (DB connections, SDK clients, configuration loading) in initialization code. They run once on cold start and are reused across all warm invocations.

---

## 3. Lambda Invocation Types

Lambda supports three invocation types. The type determines how the caller interacts with the function.

### Synchronous Invocation (`RequestResponse`)

```
Caller ──── invoke ────► Lambda ──── process ────► Response
  │                                                    │
  │◄───────────── waits for response ─────────────────│
  │                                                    │
  Caller blocks until Lambda returns.
  Used by: API Gateway, CLI, SDK direct calls.
  Timeout: up to 15 minutes.
  Errors: returned directly to caller.
```

### Asynchronous Invocation (`Event`)

```
Caller ──── invoke ────► Lambda Event Queue ──── process ────► (no response to caller)
  │                           │
  │◄── 202 Accepted ─────────│
  │    (immediate return)     │
  │                           ├── Retry 1 (after 1 min on failure)
  │                           ├── Retry 2 (after 2 min on failure)
  │                           └── Send to DLQ / On-Failure Destination
  │
  Caller does NOT wait.
  Used by: SNS, S3 Events, EventBridge.
  Retries: 2 automatic retries on failure.
```

### Event Source Mapping (Poll-Based)

```
┌───────────┐         ┌──────────────────┐         ┌──────────┐
│           │  poll   │  Event Source     │ invoke  │          │
│  SQS      │◄────────│  Mapping         │────────►│  Lambda  │
│  Queue    │         │  (Lambda manages) │         │  Handler │
│           │  batch  │                   │  batch  │          │
└───────────┘         └──────────────────┘         └──────────┘

Lambda polls the source on your behalf.
Messages are pulled in batches (1–10,000 depending on source).
Used by: SQS, DynamoDB Streams, Kinesis.
On success: Lambda deletes messages from SQS automatically.
On failure: Messages return to queue after visibility timeout.
```

### Invocation Type Comparison

| Aspect | Synchronous | Asynchronous | Event Source Mapping |
|---|---|---|---|
| Caller waits | Yes | No | N/A (Lambda polls) |
| Response returned | Full response | 202 Accepted | N/A |
| Retries | Caller must retry | 2 automatic | Based on source |
| Error handling | Caller receives error | DLQ / Destination | Source-specific |
| Used by | API Gateway, CLI | SNS, S3, EventBridge | SQS, DynamoDB Streams |
| Max timeout | 15 minutes | 15 minutes | 15 minutes |

---

## 4. Lambda Handler — Anatomy

### Python Handler

```python
def handler(event, context):
    """
    event   — The input data (JSON). Structure depends on the trigger.
    context — Runtime information about the invocation.
    
    context.function_name        — Name of the function
    context.memory_limit_in_mb   — Allocated memory
    context.aws_request_id       — Unique invocation ID
    context.log_group_name       — CloudWatch log group
    context.log_stream_name      — CloudWatch log stream
    context.get_remaining_time_in_millis()  — Time before timeout
    """
    return {
        'statusCode': 200,
        'body': json.dumps({'message': 'success'})
    }
```

### Node.js Handler

```javascript
exports.handler = async (event, context) => {
    // event   — Input data (parsed JSON object)
    // context — Runtime information
    //   context.functionName
    //   context.memoryLimitInMB
    //   context.awsRequestId
    //   context.getRemainingTimeInMillis()
    
    return {
        statusCode: 200,
        body: JSON.stringify({ message: 'success' })
    };
};
```

### Event Structure by Trigger

```
API Gateway (Proxy):          SQS:                         SNS:
{                             {                            {
  "httpMethod": "POST",         "Records": [                 "Records": [
  "path": "/users",              {                            {
  "headers": {...},                "body": "...",               "Sns": {
  "body": "{...}",                "receiptHandle": "...",        "Message": "...",
  "queryStringParameters": {},    "messageAttributes": {},       "Subject": "...",
  "pathParameters": {}            "eventSource": "aws:sqs"       "TopicArn": "..."
}                                }                              }
                               ]                              }
                             }                              ]
                                                          }
```

---

## 5. Lambda Packaging — ZIP Deployment

### Package Structure

```
function.zip
 ├── lambda_function.py        (or index.js / handler.go)
 ├── requirements/              
 │   └── (installed dependencies)
 └── utils/
     └── helpers.py            (your modules)

CRITICAL RULES:
 • Handler file MUST be at the root of the ZIP
 • Handler setting format: "filename.function_name"
   - Python: "lambda_function.handler" → lambda_function.py → def handler()
   - Node.js: "index.handler" → index.js → exports.handler
 • Max ZIP size: 50 MB (direct upload) / 250 MB (unzipped)
 • For larger packages: use S3 upload or container images
```

### Packaging with Dependencies (Python)

```
mkdir package
pip install -r requirements.txt -t package/
cp lambda_function.py package/
cd package && zip -r ../function.zip .
```

### Packaging with Dependencies (Node.js)

```
npm install
zip -r function.zip index.js node_modules/
```

---

## 6. Lambda Layers

Layers are ZIP archives containing libraries, custom runtimes, or shared code that multiple functions can use.

```
┌───────────────────────────────────────┐
│           Lambda Function              │
│                                        │
│  /var/task/          (your code)       │
│  /opt/               (layers)          │
│  ├── /opt/python/    (Python libs)     │
│  ├── /opt/nodejs/    (Node.js libs)    │
│  └── /opt/bin/       (custom bins)     │
│                                        │
│  Up to 5 layers per function           │
│  Total unzipped size: 250 MB max       │
└───────────────────────────────────────┘

Benefits:
 ✓ Smaller deployment packages
 ✓ Shared dependencies across functions
 ✓ Separate dependency lifecycle from function code
 ✓ Versioned — each publish creates an immutable version
```

---

## 7. Lambda Concurrency and Scaling

```
Request 1 ──► [Execution Env 1] ──► Response 1
Request 2 ──► [Execution Env 2] ──► Response 2      (scaled up)
Request 3 ──► [Execution Env 3] ──► Response 3      (scaled up)
Request 4 ──► [Execution Env 1] ──► Response 4      (reused — warm)

Default: Up to 1,000 concurrent executions per account per region.
Each concurrent request gets its own execution environment.
After idle period (~5–15 min), environments are shut down.
```

### Concurrency Types

| Type | What It Does | Use Case |
|---|---|---|
| **Unreserved** | Default — function shares account pool | Most functions |
| **Reserved** | Guarantees N concurrent executions | Critical functions that must not be throttled |
| **Provisioned** | Pre-warms N execution environments | Latency-sensitive (eliminates cold starts) |

---

## 8. Lambda Error Handling and Retry Behavior

### Synchronous Invocation Errors

```
Caller ──► Lambda ──► ERROR (exception, timeout, OOM)
                        │
                        ▼
              Error returned to caller
              (FunctionError header set)
              Caller must implement retry logic
```

### Asynchronous Invocation Errors

```
Event ──► Lambda ──► ERROR
                       │
                       ├── Retry 1 (after ~1 minute)
                       │     │
                       │     ├── SUCCESS ──► Done ✓
                       │     │
                       │     └── ERROR
                       │           │
                       │           ├── Retry 2 (after ~2 minutes)
                       │           │     │
                       │           │     ├── SUCCESS ──► Done ✓
                       │           │     │
                       │           │     └── ERROR ──► DLQ or OnFailure Destination
                       │           │
                       Total: 3 attempts (1 original + 2 retries)
```

### SQS Event Source Mapping Errors

```
SQS ──► Lambda ──► ERROR (function fails)
                     │
                     ▼
          Message NOT deleted from SQS
          Visibility timeout expires
          Message becomes visible again
                     │
                     ▼
          SQS delivers message again
          (up to maxReceiveCount times)
                     │
                     ▼
          After maxReceiveCount: moved to SQS DLQ
```

---

## 9. Lambda in LocalStack

| Aspect | LocalStack Behavior |
|---|---|
| **Execution Mode** | By default, runs functions in Docker containers (hot reloading supported) |
| **Supported Runtimes** | `python3.x`, `nodejs18.x`, `nodejs20.x`, `java11`, `java17`, `java21`, `dotnet6`, `go1.x`, `ruby3.2`, `provided.al2`, `provided.al2023` |
| **ZIP Deploy** | Fully supported (file path or S3 reference) |
| **Layers** | Fully supported (create, publish, attach) |
| **Environment Variables** | Fully supported |
| **Invocation Types** | `RequestResponse` (sync) and `Event` (async) supported |
| **Event Source Mappings** | SQS, DynamoDB Streams, Kinesis supported |
| **Timeout** | Honored — function is killed after timeout |
| **Memory** | Configurable but actual limit enforcement varies |
| **CloudWatch Logs** | Functions write logs to LocalStack CloudWatch |
| **Versioning / Aliases** | Supported |
| **Concurrency Controls** | Stored but not enforced |
| **Function URL** | Supported in newer LocalStack versions |
| **Role ARN** | Required in CLI but not enforced (placeholder accepted) |
| **Cold Starts** | Exist — first invocation starts a Docker container |

> **Key Note:** LocalStack Lambda **actually executes your code**. This is not a mock — your function runs in a real container, processes real events, connects to real LocalStack services (DynamoDB, SQS, S3), and produces real outputs.

### LocalStack Lambda Execution Modes

```
Docker Mode (default):
  Function code → Docker container → Execute → Return result
  • Each function gets its own container
  • Cold starts are real (container spin-up time)
  • Most accurate simulation of AWS behavior

Local Mode (LAMBDA_EXECUTOR=local):
  Function code → Direct execution in LocalStack process
  • Faster (no container overhead)
  • Less isolation
  • Good for rapid development
```

---

## 10. Lambda Function Configuration — Key Settings

| Setting | Default | Range | Purpose |
|---|---|---|---|
| `Timeout` | 3 sec | 1 – 900 sec (15 min) | Max execution time before kill |
| `MemorySize` | 128 MB | 128 – 10,240 MB | RAM allocation (also affects CPU proportionally) |
| `Handler` | — | filename.function | Entry point for the runtime |
| `Runtime` | — | See supported list | Language runtime version |
| `Environment` | — | Key-value pairs | Config injected at runtime |
| `EphemeralStorage` | 512 MB | 512 – 10,240 MB | Temp disk at /tmp |

### Memory ↔ CPU Relationship

```
Memory (MB)     vCPU Allocation
─────────────   ───────────────
128             ~0.08 vCPU
512             ~0.33 vCPU
1,024           ~0.58 vCPU
1,769           1 full vCPU
3,538           2 vCPUs
10,240          6 vCPUs

More memory = more CPU = faster execution = potentially lower cost
(function runs faster → billed for fewer milliseconds)
```

---

## 11. Integration with Other AWS Services

Lambda is the **central compute glue** that connects everything.

| Service | Direction | How It Connects |
|---|---|---|
| **API Gateway** | API GW → Lambda | Synchronous invocation via `AWS_PROXY` integration. Lambda receives full HTTP event. |
| **SQS** | SQS → Lambda | Event Source Mapping. Lambda polls SQS, processes batches, auto-deletes on success. |
| **SNS** | SNS → Lambda | Asynchronous invocation. SNS pushes message to Lambda. |
| **DynamoDB** | Lambda → DynamoDB | Lambda reads/writes items using AWS SDK. |
| **DynamoDB Streams** | DDB Streams → Lambda | Event Source Mapping. Lambda processes change events from DynamoDB. |
| **S3** | S3 → Lambda | Asynchronous invocation. S3 triggers Lambda on object create/delete. |
| **S3** | Lambda → S3 | Lambda reads/writes objects using AWS SDK. |
| **Secrets Manager** | Lambda → Secrets Manager | Lambda retrieves secrets at runtime using AWS SDK. |
| **CloudWatch** | Lambda → CloudWatch | Automatic. All `print`/`console.log` output goes to CloudWatch Logs. |
| **CloudWatch** | CloudWatch → Lambda | Scheduled events (cron) trigger Lambda. |

---

