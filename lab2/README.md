# Lab 2: DynamoDB Local Setup

This lab uses Docker Compose to run a local DynamoDB instance and a Jupyter notebook server. The DynamoDB service is configured so the Python notebook can use `boto3.client("dynamodb")` without adding an explicit endpoint URL in the notebook code.

## Setup Instructions

1. **Start the services:**
   Open your terminal in this folder (`lab2`) and run:
   ```bash
   docker compose up -d
   ```

2. **Open Jupyter:**
   Go to:
   ```text
   http://localhost:8889/lab
   ```

3. **Open the notebook:**
   In Jupyter, open:
   ```text
   DynamoDB.ipynb
   ```

## Connection Details

From inside the Jupyter notebook, use:

```python
import boto3

client = boto3.client("dynamodb")
```

The Docker Compose environment points this client to the local DynamoDB service:

- **DynamoDB endpoint inside Docker:** `http://dynamodb:8000`
- **DynamoDB endpoint from your host machine:** `http://localhost:8000`
- **AWS region:** `us-east-1`
- **AWS access key:** `local`
- **AWS secret key:** `local`

## Checking the Services

To check that both containers are running:

```bash
docker compose ps
```

To view logs:

```bash
docker compose logs
```

## Stopping the Lab

When you are finished, stop the containers with:

```bash
docker compose down
```

If you also want to delete the local DynamoDB data volume and start fresh next time:

```bash
docker compose down -v
```
