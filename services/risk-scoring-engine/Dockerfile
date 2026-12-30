# syntax=docker/dockerfile:1
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
# Cache mount persists pip's download cache across builds (BuildKit-only, see
# docs/DOCKER_OPTIMIZATION.md).
# pip's default per-read timeout (15s) is too short on a slow/flaky connection — raise it so
# a slow link times out less eagerly than it fails outright.
ENV PIP_DEFAULT_TIMEOUT=100
RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt

COPY . .

EXPOSE 8004

# WEB_CONCURRENCY: uvicorn worker processes. Safe to run >1 now that store.py's pending/result
# state lives in Redis instead of an in-process dict (see store.py) — workers/replicas share it.
ENV WEB_CONCURRENCY=2
CMD ["sh", "-c", "uvicorn main:app --host 0.0.0.0 --port 8004 --workers ${WEB_CONCURRENCY}"]
