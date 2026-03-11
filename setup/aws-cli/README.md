# Local AWS Development Environment

> Docker · Docker Compose · LocalStack · AWS CLI v1 · AWS CLI v2

---

## Table of Contents

1. [Docker Installation](#1-docker-installation)
2. [Docker Compose Installation](#2-docker-compose-installation)
3. [LocalStack Installation](#3-localstack-installation)
4. [AWS CLI Version 1 Installation](#4-aws-cli-version-1-installation)
5. [AWS CLI Version 2 Installation](#5-aws-cli-version-2-installation)
6. [How to Switch Between AWS CLI v1 and v2](#6-how-to-switch-between-aws-cli-v1-and-v2)
7. [Troubleshooting](#7-troubleshooting)
8. [Final Verification Checklist](#8-final-verification-checklist)

---

## 1. Docker Installation

> **Official Docs:** https://docs.docker.com/engine/install/ubuntu/
>
> **All Platforms:** https://docs.docker.com/get-started/get-docker/

### Linux (Ubuntu/Debian)

```bash
# Remove old versions
sudo apt-get remove -y docker docker-engine docker.io containerd runc 2>/dev/null

# Install prerequisites
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg lsb-release

# Add Docker repository
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker Engine
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Enable and start
sudo systemctl start docker
sudo systemctl enable docker

# Add user to docker group
sudo usermod -aG docker $USER
```

**You must log out and log back in after `usermod`.** A simple `source ~/.bashrc` is NOT enough.

### macOS / Windows

Download Docker Desktop from https://www.docker.com/products/docker-desktop and install.

### Verify

```bash
docker --version           # → Docker version 27.x.x+
docker run hello-world     # → "Hello from Docker!"
```

### Common Errors

**"permission denied while trying to connect to the docker API"**

```bash
sudo usermod -aG docker $USER
# Then LOG OUT and LOG BACK IN (full logout, not source bashrc)

# Verify after login:
groups                     # must include "docker"
```

**"Cannot connect to the Docker daemon"**

```bash
sudo systemctl start docker
sudo systemctl enable docker
```

> **Full post-install steps:** https://docs.docker.com/engine/install/linux-postinstall/

---

## 2. Docker Compose Installation

> **Official Docs:** https://docs.docker.com/compose/install/

Docker Compose v2 is included as a plugin with `docker-compose-plugin` (already installed in step 1).

### Verify

```bash
docker compose version     # → Docker Compose version v2.x.x
```

### If Not Installed

```bash
sudo apt-get install -y docker-compose-plugin
```

**"docker-compose: command not found"** — The old hyphenated `docker-compose` is deprecated. Use `docker compose` (space).

---

## 3. LocalStack Installation

> **Official Install Guide:** https://docs.localstack.cloud/getting-started/installation/
>
> **LocalStack CLI GitHub:** https://github.com/localstack/localstack-cli
>
> **Docker Hub Image:** https://hub.docker.com/r/localstack/localstack
>
> **Configuration Reference:** https://docs.localstack.cloud/references/configuration/

LocalStack runs as a Docker container. There are two ways to start it.

### Method A: LocalStack CLI (pip)

**Install:**

```bash
pip install localstack-core
```

DO NOT run `pip install localstack`. That package tries to install `localstack-ext` which has broken metadata across all versions. It will loop through 20+ versions downloading and failing on every one, eventually erroring out. The correct package is **`localstack-core`**.

> This is documented in the official install guide under "Other/Python":
> https://docs.localstack.cloud/getting-started/installation/

**PATH fix** (required if `localstack: command not found`):

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

**Verify:**

```bash
localstack --version       # → LocalStack CLI 4.13.1
```

Warnings about TripleDES or urllib3/chardet version mismatches are harmless. Ignore them.

**Start / Stop / Logs:**

```bash
localstack start -d        # start in background
localstack stop             # stop
localstack logs             # view logs
```

### Method B: Docker Compose

> **Official Docker Compose guide:** https://docs.localstack.cloud/getting-started/installation/#docker-compose

Create `docker-compose.yml`:

```yaml
version: "3.8"

services:
  # ── 1. LocalStack ──────────────────────────────────────────
  localstack:
    image: localstack/localstack:latest
    container_name: systango-localstack
    ports:
      - "4566:4566"
    environment:
      - SERVICES=cloudwatch,logs,sqs,dynamodb,secretsmanager,apigateway,s3,lambda,sns,iam
      - EAGER_SERVICE_LOADING=1
      - AWS_DEFAULT_REGION=us-east-1
      - DEBUG=0
    volumes:
      - localstack_data:/var/lib/localstack
      - /var/run/docker.sock:/var/run/docker.sock
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:4566/_localstack/health"]
      interval: 10s
      timeout: 5s
      retries: 20
```

```bash
docker compose up -d       # start
docker compose down        # stop
docker compose down -v     # stop + wipe data
```

### Verify LocalStack Is Running

```bash
docker ps                  # look for localstack-main with status "healthy"
curl http://localhost:4566/_localstack/health
```

Expected: JSON output with services showing `"available"`.

### Common Issues

**"Error: LocalStack container named 'localstack-main' already exists"**

```bash
docker rm -f localstack-main
localstack start -d
```

**"Bind for 0.0.0.0:4566 failed: port is already allocated"**

```bash
docker rm -f localstack-main
lsof -i :4566
kill -9 <PID>
localstack start -d
```

**"Docker could not be found on the system"**

Docker is not running or your user lacks permission. See [Docker Installation](#1-docker-installation) common errors.

---

## 4. AWS CLI Version 1 Installation

### Install pip (if missing)

```bash
sudo apt-get install -y python3-pip
```

### Install AWS CLI v1

```bash
pip install awscli
```

If you get a `--break-system-packages` error, your pip is version 23+. On Ubuntu 22.04 with pip 22.0.2 this flag is not needed. If you have upgraded pip and see this error:

```bash
pip install awscli --break-system-packages
```

### Verify

```bash
aws --version
```

Expected:

```
aws-cli/1.44.35 Python/3.10.12 Linux/6.8.0-94-generic botocore/1.42.45
```

The `1.x.x` confirms you are on v1.

### Configure for LocalStack

```bash
aws configure
```

Enter:

```
AWS Access Key ID:     test
AWS Secret Access Key: test
Default region name:   us-east-1
Default output format: json
```

These are dummy credentials. LocalStack does not validate them.

### Disable Pager

AWS CLI v1 can open output in `less`, which looks like a hang. Disable it:

```bash
echo 'export AWS_PAGER=""' >> ~/.bashrc
source ~/.bashrc
```

### Test Against LocalStack

```bash
aws s3 ls --endpoint-url=http://localhost:4566
```

Empty output with no errors means it is working.

### Common Issues

**"aws: command not found"**

pip installed the binary to `~/.local/bin` which is not in your PATH:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

**"Unable to locate credentials"**

You have not run `aws configure`. Run it and enter `test` / `test` as shown above.

---

## 5. AWS CLI Version 2 Installation

There is no pip package for AWS CLI v2. It must be installed using the official binary installer.

### Install unzip (if missing)

```bash
sudo apt-get install -y unzip
```

### Download and Install (Linux x86_64)

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
rm -rf awscliv2.zip aws/
```

### Download and Install (Linux ARM64)

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-aarch64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
rm -rf awscliv2.zip aws/
```

### macOS (Intel + Apple Silicon)

```bash
curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
sudo installer -pkg AWSCLIV2.pkg -target /
rm AWSCLIV2.pkg
```

Or via Homebrew:

```bash
brew install awscli
```

### Windows

Download the MSI installer from https://aws.amazon.com/cli/ and run it.

### Verify

```bash
aws --version
```

Expected:

```
aws-cli/2.x.x Python/3.x.x Linux/x86_64 ...
```

The `2.x.x` confirms you are on v2.

### Configure for LocalStack

Same as v1:

```bash
aws configure
```

```
AWS Access Key ID:     test
AWS Secret Access Key: test
Default region name:   us-east-1
Default output format: json
```

### Disable Pager

```bash
echo 'export AWS_PAGER=""' >> ~/.bashrc
source ~/.bashrc
```

### Important: --cli-binary-format

AWS CLI v2 changed how it handles binary input. Some commands (like Lambda `invoke`, SNS `publish` with binary payloads) may fail with `InvalidParameter` errors.

When this happens, add `--cli-binary-format raw-in-base64-out` to the command:

```bash
aws lambda invoke \
  --function-name my-function \
  --payload '{"key": "value"}' \
  --cli-binary-format raw-in-base64-out \
  --endpoint-url=http://localhost:4566 \
  output.json
```

Or set it globally:

```bash
aws configure set cli_binary_format raw-in-base64-out
```

This flag does not exist in v1 and will cause an error if used with v1.

### v1 vs v2 Comparison for LocalStack

| | AWS CLI v1 | AWS CLI v2 |
|---|---|---|
| Install method | `pip install awscli` | Binary installer (no pip) |
| Binary format | Passes raw input by default | Base64-encodes by default |
| `--cli-binary-format` | Not supported (causes error) | Required for some commands |
| `cloudformation package` | Works with awslocal | Known limitation with awslocal |
| SSO support | Basic | Full (with `aws sso login`) |
| Auto-prompt | No | Yes (`--cli-auto-prompt`) |
| Recommended for | Simple LocalStack dev | Production parity, SSO workflows |

---

## 6. How to Switch Between AWS CLI v1 and v2

### Check Current Version

```bash
aws --version
```

- Starts with `aws-cli/1.` = v1 (pip install)
- Starts with `aws-cli/2.` = v2 (binary install)

### Remove v1 (pip)

```bash
pip uninstall awscli -y
```

### Remove v2 (binary)

```bash
sudo rm -rf /usr/local/aws-cli
sudo rm -f /usr/local/bin/aws
sudo rm -f /usr/local/bin/aws_completer
```

### Install v1 After Removing v2

```bash
pip install awscli
```

### Install v2 After Removing v1

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
rm -rf awscliv2.zip aws/
```

### Do Not Run Both

Having v1 (pip) and v2 (binary) installed simultaneously causes unpredictable behavior. Always remove one before installing the other.

### Recommendation

Use **v1** if you need `cloudformation package` with awslocal, or want the simplest pip-based setup.

Use **v2** if you need SSO support, auto-prompt, or want parity with production AWS.

---

## 7. Troubleshooting

### "Unknown options: --cli-binary-format"

You are using AWS CLI v1. The `--cli-binary-format` flag only exists in v2. Remove it from your command. v1 passes raw input by default so the flag is unnecessary.

### InvalidParameter Errors in SNS publish

If using CLI v2 and passing JSON payloads to `sns publish`:

```bash
aws sns publish \
  --topic-arn arn:aws:sns:us-east-1:000000000000:my-topic \
  --message '{"key":"value"}' \
  --cli-binary-format raw-in-base64-out \
  --endpoint-url=http://localhost:4566
```

Without `--cli-binary-format raw-in-base64-out`, v2 may base64-encode the message and cause `InvalidParameter`.

### Token Invalid During confirm-subscription

SNS subscription confirmation tokens in LocalStack are simulated. Use the token exactly as returned by LocalStack. If the token appears as a UUID, pass it directly:

```bash
aws sns confirm-subscription \
  --topic-arn arn:aws:sns:us-east-1:000000000000:my-topic \
  --token <token-from-localstack> \
  --endpoint-url=http://localhost:4566
```

If the token is expired or invalid, delete and recreate the subscription.

### Endpoint URL Mistakes

Every AWS CLI command against LocalStack needs `--endpoint-url=http://localhost:4566`.

Common mistakes:

```bash
# WRONG — missing http://
aws s3 ls --endpoint-url=localhost:4566

# WRONG — wrong port
aws s3 ls --endpoint-url=http://localhost:4567

# WRONG — https instead of http
aws s3 ls --endpoint-url=https://localhost:4566

# CORRECT
aws s3 ls --endpoint-url=http://localhost:4566
```

To avoid typing `--endpoint-url` every time, install awslocal:

```bash
pip install awscli-local     # if using CLI v2
pip install "awscli-local[ver1]"  # if using CLI v1

awslocal s3 ls               # no --endpoint-url needed
```

> **awslocal GitHub:** https://github.com/localstack/awscli-local

### Port 4566 Already in Use

```bash
docker rm -f localstack-main 2>/dev/null
lsof -i :4566
kill -9 <PID>
localstack start -d
```

### AWS CLI Not Found After Install

pip installs to `~/.local/bin`. The binary installer installs to `/usr/local/bin`. Check both:

```bash
which aws
ls ~/.local/bin/aws 2>/dev/null
ls /usr/local/bin/aws 2>/dev/null
```

If it exists but is not found, add to PATH:

```bash
echo 'export PATH="$HOME/.local/bin:/usr/local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### Docker Permission Denied

```bash
sudo usermod -aG docker $USER
```

Then **log out and log back in**. Not `source ~/.bashrc`. Not `newgrp docker`. A full logout/login or reboot.

### CLI Working but LocalStack Not Responding

```bash
# Is LocalStack running?
docker ps | grep localstack

# If not listed:
localstack start -d

# If listed but unhealthy:
docker logs localstack-main

# Clean restart:
docker rm -f localstack-main
localstack start -d

# Wait 10-15 seconds, then:
curl http://localhost:4566/_localstack/health
```

### "pip install localstack" Loops and Fails

Known issue. The `localstack` meta-package depends on `localstack-ext` which has broken metadata. Use `localstack-core` instead:

```bash
pip install localstack-core
```
---

## 8. Final Verification Checklist

Run each command in order. All must succeed.

### Docker Running

```bash
docker ps
```

Must return a table (even if empty). No errors.

### LocalStack Running

```bash
curl http://localhost:4566/_localstack/health
```

Must return JSON with services showing `"available"`.

### AWS CLI Working

```bash
aws --version
```

Must return `aws-cli/1.x.x` or `aws-cli/2.x.x`.

### Create S3 Bucket

```bash
aws s3 mb s3://test-bucket --endpoint-url=http://localhost:4566
aws s3 ls --endpoint-url=http://localhost:4566
```

### Create SQS Queue

```bash
aws sqs create-queue --queue-name test-queue --endpoint-url=http://localhost:4566
aws sqs list-queues --endpoint-url=http://localhost:4566
```

### Create SNS Topic

```bash
aws sns create-topic --name test-topic --endpoint-url=http://localhost:4566
aws sns list-topics --endpoint-url=http://localhost:4566
```

### Cleanup

```bash
aws s3 rb s3://test-bucket --endpoint-url=http://localhost:4566
aws sqs delete-queue --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/test-queue --endpoint-url=http://localhost:4566
aws sns delete-topic --topic-arn arn:aws:sns:us-east-1:000000000000:test-topic --endpoint-url=http://localhost:4566
```
---

## Official Documentation Links

| Component | Documentation |
|---|---|
| **Docker Engine** | https://docs.docker.com/engine/install/ubuntu/ |
| **Docker Desktop** | https://docs.docker.com/get-started/get-docker/ |
| **Docker Post-Install (Linux)** | https://docs.docker.com/engine/install/linux-postinstall/ |
| **Docker Compose** | https://docs.docker.com/compose/install/ |
| **LocalStack Install Guide** | https://docs.localstack.cloud/getting-started/installation/ |
| **LocalStack CLI GitHub** | https://github.com/localstack/localstack-cli |
| **LocalStack Docker Image** | https://hub.docker.com/r/localstack/localstack |
| **LocalStack Configuration** | https://docs.localstack.cloud/references/configuration/ |
| **awslocal CLI GitHub** | https://github.com/localstack/awscli-local |
| **AWS CLI v1 (PyPI)** | https://pypi.org/project/awscli/ |
| **AWS CLI v2 Install Guide** | https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html |
| **AWS CLI v2 Reference** | https://docs.aws.amazon.com/cli/ |

---

**License:** Apache 2.0 (LocalStack, awscli-local, AWS CLI)
