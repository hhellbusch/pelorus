# Pelorus Project Context

## What
DORA metrics platform for OpenShift/Kubernetes. Measures Lead Time for Change, Deployment Frequency, Mean Time to Restore, and Change Failure Rate by collecting events from git providers and issue trackers into Prometheus/Grafana.

## Architecture

```
[git/issue providers] → Exporters → Prometheus → Grafana
                              ↑
                        Pelorus Operator (Helm-based, manages CR)
```

**Exporters** (single container image, `APP_FILE` selects type):
- `committime` — commit-to-deploy lead time
- `deploytime` — deployment timestamps
- `failure` — incident resolution time
- `webhook` — real-time deploy event ingestion

**Operator** — `pelorus-operator/helm-charts/pelorus/` (Helm-based, operator SDK)

## Directory Layout

```
exporters/            — Python exporters (committime, deploytime, failure, webhook)
pelorus-operator/     — Helm-based operator + CRD + Helm chart
demo/                 — install.sh, seed-metrics.sh, live-demo.sh
docs/                 — mkdocs documentation
```

## Development Workflow

```bash
# Build operator
docker build -t pelorus-operator:latest -f pelorus-operator/Dockerfile pelorus-operator/

# Build exporters (single image, APP_FILE selects type)
docker build -t pelorus-exporter:latest -f exporters/Containerfile exporters/

# Deploy on OpenShift
./demo/install.sh          # Full install (auto-detects operator source)
make deploy IMG=...        # Or deploy operator directly
```

## Known Constraints

- **Prometheus Operator v0.59.0+ required** — Earlier versions lack `additionalArgs` support for the Prometheus CRD (needed for OOO ingestion)
- **OpenShift SCC** — k8s-operatorhub CSV hardcodes `runAsUser: 65534`, conflicts with OCP UID ranges. `demo/install.sh` applies a patch automatically
- **Historical backfill requires persistent storage** — TSDB blocks are imported directly into `/prometheus`; emptyDir loses them on restart
- **OCP 4.20+** — Latest prerequisite (was 4.16, bumped in `c5f0e9b`)

## Current Priorities

1. **Upstream OCP catalog PR** — Get Prometheus Operator v0.70.0+ into OpenShift community-operators with SCC compatibility
2. **Automate CSV patch** in `demo/install.sh` — Detect and patch `runAsUser` automatically
3. **Document OOO requirements** in Pelorus docs — Version requirements, backfill setup, troubleshooting

## Debugging & Investigation

- **Active work logs:** `DEV-JOURNAL.md` (investigation timelines, decisions)
- **Troubleshooting runbooks:** `docs/troubleshooting/`
- **Experiment notes:** `demo/REMOTE_WRITE_EXPERIMENT_FINDINGS.md`
