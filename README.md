# TAINUX Cognitive Diff

[![License](https://img.shields.io/badge/License-Apache%202.0-red.svg)](LICENSE)
[![Go](https://img.shields.io/badge/Go-1.22+-blue)](https://go.dev)
[![OKD](https://img.shields.io/badge/OKD-4.12--4.21-red)](https://okd.io)
[![CI](https://github.com/tainuxsoftware/cognitive-diff/actions/workflows/ci.yml/badge.svg)](https://github.com/tainuxsoftware/cognitive-diff/actions/workflows/ci.yml)

**TAINUX Cognitive Diff** - Infrastructure change analysis with full contextual impact assessment.

Evaluates every modification to your OKD or OpenShift environment, explains the cascading risks across workloads and dependencies, and surfaces actionable guidance before a single change reaches production.

**Website:** [tainux.io](https://tainux.io)

---

## Features

- Pre-deploy risk scoring for Kubernetes manifests and Helm releases
- Dependency graph analysis across namespaces and services
- AI-generated change summaries with severity classification
- GitOps integration with automated diff review on pull requests

## Quick install

```bash
helm repo add tainux https://charts.tainux.io
helm repo update
helm install cognitive-diff tainux/cognitive-diff \
  -n tainux-system --create-namespace
```

## Repository structure

```
cognitive-diff/
├── api/v1alpha1/          CRD types
├── cmd/cognitive-diff/    Main entrypoint
├── internal/
│   ├── controller/        Kubernetes operator controller
│   ├── analyzer/          Change impact analysis engine
│   ├── git/               GitOps / PR integration
│   ├── reporter/          Report generation
│   └── api/               REST API handlers
├── deploy/
│   ├── helm/              Helm chart source
│   └── manifests/         Raw Kubernetes manifests
└── docs/
```

## License

Apache 2.0 — [TAINUX Software](https://tainux.io)
