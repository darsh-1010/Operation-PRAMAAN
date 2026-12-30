# Docker build optimization — Operation PRAMAN

**The question this answers:** "If I only change a line of Python, does Docker rebuild the
whole image (re-downloading PyTorch, DeepFace weights, PaddleOCR, etc.) or just the small bit
that changed?"

**Short answer for this repo today: mostly, it's already right.** All 5 Dockerfiles
(`services/ocr-consistency-check`, `visual-image-forensics`, `biometric-matching`,
`risk-scoring-engine`, `frontend`) already put `COPY requirements.txt .` → install → `COPY . .`
in that order, which is the one rule that matters most. This doc explains *why* that works,
closes the 3 gaps that remain, and tells you exactly what to change.

## Apply-this-now checklist (ordered by effort : impact)

| # | Change | Effort | Impact |
|---|---|---|---|
| 1 | Add a pip **BuildKit cache mount** to `ocr-consistency-check`, `visual-image-forensics`, `risk-scoring-engine` (biometric-matching already has one) | 1 line each | Large — re-installs after a `requirements.txt` change go from "re-download everything from PyPI" to "re-link from local cache", especially huge for `paddlepaddle`/`torch` wheels (100s of MB) |
| 2 | Move the 41MB `services/visual-image-forensics/models/sidtd_efficientnet_b3.pth` checkpoint into its **own `COPY` layer**, before `COPY . .` | 1 line | Medium — stops a 41MB layer re-hash/re-copy on every code-only change to that service |
| 3 | Same for `services/ocr-consistency-check/tessdata/` (8.5MB of language packs) | 1 line | Small-medium — same mechanism, smaller payoff |
| 4 | Add `type=gha` BuildKit cache export/import to the (not-yet-written) CI workflow — see `docs/OBSERVABILITY_AND_CICD.md` | a few lines in the workflow, not the Dockerfile | Large for CI specifically — local `docker compose build` already reuses layers from disk; CI runners start empty every time unless told to pull a cache |
| 5 | Multi-stage builds | — | **Skipped on purpose, see "Why not multi-stage builds" below** |

Everything below explains the mechanism so you know why, not just what.

---

## 0. The thing that actually broke a real build here: concurrent builds split your bandwidth

Everything above is about *repeat* builds. The very first build on a fresh machine (or after
`docker system prune`) has to download every wheel for every service from scratch no matter
how well the Dockerfiles are written — and that's where a real failure happened while writing
this doc.

`docker compose up -d --build` (or `docker compose build` with no service name) builds **all
services concurrently** by default. On a connection that measured ~400KB/s to PyPI here, that
got split 5 ways — individual `pip install` downloads crawled at 130–257 KB/s, and one of them
(`biometric-matching`, mid-download of a large wheel) hit pip's default 15-second **read**
timeout and failed outright, which cancelled the other 4 in-flight builds too (`buildx bake`
cancels sibling targets when one fails). This has nothing to do with layer ordering or cache
mounts — it's bandwidth contention, and it will recur on any slow/shared connection.

**Two independent fixes, both applied in this repo:**

1. **Build one service at a time on a slow link**, so each gets the full available bandwidth
   instead of a fifth of it:
   ```bash
   docker compose build ocr-consistency-check
   docker compose build visual-image-forensics
   docker compose build biometric-matching
   docker compose build risk-scoring-engine
   docker compose build frontend
   docker compose up -d   # no --build — images already built above
   ```
   Slower wall-clock for a full cold build (no parallelism), but each individual download is
   far less likely to starve and time out.
2. **Raise pip's read timeout** so a slow-but-not-dead connection doesn't get killed early.
   Added `ENV PIP_DEFAULT_TIMEOUT=100` (default is 15s) right before each `pip install` in all
   4 Python services' Dockerfiles. This doesn't fix a dead connection, but it stops a merely
   *slow* one from erroring out mid-download.

Neither of these is Docker-specific advice — it's the same bandwidth-contention problem you'd
hit running any 5 concurrent downloads on a constrained link — but it's worth stating plainly
here because it's the failure that's actually most likely to bite on a real machine, more than
any layer-ordering subtlety.

---

## 1. The core rule: layer order, and why it already works here

Docker builds an image as a stack of layers, one per instruction, and caches each layer keyed
by (a) the instruction's own content and (b) the state of the layer below it. The moment one
layer's input changes, Docker reruns that instruction *and every instruction after it* — the
cache for everything below is still good, everything from that point up is thrown away and
redone.

A naive Dockerfile does this:
```dockerfile
COPY . .
RUN pip install -r requirements.txt
```
Here the *entire source tree* is one layer, dependency install is the next. Change one line in
`main.py` → the `COPY . .` layer's hash changes → `pip install` reruns from scratch, even though
`requirements.txt` didn't change. For this repo that would mean re-downloading `torch`,
`paddlepaddle`, `deepface`'s TensorFlow backend, etc. on every single code edit. That's the
exact problem being asked about.

