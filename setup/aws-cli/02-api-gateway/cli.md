# API Gateway — AWS CLI Commands for LocalStack

## Step-by-Step Execution Guide

> **Prerequisites:**
> - LocalStack is running
> - AWS CLI v2 is installed
> - All parameter values are defined in [`parameters.md`](./parameters.md)
>
> **Dependency Note:** This section uses `MOCK` integrations throughout, making it fully self-contained. No Lambda or other backend service is required. IAM roles are not needed for mock integrations.

---

## Step 1 — Create a REST API

Creates the top-level API container.

```bash
awslocal apigateway create-rest-api \
  --name local-api \
  --description "LocalStack REST API for local development"
```

**What this does:**
Registers a new REST API named `local-api` in the LocalStack API Gateway store. This returns an `id` that every subsequent command requires.

**Verification:**

```bash
awslocal apigateway get-rest-apis
```

**Expected Output:**

```json
{
    "items": [
        {
            "id": "abc123def4",
            "name": "local-api",
            "description": "LocalStack REST API for local development",
            "createdDate": "2026-02-10T00:00:00Z",
            "apiKeySource": "HEADER",
            "endpointConfiguration": {
                "types": ["EDGE"]
            }
        }
    ]
}
```

> **CRITICAL:** Save the `id` value. All following commands reference it as `{api-id}`. Replace `{api-id}` with the actual value in every command below.

---

## Step 2 — Get the Root Resource ID

Every REST API is created with a root resource (`/`). You need its ID to create child resources.

```bash
awslocal apigateway get-resources \
  --rest-api-id {api-id}
```

**What this does:**
Retrieves all resources for the API. At this point, only the root resource `/` exists.

**Expected Output:**

```json
{
    "items": [
        {
            "id": "a1b2c3d4e5",
            "path": "/"
        }
    ]
}
```

> **CRITICAL:** Save the root resource `id`. All following commands reference it as `{root-id}`.

---

## Step 3 — Create the `/users` Resource

Creates the users collection endpoint.

```bash
awslocal apigateway create-resource \
  --rest-api-id {api-id} \
  --parent-id {root-id} \
  --path-part users
```

**What this does:**
Creates a new resource at path `/users` as a child of the root resource. This resource will hold the `GET` and `POST` methods.

**Verification:**

```bash
awslocal apigateway get-resources \
  --rest-api-id {api-id}
```

**Expected Output:**

```json
{
    "items": [
        { "id": "a1b2c3d4e5", "path": "/" },
        { "id": "f6g7h8i9j0", "path": "/users", "parentId": "a1b2c3d4e5",
          "pathPart": "users" }
    ]
}
```

> Save the `/users` resource `id` as `{users-id}`.

---

## Step 4 — Create the `/users/{userId}` Resource

Creates the path-parameter resource for individual user operations.

```bash
awslocal apigateway create-resource \
  --rest-api-id {api-id} \
  --parent-id {users-id} \
  --path-part "{userId}"
```

**What this does:**
Creates a child resource under `/users` with a path parameter `{userId}`. The curly braces tell API Gateway this is a dynamic segment.

**Verification:**

```bash
awslocal apigateway get-resources \
  --rest-api-id {api-id}
```

**Expected Output (3 resources now):**

```json
{
    "items": [
        { "id": "a1b2c3d4e5", "path": "/" },
        { "id": "f6g7h8i9j0", "path": "/users" },
        { "id": "k1l2m3n4o5", "path": "/users/{userId}", "parentId": "f6g7h8i9j0",
          "pathPart": "{userId}" }
    ]
}
```

> Save the `/users/{userId}` resource `id` as `{userId-resource-id}`.

---

## Step 5 — Create the `/health` Resource

Creates a utility endpoint for health checks.

```bash
awslocal apigateway create-resource \
  --rest-api-id {api-id} \
  --parent-id {root-id} \
  --path-part health
```

**What this does:**
Creates the `/health` resource as a sibling of `/users` under the root.

**Verification:**

```bash
awslocal apigateway get-resources \
  --rest-api-id {api-id}
```

**Expected Output (4 resources now):**

