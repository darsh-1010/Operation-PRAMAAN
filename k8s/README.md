# k8s/ — not deployed anywhere yet

These manifests are the realized version of the examples in
[`docs/INFRASTRUCTURE.md`](../docs/INFRASTRUCTURE.md) Part 3. Per that doc's own recommendation,
Operation PRAMAN isn't on Kubernetes today — `docker-compose.yml` is still the real way to run
this project. These files exist so they're ready the day there's an actual cluster to point them
at, not because anything here is applied anywhere right now.

Read `docs/INFRASTRUCTURE.md` Part 3 before changing anything here — every value below (ports,
env vars, resource numbers, which services get an HPA) is explained and sourced there, not
invented fresh in this directory.

**Validation status:** every file here parses as valid YAML (checked). None has been validated
against a live Kubernetes API server's OpenAPI schema (`kubectl apply --dry-run=client
--validate`) or applied to a real cluster, since there isn't one — that's the whole point of
this directory existing ahead of actual adoption. Run that validation the first time you point
these at a real cluster, before relying on them.

## The one rule that must never be violated here

**`biometric-matching` stays at `replicas: 1` and gets no HorizontalPodAutoscaler.** Its
face-vector store (`vector_db.py`) is Milvus Lite — a single embedded, file-locked database, not
a server. Running more than one replica (or adding an HPA, whose entire job is to add replicas
under load) breaks this silently: see `docs/INFRASTRUCTURE.md` Part 3 §4 for the full
explanation, confirmed by reading `vector_db.py` directly and corroborated by Milvus's own docs.
Don't "fix" `biometric-matching.yaml`'s replica count without reading that section first and
confirming a real Milvus server migration has happened.

## Files

| File | What it is |
|---|---|
| `namespace.yaml` | the `praman` namespace everything else lives in |
| `secrets.example.yaml` | **template only, placeholder values** — never commit real secrets; copy to `secrets.yaml` (gitignored) and fill in real values, or use the `kubectl create secret` command in the doc instead |
| `postgres.yaml` | StatefulSet + PVC + headless Service (see the doc for why a managed DB is the better real recommendation) |
| `redis.yaml` | StatefulSet + PVC + headless Service |
| `evidence-pvc.yaml` | shared `ReadWriteMany` PVC for encrypted uploads (`EVIDENCE_DIR`) — mounted by both `ocr-consistency-check` and `biometric-matching`; check your cluster's storage class supports RWX before applying with >1 OCR replica |
| `risk-scoring-engine.yaml` | Deployment + Service — 2 replicas, has a real `/health` endpoint |
| `ocr-consistency-check.yaml` | Deployment + Service — 2 replicas |
| `visual-image-forensics.yaml` | Deployment + Service — 2 replicas |
| `biometric-matching.yaml` | Deployment + Service — **1 replica, no HPA, see above** |
| `frontend.yaml` | Deployment + Service — static Vite build |
| `anvil-dev-only.yaml` | local test-chain Deployment for dev/demo parity with compose — **never include in a production overlay**, per LEDGER.md |
| `ledger-deploy-job.yaml` | one-shot `Job`, not a Deployment — deploys the ledger contract |
| `hpa.yaml` | HorizontalPodAutoscalers for `ocr-consistency-check`, `visual-image-forensics`, `risk-scoring-engine` only — deliberately excludes `biometric-matching` |
| `ingress.yaml` | path-based routing so the frontend's browser-side code can reach the backend services (ClusterIP Services alone are not reachable from a browser — see the doc) |
