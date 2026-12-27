# env-check-runner

Reproducible container runtime for automated checks.

## Overview

Provides a lightweight, stateless container runtime with dual light and browser profiles for isolated automated command execution.

## Container Profiles

- `light`: Go runtime (`env-check`) + CLI utilities (`Dockerfile.light`)
- `browser`: Playwright Chromium + CLI utilities (`Dockerfile.browser`)

## Automation Workflows

- `.github/workflows/ci-images.yml` (CI Images): Builds and publishes `ghcr.io/garbles-jib/env-check-runner:light` and `:browser`
- `.github/workflows/sandbox-run.yml` (Sandbox Run): On-demand dispatch runner

## Local Development

```bash
make test
make build
```
