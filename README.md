# FastAPI AWS Utility Setup

> This repository contains a FastAPI AWS utility and is published on the `main` branch.

## Project Overview

This repository contains a small FastAPI application that exposes AWS usage and system health information through HTTP endpoints.

Key files:
- `main.py` - starts the FastAPI app using Uvicorn
- `app/api.py` - defines the FastAPI application and includes routers
- `routes/metrics.py` - defines the `/health` endpoint
- `routes/aws_usage.py` - defines the `/aws_usage` endpoint
- `services/metric_service.py` - uses `psutil` to collect system metrics
- `services/aws_usage.py` - uses `boto3` to connect to AWS and list S3 buckets and EC2 instances
- `requirements.txt` - Python dependencies

## What this app does

- Starts a FastAPI service on `http://127.0.0.1:8000`
- Exposes `/` - hello endpoint for testing
- Exposes `/health` - returns system metrics (CPU, disk, RAM utilization)
- Exposes `/aws_usage` - returns AWS resource summary (S3 buckets, EC2 instances)
- Uses `boto3` to authenticate and interact with AWS services
- Uses `psutil` to monitor system health metrics

## Prerequisites

- Python 3.8+ installed
- AWS CLI or AWS credentials configured locally
- Network access to AWS

## Setup Steps

1. Install dependencies

```bash
git clone https://github.com/aryan-ramteke/python-fastapi-app.git
cd python-fastapi-app
pip install -r requirements.txt
```

2. Configure AWS credentials

The app uses `boto3`, which automatically reads AWS credentials from standard AWS locations.

### Option A: Use `aws configure`

```bash
aws configure
```

Enter:
- `AWS Access Key ID`
- `AWS Secret Access Key`
- `Default region name` (for example, `ap-south-1`)
- `Default output format` (optional, e.g. `json`)

This creates:
- `~/.aws/credentials`
- `~/.aws/config`

### Option B: Create credentials files manually

Create `~/.aws/credentials`:

```ini
[default]
aws_access_key_id = YOUR_ACCESS_KEY_ID
aws_secret_access_key = YOUR_SECRET_ACCESS_KEY
```

Create `~/.aws/config`:

```ini
[default]
region = ap-south-1
output = json
```

> Note: The app uses the default AWS profile unless you change the code to use a named profile.

## Run the app

```bash
python main.py
```

Then open:
- `http://127.0.0.1:8000` for a basic check
- `http://127.0.0.1:8000/docs` for Swagger UI interactive API docs
- `http://127.0.0.1:8000/redoc` for ReDoc API documentation

## Test the endpoints

Use a browser or `curl`:

```bash
# Test hello endpoint
curl http://127.0.0.1:8000/

# Test health endpoint (system metrics)
curl http://127.0.0.1:8000/health

# Test AWS usage endpoint
curl http://127.0.0.1:8000/aws_usage
```

Expected responses:
- `/` - Simple hello message
- `/health` - JSON containing CPU, disk, and RAM utilization with health status
- `/aws_usage` - JSON containing S3 buckets and EC2 instances from your AWS account

## How AWS credentials are used

The `services/aws_usage.py` file uses `boto3.client(service)`:

```python
client = boto3.client(service)
```

`boto3` automatically loads credentials from:
- environment variables (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`)
- `~/.aws/credentials`
- `~/.aws/config`
- IAM role if running on AWS infrastructure

## Troubleshooting

- If the endpoint returns authentication errors, confirm credentials are correct in `~/.aws/credentials`
- If the AWS region is wrong, update `~/.aws/config`
- Run `aws sts get-caller-identity` to verify the active account

## Notes

- The app currently uses the default AWS profile.
- If you want to support different profiles, the code can be updated to pass `profile_name` to `boto3.Session()`.
- Keep AWS credentials secure and do not commit them to source control.
