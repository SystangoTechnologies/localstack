# Local AWS Dev Environment
> Organization-level Local AWS Platform powered by **LocalStack**.  
> Docker · LocalStack · AWS CLI · awslocal
> Tested: Ubuntu 22.04 · Python 3.10 · pip 22.0.2

---

## Prerequisites & Installation

### 1. Docker — Required

**Install Docker Desktop:**
- macOS: [Download Docker Desktop for Mac](https://www.docker.com/products/docker-desktop)
- Windows: [Download Docker Desktop for Windows](https://www.docker.com/products/docker-desktop) (WSL 2 backend recommended)
- Linux: Install Docker Engine + Docker Compose plugin ↓


**Linux (Ubuntu/Debian):**

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg lsb-release
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo usermod -aG docker $USER    # log out & back in after this
```

**Verify:**

```bash
docker --version           # → Docker version 24.x+ or 27.x+
docker compose version     # → Docker Compose version v2.x+
docker run hello-world     # → "Hello from Docker!"
```


## Quick Start

```bash
# Clone and start — one command
docker compose up --build
```

## Stopping

```bash
docker compose down
```

To also remove stored data:

```bash
docker compose down -v
```

---

### 2. LocalStack CLI

```bash
pip install localstack-core
```

> ⚠️ `pip install localstack` only installs `localstack-client` (a helper lib), **not** the CLI.
> The actual CLI lives in the **`localstack-core`** package.

**PATH fix** (if `localstack: command not found`):

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

**Verify → Start → Health check:**

```bash
localstack --version                            # → LocalStack CLI 
localstack start -d                             # start in background
curl http://localhost:4566/_localstack/health    # all services → "available"
```

**Stop / Logs:**

```bash
localstack stop
localstack logs
```

**Stale container?**

```bash
docker rm -f localstack-main && localstack start -d
```

---

### 3. AWS CLI

```bash
pip install awscli
aws --version              # → aws-cli
```

> This installs **AWS CLI v1** via pip. There is no official pip package for v2.
> For **v2**, use the binary installer:
>
> ```bash
> # Linux x86_64
> curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
> unzip awscliv2.zip && sudo ./aws/install
>
> # macOS
> curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
> sudo installer -pkg AWSCLIV2.pkg -target /
>
> # macOS (Homebrew)
> brew install awscli
> ```

**Configure for LocalStack** (dummy creds — LocalStack accepts anything):

```bash
aws configure
```

```
AWS Access Key ID:     test
AWS Secret Access Key: test
Default region name:   us-east-1
Default output format: json
```

**Disable pager:**

```bash
echo 'export AWS_PAGER=""' >> ~/.bashrc && source ~/.bashrc
```

---

### 4. awslocal (CLI wrapper)

> [github.com/localstack/awscli-local](https://github.com/localstack/awscli-local) · PyPI: `awscli-local`
>
> Thin wrapper around `aws` — auto-sets `--endpoint-url=http://localhost:4566`.

```bash
# Wrapper + AWS CLI v1 together
pip install "awscli-local[ver1]"

# Or wrapper only (manage your own aws cli version)
pip install awscli-local
```

**Usage:**

```bash
# instead of:
aws --endpoint-url=http://localhost:4566 kinesis list-streams

# just:
awslocal kinesis list-streams
```

**Shell completion** (bash — add to `~/.bashrc`):

```bash
complete -C '/usr/local/bin/aws_completer' aws
complete -C '/usr/local/bin/aws_completer' awslocal
```

**Configuration env vars:**

| Variable | Purpose | Default |
|---|---|---|
| `AWS_ENDPOINT_URL` | Endpoint to connect to | `http://localhost:4566` |
| `LOCALSTACK_HOST` | Host:port *(deprecated)* | `localhost:4566` |
| `USE_SSL` | Use SSL *(deprecated)* | `False` |

**Known limitation:** `cloudformation package` doesn't work with AWS CLI v2 (can't set `--s3-endpoint-url`). Fix: use v1 (`pip install awscli`).

**DIY alias alternative:**

```bash
alias awslocal="AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test \
  AWS_DEFAULT_REGION=\${DEFAULT_REGION:-\$AWS_DEFAULT_REGION} \
  aws --endpoint-url=http://\${LOCALSTACK_HOST:-localhost}:4566"
```

> Note: alias doesn't support `cloudformation package` with custom S3 endpoint URLs.

---

## Docker Compose (alternative to LocalStack CLI)

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  localstack:
    image: localstack/localstack:latest
    container_name: localstack
    ports:
      - "4566:4566"
      - "4510-4559:4510-4559"
    environment:
      - DEBUG=0
    volumes:
      - "./localstack-data:/var/lib/localstack"
      - "/var/run/docker.sock:/var/run/docker.sock"
```

```bash
docker compose up          # start
docker compose down        # stop
docker compose down -v     # stop + wipe data
```

---

## Environment Variables

Add to `~/.bashrc` or `~/.zshrc`:

```bash
export AWS_ENDPOINT_URL=http://localhost:4566
export AWS_DEFAULT_REGION=us-east-1
export AWS_ACCESS_KEY_ID=test
export AWS_SECRET_ACCESS_KEY=test
export AWS_PAGER=""
export PATH="$HOME/.local/bin:$PATH"
```

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `localstack: command not found` | Add `$HOME/.local/bin` to PATH |
| `pip install localstack` — no CLI | Use `pip install localstack-core` |
| Container already exists | `docker rm -f localstack-main` |
| `permission denied` (Docker) | `sudo usermod -aG docker $USER` → log out/in |
| Port 4566 in use | `lsof -i :4566` → `kill -9 <PID>` |
| Docker daemon not running | `sudo systemctl start docker` or launch Docker Desktop |
| `Unable to locate credentials` | `aws configure` → `test` / `test` |
| TripleDES deprecation warnings | Harmless — ignore |
| `docker-compose: command not found` | Use `docker compose` (space, not hyphen) |
| CF package fails on CLI v2 | Downgrade: `pip install awscli` (v1) |
| awslocal tab completion missing | Add `complete -C` line to `~/.bashrc` |

---

## Resources

- [LocalStack Docs](https://docs.localstack.cloud/)
- [awslocal GitHub](https://github.com/localstack/awscli-local)
- [Docker Docs](https://docs.docker.com/)
- [LocalStack Community](https://discuss.localstack.cloud/)

---

