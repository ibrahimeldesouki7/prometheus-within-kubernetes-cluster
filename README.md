# 📊 Cloud-Native Kubernetes Observability & Monitoring with Prometheus & Alertmanager

[![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Alertmanager](https://img.shields.io/badge/Alertmanager-v0.28.1-critical?style=for-the-badge&logo=prometheus&logoColor=white)](https://prometheus.io/docs/alerting/latest/alertmanager/)
[![Prometheus Operator](https://img.shields.io/badge/Prometheus_Operator-CRDs-blue?style=for-the-badge&logo=kubernetes&logoColor=white)](https://prometheus-operator.dev/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-1.28%2B-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Helm](https://img.shields.io/badge/Helm-3.x-0F1689?style=for-the-badge&logo=helm&logoColor=white)](https://helm.sh/)
[![Node.js](https://img.shields.io/badge/Node.js-prom--client-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Redis](https://img.shields.io/badge/Redis-Exporter-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![GitLab CI/CD](https://img.shields.io/badge/GitLab_CI%2FCD-Ready-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)](https://docs.gitlab.com/ee/ci/)

An enterprise-grade **Cloud-Native Observability, Metrics Telemetry, and Intelligent Alerting Platform** built for Kubernetes using the **Prometheus Operator (`kube-prometheus-stack`)**, **Alertmanager**, **PrometheusRules**, **ServiceMonitors**, **Database Exporters (Redis)**, and custom **Node.js application metrics instrumentation (`prom-client`)**.

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Architecture & Telemetry Pipeline](#-architecture--telemetry-pipeline)
- [Technologies & Tools Matrix](#-technologies--tools-matrix)
- [Repository Structure](#-repository-structure)
- [Observability Components Breakdown](#-observability-components-breakdown)
  - [1. Prometheus Rules & Alerting Definitions](#1-prometheus-rules--alerting-definitions)
  - [2. Alertmanager Routing & Email Notifications](#2-alertmanager-routing--email-notifications)
  - [3. Redis Database Monitoring & Exporter](#3-redis-database-monitoring--exporter)
  - [4. Node.js Application Metrics Instrumentation](#4-nodejs-application-metrics-instrumentation)
  - [5. Microservices Telemetry Demo](#5-microservices-telemetry-demo)
  - [6. Config Reloader & Dynamic Reloading](#6-config-reloader--dynamic-reloading)
- [Step-by-Step Deployment Guide](#-step-by-step-deployment-guide)
- [PromQL Alerting Expressions Reference](#-promql-alerting-expressions-reference)
- [GitLab CI/CD Pipeline Integration](#-gitlab-cicd-pipeline-integration)
- [Troubleshooting & Verification](#-troubleshooting--verification)
- [License](#-license)

---

## 💡 Overview

Modern distributed microservices running on Kubernetes require robust end-to-end observability, fine-grained service discovery, real-time metrics scraping, and automated alerting.

This project delivers a complete operational observability stack:
- **Declarative Service Discovery:** Utilizes Prometheus Operator Custom Resource Definitions (`ServiceMonitor`) to scrape application endpoints dynamically without manual static target configurations.
- **Multi-Tier Alerting with PromQL:** Evaluates node-level health (Host CPU load), container states (Pod crashlooping), database telemetry (Redis uptime and connection saturation), and application latency.
- **Intelligent Alert Routing & Inhibit Rules:** Configures Alertmanager routes, repeat intervals, notification deduplication, and inhibition rules to suppress low-priority warnings when critical outages occur.
- **Custom Application Instrumentation:** Implements custom RED metrics (Rate, Errors, Duration) using `prom-client` in a containerized Node.js service.
- **Zero-Downtime Live Reloads:** Uses `prometheus-config-reloader` sidecars to watch rule files and secrets, triggering instant dynamic reloads via HTTP endpoints without restarting pods.

---

## 🏗 Architecture & Telemetry Pipeline

```mermaid
flowchart TD
    subgraph K8sCluster ["Kubernetes Cluster (Namespace: default & monitoring)"]
        subgraph Apps ["Workloads & Databases"]
            NodeApp["Node.js Web App\n(prom-client :3000/metrics)"]
            Redis["Redis Cart Database\n(:6379)"]
            RedisExp["Redis Exporter\n(:9121/metrics)"]
            Microservices["Google Boutique Microservices\n(10-Tier Demo)"]
        end

        subgraph OperatorCRDs ["Prometheus Operator CRDs"]
            SM_Node["ServiceMonitor: monitoring-node-app"]
            SM_Redis["ServiceMonitor: redis-exporter"]
            Rule_Main["PrometheusRule: main-rules\n(HostHighCpuLoad, PodCrashLooping)"]
            Rule_Redis["PrometheusRule: redis-rules\n(RedisDown, RedisTooManyConnections)"]
            AM_Config["AlertmanagerConfig: main-rules-alert-config"]
            Secret_Mail["Kubernetes Secret: gmail-auth"]
        end

        subgraph PromCore ["Prometheus Core Stack"]
            PromServer["Prometheus Server\n(Scrapes & Evaluates Rules)"]
            Reloader["prometheus-config-reloader\n(Live Watches ConfigMaps/Secrets)"]
            AlertMgr["Alertmanager v0.28.1\n(Routing, Grouping, Inhibit Rules)"]
        end
    end

    subgraph External ["External Alert Receivers"]
        SMTP["Gmail SMTP Server\n(smtp.gmail.com:587)"]
        Engineer["On-Call Engineer / SRE Email"]
    end

    %% Scraping Flow
    NodeApp -->|Exposes /metrics| SM_Node
    Redis --> RedisExp
    RedisExp -->|Exposes /metrics| SM_Redis
    SM_Node --> PromServer
    SM_Redis --> PromServer

    %% Rules & Config Flow
    Rule_Main -.->|Loaded by label: release=monitoring| PromServer
    Rule_Redis -.->|Loaded by label: release=monitoring| PromServer
    AM_Config -.->|Configures| AlertMgr
    Secret_Mail -.->|SMTP Auth Credentials| AlertMgr
    Reloader -.->|Triggers /-/reload on change| PromServer
    Reloader -.->|Triggers /-/reload on change| AlertMgr

    %% Alert Dispatch Flow
    PromServer -->|Fires Active Alerts| AlertMgr
    AlertMgr -->|Routes via TLS SMTP| SMTP
    SMTP -->|Dispatches Email Alerts| Engineer
```

---

## 🛠 Technologies & Tools Matrix

| Technology / Tool | Version / Scope | Purpose & Functionality |
| :--- | :--- | :--- |
| **[Prometheus](https://prometheus.io/)** | `v2.x` | Time-series database, metrics scraper, and PromQL query engine. |
| **[Prometheus Operator](https://prometheus-operator.dev/)** | `kube-prometheus-stack 78.4.0` | Kubernetes Operator automating lifecycle, configuration, and CRD management. |
| **[Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/)** | `v0.28.1` | Alert deduplication, grouping, rate-limiting, inhibition, and email dispatch. |
| **[prometheus-config-reloader](https://quay.io/repository/prometheus-operator/prometheus-config-reloader)** | `v0.86.1` | Sidecar container watching ConfigMaps/Secrets to trigger live HTTP reloads (`/-/reload`). |
| **[prom-client](https://github.com/siimon/prom-client)** | `v15.1.3` | Prometheus client instrumentation library for Node.js capturing HTTP counters & latency histograms. |
| **[Redis Exporter](https://github.com/oliver006/redis_exporter)** | `Latest` | Prometheus exporter for Redis server metrics (uptime, memory, client connections). |
| **[Google Cloud Microservices Demo](https://github.com/GoogleCloudPlatform/microservices-demo)** | `v0.2.3` | 10-tier e-commerce microservices demo simulating realistic traffic and cluster load. |
| **[Kubernetes](https://kubernetes.io/)** | `1.28+` | Container orchestrator hosting the observability platform and target workloads. |
| **[Helm](https://helm.sh/)** | `v3.x` | Kubernetes package manager used to install and configure `kube-prometheus-stack` and exporters. |
| **[Docker](https://www.docker.com/)** | `v24+` | Container runtime and image builder for instrumented microservices. |

---

## 📂 Repository Structure

```text
14.prometheus/
├── alert-manager-configuration.yaml  # AlertmanagerConfig CRD for routing & Gmail SMTP integration
├── alert-rules.yaml                  # PrometheusRule CRD for Host CPU & Pod CrashLooping alerts
├── alertmanager_config               # Global Alertmanager fallback configuration and inhibition rules
├── config-microservices.yaml         # Complete 10-tier Google Cloud Microservices Demo deployment
├── config-reloader.txt               # Diagnostic runtime logs of prometheus-config-reloader sidecar
├── email-secret.yaml                 # Base64 encoded Kubernetes Secret for SMTP authentication
├── redis-rules.yaml                  # PrometheusRule CRD for Redis uptime & connection saturation
├── redis-values.yaml                 # Helm values file configuring Redis Exporter & ServiceMonitor
├── nodejs-app-monitoring/            # Instrumented Node.js Application Stack
│   ├── app/
│   │   ├── images/                   # Static demo assets
│   │   ├── index.html                # Sample UI template
│   │   └── server.js                 # Express server instrumented with prom-client (/metrics endpoint)
│   ├── Dockerfile                    # Container definition for the Node.js application
│   ├── k8s-config.yaml               # K8s Deployment, Service, and ServiceMonitor CRD
│   ├── package.json                  # Node.js dependencies (express, prom-client)
│   └── README.md                     # Node.js app local run and Docker build guide
└── .gitignore                        # Professional gitignore protecting secrets, configs, & IDE files
```

---

## 🔍 Observability Components Breakdown

---

### 1. Prometheus Rules & Alerting Definitions

Prometheus rules are declared via the **`monitoring.coreos.com/v1` `PrometheusRule`** Custom Resource. The Prometheus Operator automatically aggregates and loads rules matching labels:
```yaml
labels:
  app: kube-prometheus-stack
  release: monitoring
```

#### A. Host & Pod Rules (`alert-rules.yaml`):
- **`HostHighCpuLoad` (Warning):**
  Fires if total node CPU consumption exceeds 50% continuously for 2 minutes:
  ```promql
  100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[2m])) * 100) > 50
  ```
- **`KubernetesPodCrashLooping` (Critical):**
  Fires immediately if a container restart count exceeds 5:
  ```promql
  kube_pod_container_status_restarts_total > 5
  ```

#### B. Database Rules (`redis-rules.yaml`):
- **`RedisDown` (Critical):**
  Fires immediately if the Redis instance cannot be reached (`redis_up == 0`).
- **`RedisTooManyConnections` (Warning):**
  Fires if active client connections exceed 90% of configured maximum client capacity for 2 minutes:
  ```promql
  redis_connected_clients / redis_config_maxclients * 100 > 90
  ```

---

### 2. Alertmanager Routing & Email Notifications

Alertmanager handles alert deduplication, routing, and dispatching.

#### AlertmanagerConfig CRD (`alert-manager-configuration.yaml`):
Declarative configuration routing matched alerts to an email receiver:
```yaml
apiVersion: monitoring.coreos.com/v1alpha1
kind: AlertmanagerConfig
metadata:
  name: main-rules-alert-config
  namespace: monitoring
spec:
  route:
    receiver: 'email'
    repeatInterval: 30m
    routes:
    - matchers:
      - name: alertname
        value: HostHighCpuLoad
    - matchers:
      - name: alertname
        value: KubernetesPodCrashLooping
      repeatInterval: 10m
  receivers:
  - name: 'email'
    emailConfigs:
    - to: 'ibrahim.hussein.ee@gmail.com'
      from: 'ibrahim.hussein.ee@gmail.com'
      smarthost: 'smtp.gmail.com:587'
      authUsername: 'ibrahim.hussein.ee@gmail.com'
      authIdentity: 'ibrahim.hussein.ee@gmail.com'
      authPassword:
        name: gmail-auth
        key: password
```

#### Alert Inhibition Rules (`alertmanager_config`):
Prevents alert fatigue by silencing warning/info alerts when critical alerts fire for the same namespace/alert:
- If `severity: critical` is active $\rightarrow$ suppress `severity: warning` and `severity: info`.
- If `severity: warning` is active $\rightarrow$ suppress `severity: info`.

---

### 3. Redis Database Monitoring & Exporter

Monitors Redis database state using `prometheus-community/prometheus-redis-exporter`.

#### Helm Configuration (`redis-values.yaml`):
```yaml
serviceMonitor:
  enabled: true
  labels:
    release: monitoring

redisAddress: redis://redis-cart:6379
```
- Targets internal Kubernetes service `redis-cart:6379`.
- Automatically deploys a `ServiceMonitor` discovered by the Prometheus Operator.

---

### 4. Node.js Application Metrics Instrumentation

Located in [`nodejs-app-monitoring/`](file:///e:/DevOps_projects/14.prometheus/nodejs-app-monitoring), this service demonstrates custom application-level metrics using **`prom-client`**.

#### Metrics Collected (`server.js`):
1. **Default System Metrics:** Node.js process memory, garbage collection, event loop lag, CPU usage collected every 5 seconds via `collectDefaultMetrics({ timeout: 5000 })`.
2. **HTTP Request Counter (`http_request_operations_total`):**
   ```javascript
   const httpRequestsTotal = new client.Counter({
     name: 'http_request_operations_total',
     help: 'Total number of Http requests'
   });
   ```
3. **HTTP Latency Histogram (`http_request_duration_seconds`):**
   ```javascript
   const httpRequestDurationSeconds = new client.Histogram({
     name: 'http_request_duration_seconds',
     help: 'Duration of Http requests in seconds',
     buckets: [0.1, 0.5, 2, 5, 10]
   });
   ```
4. **Metrics Scraping Endpoint:** Exposed on `/metrics` with `client.register.contentType`.

#### Kubernetes ServiceMonitor (`k8s-config.yaml`):
```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: monitoring-node-app
  labels:
    release: monitoring
    app: nodeapp
spec:
  endpoints:
  - path: /metrics
    port: service
    targetPort: 3000
  namespaceSelector:
    matchNames:
    - default
  selector:
    matchLabels:
      app: nodeapp
```

---

### 5. Microservices Telemetry Demo

[`config-microservices.yaml`](file:///e:/DevOps_projects/14.prometheus/config-microservices.yaml) provisions the **Google Cloud Online Boutique** microservices demo, consisting of:
- `emailservice`, `recommendationservice`, `productcatalogservice`, `cartservice`, `currencyservice`, `paymentservice`, `shippingservice`, `frontend`, `checkoutservice`, and `adservice`.
- Demonstrates cluster-wide metric aggregation, CPU/Memory request & limit monitoring, and readiness/liveness probe tracing.

---

### 6. Config Reloader & Dynamic Reloading

As evidenced in [`config-reloader.txt`](file:///e:/DevOps_projects/14.prometheus/config-reloader.txt), the `prometheus-config-reloader:v0.86.1` sidecar continuously watches:
- `/etc/prometheus/rules/`
- `/etc/alertmanager/config/`
- Secret & ConfigMap volume mounts

When changes are detected, it executes an HTTP POST to `http://localhost:9090/-/reload` and `http://localhost:9093/-/reload`, applying rule modifications in real time without downtime.

---

## 🚀 Step-by-Step Deployment Guide

### Step 1: Install `kube-prometheus-stack` via Helm
```bash
# Add prometheus-community chart repository
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Install the stack in the monitoring namespace
helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace
```

### Step 2: Deploy SMTP Credentials Secret & AlertmanagerConfig
```bash
# Deploy the secret (ensure your Gmail App Password is configured)
kubectl apply -f email-secret.yaml -n monitoring

# Deploy the Alertmanager routing configuration
kubectl apply -f alert-manager-configuration.yaml -n monitoring
```

### Step 3: Deploy Custom PrometheusRules
```bash
# Apply host CPU and pod crashlooping rules
kubectl apply -f alert-rules.yaml -n monitoring

# Apply Redis database rules
kubectl apply -f redis-rules.yaml -n monitoring
```

### Step 4: Deploy Redis Database & Redis Exporter
```bash
# Deploy Redis Exporter using Helm values
helm install redis-exporter prometheus-community/prometheus-redis-exporter \
  -f redis-values.yaml \
  --namespace monitoring
```

### Step 5: Deploy the Instrumented Node.js Application
```bash
# Deploy Deployment, Service, and ServiceMonitor
kubectl apply -f nodejs-app-monitoring/k8s-config.yaml
```

### Step 6: Access Prometheus, Alertmanager & Grafana Dashboards
```bash
# Forward Prometheus Web UI (Port 9090)
kubectl port-forward svc/monitoring-kube-prometheus-prometheus -n monitoring 9090:9090

# Forward Alertmanager Web UI (Port 9093)
kubectl port-forward svc/monitoring-kube-prometheus-alertmanager -n monitoring 9093:9093

# Forward Grafana Dashboard (Port 3000)
kubectl port-forward svc/monitoring-grafana -n monitoring 8080:80
```

---

## 📈 PromQL Alerting Expressions Reference

| Alert Name | PromQL Expression | Threshold / Condition | Severity |
| :--- | :--- | :--- | :--- |
| **`HostHighCpuLoad`** | `100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[2m])) * 100) > 50` | Average CPU usage $> 50\%$ over 2m | `warning` |
| **`KubernetesPodCrashLooping`** | `kube_pod_container_status_restarts_total > 5` | Restart count $> 5$ | `critical` |
| **`RedisDown`** | `redis_up == 0` | Redis instance unreachable | `critical` |
| **`RedisTooManyConnections`** | `redis_connected_clients / redis_config_maxclients * 100 > 90` | Connection saturation $> 90\%$ for 2m | `warning` |
| **`HttpRequestRate`** | `sum(rate(http_request_operations_total[5m]))` | Throughput (Requests / sec) | `info` |
| **`Http95thPercentileLatency`**| `histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))` | 95th percentile response duration | `warning` |

---

## 🦊 GitLab CI/CD Pipeline Integration

Add the following `.gitlab-ci.yml` to automate manifest linting, `promtool` rule validation, and deployment:

```yaml
stages:
  - lint
  - validate
  - deploy

variables:
  KUBECONFIG: "/tmp/kubeconfig"

# 1. Lint Kubernetes Manifests
kube-linter:
  stage: lint
  image: stackrox/kube-linter:latest
  script:
    - kube-linter lint .

# 2. Validate PromQL Rules with Promtool
validate-promql-rules:
  stage: validate
  image: prom/prometheus:latest
  script:
    - promtool check rules alert-rules.yaml
    - promtool check rules redis-rules.yaml

# 3. Deploy Observability Stack to Kubernetes
deploy-monitoring:
  stage: deploy
  image: dtzar/helm-kubectl:latest
  before_script:
    - mkdir -p $(dirname $KUBECONFIG)
    - echo "$KUBERNETES_KUBECONFIG" | base64 -d > $KUBECONFIG
  script:
    - kubectl apply -f email-secret.yaml -n monitoring
    - kubectl apply -f alert-manager-configuration.yaml -n monitoring
    - kubectl apply -f alert-rules.yaml -n monitoring
    - kubectl apply -f redis-rules.yaml -n monitoring
    - kubectl apply -f nodejs-app-monitoring/k8s-config.yaml
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual
```

---

## 🩺 Troubleshooting & Verification

### 1. Prometheus Rules Not Detected
- **Cause:** Missing or mismatched labels on `PrometheusRule` objects.
- **Solution:** Verify that the rule metadata includes `release: monitoring` and `app: kube-prometheus-stack`:
  ```bash
  kubectl get prometheusrule -n monitoring --show-labels
  ```

### 2. ServiceMonitor Not Scraping Targets
- **Cause:** Service label mismatch or missing scrape endpoint port name.
- **Solution:** Verify `Service` port name matches the `port:` field in `ServiceMonitor` (e.g. `name: service` in Service and `port: service` in ServiceMonitor).

### 3. Email Alerts Not Received
- **Cause:** Gmail requires an **App Password** when 2-Factor Authentication (2FA) is enabled.
- **Solution:** Generate an App Password in your Google Account security settings, encode in Base64 (`echo -n "password" | base64`), and update `email-secret.yaml`.

---

## 👥 Authors & Maintainers

- **DevOps & SRE Team**
- **Project:** Cloud-Native Kubernetes Monitoring & Observability Suite

---

## 📄 License

This project is licensed under the [Apache 2.0 License](https://www.apache.org/licenses/LICENSE-2.0). Prometheus, Alertmanager, and related subprojects are licensed under the Apache License 2.0.
