# Observability & CI/CD — maturing what's already there

This repo already has the *skeleton* of an observability stack (Prometheus + Grafana in
`docker-compose.yml`) and nothing for CI/CD. This doc is the concrete, copy-pasteable path from
"skeleton" to "actually catches problems before a human does," written for someone who has never
run Prometheus or GitHub Actions before. For what's already decided and deferred on the
app-architecture side (task queues, tracing, GPU, API gateway), see
[`PRODUCTION_IMPROVEMENTS.md`](../PRODUCTION_IMPROVEMENTS.md) — this doc doesn't repeat that one.
For how to make the Docker builds themselves fast, see
[`DOCKER_OPTIMIZATION.md`](DOCKER_OPTIMIZATION.md) (a sibling doc) — this one only covers *what*
CI should build and watch, not *how* to make each build fast.

## If you only do 3 things

1. **Add the 4 Grafana dashboard panels in [§1](#1-grafana-dashboards-the-4-panels-that-matter) below.**
   Right now Prometheus is collecting data nobody looks at — Grafana has a datasource but zero
   dashboards. This is a 10-minute copy-paste that turns "we have metrics" into "we'd actually
   notice an outage."
2. **Add the 3 alert rules in [§2](#2-prometheus-alerts-the-3-failure-modes-this-repos-own-docs-already-warn-about).**
   They cover 3 failure modes this codebase's own README and LEDGER.md already identify as
   silent/dangerous: a blank auth token causing every screening to quietly 503, the blockchain
   ledger halting without anyone noticing, and a cold-start container not being ready for traffic.
3. **Add the single CI workflow in [§3.1](#31-the-one-workflow-to-add-first-testlint-on-every-pr).**
   It runs each service's existing tests on every PR. Today nothing runs them automatically —
   a broken `test_main.py` can sit broken for weeks because no one re-runs it by hand.

Everything else in this doc (dashboard-as-code, build-only-what-changed CI, multi-env compose) is
real and worth doing, but it's the "once the above is working" layer.

---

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
layer-ordering fixes in [`DOCKER_OPTIMIZATION.md`](DOCKER_OPTIMIZATION.md) for the actual speedup;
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

## What this doc does not cover

- *How* to make each Docker build itself fast (layer ordering, cache mounts, rebuilding only the
  service whose source actually changed) — that's [`DOCKER_OPTIMIZATION.md`](DOCKER_OPTIMIZATION.md).
- Distributed tracing, a task queue, an API gateway, GPU inference — already researched and
  deliberately deferred in [`PRODUCTION_IMPROVEMENTS.md`](../PRODUCTION_IMPROVEMENTS.md); this doc
  doesn't re-litigate those calls.
- Upload/file-parsing security hardening — that's [`SECURITY.md`](../SECURITY.md)'s job; nothing
  in this doc's CI/CD recommendations reintroduces a risk it warns about (the test workflow in
  §3.1 doesn't execute untrusted input, and the build workflow in §3.2 only builds from the repo's
  own Dockerfiles, not user-supplied content).
