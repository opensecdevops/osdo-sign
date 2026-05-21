# osdo-sign

> Part of the [OSDO Framework](https://github.com/opensecdevops/osdo) — Open SecDevOps

Sign artifacts and container images using Cosign/Sigstore

## Quick Start

```yaml
- uses: opensecdevops/osdo-sign@v2
```

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `artifact` | Artifact or image to sign | Yes | `""` |
| `key` | Signing key or reference | No | `""` |
| `method` | Signing method (cosign, gpg, etc.) | No | `cosign` |

## Outputs

| Output | Description |
|--------|-------------|
| `signature` | Path to signature file |

## Example

```yaml
name: Security Scan
on: [push, pull_request]

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: opensecdevops/osdo-sign@v2
        with:
          artifact: "ghcr.io/acme/sample-app:latest"
          key: "cosign.key"
          method: "cosign"
```

## Part of OSDO

This action is part of the [OSDO Framework](https://github.com/opensecdevops/osdo). Use it standalone or combine with other OSDO actions:

- [osdo-sast](https://github.com/opensecdevops/osdo-sast) — Static Analysis
- [osdo-sca](https://github.com/opensecdevops/osdo-sca) — Dependency Scanning
- [osdo-secrets-scan](https://github.com/opensecdevops/osdo-secrets-scan) — Secret Detection
- [osdo-container-scan](https://github.com/opensecdevops/osdo-container-scan) — Container Security
- [osdo-iac-scan](https://github.com/opensecdevops/osdo-iac-scan) — IaC Scanning
- [osdo-sbom](https://github.com/opensecdevops/osdo-sbom) — SBOM Generation
- [osdo-sign](https://github.com/opensecdevops/osdo-sign) — Artifact Signing

## License

Apache-2.0
