# API Gateway — Service Flow & Architecture

---

## 1. Purpose of API Gateway

Amazon API Gateway is a fully managed service that acts as the **front door** for applications to access backend services via HTTP/REST/WebSocket APIs.

Its core responsibilities:

- **Request routing** — Maps incoming HTTP methods and URL paths to backend integrations.
- **Protocol translation** — Converts client HTTP requests into backend-compatible invocations (Lambda proxy, HTTP proxy, AWS service proxy, mock).
- **Traffic management** — Handles throttling, rate limiting, and request/response transformations.
- **Stage management** — Supports multiple deployment stages (dev, staging, prod) from a single API definition.
- **API lifecycle** — Versioning, deployment history, and rollback capabilities.

### API Gateway Resource Hierarchy

Understanding this hierarchy is critical — every CLI command targets one of these levels:

```
REST API (top-level container)
 │
 ├── Resource (URL path segment: /, /users, /users/{id})
 │    │
 │    └── Method (HTTP verb on a resource: GET, POST, PUT, DELETE)
 │         │
 │         ├── Method Request  ── request parameters, validators, auth
 │         │
 │         ├── Integration     ── backend connection (Lambda, HTTP, Mock)
 │         │
 │         ├── Integration Response ── backend response mapping
 │         │
 │         └── Method Response ── client response shape (status codes, headers)
 │
 ├── Deployment (snapshot of API configuration)
 │    │
 │    └── Stage (named reference to a deployment: dev, prod)
 │
 └── Authorizer (optional — JWT, Lambda, IAM)
```

Each level must be created in order. You cannot create a Method without a Resource, and you cannot deploy without at least one Method.

---

## 2. API Gateway in LocalStack

LocalStack emulates the API Gateway REST API surface on the standard endpoint (`http://localhost:4566`).

| Aspect | LocalStack Behavior |
|---|---|
| **Supported API Types** | REST API (`create-rest-api`). HTTP APIs and WebSocket APIs have limited support. |
| **Invoke URL Format** | `http://localhost:4566/restapis/{api-id}/{stage}/_user_request_/{path}` |
| **Alternate Invoke URL** | `http://{api-id}.execute-api.localhost.localstack.cloud:4566/{stage}/{path}` |
| **Deployments** | Fully supported — stages resolve to deployment snapshots. |
| **Integration Types** | `AWS_PROXY` (Lambda proxy), `HTTP`, `HTTP_PROXY`, `MOCK` are supported. |
| **Request Validators** | Stored but validation behavior may be limited. |
| **Authorizers** | Lambda authorizers are supported. Cognito authorizers have limited support. |
| **Throttling / Quotas** | Not enforced — all requests are accepted regardless of rate. |
| **Custom Domains** | Stored but DNS resolution must be handled externally. |
| **API Keys / Usage Plans** | API key resources are created but enforcement depends on LocalStack version. |

> **Key Difference from AWS:** On real AWS, API Gateway generates an invoke URL like `https://{api-id}.execute-api.{region}.amazonaws.com/{stage}`. On LocalStack, you must use the LocalStack-specific URL format shown above.

---

## 3. Request / Response Flow

<!-- Placeholder: Insert architecture diagram here -->

### 3.1 — Client-to-Backend Flow (Lambda Proxy Integration)

This is the most common pattern. API Gateway receives an HTTP request and forwards it to a Lambda function.

```
Client (curl / browser / Postman)
    │
    │  HTTP Request: POST /users  {"name": "John"}
    ▼
┌─────────────────────────────────────────────┐
│            API Gateway (REST API)            │
│                                              │
│  1. Match Resource:    /users                │
│  2. Match Method:      POST                  │
│  3. Run Authorizer:    (if configured)       │
│  4. Validate Request:  (if validator set)    │
│  5. Transform Request: (mapping template)    │
│                                              │
│  Integration Type: AWS_PROXY                 │
│  ─────────────────────────────────────────── │
│  Builds Lambda invocation payload:           │
│  {                                           │
│    "httpMethod": "POST",                     │
│    "path": "/users",                         │
│    "body": "{\"name\": \"John\"}",           │
│    "headers": { ... },                       │
│    "queryStringParameters": null,            │
│    "pathParameters": null                    │
│  }                                           │
└──────────────────┬──────────────────────────┘
                   │
                   │  Synchronous Invocation
                   ▼
          Lambda Function (backend)
                   │
                   │  Returns:
                   │  {
                   │    "statusCode": 201,
                   │    "body": "{\"id\": \"u-123\"}"
                   │  }
                   ▼
┌─────────────────────────────────────────────┐
│            API Gateway (Response)            │
│                                              │
│  6. Map Integration Response                 │
│  7. Set Method Response headers              │
│  8. Return HTTP response to client           │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
Client receives: HTTP 201  {"id": "u-123"}
```

