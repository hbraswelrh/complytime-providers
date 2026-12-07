# Proposal

## Why

When Ampel's Generate RPC finds no matching granular policies, it
returns success without updating the target's generation index.
`complyctl` can then call Scan, which reuses the target's previous
bundle and evaluates checks outside the new selection.

## What Changes

- Return a failed Generate response when a nonempty list of requested
  requirements maps to zero granular policies.
- Preserve partial matches: Generate continues to publish only the
  matched granular policies.
- Verify the full, partial, zero-match, and restored-full sequence
  against the same target.

## Capabilities

### Modified Capabilities

- `target-scoped-generation`: Ampel exposes an unmatched selection as
  a generation failure, so the host does not proceed to Scan.

## Impact

- Ampel Generate callers receive an operational error for zero
  matches, including when no prior generation exists.
- No provider API, complypack format, or OPA changes are needed.
- Once a fixed build passes the scoped-execution regression,
  `complyctl` can enable that build for `scan --control-id`.
