# MLOX in one line

An open-source “MLOps-in-a-box” that lets individuals and small teams stand up, run, and monitor a full ML stack on-prem or hybrid, with a simple UI plus a Python SDK so your code talks to the infra out of the box.

### What you actually get

    * Click-to-deploy MLOps stacks (on a single node Docker, single- or multi-node K8s, native os): pre-vetted OSS bundles (tracking, orchestration, serving, feature store, observability) you can install, configure, monitor and update from a web UI. Hybrid/on-prem is a first-class target.

    * Python SDK (PyPI): one import to wire auth, config/secrets, experiment tracking, feature reads/writes, model logging/serving, and metrics—no yak-shaving.

    * Production-ish templates (to come): runnable blueprints for common paths (batch training → registry → serving, offline→online feature materialization, scheduled retraining, drift checks).

### Reference stack (substitutable OSS building blocks)

    * Orchestration: Apache Airflow for DAGs/scheduling.

    * Experiment tracking & registry: MLflow Tracking/Registry.

    * Feature store: Feast (rgistry server, offline/online, materialization jobs).

    * Model serving: MLServer using your MLFlow models; keep KServe as the K8s path.

    * Observability: OpenTelemetry (instrumentation)

    * Secret Management: GCP Secret Manager and MLOX Secrets

Why these? They’re mature, OSS, and play nicely together (and you can swap them later). The UI/SDK hide the glue so you don’t have to deep-dive each system on day one.

### How it’s put together (high level)

    * Control plane (UI + API): add a server, define a stack, set secrets/config, deploy services, watch data flow and health.

    * Data/ML plane: Airflow runs jobs; your code uses the SDK to log to MLflow, read/write Feast features, push models to registry/serving; OTel emits traces/metrics/logs.

### What’s new/different

    * Everything in one coherent developer experience (UI + SDK + templates), optimized for small teams + on-prem/hybrid—without locking you into any one cloud. Existing toolchains cover pieces; MLOX focuses on turnkey integration and portability.

### What success looks like (prototype KPIs)

    * < 10-min greenfield install of multiple servers and backends to a working stack.

    * “Hello, MLOps” flow runs start-to-finish: schedule → feature materialization → train → register → serve → monitor.

    * Replace any one component (e.g., serving) without touching user code (SDK abstraction).
