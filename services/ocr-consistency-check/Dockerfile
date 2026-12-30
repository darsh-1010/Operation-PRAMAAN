# syntax=docker/dockerfile:1
FROM python:3.11-slim

WORKDIR /app

# paddleocr/paddlex pull in a full opencv build (opencv-contrib-python) alongside our own
# opencv-python-headless pin — whichever installs last wins the file overwrite, since both
# ship a `cv2` module. python:3.11-slim has none of the shared libs that build needs at
# import time (PaddleOCR was silently falling back to Tesseract because of this), so
# install them rather than fight pip over which opencv variant "wins".
# tesseract-ocr: the binary behind the multilingual path (multilingual_ocr.py). Without it the
# bundled tessdata/nep.traineddata can never run, i.e. no Devanagari OCR for Nepali citizenship
# certificates — the language packs themselves come from ./tessdata (TESSDATA_PREFIX below).
RUN apt-get update && apt-get install -y --no-install-recommends \
    libgl1 libglib2.0-0 libsm6 libxext6 libxrender1 libxcb1 tesseract-ocr \
    && rm -rf /var/lib/apt/lists/*
ENV TESSDATA_PREFIX=/app/tessdata

COPY requirements.txt .
# Cache mount persists pip's download cache across builds (BuildKit-only, see
# docs/INFRASTRUCTURE.md) — paddlepaddle/opencv wheels are large, re-downloading them on
# every requirements.txt change is the expensive case this avoids.
# pip's default per-read timeout (15s) is too short on a slow/flaky connection downloading
# multi-hundred-MB wheels — raise it so a slow link times out less eagerly than it fails outright.
ENV PIP_DEFAULT_TIMEOUT=100
RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt

# Pre-download the PaddleOCR model weights this service actually uses (PP-OCRv6_small_det +
# PP-OCRv6_small_rec) so they're baked into the image instead of being fetched from
# HuggingFace on first request. Without this, every fresh container cold-downloads them at
# startup (see ocr_engine.py's OCREngine._initialize — same race/slow-startup class of bug
# already fixed for DeepFace's weights in biometric-matching's Dockerfile).
RUN FLAGS_use_mkldnn=0 FLAGS_enable_pir_api=0 python -c "\
from paddleocr import PaddleOCR; \
PaddleOCR(text_detection_model_name='PP-OCRv6_small_det', text_recognition_model_name='PP-OCRv6_small_rec', \
enable_mkldnn=False, use_doc_unwarping=False, use_doc_orientation_classify=False, use_textline_orientation=False)"

COPY tessdata/ ./tessdata/
COPY . .

EXPOSE 8001

# WEB_CONCURRENCY: uvicorn worker processes. Heavy OCR/CV pipeline calls run off the event
# loop (see main.py's run_in_threadpool use) but still tie up one worker's thread pool for
# the duration of a request, so more than 1 process is needed for real concurrency.
ENV WEB_CONCURRENCY=2
CMD ["sh", "-c", "uvicorn main:app --host 0.0.0.0 --port 8001 --workers ${WEB_CONCURRENCY}"]