The fix already in every Dockerfile here:
```dockerfile
COPY requirements.txt .          # layer invalidates only when requirements.txt changes
RUN pip install -r requirements.txt   # cached, skipped entirely when the layer above is cached
COPY . .                         # layer invalidates on every code change — but it's now AFTER install
```
Now a code-only change invalidates only the final `COPY . .` layer (and anything after it —
there's nothing after it in any of these Dockerfiles, so the blast radius is exactly one layer).
`pip install` is skipped, not rerun. **Check each Dockerfile yourself:**

- `services/ocr-consistency-check/Dockerfile` lines 18–21 — correct order ✅
- `services/visual-image-forensics/Dockerfile` lines 5–8 — correct order ✅
- `services/biometric-matching/Dockerfile` lines 14, 31 — correct order ✅ (plus more, see §2)
- `services/risk-scoring-engine/Dockerfile` lines 5–8 — correct order ✅
- `frontend/Dockerfile` lines 5–8 (`COPY package*.json .` → `npm install` → `COPY . .`) — correct order ✅

So there is no reordering to do. The remaining gaps are about what happens *inside* the
"re-run from scratch" case (when `requirements.txt` genuinely does change), and about large
binary assets sitting inside the `COPY . .` layer.

## 2. BuildKit cache mounts — 3 of 4 Python services are missing this

Layer caching (§1) only helps when the *layer's inputs didn't change at all*. The moment
`requirements.txt` itself changes — add one package, bump one version — the whole
`pip install` layer reruns, and by default that means every wheel is re-downloaded from PyPI,
even the 99 packages that didn't change. A **BuildKit cache mount** fixes this differently: it
gives the `RUN` step a persistent scratch directory *outside the image* (so it doesn't bloat the
image or get shipped), that survives across builds regardless of layer-cache hits or misses.
pip's own download cache lives there — unchanged wheels come from local disk instead of the
network.

`services/biometric-matching/Dockerfile` already does this correctly (lines 1, 14–17):
```dockerfile
# syntax=docker/dockerfile:1
...
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt
```
Note it also correctly **dropped** `--no-cache-dir` — that flag tells pip to not keep a cache at
all, which defeats the mount. If you add a cache mount, remove `--no-cache-dir` in the same
edit, or the mount sits there empty.

**The other 3 Python Dockerfiles still use the old form and need this change:**

`services/ocr-consistency-check/Dockerfile` (lines 18–19), currently:
```dockerfile
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
```
→
```dockerfile
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt
```
(needs `# syntax=docker/dockerfile:1` added as the file's first line, same as biometric-matching.)

`services/visual-image-forensics/Dockerfile` (lines 5–6) and `services/risk-scoring-engine/Dockerfile`
(lines 5–6) — identical change, identical reasoning. These two matter most of the four: forensics
installs `torch`+`torchvision` (large wheels), and risk-scoring-engine's chain/web3 stack pulls a
nontrivial dependency tree too.

**apt, too.** `ocr-consistency-check` and `biometric-matching` both run `apt-get update && apt-get
install ... && rm -rf /var/lib/apt/lists/*` — the `rm -rf` at the end is good for final image size,
but it means apt's own download cache is thrown away every build, same problem as pip. This one
is lower priority (the apt package list here is short and stable — `libgl1`, `libglib2.0-0`,
`tesseract-ocr`, etc. — so it's rarely invalidated), but the same pattern applies if it ever
becomes a pain point:
```dockerfile
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends libgl1 libglib2.0-0 tesseract-ocr
```
(drop the `rm -rf /var/lib/apt/lists/*` when doing this — that directory is now the cache mount,
cleaning it defeats the mount; final image size is unaffected because the mount isn't part of
the image layer).

**One caveat that matters for this repo specifically:** cache mounts are a *local Docker build
cache* feature — they speed up `docker compose build` on your own machine across many builds, but
they are **not exported/imported** by `docker save`/`load` or by CI artifact caching. A CI runner
that starts from a clean VM every time gets no benefit from `--mount=type=cache` unless paired
with `--cache-from/--cache-to` on the `docker buildx build` invocation (BuildKit's registry/GHA
layer-cache export, covered in `docs/OBSERVABILITY_AND_CICD.md`'s CI section — don't duplicate
that setup here, just know the two are complementary: cache mounts speed up *local* rebuilds,
`--cache-from/--cache-to` speeds up *CI* rebuilds).

## 3. Large binary model files inside `COPY . .`

Two services now ship trained model weights as files committed to the repo, inside the
directory that `COPY . .` copies wholesale:

- `services/visual-image-forensics/models/sidtd_efficientnet_b3.pth` — **41MB**, the
  EfficientNet-B3 tamper/forgery classifier from the `src/module2/` implementation.
- `services/ocr-consistency-check/tessdata/*.traineddata` — **8.5MB** total (`eng`, `hin`, `nep`,
  `ben`, `urd` language packs for Tesseract).

Neither is downloaded at runtime (that race-condition class of bug was already fixed for
DeepFace's weights in `biometric-matching`'s Dockerfile — see its `RUN python -c "...
build_model(...)"` step). These are static files checked into git, so there's no "it
re-downloads them" problem. The problem is narrower: because they live inside the same tree as
`main.py`, **every code-only change still re-copies and re-hashes those bytes** as part of the
single `COPY . .` layer, even though the model/language-pack bytes themselves didn't change.
For a 41MB file that's a measurable chunk of build time and of the layer that gets pushed/pulled
on every deploy.

Fix: give large, rarely-changing binary assets their own `COPY` line *before* the general
`COPY . .`, so editing `main.py` only touches the small, fast layer:

`services/visual-image-forensics/Dockerfile`, after the `pip install` line:
```dockerfile
COPY models/ ./models/
COPY . .
```

`services/ocr-consistency-check/Dockerfile`, same idea:
```dockerfile
COPY tessdata/ ./tessdata/
COPY . .
```
(Harmless if `COPY . .` would've copied the same bytes anyway — Docker just skips the
now-already-cached layer for that directory. The only downside is one extra line per Dockerfile,
which is exactly the size of win worth taking here.)

## 4. `.dockerignore` — already correct, nothing to do

Checked all 5: `services/ocr-consistency-check/.dockerignore`,
`services/visual-image-forensics/.dockerignore`, `services/biometric-matching/.dockerignore`,
`services/risk-scoring-engine/.dockerignore`, `frontend/.dockerignore`. All exclude `.env`,
`.git`, `__pycache__/`, `*.pyc`, and the macOS `._*` AppleDouble files this exFAT-drive repo
produces (those would otherwise bust the build-context hash on every build, since macOS rewrites
them on access, and PaddleOCR's own loader chokes if it tries to read one as an image). The
Python services also exclude `.venv/`/`venv/`, the frontend excludes `node_modules/`/`dist/`.
Nothing missing — no change needed.

## 5. Why not multi-stage builds

Multi-stage builds pay off when a Dockerfile installs **build-time-only tooling** (a C compiler,
`build-essential`, dev headers) to compile a wheel, then that toolchain sits in the final image
unused, bloating it. **None of these 5 Dockerfiles do that.** Every `apt-get install` here
(`libgl1`, `libglib2.0-0`, `libsm6`, `libxext6`, `libxrender1`, `libxcb1`, `tesseract-ocr`) is a
**runtime shared library**, not a build tool — `opencv`, `deepface`, and `paddleocr` need these
`.so` files to even *import*, so a "builder" stage wouldn't let the final stage drop them; it'd
just copy them across unchanged. All the Python dependencies here (torch, paddlepaddle, deepface,
opencv-python-headless, cryptography, etc.) ship prebuilt `manylinux` wheels for this
platform/Python version — no `gcc` is installed anywhere in these Dockerfiles, which is itself
good evidence no compilation is happening at build time. Adding a builder stage here would add a
second `FROM`, duplicate the apt-get line, and save roughly nothing. Per this repo's own
`CLAUDE.md` ("no speculative abstraction... build for the case in front of you") this is
deliberately left out — revisit only if a future dependency genuinely needs compiling (e.g. you
add a package with no prebuilt wheel for `python:3.11-slim`'s platform, and `pip install` starts
invoking a compiler toolchain you had to apt-get in).

## 6. One more lever not yet asked for directly: pin the base image

All 5 Dockerfiles use a floating tag — `python:3.11-slim` / `node:20-slim` — not a digest. This
isn't a caching problem (Docker still caches against whatever manifest it last pulled), but it
means two builds on two different days/machines can silently use different underlying base
images if Docker Hub republishes the `slim` tag (security patches land in the same tag).
Low-urgency, not part of "code change forces rebuild," but worth knowing: pin to a digest
(`python:3.11-slim@sha256:...`) once the stack is closer to a production deploy, so a rebuild is
reproducible byte-for-byte, not just "fast."

## Sources

Community guidance on BuildKit cache-mount semantics (`sharing=locked` for apt,
cache-mount-vs-`--no-cache-dir`, cache mounts not surviving CI runner resets) drawn from:
[Stop waiting 15 minutes for Docker builds in CI](https://dev.to/locionic/stop-waiting-15-minutes-for-docker-builds-in-ci-use-buildkit-cache-mounts-39pf),
[Speed Up Docker Builds with BuildKit Cache Mounts](https://devopsdrops.uk/articles/docker-buildkit-cache-mounts-pip-npm-apt),
[How to Use RUN --mount=type=cache](https://oneuptime.com/blog/post/2026-02-08-how-to-use-run-mounttypecache-for-package-manager-caching/view).
CI-side `--cache-from/--cache-to type=gha` guidance (needs a BuildKit-backed builder, `mode=max`
for multi-stage, 10GB-per-repo size cap, `cache-to` without `cache-from` is a no-op) from Docker's
own docs: [Cache management with GitHub Actions](https://docs.docker.com/build/ci/github-actions/cache/).
Treat the non-docs.docker.com links as community corroboration, not a primary source.
