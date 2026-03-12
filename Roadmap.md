# Roadmap

> **Live tracker:** [GitHub Project Board](https://github.com/users/coaxk/projects/3)
> This page explains the strategy. The board tracks individual tasks.

---

## Current Focus — Infrastructure & Quality

| Task | Status |
|------|--------|
| SECURITY.md + GitHub infrastructure | In Progress |
| CI/CD: test matrix (Python + Node), CodeQL, Bandit, Trivy | In Progress |
| Documentation review | TODO |
| Backend API tests | TODO |
| Frontend component tests | TODO |

## Near Term — v1.7.0

> Features parked from v1.6.1 development.

| Task | Effort |
|------|--------|
| Full onboarding wizard — guided first-run setup | High |
| YAML diff viewer — preview compose changes before apply | Medium |
| Compose file backup and apply system | Medium |
| Docker image optimization | Medium |

## Medium Term — Features

| Task | Effort |
|------|--------|
| Tuning profiles — save/load named configurations | Medium |
| Batch language operations — enable/disable groups | Low |
| Subgen log parsing improvements | Medium |
| Connection health monitoring — periodic ping | Low |
| Export tuning config as shareable JSON/YAML | Low |
| Import community profiles from subbrainarr-profiles | Medium |
| Dark/light theme toggle | Low |
| Language data validation — automated Subgen parity check | Medium |

## Long Term — Ecosystem

| Task | Effort |
|------|--------|
| Shared code extraction — compose parser for ecosystem | High |

## Design Principles

- **Subgen parity** — support every language Subgen supports, with correct tuning defaults
- **Hardware-aware** — recommendations adapt to GPU/CPU, never suggest impossible configs
- **Explain everything** — "What will happen" previews, explainer text, guided wizards
- **Non-destructive** — preview before apply, backup before modify
