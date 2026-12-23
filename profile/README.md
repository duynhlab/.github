# duynhlab

An e-commerce platform built in the open for learning: Go microservices on
Kubernetes, delivered with GitOps and observed end to end.

**Stack:** Go · Kubernetes (Kind) · Flux Operator · Envoy Gateway · Keycloak ·
PostgreSQL (CloudNativePG) · Temporal · OpenBao · VictoriaMetrics · Grafana ·
ClickHouse · OpenTelemetry

## Start here

[homelab](https://github.com/duynhlab/homelab) is the hub: the GitOps
manifests, observability, databases, secrets and all the docs.

## How the repositories fit together

```mermaid
flowchart LR
  pkg["pkg<br/>shared Go modules"] --> services["Services<br/>Go APIs"]
  services --> ci["gha-workflows<br/>test, scan, build"]
  apps["Web apps<br/>storefront, back office"] --> ci
  ci --> registry["GHCR<br/>images, charts, bundles"]
  charts["helm-charts"] --> registry
  dashboards["grafana-dashboards"] --> registry
  homelab["homelab<br/>GitOps"] -->|pins versions| cluster["Kubernetes<br/>Flux"]
  registry -->|pulled by Flux| cluster
```

## Repositories

### Services

| Repository | Purpose |
|------------|---------|
| [user-service](https://github.com/duynhlab/user-service) | Customer profiles: the name, phone and address of each account |
| [product-service](https://github.com/duynhlab/product-service) | Product catalog and current prices; the price authority at checkout |
| [inventory-service](https://github.com/duynhlab/inventory-service) | Stock per warehouse, reservations and the stock movement ledger |
| [cart-service](https://github.com/duynhlab/cart-service) | Per-user shopping cart with the price taken when an item is added |
| [checkout-service](https://github.com/duynhlab/checkout-service) | Checkout session: address, shipping, payment and a last price and stock check |
| [order-service](https://github.com/duynhlab/order-service) | Orders and the workflow that fulfils them |
| [payment-service](https://github.com/duynhlab/payment-service) | Payments and refunds, recorded in a double-entry ledger |
| [shipping-service](https://github.com/duynhlab/shipping-service) | Shipments, tracking numbers and shipping quotes |
| [review-service](https://github.com/duynhlab/review-service) | Product reviews and star ratings |
| [notification-service](https://github.com/duynhlab/notification-service) | Customer notification inbox and its read state |
| [analytics-service](https://github.com/duynhlab/analytics-service) | Read-only commerce overview for staff, served from ClickHouse |

### Web apps

| Repository | Purpose |
|------------|---------|
| [frontend](https://github.com/duynhlab/frontend) | Customer storefront, a React single-page app |
| [admin-service](https://github.com/duynhlab/admin-service) | Back-office portal for staff, a React single-page app |

### Platform

| Repository | Purpose |
|------------|---------|
| [homelab](https://github.com/duynhlab/homelab) | GitOps, observability, databases, secrets and docs for the platform |
| [pkg](https://github.com/duynhlab/pkg) | Shared Go modules: auth, telemetry, database, logging and gRPC |
| [helm-charts](https://github.com/duynhlab/helm-charts) | Helm charts that deploy the services and their SLOs |
| [gha-workflows](https://github.com/duynhlab/gha-workflows) | Reusable GitHub Actions workflows: test, scan, build, sign and release |
| [images](https://github.com/duynhlab/images) | OCI images the platform builds for its own config and tooling |
| [grafana-dashboards](https://github.com/duynhlab/grafana-dashboards) | Grafana dashboards written in Go and shipped as an OCI artifact |

### Tooling

| Repository | Purpose |
|------------|---------|
| [gh-patcher](https://github.com/duynhlab/gh-patcher) | CLI that applies the same rulesets and reviewers to every repository |
| [gha-workflows-e2e](https://github.com/duynhlab/gha-workflows-e2e) | Small Go service that runs the shared workflows end to end |
| [skills](https://github.com/duynhlab/skills) | Claude Code plugin with the runbooks and skills used on the platform |
| [github-insights](https://github.com/duynhlab/github-insights) | Activity dashboard for the public repositories, on GitHub Pages |

### Experiments

| Repository | Purpose |
|------------|---------|
| [backstage](https://github.com/duynhlab/backstage) | Backstage developer portal with self-service templates |
| [gitops](https://github.com/duynhlab/gitops) | GitOps repository that the Backstage templates open pull requests against |
| [packages](https://github.com/duynhlab/packages) | Packages the platform as one RPM served from a YUM repository |
| [trivy-viewer](https://github.com/duynhlab/trivy-viewer) | Dashboard that collects Trivy Operator reports from many clusters |
| [release-radar](https://github.com/duynhlab/release-radar) | Tracks new releases of infrastructure tools on GitHub |
| [tf-local](https://github.com/duynhlab/tf-local) | Terraform and AWS lab that runs on a local AWS emulator |
| [wolfi-images](https://github.com/duynhlab/wolfi-images) | Minimal container images built on Wolfi |
| [base64-plugin](https://github.com/duynhlab/base64-plugin) | hyper-mcp WebAssembly plugin with base64 encode and decode tools |
