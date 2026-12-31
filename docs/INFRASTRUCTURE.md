# Infrastructure — observability, CI/CD, Docker build optimization, and Kubernetes

Operation PRAMAN already has the *skeleton* of an observability stack (Prometheus + Grafana in
`docker-compose.yml`), working Dockerfiles for all 5 services, and nothing for CI/CD or
Kubernetes. This doc is the concrete, copy-pasteable path from "skeleton" to "actually catches
problems before a human does, builds fast, and is ready to move to a real cluster when the time
comes," written for someone who has never run Prometheus, GitHub Actions, tuned a Dockerfile, or
written a Kubernetes manifest before.

For what's already decided and deferred on the app-architecture side (task queues, tracing,
GPU, API gateway), see [`PRODUCTION_IMPROVEMENTS.md`](../PRODUCTION_IMPROVEMENTS.md) — this doc
doesn't repeat that one. For upload/file-parsing security, see [`SECURITY.md`](../SECURITY.md) —
nothing below reintroduces a risk it warns about.

## If you only do 5 things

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
5. **Before touching Kubernetes at all, read [Part 3 §4's Milvus Lite flag](#4-statefulsets-vs-deployments-for-postgresredis--and-the-milvus-lite-flag).**
   `biometric-matching` cannot safely run more than 1 replica today — its face-vector store is a
   single embedded file, not a server. This is the one finding in Part 3 that isn't just a YAML
   choice; get it wrong and face-matching silently breaks under any horizontal scaling.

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

# Part 3 — Kubernetes

The manifests below are also realized as actual files under [`k8s/`](../k8s/) at the repo root
— see [`k8s/README.md`](../k8s/README.md) for the full file list. The YAML in this section
explains *why*; the files in `k8s/` are the thing you'd actually `kubectl apply`.

**Should this repo be on Kubernetes at all right now? Not yet — and that's not a cop-out, here's
the actual reasoning.** This is a 4-microservice FastAPI hackathon/demo project (SIH26188), one
team, one `docker-compose.yml`, running on what reads like a single host or a laptop for demos.
Kubernetes' entire value proposition — scheduling across a fleet of nodes, self-healing across
node failure, rolling updates with zero downtime for paying traffic, horizontal autoscaling under
real load — doesn't exist yet when:

- There's no fleet: compose already runs everything fine on one Docker host.
- There's no real traffic pattern to autoscale against (SIH is a hackathon submission + demo).
- `biometric-matching`'s Milvus Lite is a **local embedded file** (see §4 below) — the single
  biggest architectural blocker to horizontal scaling isn't solved by moving to k8s, it's made
  worse (multiple pods on different nodes can't even share the file the way multiple compose
  containers on one host theoretically could if they mounted the same volume).
- The team almost certainly doesn't have a Kubernetes cluster lying around, and the research,
  YAML-authoring, and debugging tax (DNS-not-resolving, ImagePullBackOff, CrashLoopBackOff, probe
  misconfiguration) is real cost for a project at this stage.

Per the official Kubernetes docs' own framing ("Learn Kubernetes Basics" / "About Kubernetes"),
k8s earns its complexity when you need multi-node scheduling, workload portability across
clouds/on-prem, self-healing at scale, and declarative rollout control across many services and
many replicas — none of which is this repo's current problem. The honest read:
`docker-compose.yml` plus the `docker-compose.prod.yml` override pattern in Part 1 §4.2 above
gets PRAMAN to a believable "staging" story without any of this.

**When it would become the right call:** once PRAMAN is deployed for real pilot/production use by
an actual department — genuine concurrent load across the 4 detection services, a need to run
across multiple machines/AZs for availability, and (per LEDGER.md's own production guidance) a
move off Anvil to a permissioned Besu network that itself usually runs as a small
k8s-or-similar-managed cluster of validator nodes run by different organizations. At that point
the manifests below are the starting point — written now so they're ready, not because they're
needed today. §11's pragmatic recommendation gives the concrete "adopt it like this, when" answer.

## 1. Workload inventory (what `docker-compose.yml` actually runs)

| Compose service | k8s workload kind | Why |
|---|---|---|
| `ocr-consistency-check` | Deployment | stateless HTTP API, horizontally scalable |
| `visual-image-forensics` | Deployment | stateless HTTP API |
| `biometric-matching` | Deployment **but capped at 1 replica today** | stateless HTTP API *except* for its embedded Milvus Lite file — see §4's flag |
| `risk-scoring-engine` | Deployment | stateless HTTP API; already Redis-backed for cross-instance state (`store.py`), so this is the one service in the repo *actually* designed for N replicas |
| `frontend` | Deployment | static Vite build served by its own server; stateless |
| `postgres` | StatefulSet (or managed service — see §4) | needs stable storage identity |
| `redis` | StatefulSet (or managed service — see §4) | needs stable storage identity (though as pure cache it's more tolerant of loss) |
| `anvil` | **Do not containerize as-is for anything beyond dev/demo** — see §6 | local-only test chain per LEDGER.md |
| `ledger-deploy` | Job | one-shot, runs to completion, exits — see §6 |
| `prometheus` / `grafana` | covered in Part 1 — in k8s these are normally the `kube-prometheus-stack` Helm chart, not hand-written manifests (see §10) | |

## 2. Core manifests per service

### 2.1 Health probes — what each service actually exposes

Checked each service's `main.py` directly:

- All 4 backend services expose **`/metrics`** (Prometheus text format via the metrics
  middleware every service's `main.py` sets up) — this responds 200 as long as the process is up
  and serving HTTP, so it's usable as a liveness/readiness check even though it's not a dedicated
  health endpoint.
- **`risk-scoring-engine` is the only one with a dedicated `GET /health`** (`main.py` line 308).
- `ocr-consistency-check`, `visual-image-forensics`, `biometric-matching` have **no dedicated
  `/health`** — only `/metrics`. Use `/metrics` as the probe path for those three. It's not ideal
  (it doesn't tell you if, say, the Postgres connection or the OCR/face model actually loaded —
  only that the HTTP server is alive), but it's what exists today without inventing a new
  endpoint this research wasn't asked to add.

### 2.2 Resource requests/limits — real numbers per service, from what each actually does

None of this is in `docker-compose.yml` today (no `mem_limit`/`cpus`/`deploy.resources` —
`SECURITY.md` already flags this as an open gap). Kubernetes *requires* you to confront this
because `resources.requests`/`limits` on every container is how the scheduler and the
OOM-killer work at all — there's no implicit "whatever the host has" fallback the way bare
Docker allows.

Sizing basis, read from each service's own Dockerfile/requirements:

- **`risk-scoring-engine`**: no ML inference, pure FastAPI + Postgres/Redis + web3 calls
  (`chain.py`) + Merkle hashing (stdlib). Lightest of the 4.
- **`ocr-consistency-check`**: PaddleOCR (`PP-OCRv6_small_det`/`_rec`, pre-baked per Dockerfile)
  + Tesseract fallback. Moderate CPU, moderate memory for loaded OCR models.
- **`visual-image-forensics`**: torch/torchvision-based. CPU/memory for CNN inference on
  uploaded images.
- **`biometric-matching`**: DeepFace (RetinaFace detector + ArcFace embedding + Fasnet
  anti-spoofing, all pre-baked) — the heaviest of the 4; memory scales with isolated worker-process
  count (`inference_pool.py`). Also runs Milvus Lite in-process.

Suggested starting requests/limits (CPU in millicores, memory in Mi — **first-pass estimates to
iterate on with real load testing, not measured numbers**):

| Service | requests.cpu | requests.memory | limits.cpu | limits.memory |
|---|---|---|---|---|
| `risk-scoring-engine` | 250m | 256Mi | 500m | 512Mi |
| `ocr-consistency-check` | 500m | 1Gi | 1000m | 2Gi |
| `visual-image-forensics` | 500m | 1Gi | 1000m | 2Gi |
| `biometric-matching` | 1000m | 2Gi | 2000m | 4Gi |
| `frontend` | 100m | 128Mi | 250m | 256Mi |

Each Dockerfile defaults `WEB_CONCURRENCY=2` (risk-scoring-engine, ocr, forensics; biometric is
pinned to `1` — see §4). Each extra uvicorn worker is roughly another full copy of that service's
loaded models in memory — multiply the memory estimate above by `WEB_CONCURRENCY` when sizing for
real; this table assumes the compose defaults.

### 2.3 Full example: `risk-scoring-engine` (Deployment + Service, complete and runnable)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: risk-scoring-engine
  namespace: praman
  labels:
    app: risk-scoring-engine
spec:
  replicas: 2   # safe to run >1 — store.py's pending/result state lives in Redis, not an
                # in-process dict (per the Dockerfile's own comment on WEB_CONCURRENCY)
  selector:
    matchLabels:
      app: risk-scoring-engine
  template:
    metadata:
      labels:
        app: risk-scoring-engine
      annotations:
        prometheus.io/scrape: "true"   # see §10 — kubernetes_sd_configs picks this up
        prometheus.io/port: "8004"
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
      containers:
        - name: risk-scoring-engine
          image: ghcr.io/<org>/praman-risk-scoring-engine:latest   # built from
                                                                     # services/risk-scoring-engine/Dockerfile
          ports:
            - containerPort: 8004
          env:
            - name: POSTGRES_HOST
              value: postgres
            - name: REDIS_URL
              value: redis://redis:6379/0
            - name: CHAIN_RPC_URL
              value: http://anvil:8545   # dev/demo only — see §6; production points this at
                                          # Polygon Amoy or a permissioned Besu RPC endpoint
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef: { name: praman-secrets, key: postgres-password }
            - name: RISK_TOKEN_OCR
              valueFrom:
                secretKeyRef: { name: praman-secrets, key: risk-token-ocr }
            - name: RISK_TOKEN_FORENSICS
              valueFrom:
                secretKeyRef: { name: praman-secrets, key: risk-token-forensics }
            - name: RISK_TOKEN_BIOMETRIC
              valueFrom:
                secretKeyRef: { name: praman-secrets, key: risk-token-biometric }
            - name: ANCHOR_PRIVATE_KEY
              valueFrom:
                secretKeyRef: { name: praman-secrets, key: anchor-private-key }
          resources:
            requests: { cpu: 250m, memory: 256Mi }
            limits: { cpu: 500m, memory: 512Mi }
          readinessProbe:
            httpGet: { path: /health, port: 8004 }
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet: { path: /health, port: 8004 }
            initialDelaySeconds: 15
            periodSeconds: 20
---
apiVersion: v1
kind: Service
metadata:
  name: risk-scoring-engine
  namespace: praman
spec:
  selector:
    app: risk-scoring-engine
  ports:
    - port: 8004
      targetPort: 8004
  type: ClusterIP
```

This is the simplest of the 4 because it has a real `/health` endpoint and no heavy ML model to
warm up, matching why it was picked as the representative example.

### 2.4 Deltas for the other 3 backend services + frontend

| Service | Probe path | replicas | requests (cpu/mem) | limits (cpu/mem) | Extra env (beyond POSTGRES/REDIS/RISK_ENGINE_URL) | Notes |
|---|---|---|---|---|---|---|
| `ocr-consistency-check` | `/metrics` (no dedicated health route) | 2 | 500m / 1Gi | 1000m / 2Gi | `EVIDENCE_KEY` (Secret), `EVIDENCE_DIR=/data/evidence`, `UIDAI_CERT_DIR`, `RISK_ENGINE_TOKEN` (Secret) | Needs the shared `pramaan-evidence` volume mounted |
| `visual-image-forensics` | `/metrics` | 2 | 500m / 1Gi | 1000m / 2Gi | `RISK_ENGINE_TOKEN` (Secret), `SCREEN_RATE_LIMIT` | No persistent volume needed — stateless beyond Redis-backed rate limiting |
| `biometric-matching` | `/metrics` | **1 — do not scale past 1 without resolving the Milvus Lite file-lock issue, see §4** | 1000m / 2Gi | 2000m / 4Gi | `EVIDENCE_KEY` (Secret), `EVIDENCE_DIR=/data/evidence`, `RISK_ENGINE_TOKEN` (Secret), `WEB_CONCURRENCY=1` (compose already pins this — Milvus Lite file-locks, so even within one pod only 1 worker can hold the lock) | Mounts same `pramaan-evidence` volume as OCR (selfies) |
| `frontend` | `/` (static server — a plain TCP or `GET /` probe is enough) | 2 | 100m / 128Mi | 250m / 256Mi | `VITE_*_SERVICE_URL` — **build-time baked, not runtime env**, see §5 | No backend secrets at all — it's a static bundle |

## 3. ConfigMaps vs Secrets

Classification, checked against each service's actual `.env.example`:

**Secrets (must not be plain ConfigMap values):**
- `POSTGRES_PASSWORD` (shared by ocr-consistency-check, biometric-matching, risk-scoring-engine,
  postgres itself)
- `RISK_ENGINE_TOKEN` (each of the 3 detection modules' copy) / `RISK_TOKEN_OCR` /
  `RISK_TOKEN_FORENSICS` / `RISK_TOKEN_BIOMETRIC` (risk-scoring-engine's matching slots) — per
  `auth.py` and README's auth-token setup section, each module's `RISK_ENGINE_TOKEN` must
  **equal** the risk engine's corresponding `RISK_TOKEN_*`, so these are 4 separate secret values
  that have to land in 4 different pods consistently
- `EVIDENCE_KEY` (ocr-consistency-check + biometric-matching — same value, encrypts uploaded
  evidence at rest per `evidence.py`; losing it loses every stored file)
- `ANCHOR_PRIVATE_KEY` (risk-scoring-engine — per LEDGER.md, "the crown jewel"; anyone holding it
  can anchor forged batches going forward)

**Plain config (ConfigMap, or just inline env in the manifest):**
- `PORT`, `LOG_LEVEL`, `OCR_ENGINE`, `USE_ANGLE_CLS`, `ENABLE_MKLDNN`, `CPU_THREADS`, `OCR_LANG`
- `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DB`, `POSTGRES_USER` (the username isn't secret;
  only the password is)
- `REDIS_URL` (no auth in this repo's Redis setup, so it's not a secret — just a DNS name)
- `SCREEN_RATE_LIMIT`, `INFERENCE_WORKERS`, `WEB_CONCURRENCY`
- `CHAIN_RPC_URL`, `CHAIN_EXPLORER_URL`, `ANCHOR_CONTRACT_ADDRESS`, `ANCHOR_INTERVAL_SECONDS`,
  `ANCHOR_MAX_BATCH`, `ANCHOR_CONFIRMATIONS` (the *address* and tuning knobs aren't secret — the
  deploy key is)
- `RISK_SESSION_TTL_SECONDS`, `UIDAI_CERT_DIR`, `NP_CITIZENSHIP_REQUIRE_REVIEW`,
  `PADDLE_RETRY_AFTER_SECONDS`

Concrete `Secret` manifest (values shown with placeholders — never commit real values, same rule
as this repo's own `.env.example` convention):

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: praman-secrets
  namespace: praman
type: Opaque
stringData:   # stringData lets you write plaintext here; k8s stores it base64-encoded
  postgres-password: "changeme-generate-a-real-one"
  risk-token-ocr: "change-me-to-a-long-random-token-shared-with-risk-engine"
  risk-token-forensics: "change-me-to-a-long-random-token-shared-with-risk-engine"
  risk-token-biometric: "change-me-to-a-long-random-token-shared-with-risk-engine"
  evidence-key: ""   # base64 of 32 random bytes — see evidence.py's own generation command
  anchor-private-key: "0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80"
    # ^ this exact value is Anvil's PUBLIC dev account #0 (known to everyone, local-chain-only,
    # chain id 31337 only) — swap for a real funded key before pointing CHAIN_RPC_URL anywhere else
```

Or imperatively, matching the repo's existing "generate with a one-liner" style:

```bash
kubectl create secret generic praman-secrets -n praman \
  --from-literal=postgres-password="$(openssl rand -base64 24)" \
  --from-literal=risk-token-ocr="$(python3 -c 'import secrets; print(secrets.token_urlsafe(36))')" \
  --from-literal=risk-token-forensics="$(python3 -c 'import secrets; print(secrets.token_urlsafe(36))')" \
  --from-literal=risk-token-biometric="$(python3 -c 'import secrets; print(secrets.token_urlsafe(36))')" \
  --from-literal=evidence-key="$(python3 -c 'import base64,os; print(base64.b64encode(os.urandom(32)).decode())')" \
  --from-literal=anchor-private-key="0xYOUR_FUNDED_KEY_HERE"
```

**Important same-value constraint to get right across pods:** `RISK_TOKEN_OCR`
(risk-scoring-engine's env) and `RISK_ENGINE_TOKEN` (ocr-consistency-check's env) must be the
*identical string* — same for forensics and biometric's slots. Reference the **same** Secret key
from both Deployments' `env[].valueFrom.secretKeyRef` rather than generating independent values
per service, or the modules' results silently stop reaching the risk engine (per `auth.py`: "None
set = every module write is refused (503)"). §8 below covers the deeper secrets-management story
(rotation, ESO, Vault/KMS) — this section only classifies what's secret vs what isn't.

## 4. StatefulSets vs Deployments for Postgres/Redis — and the Milvus Lite flag

**Recommendation for this repo's actual scale: don't self-host either in k8s at all — use a
managed Postgres and managed Redis once this is a real deployment, and only reach for
StatefulSet+PVC if there's a hard requirement to stay self-hosted** (data residency for
government use, no cloud-managed-DB budget, etc.) — which, given this is a government
identity-screening system (DPDP Act referenced directly in LEDGER.md), is plausible, so both
paths are documented.

**If self-hosting (StatefulSet + PVC) — e.g. for data-residency reasons:**

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: praman
spec:
  serviceName: postgres
  replicas: 1   # single primary — no read replica/HA setup in this repo today; that's a
                # separate, larger decision (Patroni/pgpool) this doc isn't scoping
  selector:
    matchLabels: { app: postgres }
  template:
    metadata:
      labels: { app: postgres }
    spec:
      containers:
        - name: postgres
          image: postgres:16-alpine   # same tag docker-compose.yml already pins
          ports: [{ containerPort: 5432 }]
          env:
            - name: POSTGRES_DB
              value: postgres
            - name: POSTGRES_USER
              value: postgres
            - name: POSTGRES_PASSWORD
              valueFrom: { secretKeyRef: { name: praman-secrets, key: postgres-password } }
          volumeMounts:
            - { name: data, mountPath: /var/lib/postgresql/data }
          readinessProbe:
            exec: { command: ["pg_isready", "-U", "postgres"] }   # same check compose's healthcheck uses
            periodSeconds: 5
  volumeClaimTemplates:
    - metadata: { name: data }
      spec:
        accessModes: ["ReadWriteOnce"]
        resources: { requests: { storage: 10Gi } }
```

A matching **headless Service** (`clusterIP: None`) gives StatefulSet pods their stable DNS
identity — but since this repo runs a single Postgres instance (not clustered/sharded; each of
the 3 services self-provisions its own tables on connect per `db.py`), a plain headless Service
pointing `POSTGRES_HOST=postgres` at the one pod is enough. Same StatefulSet+PVC shape applies to
`redis`, minus the password (this repo's Redis has no auth configured).

**Why managed is the better recommendation anyway:** Kubernetes does not make running a database
*safer* — it still requires you to handle backups, failover, patching, and storage performance
yourself; a managed service does that for you. For a small-team project, self-hosting Postgres in
k8s is extra operational surface with no benefit unless data residency forces it.

**Milvus Lite — explicit confidence flag, verified against the actual code and corroborated by
web research, not an assumption.** Read `vector_db.py` directly. Confirmed: `biometric-matching`'s
face-vector search is **not** a separate Milvus server — it's
`MilvusClient(uri="/data/evidence/milvus_faces.db")`, i.e. Milvus Lite, an embedded, local,
file-based vector store (same shape as SQLite) living inside the `pramaan-evidence` volume. This
is a single file one process locks, and the compose file's own comment on `WEB_CONCURRENCY=1` for
this service already says why: "Milvus Lite ... file-locks its db — only one process can hold it
... leaves one uvicorn worker permanently unable to connect, silently no-op'ing blacklist checks
on that worker."

A follow-up web search corroborates this from outside the repo: Milvus Lite's own packaging docs
describe it creating a **file lock on startup to prevent concurrent access**, and a Zilliz
vector-database deployment-mode writeup states plainly that "the embedded `.db` file mode doesn't
support concurrent access from multiple processes" — Milvus Lite is positioned for
prototyping/notebooks/tests only, with Milvus Standalone or Distributed as the multi-process/
production path.

**This is the single most important "don't just lift-and-shift" finding in this whole research —
it's a real architectural constraint, not a YAML detail.** Running `biometric-matching` at
`replicas: 2+` in Kubernetes would very likely reproduce that same silent-no-op failure mode
across pods, possibly worse (different pods could schedule onto different nodes with no shared
filesystem at all unless the PVC is `ReadWriteMany`, which most default storage classes don't
support). **Verify before scaling this service past 1 replica:** either (a) keep
`biometric-matching` pinned to `replicas: 1` indefinitely (acceptable for current scale, but a
real single point of failure and no horizontal throughput for production), or (b) migrate to a
real Milvus server deployment (Milvus's own k8s Helm chart / Milvus Operator) or a different
vector DB so multiple pods can share one backing store.

## 5. Frontend + Ingress — the real constraint, not "just use Service DNS"

Confirmed from `frontend/.env.example` and `frontend/src/lib/riskEngine.ts` /
`submitScreening.ts`: the frontend reads `VITE_OCR_SERVICE_URL`, `VITE_FORENSICS_SERVICE_URL`,
`VITE_BIOMETRIC_SERVICE_URL`, `VITE_RISK_SERVICE_URL` via `import.meta.env.VITE_*`. **Vite env
vars are baked into the static JS bundle at build time** — they are not read at container
runtime. The code that runs is literally the browser's own JavaScript, executing on the end
user's machine, not inside the cluster.

This means the naive "just point `VITE_RISK_SERVICE_URL` at `http://risk-scoring-engine:8004`
(the Service DNS name)" **does not work**: that hostname only resolves inside the cluster's
internal DNS (CoreDNS) — a browser on someone's laptop has no route to it and no way to resolve
it at all. This isn't a Kubernetes-specific problem either — the same issue exists with Docker
Compose's service names, which is exactly why `docker-compose.yml`'s
`RISK_ENGINE_URL=http://risk-scoring-engine:8004` only appears on the *backend* services calling
each other, never on the frontend, which instead gets `VITE_*_SERVICE_URL=http://localhost:800X`
for the browser to hit directly.

**Two correct fixes, in order of fit for this repo:**

1. **Ingress with path-based routing, frontend rewrites its own calls to relative paths.** Put an
   Ingress controller (nginx-ingress or similar) in front of the cluster; route `/api/ocr/*` →
   `ocr-consistency-check:8001`, `/api/forensics/*` → `visual-image-forensics:8002`,
   `/api/biometric/*` → `biometric-matching:8003`, `/api/risk/*` → `risk-scoring-engine:8004`, and
   `/` → `frontend`. Then set the `VITE_*` build-time env vars to **relative paths**
   (`/api/ocr`, etc.) instead of absolute `http://localhost:800X` URLs. The browser's requests go
   back to whatever origin served the page, and the Ingress controller does the internal routing
   server-side, where cluster DNS actually resolves. This needs a one-time code change to how the
   4 URLs are constructed/consumed if the current code assumes full origins with CORS rather than
   same-origin relative paths.
   ```yaml
   apiVersion: networking.k8s.io/v1
   kind: Ingress
   metadata:
     name: praman-ingress
     namespace: praman
     annotations:
       nginx.ingress.kubernetes.io/rewrite-target: /$2
   spec:
     ingressClassName: nginx
     rules:
       - http:
           paths:
             - path: /api/risk(/|$)(.*)
               pathType: ImplementationSpecific
               backend: { service: { name: risk-scoring-engine, port: { number: 8004 } } }
             - path: /api/ocr(/|$)(.*)
               pathType: ImplementationSpecific
               backend: { service: { name: ocr-consistency-check, port: { number: 8001 } } }
             - path: /api/forensics(/|$)(.*)
               pathType: ImplementationSpecific
               backend: { service: { name: visual-image-forensics, port: { number: 8002 } } }
             - path: /api/biometric(/|$)(.*)
               pathType: ImplementationSpecific
               backend: { service: { name: biometric-matching, port: { number: 8003 } } }
             - path: /
               pathType: Prefix
               backend: { service: { name: frontend, port: { number: 3000 } } }
   ```
2. **Reverse-proxy sidecar/nginx inside the frontend pod** (if changing the frontend's URL
   construction is out of scope right now): ship a small nginx config alongside the built static
   files that proxies `/api/*` paths to the backend Services by their in-cluster DNS names, and
   keep the frontend code pointed at those same relative `/api/*` paths. Functionally the same
   fix as option 1, just with the proxying logic living in the frontend's own pod instead of a
   cluster-wide Ingress controller.

Either way, **this is not optional** — without one of these two, the frontend literally cannot
reach the backend services once they're behind ClusterIP Services, because ClusterIP + cluster
DNS is deliberately not reachable from outside the cluster, which includes the user's own browser
even though the browser loaded its page *from* the cluster.

## 6. What NOT to containerize as-is

- **`anvil`**: LEDGER.md is explicit that this is a **dev-only** local EVM test chain
  (production should use Polygon Amoy or a permissioned Hyperledger Besu network run by multiple
  organisations, or MeitY's Vishvasya/NBF blockchain-as-a-service). Don't write a k8s Deployment
  for `anvil` intended for production use. For k8s dev/demo parity it's fine as a small
  Deployment purely to mirror what compose does locally; just don't let it leak into any "prod"
  overlay, the same way Part 1 §4.2 already says to drop it from `docker-compose.prod.yml`.
- **`ledger-deploy` → Kubernetes Job, not a Deployment.** `ledger-deploy` runs
  `python deploy_contract.py`, deploys the contract if it isn't already at
  `ANCHOR_CONTRACT_ADDRESS`, and **exits** (`restart: "no"` in compose, and
  `risk-scoring-engine`'s own `depends_on: ledger-deploy: condition: service_completed_successfully`
  proves it's designed to run-once-then-finish). A Deployment's whole model is "keep N replicas
  running forever, restart on crash" — applying that to a program that's *supposed* to exit 0
  means Kubernetes would keep relaunching it forever. A `Job` is k8s's primitive for "run this to
  completion, succeed or retry up to a limit, then stop":
  ```yaml
  apiVersion: batch/v1
  kind: Job
  metadata:
    name: ledger-deploy
    namespace: praman
  spec:
    backoffLimit: 3
    template:
      spec:
        restartPolicy: OnFailure
        containers:
          - name: ledger-deploy
            image: ghcr.io/<org>/praman-risk-scoring-engine:latest   # same image as
                                                                       # risk-scoring-engine
            command: ["python", "deploy_contract.py"]
            env:
              - name: CHAIN_RPC_URL
                value: http://anvil:8545
              - name: ANCHOR_PRIVATE_KEY
                valueFrom: { secretKeyRef: { name: praman-secrets, key: anchor-private-key } }
  ```
  And `risk-scoring-engine`'s Deployment needs an **init container** replicating compose's
  `depends_on: condition: service_completed_successfully` — k8s has no native "wait for this Job
  to finish" dependency between a Job and a Deployment the way Compose does. The common pattern is
  an `initContainers` entry that waits (e.g. `kubectl wait --for=condition=complete
  job/ledger-deploy` logic, or a small wait-loop script) before the main container starts —
  flagging this as a real gap to solve, since Jobs and Deployments have no built-in ordering
  primitive between them.

## 7. CI/CD to a cluster: extend `build-and-push.yml`, don't reach for GitOps yet

**What already exists** (Part 1 §3.2): `build-and-push.yml` already uses `dorny/paths-filter` to
build/push only the services that changed, tags each image `ghcr.io/<repo>/<service>:<sha>`, and
stops at "image pushed to GHCR" — Part 1 §3.3 explicitly says a deploy step was skipped because
there was no cluster to deploy to. Once there is one, the natural next step is adding a `deploy`
job to that *same* workflow, not a new system.

### The simplest thing that works: `kubectl set image` in the existing workflow

```yaml
  deploy:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: azure/setup-kubectl@v4
      - name: Configure kubeconfig
        run: |
          mkdir -p ~/.kube
          echo "${{ secrets.KUBE_CONFIG_B64 }}" | base64 -d > ~/.kube/config
      - name: Roll out changed services
        run: |
          # one line per service that actually built this run — reuse the same
          # matrix.changed outputs build-and-push.yml already computes
          if [ "${{ needs.detect-changes.outputs.ocr }}" == "true" ]; then
            kubectl set image deployment/ocr-consistency-check \
              ocr-consistency-check=ghcr.io/${{ github.repository }}/ocr-consistency-check:${{ github.sha }} \
              -n praman
          fi
          # ...repeat per service...
          kubectl rollout status deployment/ocr-consistency-check -n praman --timeout=120s
```

This is ~15 lines added to a workflow that already exists, reuses the paths-filter output the
build job already has, and needs exactly one new secret (`KUBE_CONFIG_B64`, see §8 below for why
that secret itself is worth protecting carefully). `kubectl rollout status` makes the workflow
fail loudly if the new pods never become ready — no silent "pushed but didn't actually deploy."

### When Argo CD / Flux (GitOps) is actually justified — and why it's probably overkill here now

GitOps tooling (Argo CD, Flux) reconciles cluster state against a Git repo continuously —
catching drift, giving an audit trail of every change, letting you roll back by reverting a
commit instead of re-running a pipeline. Real value, but it's a second system to run, upgrade,
and grant cluster-admin-adjacent access to.

The consensus across multiple practitioner write-ups (2026) isn't a hard number, but points at
the same qualitative line:

- Stay with CI + `kubectl`/`helm` while: one cluster, a handful of services, deploys driven by one
  team's CI pipeline, and no recurring "why is prod different from what's in Git" drift incidents.
- Argo CD/Flux starts paying for itself once you have **multiple clusters or environments**,
  **several teams deploying independently and often**, or drift keeps recurring because changes
  bypass CI.
- The hidden cost nobody skips: someone has to run GitOps itself — upgrades, RBAC, its own
  monitoring, disaster recovery for the control plane. One source pegged the learning curve at
  ~2 weeks for a team new to it.

**For this repo specifically: overkill, and should stay that way until a concrete trigger fires.**
Operation PRAMAN today is a single team, a single demo cluster at most, 4 backend services + a
frontend, deployed by the one CI pipeline that already exists. Adding Argo CD now would be
solving a problem this repo doesn't have — the same principle `CLAUDE.md` already states for app
code ("no speculative abstraction... build for the case in front of you") applies here.
**Concrete trigger to revisit:** the day there are 2+ people regularly pushing to the same cluster
outside a single PR-merge-triggers-deploy pipeline, or 2+ environments that need to independently
reconcile and drift apart. Until then, `kubectl set image` in the existing workflow is the
correct amount of tooling.

## 8. Secrets management: Kubernetes Secrets vs a cloud secrets manager

§3 above classified *which* env vars are secrets; this section covers rotation, access control,
and the deeper story for a real deployment.

### Plain Kubernetes Secrets: what they actually give you, and don't

A Kubernetes `Secret` is base64-encoded, not encrypted, unless the cluster has **encryption at
rest** enabled for the `secrets` resource (off by default on a self-managed cluster; on by
default on most managed offerings — worth confirming per-provider, don't assume). Even encrypted
at rest, anyone with `get secrets` RBAC in that namespace can read the plaintext value straight
back out — no access-grant audit trail, no automatic rotation. That's an honest description of
the baseline, not a reason to avoid K8s Secrets entirely — they remain the final hop (every
secrets-manager integration still ends by presenting the value to the pod as a K8s Secret or
mounted file).

### The bridge pattern: cloud secrets manager + External Secrets Operator (ESO)

The standard 2026 pattern is **not** "replace Kubernetes Secrets," it's "stop hand-writing them":
a cloud secrets manager (AWS Secrets Manager, GCP Secret Manager, Vault) holds the actual value
with real encryption, access policies, and audit logging; the **External Secrets Operator** (a
cluster-side controller) reads from that backend on an interval and materializes/refreshes a
normal Kubernetes `Secret` object from it. Application code and pod specs don't change — they
still read a K8s Secret — but the value's source of truth, rotation, and access audit now live in
a real secrets manager instead of `kubectl create secret` run by hand once.

```yaml
# ExternalSecret CR — one per secret, pulls from AWS Secrets Manager into a K8s Secret
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: risk-engine-tokens
  namespace: praman
spec:
  secretStoreRef: { name: aws-secretsmanager, kind: ClusterSecretStore }
  refreshInterval: 1h
  target: { name: risk-engine-tokens }
  data:
    - secretKey: RISK_TOKEN_OCR
      remoteRef: { key: praman/risk-tokens, property: ocr }
    - secretKey: RISK_TOKEN_FORENSICS
      remoteRef: { key: praman/risk-tokens, property: forensics }
    - secretKey: RISK_TOKEN_BIOMETRIC
      remoteRef: { key: praman/risk-tokens, property: biometric }
```

This directly solves the README.md footgun: the 4 token values come from **one** secrets-manager
entry instead of 4 separately hand-copied `.env` files that can drift out of sync — the exact
failure mode README.md warns about ("leave them unset and risk-scoring-engine silently refuses
every module's result with 503").

### Recommendation: hackathon stage vs real government deployment

These need different answers, mirroring LEDGER.md's own trust-model split (Anvil/single-signer
for a demo vs a permissioned multi-org Besu network for production) — the secrets story
shouldn't be weaker than the trust model LEDGER.md already commits to.

- **Hackathon/demo stage (now):** plain Kubernetes `Secret` objects, created via
  `kubectl create secret generic --from-env-file` from each service's existing `.env`, is enough.
  One team, one cluster, no rotation requirement for a demo running a few days — introducing ESO
  + a cloud secrets manager is real infra to stand up for a problem (secret sprawl across *many*
  environments/teams) this stage doesn't have yet.
- **Real government deployment:** `ANCHOR_PRIVATE_KEY` being "the crown jewel" (LEDGER.md's own
  words) and LEDGER.md's recommendation of a **permissioned Besu network run by multiple
  organisations** makes a single plain K8s Secret for that key actively inconsistent with the
  trust model already chosen for the chain itself: if no one org should unilaterally control
  anchoring, no single org's cluster admin should be able to `kubectl get secret` the anchoring
  key either. For that stage: **Vault or a cloud KMS/HSM** holding the key such that the *signing
  operation* happens inside the KMS/HSM boundary and the raw private key material never
  materializes in a pod's environment at all — stronger than ESO syncing it into a K8s Secret,
  because ESO-into-a-Secret still means the plaintext key sits in `etcd` and in the pod's memory.
  The 4 `RISK_TOKEN_*`/`RISK_ENGINE_TOKEN` pairs and `POSTGRES_PASSWORD` are lower-stakes
  (rotatable, not "crown jewel" per LEDGER.md) and fit the ESO + cloud-secrets-manager pattern
  above without needing a full KMS/HSM signing boundary.

**Confidence note:** the ESO + cloud-secrets-manager pairing and the KMS/HSM-for-signing-keys
pattern are well-established; the specific claim that EKS/GKE/AKS enable etcd encryption-at-rest
by default should be verified per-provider before stating it as fact in a real deployment doc —
this is inferred from general knowledge, not from checking each cloud's current docs.

## 9. Autoscaling: which services benefit, and the `loky`/HPA interaction

### CPU-bound vs I/O-bound, per this repo's own code

- **`biometric-matching`** (DeepFace calls) and **`ocr-consistency-check`** (PaddleOCR calls) are
  both CPU-bound inference — `PRODUCTION_IMPROVEMENTS.md` #1 explicitly built crash isolation
  around PaddleOCR segfaulting during real CPU inference, and DeepFace model loading/inference is
  the other documented CPU-heavy path. **Only `ocr-consistency-check` actually gets an HPA below**
  — `biometric-matching` is CPU-bound too, but §4's Milvus Lite finding overrides that: it's
  pinned to `replicas: 1` and explicitly has no autoscaler, because scaling it out would break
  its face-vector store, not just add capacity.
- **`visual-image-forensics`** sits in between today (CNN inference, likely CPU-bound once its
  own TODO — GPU inference, per `PRODUCTION_IMPROVEMENTS.md`'s deferred section — is implemented)
  and should get the same HPA treatment as `ocr-consistency-check`.
- **`risk-scoring-engine`** is mostly I/O-bound orchestration — it waits on the 3 detection
  modules' pushed results, does fusion arithmetic (cheap), persists to Postgres, and runs the
  ledger's background anchoring loop. CPU utilization is the wrong scaling signal for it — a
  small fixed replica count for availability fits better than a CPU-threshold HPA.

### Concrete HPA YAML

**`biometric-matching` deliberately has no HPA here.** It's the one service in §9's CPU-bound
list that would otherwise get the same aggressive-scaling treatment as `ocr-consistency-check`
below — but §4's Milvus Lite finding overrides that: its face-vector store is a single
file-locked embedded database that cannot safely be read/written by more than one process.
Pinning `replicas: 1` (`k8s/biometric-matching.yaml`) and adding an HPA here would directly
contradict that — an HPA's entire job is to add replicas under load, which is exactly what must
not happen to this service until it's migrated to a real Milvus server deployment. Revisit this
once that migration is done, not before.

```yaml
# ocr-consistency-check: CPU-bound (PaddleOCR). Scale aggressively on CPU.
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: ocr-consistency-check
  namespace: praman
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: ocr-consistency-check }
  minReplicas: 2
  maxReplicas: 8
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 70 } }
---
# visual-image-forensics: same shape as ocr-consistency-check — CPU-bound CNN inference,
# no shared-state constraint like biometric-matching's, safe to scale the same way.
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: visual-image-forensics
  namespace: praman
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: visual-image-forensics }
  minReplicas: 2
  maxReplicas: 8
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 70 } }
---
# risk-scoring-engine: I/O-bound orchestration. Fixed low replica count for
# availability, not an aggressive CPU-driven HPA — CPU is the wrong signal here.
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: risk-scoring-engine
  namespace: praman
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: risk-scoring-engine }
  minReplicas: 2
  maxReplicas: 4
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 85 } }   # high: only scale on genuine saturation
```

This also gives the HPA its denominator for finally closing the `SECURITY.md` gap it names as
still open ("no container runs as non-root and no resource/memory limits exist anywhere today")
— an HPA with a CPU/memory *target* only means anything once the Deployment's pod spec actually
sets `resources.limits`/`resources.requests` (the §2.3 example above already includes
`securityContext.runAsNonRoot` + resource limits for this exact reason).

### Does `loky`'s worker-process pool conflict with replica-level HPA scaling?

**No — they complement each other and operate at different layers, but there is a real
resource-accounting gotcha to watch.** Per `PRODUCTION_IMPROVEMENTS.md` #1, `loky`'s
`get_reusable_executor()` runs each inference call in its own **worker process** inside one
container — crash isolation *within a pod*. HPA adds or removes **whole pods** based on aggregate
CPU/memory across the Deployment — capacity scaling *across pods*. Nothing about running loky
workers makes a pod's CPU usage invisible to HPA — those processes still run inside the pod's
cgroup, counted the same way.

**The gotcha (inferred, not confirmed against loky's own docs):** `loky`'s reusable executor
defaults to spawning a pool sized to the host's visible CPU count, which inside a container can
mean *the node's* CPU count rather than the pod's `resources.limits.cpu` value, unless explicitly
capped (`get_reusable_executor(max_workers=N)` matching the container's CPU limit — needs
checking against the pinned `loky` version in each service's `requirements.txt`). If the worker
pool oversizes itself relative to the pod's actual CPU quota, workers compete for the same limited
CPU share — throttled (not crashed) workers, higher latency, and HPA sees that pod pinned at its
CPU limit and scales out *more* pods than the real workload needs, each similarly oversubscribed
internally. The fix is bounding `max_workers` to match `resources.limits.cpu` explicitly in each
service's `inference_pool.py` — both numbers should agree.

## 10. Observability on Kubernetes: does the compose Prometheus setup survive the move?

**Short answer: the Grafana dashboards and alert rules (Part 1 §1-§2) survive unchanged — they're
PromQL against metric names, not infrastructure-specific. The `prometheus.yml` scrape config does
not survive unchanged** — it hardcodes Docker Compose service-DNS names as static targets, which
don't exist in Kubernetes.

### The concrete diff

Today (`monitoring/prometheus.yml`):
```yaml
scrape_configs:
  - job_name: ocr-consistency-check
    static_configs: [{ targets: ["ocr-consistency-check:8001"] }]
  - job_name: visual-image-forensics
    static_configs: [{ targets: ["visual-image-forensics:8002"] }]
  - job_name: biometric-matching
    static_configs: [{ targets: ["biometric-matching:8003"] }]
  - job_name: risk-scoring-engine
    static_configs: [{ targets: ["risk-scoring-engine:8004"] }]
```

On Kubernetes, pods are ephemeral and get new IPs on every restart/reschedule/scale event — a
static hostname:port list breaks the moment a pod restarts with a new IP, and breaks entirely once
HPA (§9) means the target list has no fixed count. The replacement is `kubernetes_sd_configs`,
which asks the Kubernetes API for current pod/endpoint state on every refresh:

```yaml
scrape_configs:
  - job_name: 'praman-services'
    kubernetes_sd_configs:
      - role: pod
        namespaces: { names: ["praman"] }
    relabel_configs:
      # only scrape pods that opted in via this annotation
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: "true"
      # use the port the pod declared via annotation (8001/8002/8003/8004 per service)
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_port]
        action: replace
        target_label: __address__
        regex: (.+)
        replacement: "${1}"
      # surface the service name as the `job` label, same as today's job_name per service
      - source_labels: [__meta_kubernetes_pod_label_app]
        action: replace
        target_label: job
```

Each Deployment's pod template needs the matching annotations (already shown in the §2.3 example:
`prometheus.io/scrape: "true"`, `prometheus.io/port: "8004"`).

Everything downstream of scraping — the `http_request_duration_seconds` histogram,
`praman_audit_persist_failures_total`, and the two not-yet-wired gauges for circuit-breaker state
and ledger last-error (Part 1 §2.2-§2.3) — is unaffected: those are metric names emitted by
application code, not scrape-config concerns.

### Is kube-prometheus-stack / the Prometheus Operator worth it here?

**Standard path, but probably not worth the complexity at this repo's current scale.**
kube-prometheus-stack bundles the Prometheus Operator, Prometheus, Alertmanager, Grafana,
kube-state-metrics and node-exporter as one Helm chart, letting you add scrape targets
declaratively per-service via `ServiceMonitor`/`PodMonitor` CRDs instead of hand-editing a central
`prometheus.yml`. It earns its keep once **many services/teams are adding their own scrape
targets independently**. It also brings real cost: more components to run, and the Operator's
CRDs are explicitly documented as unstable across versions.

For Operation PRAMAN: 4 backend services, one team, a scrape config that's 4 job blocks today and
would be one `kubernetes_sd_configs` block + per-pod annotations under Kubernetes — squarely in
the "plain Prometheus with `kubernetes_sd_configs` is enough" zone. Revisit if the service count
grows well past today's 4, or ownership splits across multiple teams — the same "many independent
teams" trigger as the GitOps call in §7.

## 11. Pragmatic recommendation: adopt now, defer, or go minimal?

**Recommendation: adopt Kubernetes in a minimal, managed form (GKE Autopilot or EKS Fargate) —
not full self-managed Kubernetes, and not "defer entirely."**

- **Why not "defer Kubernetes entirely":** the repo already has 5 independently-built,
  independently-deployable Docker images (per `CLAUDE.md`'s service-independence rule) and a CI
  pipeline that already builds and pushes them per-service. That's most of the work a Kubernetes
  migration needs on the *image* side already done — the gap is only the deploy target, not a
  rearchitecture. Staying on docker-compose-only means Part 1 §4.2's "prod-like" compose override
  is the real production answer, which is honest but doesn't give independent per-service scaling
  (§9's HPA case for `biometric-matching` and `ocr-consistency-check`) or the resource-limit/
  non-root enforcement `SECURITY.md` already flags as open, which Kubernetes' `resources.limits` +
  `securityContext` close more natively than Compose's `deploy.resources`.
- **Why not full self-managed Kubernetes** (kubeadm, running your own control plane): that's real
  operational expertise this team hasn't needed yet — etcd backups, control-plane upgrades, node
  OS patching — for a single-team hackathon-to-production path where none of that complexity is
  the actual bottleneck. **GKE Autopilot or EKS with Fargate specifically**, because both remove
  node management entirely while still giving real `Deployment`/`HPA`/`Secret`/K8s-native
  observability — the parts of Kubernetes §8-§10 actually need — without taking on node-level ops
  the team has no current need to learn.
- **Timing:** adopt this once there's an actual deployment target to move to (a real cloud
  account, a demo that needs to run somewhere persistent rather than a judge's laptop via
  docker-compose) — not before. If the hackathon submission itself only needs to run via
  docker-compose on a laptop/VM for a live demo, there's no reason to stand up a cluster just to
  tear it down after judging. Kubernetes becomes the right call specifically at the step after
  that: when a second environment, real concurrent checkpoint traffic, or the resource-isolation/
  scaling gaps above stop being hypothetical.

## Sources (Part 3)

- Repo files (primary source for all service/env/port specifics above): `docker-compose.yml`,
  this doc's Parts 1-2, `services/risk-scoring-engine/LEDGER.md`, `SECURITY.md`, `README.md`
  (auth-token setup section), each `services/*/main.py`, each `services/*/.env.example`, each
  `services/*/Dockerfile`, `services/biometric-matching/app/vector_db.py`,
  `frontend/.env.example`, `frontend/src/lib/riskEngine.ts`, `frontend/src/lib/submitScreening.ts`.
- Kubernetes official docs (kubernetes.io): workload concepts (Deployments, StatefulSets, Jobs),
  "About Kubernetes"/"Learn Kubernetes Basics" framing, Secrets/ConfigMaps, Ingress, probes.
- [Liveness, Readiness, and Startup Probes (kubernetes.io)](https://kubernetes.io/docs/concepts/workloads/pods/probes/),
  [Kubernetes: Liveness and Readiness Probes — Best practices (itnext.io)](https://itnext.io/kubernetes-liveness-and-readiness-probes-best-practices-768b565ebab0).
- Milvus Lite's concurrency limits: [Milvus Lite multi-instance docs](https://tessl.io/registry/tessl/pypi-milvus-lite/files/docs/multi-instance.md),
  [How to Choose the Right Milvus Deployment Mode (Zilliz blog)](https://zilliz.com/blog/choose-the-right-milvus-deployment-mode-ai-applications).
- GitOps adoption threshold: [Argo CD: When You Actually Need It](https://dev.to/alexey-eshmetov/argo-cd-when-you-actually-need-it-597c),
  [Is ArgoCD Overkill for Small Teams?](https://oneuptime.com/blog/post/2026-02-26-argocd-overkill-small-teams/view),
  [GitOps CI/CD setup for a 5-person team](https://www.qovery.com/blog/gitops-cicd-setup-5-person-team-kubernetes-no-platform-engineer).
- Secrets management: [AWS Secrets Manager vs Vault vs ESO 2026](https://devopsboys.com/blog/aws-secrets-manager-vs-vault-vs-external-secrets-2026),
  [Secrets management in DevOps: Vault vs ESO](https://hackernoon.com/secrets-management-in-devops-vault-vs-external-secrets-operator),
  [External Secrets Operator vs Vault vs cloud secret managers](https://www.qovery.com/blog/external-secrets-operator-vs-vault-vs-cloud-secret-managers-kubernetes).
- HPA for CPU-bound inference: [AWS EKS: ML inference autoscaling with HPA/KEDA](https://docs.aws.amazon.com/eks/latest/userguide/ml-inference-autoscaling-hpa-keda.html),
  [ADR-014: Single-Worker Pod Pattern for ML Inference](https://duqueom.github.io/ML-MLOps-Portfolio/decisions/014-single-worker-pod-ml-inference).
- Prometheus Operator vs plain service discovery: [Prometheus Operator — CRD stability warning](https://prometheus-operator.dev/docs/prologue/readme/),
  [A Complete Guide to Kube-Prometheus-Stack](https://openobserve.ai/blog/kube-prometheus-stack-guide.md).

---

## What this doc does not cover

- Distributed tracing, a task queue, an API gateway, GPU inference — already researched and
  deliberately deferred in [`PRODUCTION_IMPROVEMENTS.md`](../PRODUCTION_IMPROVEMENTS.md); this
  doc doesn't re-litigate those calls.
- Upload/file-parsing security hardening — that's [`SECURITY.md`](../SECURITY.md)'s job.
- Service mesh (Istio/Linkerd), multi-cluster/multi-region, Helm packaging of the manifests in
  Part 3 — all real next steps once Kubernetes is actually adopted (§11), out of scope for this
  pass.
