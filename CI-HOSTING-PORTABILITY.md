# CI Hosting Portability (Product Template Repo)

## Current host

GitHub Actions is used for early testing.

## Command contract (host-neutral)

Every CI host must preserve these checks:

1. Required baseline docs exist (`README.md`, `CHANGELOG.md`, `OWNERS.md`, `docs/README.md`).
2. Template skeleton baseline files exist.
3. Demo fixture artifacts for feature-01 through feature-09 exist.

## Migration rule

When moving away from GitHub, port checks with identical command semantics first, then optimize.