```json
{
    "items": [
        { "id": "...", "path": "/" },
        { "id": "...", "path": "/health" },
        { "id": "...", "path": "/users" },
        { "id": "...", "path": "/users/{userId}" }
    ]
}
```

> Save the `/health` resource `id` as `{health-id}`.

---

## Step 6 — Create `GET` Method on `/users`

Defines the HTTP method that clients will call.

```bash
awslocal apigateway put-method \
  --rest-api-id {api-id} \
  --resource-id {users-id} \
  --http-method GET \
  --authorization-type NONE
```

**What this does:**
Registers `GET` as an allowed HTTP method on the `/users` resource. `NONE` means no authorization is required.

**Verification:**

```bash
awslocal apigateway get-method \
  --rest-api-id {api-id} \
  --resource-id {users-id} \
  --http-method GET
```

**Expected Output:**

```json
{
    "httpMethod": "GET",
    "authorizationType": "NONE",
    "apiKeyRequired": false
}
```

---

## Step 7 — Create Mock Integration on `GET /users`

Connects the method to a mock backend.

```bash
awslocal apigateway put-integration \
  --rest-api-id {api-id} \
  --resource-id {users-id} \
  --http-method GET \
  --type MOCK \
  --request-templates '{"application/json": "{\"statusCode\": 200}"}'
```

**What this does:**
Sets the integration type to `MOCK` for `GET /users`. The request template passes `{"statusCode": 200}` which is used by the integration response to select the correct mapping.

**Verification:**

```bash
awslocal apigateway get-integration \
  --rest-api-id {api-id} \
  --resource-id {users-id} \
  --http-method GET
```

**Expected Output:**

```json
{
    "type": "MOCK",
    "requestTemplates": {
        "application/json": "{\"statusCode\": 200}"
    },
    "passthroughBehavior": "WHEN_NO_MATCH",
    "cacheKeyParameters": [],
    "cacheNamespace": "..."
}
```

---

## Step 8 — Create Method Response for `GET /users`

Defines the response shape the client will receive.

```bash
awslocal apigateway put-method-response \
  --rest-api-id {api-id} \
  --resource-id {users-id} \
  --http-method GET \
  --status-code 200 \
  --response-models '{"application/json": "Empty"}'
```

**What this does:**
Registers HTTP 200 as a valid response status code for `GET /users`. The `Empty` model means no strict schema is enforced.

**Verification:**

```bash
awslocal apigateway get-method-response \
  --rest-api-id {api-id} \
  --resource-id {users-id} \
  --http-method GET \
  --status-code 200
```

**Expected Output:**

```json
{
    "statusCode": "200",
    "responseModels": {
        "application/json": "Empty"
    }
}
```

---

## Step 9 — Create Integration Response for `GET /users`

Maps the mock backend response to the client response with a custom body.

```bash
awslocal apigateway put-integration-response \
  --rest-api-id {api-id} \
  --resource-id {users-id} \
  --http-method GET \
  --status-code 200 \
  --response-templates '{"application/json": "{\"users\": [{\"id\": \"u-001\", \"name\": \"Alice\"}, {\"id\": \"u-002\", \"name\": \"Bob\"}]}"}'
```

**What this does:**
Defines the actual response body that the mock integration returns. When a client calls `GET /users`, they receive the hardcoded user list JSON.

**Verification:**

```bash
awslocal apigateway get-integration-response \
  --rest-api-id {api-id} \
  --resource-id {users-id} \
  --http-method GET \
  --status-code 200
```

**Expected Output:**

```json
{
    "statusCode": "200",
    "responseTemplates": {
        "application/json": "{\"users\": [{\"id\": \"u-001\", \"name\": \"Alice\"}, {\"id\": \"u-002\", \"name\": \"Bob\"}]}"
    }
}
```

---

## Step 10 — Create `POST` Method and Mock Integration on `/users`

Repeats the method → integration → method-response → integration-response chain for `POST`.

### 10a — Put Method

```bash
awslocal apigateway put-method \
  --rest-api-id {api-id} \
  --resource-id {users-id} \
  --http-method POST \
  --authorization-type NONE
```

### 10b — Put Integration