### 3.2 — Mock Integration Flow (No Backend)

Mock integrations are valuable for API prototyping and testing. API Gateway returns a hardcoded response without invoking any backend.

```
Client
    │
    │  GET /health
    ▼
API Gateway
    │
    ├── Match Resource: /health
    ├── Match Method: GET
    ├── Integration Type: MOCK
    ├── Integration Request:  {"statusCode": 200}
    ├── Integration Response: maps to Method Response
    │
    ▼
Client receives: HTTP 200  {"status": "healthy"}
```

No Lambda, no backend service — the response is entirely defined within API Gateway configuration.

### 3.3 — Stage and Deployment Flow

```
Developer creates/modifies resources and methods
    │
    ▼
aws apigateway create-deployment --rest-api-id <id> --stage-name dev
    │
    ├── Takes a snapshot of current API configuration
    ├── Creates a deployment ID
    ├── Associates it with stage "dev"
    │
    ▼
API is now invokable at:
  http://localhost:4566/restapis/{api-id}/dev/_user_request_/users
    │
    ▼
Later: create another deployment with --stage-name prod
    │
    ▼
Same API, two stages, potentially different configurations
```

---

## 4. API Gateway Integration Types — Deep Dive

Since integration type selection is the most important design decision in API Gateway, here is a detailed comparison:

| Integration Type | Backend | Request Transform | Response Transform | Use Case |
|---|---|---|---|---|
| `AWS_PROXY` | Lambda | Automatic (full event) | Lambda controls response | **Most common.** Lambda receives full HTTP context. |
| `AWS` | Any AWS service | Manual mapping templates | Manual mapping templates | Direct service integration (e.g., put item to DynamoDB without Lambda). |
| `HTTP_PROXY` | External HTTP URL | Pass-through | Pass-through | Proxy to external APIs or microservices. |
| `HTTP` | External HTTP URL | Manual mapping templates | Manual mapping templates | Transform before/after external call. |
| `MOCK` | None | Request template sets status | Response template sets body | Health checks, stubs, prototyping. |

### AWS_PROXY vs AWS — When to Use Which

**AWS_PROXY (Lambda Proxy):** The request is forwarded as-is to Lambda in a structured event object. Lambda is fully responsible for parsing the request and constructing the HTTP response (including `statusCode`, `headers`, `body`). This is the simplest and most flexible approach.

**AWS (Direct Service):** API Gateway calls an AWS service directly using mapping templates to transform the request into the service's API format. For example, you can write a VTL mapping template that converts an HTTP POST body into a `dynamodb:PutItem` request — no Lambda needed. This is more complex but eliminates Lambda cold starts for simple operations.

---

## 5. API Gateway Concepts Unique to This Service

### Resources and Path Parameters

Resources are URL path segments organized in a tree structure:

```
/                           (root resource — auto-created)
├── /users                  (static path)
│   ├── GET                 (list users)
│   ├── POST                (create user)
│   └── /{userId}           (path parameter)
│       ├── GET             (get single user)
│       ├── PUT             (update user)
│       └── DELETE          (delete user)
└── /health                 (utility endpoint)
    └── GET                 (health check)
```

Path parameters use `{paramName}` syntax. In `AWS_PROXY` integration, they arrive in `event.pathParameters.paramName` inside Lambda.

### Method Execution Chain

Every API call passes through four components in this exact order:

```
Method Request → Integration → Integration Response → Method Response
```

- **Method Request:** Defines what the client must send (required parameters, request body model, authorization).
- **Integration:** Defines where the request goes and how it's transformed.
- **Integration Response:** Defines how the backend response is mapped back.
- **Method Response:** Defines what the client receives (status codes, response headers, response model).

In `AWS_PROXY` mode, Integration Response and Method Response are largely passthrough — Lambda controls the response shape directly.

---

## 6. Integration with Other AWS Services

API Gateway's primary role is to **front** other services. The table below focuses on how API Gateway connects outward.

| Target Service | Integration Type | How It Connects |
|---|---|---|
| **Lambda** | `AWS_PROXY` or `AWS` | Most common. API Gateway invokes Lambda synchronously and returns the response to the client. |
| **DynamoDB** | `AWS` (direct) | API Gateway can call DynamoDB directly via VTL mapping templates — no Lambda required. |
| **S3** | `AWS` (direct) | Serve S3 objects through API Gateway as a download proxy. |
| **SQS** | `AWS` (direct) | Push messages to SQS directly from API Gateway — useful for async ingestion. |
| **SNS** | `AWS` (direct) | Publish to SNS topics directly from API Gateway. |

> **Cross-reference:** The IAM role `apigateway-invocation-role` (created in the IAM section) grants API Gateway permission to invoke these backend services. In LocalStack, this role is referenced but not enforced.

---
