# Atmosphere in a Box — Releases

This repository publishes release binaries (`aiab`, `aiab-agent`) and multi-arch
runner container images (`ghcr.io/ashex/atmosphereinabox/runner`) built from
tagged revisions of the upstream repository at
<https://tangled.org/kandake.africa/atmosphereinabox>.

## Triggering a release

1. Push a semver tag (for example `v0.9.0`) to
   `git@tangled.org:kandake.africa/atmosphereinabox`.
2. In GitHub Actions, run the **Release aiab binaries and runner image**
   workflow (`workflow_dispatch`) with `version` set to that tag (and
   optionally `prerelease: true`).
3. The workflow clones the tag from Tangled, runs `go vet` and `go test`,
   builds `aiab` (Linux/macOS, `amd64`/`arm64`) and `aiab-agent` (Linux,
   `amd64`/`arm64`), publishes the multi-arch runner image to GHCR, and
   creates the GitHub Release with checksums and the image digest.