```bash
awslocal apigateway put-integration \
  --rest-api-id {api-id} \
  --resource-id {users-id} \
  --http-method POST \
  --type MOCK \
  --request-templates '{"application/json": "{\"statusCode\": 200}"}'
```

### 10c — Put Method Response (201 Created)

```bash
awslocal apigateway put-method-response \
  --rest-api-id {api-id} \
  --resource-id {users-id} \
  --http-method POST \
  --status-code 201 \
  --response-models '{"application/json": "Empty"}'
```

### 10d — Put Integration Response

```bash
awslocal apigateway put-integration-response \
  --rest-api-id {api-id} \
  --resource-id {users-id} \
  --http-method POST \
  --status-code 201 \
  --selection-pattern "" \
  --response-templates '{"application/json": "{\"id\": \"u-003\", \"name\": \"NewUser\", \"status\": \"created\"}"}'
```

**What this does:**
Sets up the full method execution chain for `POST /users`. The mock returns a 201 with a fake created-user response.

**Verification:**

```bash
awslocal apigateway get-method \
  --rest-api-id {api-id} \
  --resource-id {users-id} \
  --http-method POST
```

---

## Step 11 — Create `GET` Method and Mock Integration on `/users/{userId}`

### 11a — Put Method

```bash
awslocal apigateway put-method \
  --rest-api-id {api-id} \
  --resource-id {userId-resource-id} \
  --http-method GET \
  --authorization-type NONE \
  --request-parameters '{"method.request.path.userId": true}'
```

**What this does:**
Creates the `GET` method on the path-parameter resource. The `--request-parameters` flag declares `userId` as a required path parameter.

### 11b — Put Integration

```bash
awslocal apigateway put-integration \
  --rest-api-id {api-id} \
  --resource-id {userId-resource-id} \
  --http-method GET \
  --type MOCK \
  --request-templates '{"application/json": "{\"statusCode\": 200}"}'
```

### 11c — Put Method Response

```bash
awslocal apigateway put-method-response \
  --rest-api-id {api-id} \
  --resource-id {userId-resource-id} \
  --http-method GET \
  --status-code 200 \
  --response-models '{"application/json": "Empty"}'
```

### 11d — Put Integration Response

```bash
awslocal apigateway put-integration-response \
  --rest-api-id {api-id} \
  --resource-id {userId-resource-id} \
  --http-method GET \
  --status-code 200 \
  --response-templates '{"application/json": "{\"id\": \"u-001\", \"name\": \"Alice\", \"email\": \"alice@example.com\"}"}'
```

**Verification:**

```bash
awslocal apigateway get-method \
  --rest-api-id {api-id} \
  --resource-id {userId-resource-id} \
  --http-method GET
```

---

## Step 12 — Create `GET` Method and Mock Integration on `/health`

### 12a — Put Method

```bash
awslocal apigateway put-method \
  --rest-api-id {api-id} \
  --resource-id {health-id} \
  --http-method GET \
  --authorization-type NONE
```

### 12b — Put Integration

```bash
awslocal apigateway put-integration \
  --rest-api-id {api-id} \
  --resource-id {health-id} \
  --http-method GET \
  --type MOCK \
  --request-templates '{"application/json": "{\"statusCode\": 200}"}'
```

### 12c — Put Method Response

```bash
awslocal apigateway put-method-response \
  --rest-api-id {api-id} \
  --resource-id {health-id} \
  --http-method GET \
  --status-code 200 \
  --response-models '{"application/json": "Empty"}'
```

### 12d — Put Integration Response

```bash
awslocal apigateway put-integration-response \
  --rest-api-id {api-id} \
  --resource-id {health-id} \
  --http-method GET \
  --status-code 200 \
  --response-templates '{"application/json": "{\"status\": \"healthy\", \"service\": \"local-api\", \"timestamp\": \"2026-02-10T00:00:00Z\"}"}'
```

**Verification:**

```bash
awslocal apigateway get-method \
  --rest-api-id {api-id} \
  --resource-id {health-id} \
  --http-method GET
```

---

## Step 13 — Deploy the API to `dev` Stage

Takes a snapshot of the current API configuration and makes it invokable.

