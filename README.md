# Distributed Task Queue

A learning and portfolio implementation of a Redis-backed background job queue with a
FastAPI API, worker processes, retries, priority queues, delayed execution, dead-letter
handling, job status tracking, and WebSocket monitoring.

The worker currently uses a deterministic **simulated task executor** for testing queue
behavior; it does not execute real email, billing, or report-generation tasks. This
project is not production-ready: the Docker Compose Redis service has no persistence or
backup configuration, and the API has no authentication or tenant isolation.

## Why This Project Matters

Most production systems eventually need background processing for slow, unreliable, or asynchronous work: emails, webhooks, report generation, imports, model inference, billing events, and cleanup jobs. A task queue sits at the center of those workflows and has to handle ordering, failures, retries, observability, and operational safety.

This project demonstrates those concerns in a Python implementation with Redis as the
queue and state backend. The included Compose setup is for local development; it does not
configure a Redis data volume or backups, so job state can be lost when Redis is reset.

## Architecture Overview

```text
Client
  |
  | REST / WebSocket
  v
FastAPI API  -----> Redis
  |                 |-- priority lists: high, medium, low
  |                 |-- delayed sorted set
  |                 |-- job state records
  |                 |-- event stream/pubsub
  v
Dashboard

Worker processes
  |
  | poll Redis priority queues
  v
Task executor -> success, retry with backoff, or dead-letter
```

The API accepts job submissions and stores job metadata in Redis. Each dequeue checks
high-, medium-, then low-priority queues; this is strict priority and can delay low-priority
jobs under sustained high-priority load. Workers run separately with `python -m app.worker`,
update job status, and publish events used by WebSocket clients and the dashboard.

## Features

- REST API for job submission, job lookup, recent jobs, queue stats, and health checks.
- Redis-backed priority queues: `high`, `medium`, and `low`.
- Delayed execution using a Redis sorted set.
- Worker process with configurable concurrency.
- Retry handling with exponential backoff.
- Dead-letter queue for permanently failed jobs.
- Job status model: `queued`, `delayed`, `running`, `succeeded`, `failed`, `retrying`,
  and `dead`. The simulated worker sends failures through `retrying` and then `dead`
  when retries are exhausted.
- Rich job metadata including timestamps, attempts, payload, priority, and error messages.
- WebSocket endpoint for live job updates.
- Browser dashboard at `/dashboard`.
- Structured JSON logging with `structlog`.
- Docker and Docker Compose setup.
- Pytest suite using isolated fake Redis.
- GitHub Actions CI runs Ruff and pytest on Python 3.11 and 3.12 for pushes and pull requests to `main`.

## Tech Stack

- Python 3.11+
- FastAPI
- Redis
- WebSockets
- Docker / Docker Compose
- Pydantic v2
- Pytest
- Fakeredis
- Ruff
- Structlog

## Folder Structure

```text
distributed-task-queue/
  app/
    __init__.py
    main.py
    config.py
    models.py
    redis_client.py
    queue.py
    worker.py
    events.py
    dashboard.py
    logging_config.py
  tests/
    conftest.py
    test_api.py
    test_queue.py
    test_worker.py
    test_retries.py
    test_priority.py
  .github/
    workflows/
      ci.yml
  Dockerfile
  docker-compose.yml
  pyproject.toml
  README.md
  LICENSE
  .env.example
  .gitignore
```

## Setup

Create a virtual environment and install the project:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
cp .env.example .env
```

Start Redis locally:

```bash
docker run --rm -p 6379:6379 redis:7-alpine
```

Run the API:

```bash
uvicorn app.main:app --reload
```

Run a worker in another terminal:

```bash
python -m app.worker
```

## Docker Setup

Run the full stack:

```bash
docker compose up --build
```

Services:

- API: `http://localhost:8000`
- Dashboard: `http://localhost:8000/dashboard`
- Redis: `localhost:6379`
- Worker: separate Compose service running `python -m app.worker`

## API Examples

Submit a job:

```bash
curl -X POST http://localhost:8000/jobs \
  -H "Content-Type: application/json" \
  -d '{
    "task_name": "send_email",
    "payload": {
      "to": "user@example.com",
      "subject": "Welcome"
    },
    "priority": "high",
    "delay_seconds": 0,
    "max_retries": 3
  }'
```

Submit a delayed job:

```bash
curl -X POST http://localhost:8000/jobs \
  -H "Content-Type: application/json" \
  -d '{
    "task_name": "generate_report",
    "payload": {"report_id": "rpt_123"},
    "priority": "medium",
    "delay_seconds": 30,
    "max_retries": 2
  }'
```

Get job status:

```bash
curl http://localhost:8000/jobs/<job_id>
```

List recent jobs:

```bash
curl http://localhost:8000/jobs
```

Queue statistics:

```bash
curl http://localhost:8000/queues/stats
```

Health check:

```bash
curl http://localhost:8000/health
```

## Worker Behavior

Workers poll Redis queues in strict priority order:

1. `high`
2. `medium`
3. `low`

Before execution, a job is marked `running` and its attempt count is incremented. The included `SimulatedTaskExecutor` is intentionally deterministic and testable:

- Normal jobs succeed.
- Jobs with `task_name: "always_fail"` fail.
- Jobs with payload `{"fail": true}` fail.
- Jobs with payload `{"fail_until_attempt": 1}` fail once, then succeed.

This makes retry, backoff, and dead-letter behavior easy to validate without external services.

## Retries and Dead-Letter Queue

When a job fails and attempts remain, it is marked `retrying` and placed into the delayed sorted set using exponential backoff:

```text
delay = RETRY_BACKOFF_BASE_SECONDS * 2^(attempts - 1)
```

When retries are exhausted, the job is marked `dead` and its ID is pushed into the Redis dead-letter list. The final error message is retained in the job metadata.

## WebSocket and Dashboard

Live updates are published to Redis Pub/Sub and retained in a short Redis event list.

- WebSocket endpoint: `ws://localhost:8000/ws/jobs`
- Dashboard: `http://localhost:8000/dashboard`

The dashboard shows the number of recently tracked jobs, ready queue counts, delayed jobs, running/succeeded/failed jobs from the retained recent-job window, dead-letter jobs, and recent job events. The `total_jobs` field is capped by `RECENT_JOBS_LIMIT`; it is not an all-time job count.

## Testing

Run the test suite:

```bash
pytest
```

Run linting:

```bash
ruff check .
```

The tests use `fakeredis`, so they do not require a running Redis instance.

## Configuration

Configuration is environment-driven. See `.env.example`:

```bash
REDIS_URL=redis://localhost:6379/0
WORKER_CONCURRENCY=4
WORKER_POLL_INTERVAL_SECONDS=0.5
RETRY_BACKOFF_BASE_SECONDS=2
RECENT_JOBS_LIMIT=100
EVENT_STREAM_LIMIT=200
LOG_LEVEL=INFO
```

## Future Improvements

- Add task registration with typed task handlers.
- Add worker heartbeats and worker registry.
- Add scheduled recurring jobs.
- Add Redis Streams support for stronger delivery semantics.
- Add OpenTelemetry tracing and Prometheus metrics.
- Add authentication and tenant-aware job isolation.
- Add a richer dashboard with filtering and replay controls.



