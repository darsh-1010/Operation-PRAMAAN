# syntax=docker/dockerfile:1
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
# Cache mount persists pip's download cache across builds (BuildKit-only, see
# docs/DOCKER_OPTIMIZATION.md) — torch/torchvision wheels are large.
# pip's default per-read timeout (15s) is too short on a slow/flaky connection downloading
# multi-hundred-MB wheels — raise it so a slow link times out less eagerly than it fails outright.
ENV PIP_DEFAULT_TIMEOUT=100
RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt

COPY models/ ./models/
COPY . .

EXPOSE 8002

# WEB_CONCURRENCY: uvicorn worker processes — see the other 3 services' Dockerfiles for why.
ENV WEB_CONCURRENCY=2
CMD ["sh", "-c", "uvicorn main:app --host 0.0.0.0 --port 8002 --workers ${WEB_CONCURRENCY}"]
