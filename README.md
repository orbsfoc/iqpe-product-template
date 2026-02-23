# iqpe-product-template

Repository template for product delivery repos using IQPE workflow, evidence contracts, and release governance.

## Owns

- Baseline product repo structure
- Required workflow prompts and phase gates
- Required evidence artifact conventions
- Standard CI workflow baselines for docs and governance checks
- `template-skeleton` baseline for initializing new product repos

## Required standards

- Product repos must keep phase outputs in deterministic locations.
- Gates must produce PASS/FAIL/BLOCKED with evidence links.
- Changelog and impacted key-doc references are mandatory at development/release gates.

## Demo V3 readiness fixture

- Use `demo-project-v3` as the third demo project baseline for v2 feature validation.
- Run deterministic readiness check from the runtime repo (`iqpe-mcp-runtime`):

```bash
cd Tooling/docflow
go run ./cmd/docflow v2-demo-readiness \
	--demo-root ../../../iqpe-product-template/demo-project-v3 \
	--report ../../../iqpe-product-template/demo-project-v3/artifacts/v2-demo-readiness-report.yaml
```

- Treat readiness as successful only when report summary status is `pass`.

## CI and hosting

- GitHub Actions is the active CI host for early testing.
- Product-template checks should remain portable by preserving command contracts.
- Follow `CI-HOSTING-PORTABILITY.md` in this repo after extraction.

## Extraction provenance

- See `EXTRACTION-MANIFEST.md` for source mapping from monorepo paths.
