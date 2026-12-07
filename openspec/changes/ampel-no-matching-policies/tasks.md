# Tasks

## 1. Reject unmatched generation requests

- [x] 1.1 Update the zero-match tests in
  `cmd/ampel-provider/server/server_test.go`. Add a warm case
  with an existing target index and a mixed matched/unmatched
  case that verifies only the mapped check is published.
- [x] 1.2 Make `Generate` return a failed response before writing
  artifacts when no granular policies match. Verify the Ampel
  server tests with `go test -race ./cmd/ampel-provider/server`.

## 2. Verify provider and host compatibility

- [x] 2.1 Run the repository CI-equivalent build, test, and lint
  commands. Document the zero-match behavior in the changelog.
  Podman build and tests passed. Lint reported the same G703
  finding in `internal/evidence/evidence.go` on the baseline.
- [x] 2.2 Build Ampel at a pinned revision. Verify full, partial,
  no-match, and restored-full runs for the same target with the
  `complyctl` control filter. Assert that the zero-match run
  stops before engine invocation, then record the verified build
  for host enablement.
  Verified `7ff0a37` as `0.3.0-dev.g7ff0a37` in Podman through
  the host's `tests/cross-repo/control_filter_test.sh` using
  Ampel 1.4.2 and a deterministic Snappy attestation.
