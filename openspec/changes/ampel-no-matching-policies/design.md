# Design

## Decision

In `cmd/ampel-provider/server/server.go`, keep matching and warning
logic as it is. When `convert.MatchPolicies` returns no matches,
return a `GenerateResponse` with `Success: false` and an error
message explaining that no granular policies matched the requested
requirements. Return before writing the bundle, scan configuration,
or target index.

The existing `complyctl` Generate route treats `Success: false` as
an operational error and stops before calling Scan. Old artifacts
can remain on disk for other runs. There is no distinction between a
full and filtered request on the existing Generate interface; this
failure therefore applies to both.

## Alternatives

- Publish an explicit empty selection and teach Scan to handle it.
  That requires changes to both RPCs and would represent zero
  matches as a successful generation. The chosen behavior reports
  it as a configuration error instead.
- Make the host inspect Ampel's bundle or generation index. That
  duplicates provider-specific mapping and storage logic in the
  host. Ampel already has all the information at the match point.

## Verification

Update the cold-workspace zero-match tests and add a warm-workspace
regression. Reuse the established request and index fixtures; verify
the Generate response and selected artifacts. Verify the host
workflow with a pinned build, checking actual engine selection and
the absence of an engine invocation after zero matches.