```bash
awslocal apigateway create-deployment \
  --rest-api-id {api-id} \
  --stage-name dev \
  --description "Initial deployment"
```

**What this does:**
Creates a deployment and associates it with the `dev` stage. The API is now live and callable via the LocalStack invoke URL.

**Verification:**

```bash
awslocal apigateway get-stages \
  --rest-api-id {api-id}
```

**Expected Output:**

```json
{
    "item": [
        {
            "deploymentId": "abc123",
            "stageName": "dev",
            "description": "Initial deployment",
            "createdDate": "2026-02-10T00:00:00Z"
        }
    ]
}
```

---

## Step 14 — Deploy the API to `prod` Stage

```bash
awslocal apigateway create-deployment \
  --rest-api-id {api-id} \
  --stage-name prod \
  --description "Production deployment"
```

**What this does:**
Creates a second stage pointing to the same API configuration. Both `dev` and `prod` are now independently invokable.

**Verification:**

```bash
awslocal apigateway get-stages \
  --rest-api-id {api-id}
```

**Expected Output (2 stages):**

```json
{
    "item": [
        { "stageName": "dev",  "deploymentId": "abc123" },
        { "stageName": "prod", "deploymentId": "def456" }
    ]
}
```

---

## Step 15 — Test the Live API Endpoints

Now invoke the deployed API using `curl`.

### 15a — GET /health (dev stage)

```bash
curl -s http://localhost:4566/restapis/{api-id}/dev/_user_request_/health
```

**Expected Output:**

```json
{"status": "healthy", "service": "local-api", "timestamp": "2026-02-10T00:00:00Z"}
```

### 15b — GET /users (dev stage)

```bash
curl -s http://localhost:4566/restapis/{api-id}/dev/_user_request_/users
```

**Expected Output:**

```json
{"users": [{"id": "u-001", "name": "Alice"}, {"id": "u-002", "name": "Bob"}]}
```

### 15c — POST /users (dev stage)

```bash
curl -s -X POST http://localhost:4566/restapis/{api-id}/dev/_user_request_/users \
  -H "Content-Type: application/json" \
  -d '{"name": "Charlie"}'
```

**Expected Output:**

```json
{"id": "u-003", "name": "NewUser", "status": "created"}
```

### 15d — GET /users/{userId} (dev stage)

```bash
curl -s http://localhost:4566/restapis/{api-id}/dev/_user_request_/users/u-001
```

**Expected Output:**

```json
{"id": "u-001", "name": "Alice", "email": "alice@example.com"}
```

### 15e — GET /health (prod stage)

```bash
curl -s http://localhost:4566/restapis/{api-id}/prod/_user_request_/health
```

**Expected Output:**

```json
{"status": "healthy", "service": "local-api", "timestamp": "2026-02-10T00:00:00Z"}
```

---

## Step 16 — Full Resource Audit

### 16a — List All REST APIs

```bash
awslocal apigateway get-rest-apis
```

### 16b — List All Resources and Methods

```bash
awslocal apigateway get-resources \
  --rest-api-id {api-id}
```

### 16c — List All Deployments

```bash
awslocal apigateway get-deployments \
  --rest-api-id {api-id}
```

### 16d — List All Stages

```bash
awslocal apigateway get-stages \
  --rest-api-id {api-id}
```

**What this does:**
Provides a complete inventory of all API Gateway resources created in this session.

---

## Execution Summary

| Step | Action | Resource Created |
|---|---|---|
| 1 | Create REST API | `local-api` |
| 2 | Get Root Resource ID | Reference `{root-id}` |
| 3 | Create Resource | `/users` |
| 4 | Create Resource | `/users/{userId}` |
| 5 | Create Resource | `/health` |
| 6–9 | Method + Mock Integration | `GET /users` (full chain) |
| 10 | Method + Mock Integration | `POST /users` (full chain) |
| 11 | Method + Mock Integration | `GET /users/{userId}` (full chain) |
| 12 | Method + Mock Integration | `GET /health` (full chain) |
| 13 | Create Deployment | `dev` stage |
| 14 | Create Deployment | `prod` stage |
| 15 | Test Endpoints | `curl` against all endpoints |
| 16 | Full Audit | List all API Gateway resources |

---