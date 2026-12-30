# Infrastructure — observability, CI/CD, and Docker build optimization

Operation PRAMAN already has the *skeleton* of an observability stack (Prometheus + Grafana in
`docker-compose.yml`), working Dockerfiles for all 5 services, and nothing for CI/CD. This doc
is the concrete, copy-pasteable path from "skeleton" to "actually catches problems before a
human does, and builds fast," written for someone who has never run Prometheus, GitHub Actions,
or tuned a Dockerfile before.

For what's already decided and deferred on the app-architecture side (task queues, tracing,
GPU, API gateway), see [`PRODUCTION_IMPROVEMENTS.md`](../PRODUCTION_IMPROVEMENTS.md) — this doc
doesn't repeat that one. For upload/file-parsing security, see [`SECURITY.md`](../SECURITY.md) —
nothing below reintroduces a risk it warns about.

## If you only do 4 things

1. **Add the 4 Grafana dashboard panels in [Part 1 §1](#1-grafana-dashboards-the-4-panels-that-matter).**
   Right now Prometheus is collecting data nobody looks at — Grafana has a datasource but zero
   dashboards. This is a 10-minute copy-paste that turns "we have metrics" into "we'd actually
   notice an outage."
2. **Add the 3 alert rules in [Part 1 §2](#2-prometheus-alerts-the-3-failure-modes-this-repos-own-docs-already-warn-about).**
   They cover 3 failure modes this codebase's own README and LEDGER.md already identify as
   silent/dangerous: a blank auth token causing every screening to quietly 503, the blockchain
   ledger halting without anyone noticing, and a cold-start container not being ready for traffic.
3. **Add the single CI workflow in [Part 1 §3.1](#31-the-one-workflow-to-add-first-testlint-on-every-pr).**
   It runs each service's existing tests on every PR. Today nothing runs them automatically —
   a broken `test_main.py` can sit broken for weeks because no one re-runs it by hand.
4. **Read [Part 2 §0](#0-the-thing-that-actually-broke-a-real-build-here-concurrent-builds-split-your-bandwidth)
   before your next cold build.** It's the failure most likely to actually bite you, and it
   already did once while writing this doc.

Everything else (dashboard-as-code, build-only-what-changed CI, multi-env compose, layer-cache
internals) is real and worth doing, but it's the "once the above is working" layer.

---

# Part 1 — Observability & CI/CD

## 1. Grafana dashboards: the 4 panels that matter

**Current state** (verified against the repo): `monitoring/grafana/provisioning/datasources/prometheus.yml`
auto-connects Grafana to Prometheus on first boot, but there is no
`monitoring/grafana/provisioning/dashboards/` directory — so Grafana opens to an empty "no
dashboards" screen. Nothing is broken; nothing was ever added.

Every backend service calls `Instrumentator().instrument(app).expose(app)`
(`prometheus-fastapi-instrumentator`, see e.g. `services/ocr-consistency-check/main.py:61`), which
gives you, for free, a `http_request_duration_seconds` histogram labeled by `handler`, `method`,
and `status`, scraped by `monitoring/prometheus.yml` under job names `ocr-consistency-check`,
`visual-image-forensics`, `biometric-matching`, `risk-scoring-engine`. That's RED metrics
(**R**ate, **E**rrors, **D**uration) for all 4 services with zero extra code — you just need a
dashboard that reads them.

There's also one app-specific metric already wired in: `praman_audit_persist_failures_total`
(a `Counter` in `services/risk-scoring-engine/db.py`) — LEDGER.md explicitly says to alert on it
("a decision that never reached the audit table can never be anchored").

### 1.1 Grafana won't find your dashboard unless you tell it where to look

Grafana's provisioning needs a **provider** file (tells Grafana "load dashboards from this
folder") in addition to the dashboard JSON itself. Create:

`monitoring/grafana/provisioning/dashboards/dashboards.yml`:
```yaml
apiVersion: 1

providers:
  - name: "Operation PRAMAN"
    orgId: 1
    folder: "PRAMAN"
    type: file
    disableDeletion: false
    updateIntervalSeconds: 30
    allowUiUpdates: true
    options:
      path: /etc/grafana/provisioning/dashboards
      foldersFromFilesStructure: false
```

Then mount this whole directory in `docker-compose.yml` (it already mounts the provisioning root,
so no compose change is needed — just drop files under `monitoring/grafana/provisioning/dashboards/`
and they appear after a `docker compose restart grafana`):

```yaml
  grafana:
    volumes:
      - ./monitoring/grafana/provisioning:/etc/grafana/provisioning:ro   # already there
```

### 1.2 The dashboard JSON

Save this as `monitoring/grafana/provisioning/dashboards/praman-overview.json`. It gives you 4
panels: per-service request rate, per-service error rate (non-2xx), p95 latency, and the ledger
audit-failure counter.

```json
{
  "title": "PRAMAN — Service Overview",
  "uid": "praman-overview",
  "timezone": "browser",
  "schemaVersion": 39,
  "version": 1,
  "refresh": "30s",
  "time": { "from": "now-6h", "to": "now" },
  "panels": [
    {
      "id": 1,
      "title": "Request rate by service",
      "type": "timeseries",
      "gridPos": { "h": 8, "w": 12, "x": 0, "y": 0 },
      "targets": [
        {
          "expr": "sum by (job) (rate(http_request_duration_seconds_count[1m]))",
          "legendFormat": "{{job}}"
        }
      ]
    },
    {
      "id": 2,
      "title": "Error rate (non-2xx) by service",
      "type": "timeseries",
      "gridPos": { "h": 8, "w": 12, "x": 12, "y": 0 },
      "targets": [
        {
          "expr": "sum by (job) (rate(http_request_duration_seconds_count{status=~\"4..|5..\"}[1m]))",
          "legendFormat": "{{job}} errors/sec"
        }
      ]
    },
    {
      "id": 3,
      "title": "p95 latency by service",
      "type": "timeseries",
      "gridPos": { "h": 8, "w": 12, "x": 0, "y": 8 },
      "targets": [
        {
          "expr": "histogram_quantile(0.95, sum by (job, le) (rate(http_request_duration_seconds_bucket[5m])))",
          "legendFormat": "{{job}} p95"
        }
      ],
      "fieldConfig": { "defaults": { "unit": "s" }, "overrides": [] }
    },
    {
      "id": 4,
      "title": "Ledger: audit-persist failures (should always be 0)",
      "type": "stat",
      "gridPos": { "h": 8, "w": 12, "x": 12, "y": 8 },
      "targets": [
        { "expr": "praman_audit_persist_failures_total" }
      ],
      "fieldConfig": {
        "defaults": {
          "thresholds": {
            "mode": "absolute",
            "steps": [
              { "color": "green", "value": null },
              { "color": "red", "value": 1 }
            ]
          }
        }
      }
    }
  ]
}
```

This is deliberately a *minimal, hand-written* dashboard — 4 panels, no templating variables —
because a dashboard nobody understands doesn't get looked at. Add panels incrementally once these
four are actually part of someone's routine.

**Panel 5 (circuit breaker + ledger halt state) does not exist yet** because neither is
currently exposed as a Prometheus metric — see the setup work required in §2.2 and §2.3 below
before you can add it.

---

## 2. Prometheus alerts: the 3 failure modes this repo's own docs already warn about

**Current state**: `monitoring/prometheus.yml` only has `scrape_configs` — no `rule_files:` entry
and no Alertmanager in `docker-compose.yml`. Metrics are being collected but nothing ever looks at
them and tells a human.

The lightest-weight way to get real alerts without standing up a new service: Grafana 11 (already
in the stack) has a built-in unified alerting engine that reads Prometheus as a datasource
directly — no separate Alertmanager container needed for a repo this size. The rules below are
written as **Prometheus rule YAML** (the portable, industry-standard format); if you'd rather
manage them in Grafana's UI instead of files, the PromQL `expr` is the part that transfers over.

### 2.1 Add a rule file to Prometheus

`monitoring/prometheus.yml` — add a `rule_files` section:
```yaml
global:
  scrape_interval: 15s

rule_files:
  - "alert_rules.yml"

scrape_configs:
  # ...existing scrape_configs unchanged...
```

`monitoring/alert_rules.yml` (new file):
```yaml
groups:
  - name: praman-critical
    rules:
      # README.md's own documented footgun: a blank RISK_ENGINE_TOKEN makes
      # risk-scoring-engine 503 every single submission with no obvious frontend error.
      - alert: ModuleReportsRejectedByRiskEngine
        expr: |
          sum by (job) (rate(http_request_duration_seconds_count{status="503"}[5m])) > 0
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "{{ $labels.job }} is getting 503s — check RISK_ENGINE_TOKEN / RISK_TOKEN_* match (see README's auth note)"

      # LEDGER.md: "a decision that never reached the audit table can never be anchored" —
      # this is the exact metric its own docs say to alert on.
      - alert: LedgerAuditPersistFailures
        expr: praman_audit_persist_failures_total > 0
        for: 0m
        labels:
          severity: critical
        annotations:
          summary: "risk-scoring-engine failed to persist a finalized decision to the audit table — investigate before anchoring it is even possible"

      # A service that's scraped but returning no samples at all is down, mis-starting, or the
      # network between it and Prometheus is broken — different from "slow" or "erroring".
      - alert: ServiceDown
        expr: up{job=~"ocr-consistency-check|visual-image-forensics|biometric-matching|risk-scoring-engine"} == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "{{ $labels.job }} is not reachable by Prometheus (container down, crashed, or didn't bind to 0.0.0.0)"
```

Verify the file is syntactically valid before relying on it (no new tooling needed — `promtool`
ships inside the official Prometheus image you're already running):
```bash
docker compose exec prometheus promtool check rules /etc/prometheus/alert_rules.yml
```
and mount it next to `prometheus.yml` in `docker-compose.yml`:
```yaml
  prometheus:
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - ./monitoring/alert_rules.yml:/etc/prometheus/alert_rules.yml:ro   # add this line
      - pramaan-prometheus-data:/prometheus
```

### 2.2 Making the ledger's `/ledger/status.last_error` alertable

LEDGER.md says to alert on `/ledger/status.last_error`, but today that's a JSON field returned by
an HTTP endpoint (`services/risk-scoring-engine/ledger_routes.py`), not a Prometheus metric —
Prometheus can't scrape arbitrary JSON fields. Two ways to close that gap, cheapest first:

- **Cheapest — a 2-line gauge.** In `anchor.py`, right where `anchor.state["last_error"]` is set,
  also set a `prometheus_client.Gauge("praman_ledger_last_error", ...)` to `1` when there's an
  error and `0` on success. Then alert on `praman_ledger_last_error == 1`. This is the smallest
  diff that makes LEDGER.md's own stated alerting requirement actually alertable.
- **No code change — blackbox_exporter.** Add `prometheus/blackbox-exporter` as another
  docker-compose service configured to poll `GET /ledger/status` and match on the JSON body. More
  moving parts for a system this size; only worth it if you want to avoid touching `anchor.py`.

Go with the gauge — it's a few lines in a file you already own, versus a whole extra container.

### 2.3 Exposing the circuit breaker's state

`risk_engine_breaker.py` (present in all 3 detection modules) wraps `aiobreaker.CircuitBreaker`,
which is a fork of `pybreaker` and keeps its listener interface: `add_listener()` accepts an
object with a `state_change(cb, old_state, new_state)` hook. Wire a `Gauge` there too:

```python
from prometheus_client import Gauge
from aiobreaker import CircuitBreakerListener

RISK_ENGINE_BREAKER_STATE = Gauge(
    "praman_risk_engine_breaker_open",
    "1 if the circuit breaker to risk-scoring-engine is open (failing fast), 0 if closed.",
)

class _BreakerMetrics(CircuitBreakerListener):
    def state_change(self, cb, old_state, new_state):
        RISK_ENGINE_BREAKER_STATE.set(1 if new_state.name == "open" else 0)

RISK_ENGINE_BREAKER.add_listener(_BreakerMetrics())
```

Once this exists in all 3 modules, add the 5th Grafana panel and this alert:
```yaml
      - alert: RiskEngineBreakerOpen
        expr: praman_risk_engine_breaker_open == 1
        for: 1m
        labels:
          severity: warning
        annotations:
          summary: "A module's circuit breaker to risk-scoring-engine is open — that module's /screen results aren't reaching the risk engine at all"
```

Verify this against aiobreaker's actual installed version before shipping it — the listener
hook's exact signature should be double-checked against `aiobreaker`'s source/CHANGELOG for the
version pinned in each service's `requirements.txt`, since this doc's confidence here is "very
likely, inherited from pybreaker" rather than "confirmed by reading aiobreaker's own docs."

---

## 3. CI/CD with GitHub Actions

**Current state**: there is no `.github/workflows/` directory at all. Nothing runs automatically
on a push or PR — every test in this repo is "trust someone ran it locally."

### 3.1 The one workflow to add first: test/lint on every PR

Each service is independently deployable with its own `requirements.txt` (per `CLAUDE.md` — don't
merge services or share dependency files), and each already has a runnable self-check
(`test_main.py`, `test_ledger.py`, etc., per the repo's own "non-trivial logic gets one runnable
check" rule). This workflow just runs what already exists, on every PR, for every service:

`.github/workflows/test.yml`:
```yaml
name: Test

on:
  pull_request:
  push:
    branches: [main, dev]

jobs:
  backend-tests:
    strategy:
      fail-fast: false
      matrix:
        service:
          - ocr-consistency-check
          - visual-image-forensics
          - biometric-matching
          - risk-scoring-engine
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: services/${{ matrix.service }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
          cache: "pip"
          cache-dependency-path: services/${{ matrix.service }}/requirements.txt
      - run: pip install -r requirements.txt
      - run: python -m pytest -v || python test_main.py   # services vary between pytest-style and a self-running test_main.py

  frontend-build:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: frontend
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"
          cache-dependency-path: frontend/package-lock.json
      - run: npm ci
      - run: npm run build
```

This alone — tests running automatically, with a red X on a PR instead of silence — is most of
the CI/CD value for a hackathon-stage repo this size. Everything past here is optimization on top
of that baseline.

### 3.2 Only building/pushing images for services that actually changed

Once you're pushing Docker images (e.g. to GitHub Container Registry) on merge to `dev`/`main`,
rebuilding and pushing all 5 images (4 services + frontend) on every merge wastes CI minutes and
registry storage when a PR only touched one service. Use
[`dorny/paths-filter`](https://github.com/dorny/paths-filter) (current major version `v4`) to
detect which service directories changed, then only build those:

`.github/workflows/build-and-push.yml`:
```yaml
name: Build & Push Images

on:
  push:
    branches: [main]

jobs:
  detect-changes:
    runs-on: ubuntu-latest
    outputs:
      ocr: ${{ steps.filter.outputs.ocr }}
      forensics: ${{ steps.filter.outputs.forensics }}
      biometric: ${{ steps.filter.outputs.biometric }}
      risk: ${{ steps.filter.outputs.risk }}
      frontend: ${{ steps.filter.outputs.frontend }}
    steps:
      - uses: actions/checkout@v4
      - uses: dorny/paths-filter@v4
        id: filter
        with:
          filters: |
            ocr: 'services/ocr-consistency-check/**'
            forensics: 'services/visual-image-forensics/**'
            biometric: 'services/biometric-matching/**'
            risk: 'services/risk-scoring-engine/**'
            frontend: 'frontend/**'

  build:
    needs: detect-changes
    runs-on: ubuntu-latest
    strategy:
      matrix:
        include:
          - name: ocr-consistency-check
            changed: ${{ needs.detect-changes.outputs.ocr }}
            context: services/ocr-consistency-check
          - name: visual-image-forensics
            changed: ${{ needs.detect-changes.outputs.forensics }}
            context: services/visual-image-forensics
          - name: biometric-matching
            changed: ${{ needs.detect-changes.outputs.biometric }}
            context: services/biometric-matching
          - name: risk-scoring-engine
            changed: ${{ needs.detect-changes.outputs.risk }}
            context: services/risk-scoring-engine
          - name: frontend
            changed: ${{ needs.detect-changes.outputs.frontend }}
            context: frontend
    steps:
      - name: Skip unchanged service
        if: matrix.changed != 'true'
        run: echo "${{ matrix.name }} unchanged, skipping" && exit 0
      - uses: actions/checkout@v4
        if: matrix.changed == 'true'
      - uses: docker/setup-buildx-action@v3
        if: matrix.changed == 'true'
      - uses: docker/login-action@v3
        if: matrix.changed == 'true'
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v6
        if: matrix.changed == 'true'
        with:
          context: ${{ matrix.context }}
          push: true
          tags: ghcr.io/${{ github.repository }}/${{ matrix.name }}:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

`cache-from`/`cache-to: type=gha` is GitHub Actions' own layer cache — combine this with the
layer-ordering fixes in [Part 2](#part-2--docker-build-optimization) for the actual speedup;
this workflow only decides *which* images get built at all, not how fast each one builds.

A caveat on `paths-filter`: by default it diffs against the base of the PR/push, which needs full
git history in some edge cases — if you see empty/wrong filter results, add `fetch-depth: 0` to
the `actions/checkout@v4` step in the `detect-changes` job.

### 3.3 Where this leaves manual deploys

Nothing above deploys anywhere — it stops at "image built and pushed to a registry." That's
intentional: this repo has no production target yet (no Kubernetes manifests, no cloud account
referenced anywhere). Add a deploy job only once there's an actual place to deploy to; a workflow
that deploys to nothing is dead weight.

---

## 4. Docker in production: how the pieces actually fit together

### 4.1 Should Prometheus/Grafana live in the app's `docker-compose.yml`, or a separate stack?

**For this repo's current stage (demo/hackathon, single-host docker-compose): keep them where they
are.** Splitting observability into a separate compose file/repo is the right call once:
- Prometheus/Grafana need to survive the app stack being torn down and recreated (e.g. during a
  deploy), or
- you're monitoring more than one app stack from one Grafana, or
- different teams own "the app" vs "the ops stack."

None of those are true yet. Moving them out now would be solving a problem this repo doesn't have
— the same "don't build for hypothetical scale" principle `CLAUDE.md` already states for the app
code applies to the ops tooling around it.

**The one thing worth doing now regardless:** give Prometheus and Grafana their own named volumes
(already done — `pramaan-prometheus-data`, `pramaan-grafana-data` in `docker-compose.yml`) so
`docker compose down` (without `-v`) doesn't wipe dashboards/metrics history. Already correct in
this repo — nothing to change here, just confirming it.

### 4.2 Multi-environment compose (dev / staging / prod)

Today there's one `docker-compose.yml` and one `.env.example` per service — fine for local dev,
risky once there's a real staging/prod target, because things that should differ (replica counts,
log verbosity, whether Anvil's local test chain is even present, image tags vs `build:`) have
nowhere else to live. Docker Compose's own **override file** mechanism solves this without a new
tool:

```
docker-compose.yml           # base: all services, as today
docker-compose.override.yml  # auto-loaded in dev (git-ignored if it has local tweaks)
docker-compose.prod.yml       # explicit: pinned image tags instead of build:, no Anvil/local chain
```

Dev (today's behavior, unchanged):
```bash
docker compose up -d --build
```

A "prod-like" run uses the base file *plus* an override, merged by Compose:
```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

`docker-compose.prod.yml` would, concretely for this repo:
- Replace each service's `build:` with `image: ghcr.io/<repo>/<service>:<tag>` (the image the CI
  workflow in §3.2 just pushed) — prod should run a known, tagged artifact, not rebuild from
  source.
- Drop the `anvil` + `ledger-deploy` services entirely and instead set `CHAIN_RPC_URL` to a real
  chain per LEDGER.md's own production guidance (Polygon Amoy for a demo, a permissioned
  Hyperledger Besu network for real government data) — Anvil is explicitly a *local* dev chain.
- Set tighter `WEB_CONCURRENCY`/replica counts per the measured load, instead of the dev defaults.

This is additive — nothing above requires rewriting the existing `docker-compose.yml`, only
splitting out the parts that should legitimately differ by environment.

---

# Part 2 — Docker build optimization

**The question this part answers:** "If I only change a line of Python, does Docker rebuild the
whole image (re-downloading PyTorch, DeepFace weights, PaddleOCR, etc.) or just the small bit
that changed?"

**Short answer for this repo today: mostly, it's already right.** All 5 Dockerfiles
(`services/ocr-consistency-check`, `visual-image-forensics`, `biometric-matching`,
`risk-scoring-engine`, `frontend`) already put `COPY requirements.txt .` → install → `COPY . .`
in that order, which is the one rule that matters most. This part explains *why* that works,
closes the gaps that remain, and tells you exactly what to change.

## Apply-this-now checklist (ordered by effort : impact)

| # | Change | Status | Effort | Impact |
|---|---|---|---|---|
| 1 | Add a pip **BuildKit cache mount** to `ocr-consistency-check`, `visual-image-forensics`, `risk-scoring-engine` (biometric-matching already had one) | ✅ Done | 1 line each | Large — re-installs after a `requirements.txt` change go from "re-download everything from PyPI" to "re-link from local cache", especially huge for `paddlepaddle`/`torch` wheels (100s of MB) |
| 2 | Pre-bake PaddleOCR's models into `ocr-consistency-check` at build time | ✅ Done, verified live | ~5 lines | Large — confirmed by actually running it: startup went from 60+s cold-downloading from HuggingFace to ~4s, and removes a dependency on HuggingFace being reachable at container start |
| 3 | Move the 41MB `services/visual-image-forensics/models/sidtd_efficientnet_b3.pth` checkpoint into its **own `COPY` layer**, before `COPY . .` | ✅ Done | 1 line | Medium — stops a 41MB layer re-hash/re-copy on every code-only change to that service |
| 4 | Same for `services/ocr-consistency-check/tessdata/` (8.5MB of language packs) | ✅ Done | 1 line | Small-medium — same mechanism, smaller payoff |
| 5 | Add `type=gha` BuildKit cache export/import to the CI workflow — see [Part 1 §3.2](#32-only-buildingpushing-images-for-services-that-actually-changed) | Not yet done (no CI exists yet) | a few lines in the workflow, not the Dockerfile | Large for CI specifically — local `docker compose build` already reuses layers from disk; CI runners start empty every time unless told to pull a cache |
| 6 | Multi-stage builds | Skipped on purpose | — | **See "Why not multi-stage builds" below** |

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

A second, independent failure hit the same day: this repo lives on an external **exFAT** drive,
and macOS's AppleDouble sidecar files (`._Dockerfile`, etc. — exFAT has no native xattr support,
so macOS stores extended attributes in these shadow files) made Docker's build-context reader
fail outright with `failed to xattr ...: operation not permitted`. Fixed by deleting them,
excluding `._*` in `.gitignore`, and disabling Spotlight indexing on the drive (`mdutil -i off`)
since Spotlight was what kept regenerating them.

**Fixes applied in this repo:**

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
3. **Clean `._*` files before building, on this drive specifically**: `find . -name '._*'
   -not -path './.git/*' -delete` right before a build, if they reappear.

None of this is Docker-specific advice — it's the same bandwidth-contention and exFAT-quirks
problem you'd hit on any constrained link or external drive — but it's worth stating plainly
here because these are the failures actually most likely to bite on a real machine, more than
any layer-ordering subtlety below.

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

- `services/ocr-consistency-check/Dockerfile` — correct order ✅
- `services/visual-image-forensics/Dockerfile` — correct order ✅
- `services/biometric-matching/Dockerfile` — correct order ✅ (plus more, see §2)
- `services/risk-scoring-engine/Dockerfile` — correct order ✅
- `frontend/Dockerfile` (`COPY package*.json .` → `npm install` → `COPY . .`) — correct order ✅

So there is no reordering to do. The remaining gaps are about what happens *inside* the
"re-run from scratch" case (when `requirements.txt` genuinely does change), and about large
binary assets sitting inside the `COPY . .` layer.

## 2. BuildKit cache mounts — now on all 4 Python services

Layer caching (§1) only helps when the *layer's inputs didn't change at all*. The moment
`requirements.txt` itself changes — add one package, bump one version — the whole
`pip install` layer reruns, and by default that means every wheel is re-downloaded from PyPI,
even the 99 packages that didn't change. A **BuildKit cache mount** fixes this differently: it
gives the `RUN` step a persistent scratch directory *outside the image* (so it doesn't bloat the
image or get shipped), that survives across builds regardless of layer-cache hits or misses.
pip's own download cache lives there — unchanged wheels come from local disk instead of the
network.

All 4 Python services now do this correctly:
```dockerfile
# syntax=docker/dockerfile:1
...
COPY requirements.txt .
ENV PIP_DEFAULT_TIMEOUT=100
RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt
```
Note the `--no-cache-dir` flag (present in the original 3 of 4) was **removed** — that flag
tells pip to not keep a cache at all, which defeats the mount. If you add a cache mount, remove
`--no-cache-dir` in the same edit, or the mount sits there empty.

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
layer-cache export, covered in [Part 1 §3.2](#32-only-buildingpushing-images-for-services-that-actually-changed)
— the two are complementary: cache mounts speed up *local* rebuilds, `--cache-from/--cache-to`
speeds up *CI* rebuilds).

## 2.5 PaddleOCR's own models weren't baked in either — confirmed by actually running the stack

Verified live, not just by reading code: on first `docker compose up`, `ocr-consistency-check`
took 60+ seconds to become healthy and its logs showed it cold-downloading
`PP-OCRv6_small_det`/`PP-OCRv6_small_rec` from HuggingFace — the exact same race/slow-startup
class of bug the DeepFace fix below already solved for `biometric-matching`, just not applied
here yet. On a slow connection this is also exactly the kind of download that can hit the §0
timeout problem.

Fixed the same way as DeepFace — added to `services/ocr-consistency-check/Dockerfile`, right
after `pip install`:
```dockerfile
RUN FLAGS_use_mkldnn=0 FLAGS_enable_pir_api=0 python -c "\
from paddleocr import PaddleOCR; \
PaddleOCR(text_detection_model_name='PP-OCRv6_small_det', text_recognition_model_name='PP-OCRv6_small_rec', \
enable_mkldnn=False, use_doc_unwarping=False, use_doc_orientation_classify=False, use_textline_orientation=False)"
```
(the kwargs must exactly match `ocr_engine.py`'s `OCREngine._initialize()` — if that function's
init args ever change, this line needs to change with it, or the build-time download won't
match what's requested at runtime and it'll just re-download anyway.)

Re-verified after the fix: the same container restart initialized PaddleOCR in ~4 seconds with
zero HTTP requests to huggingface.co in the logs.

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
re-downloads them" problem. The problem was narrower: because they live inside the same tree as
`main.py`, every code-only change used to re-copy and re-hash those bytes as part of the
single `COPY . .` layer, even though the model/language-pack bytes themselves didn't change.
Now fixed — both get their own `COPY` line *before* the general `COPY . .`:

`services/visual-image-forensics/Dockerfile`:
```dockerfile
COPY models/ ./models/
COPY . .
```

`services/ocr-consistency-check/Dockerfile`:
```dockerfile
COPY tessdata/ ./tessdata/
COPY . .
```

## 4. `.dockerignore` — already correct, nothing to do

Checked all 5: `services/ocr-consistency-check/.dockerignore`,
`services/visual-image-forensics/.dockerignore`, `services/biometric-matching/.dockerignore`,
`services/risk-scoring-engine/.dockerignore`, `frontend/.dockerignore`. All exclude `.env`,
`.git`, `__pycache__/`, `*.pyc`, and the macOS `._*` AppleDouble files this exFAT-drive repo
produces. The Python services also exclude `.venv/`/`venv/`, the frontend excludes
`node_modules/`/`dist/`. Nothing missing — no change needed.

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

---

## What this doc does not cover

- Distributed tracing, a task queue, an API gateway, GPU inference — already researched and
  deliberately deferred in [`PRODUCTION_IMPROVEMENTS.md`](../PRODUCTION_IMPROVEMENTS.md); this
  doc doesn't re-litigate those calls.
- Upload/file-parsing security hardening — that's [`SECURITY.md`](../SECURITY.md)'s job.
