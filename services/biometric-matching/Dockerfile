# syntax=docker/dockerfile:1
FROM python:3.11-slim

WORKDIR /app

# deepface hard-depends on plain opencv-python (not just our own opencv-python-headless
# pin below) — whichever of the two installs last wins the file overwrite, since both ship
# a `cv2` module. python:3.11-slim has none of the shared libs that build needs at import
# time, so install them rather than fight pip over which opencv variant "wins".
RUN apt-get update && apt-get install -y --no-install-recommends \
    libgl1 libglib2.0-0 libsm6 libxext6 libxrender1 libxcb1 \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
# Cache mount persists pip's download cache across builds (BuildKit-only — plain `docker
# build` without BuildKit ignores --mount and just reinstalls, still correct, just slower).
# pip's default per-read timeout (15s) is too short on a slow/flaky connection downloading
# multi-hundred-MB wheels (torch-sized) — raise it so a slow link times out less eagerly than
# it fails outright.
ENV PIP_DEFAULT_TIMEOUT=100
RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt

# Pre-download the DeepFace model weights this service actually uses (retinaface detector,
# ArcFace embedding, Fasnet anti-spoofing) so they're baked into the image instead of being
# fetched from GitHub on first request. Without this, every fresh isolated inference worker
# (see inference_pool.py) cold-downloads them at request time, and concurrent downloads to
# the same ~/.deepface/weights path race and crash the worker — see app/ml/face_encoder.py
# and app/ml/preprocessing.py for where each is used.
RUN python -c "\
from deepface.modules import modeling; \
modeling.build_model(task='face_detector', model_name='retinaface'); \
modeling.build_model(task='facial_recognition', model_name='ArcFace'); \
modeling.build_model(task='spoofing', model_name='Fasnet')"

COPY . .

EXPOSE 8003

# WEB_CONCURRENCY: uvicorn worker processes. Face detection/embedding runs off the event
# loop (see main.py's run_in_threadpool use) but still ties up one worker's thread pool for
# the duration of a request, so more than 1 process is needed for real concurrency.
ENV WEB_CONCURRENCY=2
CMD ["sh", "-c", "uvicorn main:app --host 0.0.0.0 --port 8003 --workers ${WEB_CONCURRENCY}"]
