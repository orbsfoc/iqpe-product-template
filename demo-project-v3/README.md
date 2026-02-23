# Demo Project V3 Readiness Fixture

This demo project is a deterministic test fixture for IQPE v2 feature coverage.

## Purpose

- Provide a minimal third demo project that exercises feature-01 through feature-09 artifacts.
- Enable repeatable readiness checks using Go tooling only.

## Run readiness check

From `Tooling/docflow`:

```bash
go run ./cmd/docflow v2-demo-readiness \
  --demo-root ../../portfolio/iqpe-product-template/demo-project-v3 \
  --report ../../portfolio/iqpe-product-template/demo-project-v3/artifacts/v2-demo-readiness-report.yaml
```

## Expected result

- Command exits successfully.
- Report status is `pass`.
