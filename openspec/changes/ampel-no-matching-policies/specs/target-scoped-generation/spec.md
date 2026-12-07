## ADDED Requirements

### Requirement: FR-001 Ampel rejects a zero-match generation request

Ampel MUST return a failed Generate response with a diagnostic when
a nonempty set of assessment configurations matches no granular
policies. It MUST NOT publish a bundle or index update for that
request. The response uses the existing Generate success and error
fields. A partial match MUST still generate artifacts containing
only its matched granular policies.

#### Scenario: No granular policies match after a successful run

- **Given** a target already has generated artifacts for two checks
- **When** Generate receives only unmapped requirements for that
  same target
- **Then** Generate MUST report failure and identify the absence of
  matching granular policies
- **And** it MUST NOT publish new generation artifacts or alter the
  existing index entry

#### Scenario: Some requested requirements match

- **Given** one mapped and one unmapped requested requirement
- **When** Generate runs for the target
- **Then** Generate MUST succeed and index a bundle that includes
  only the mapped check

#### Scenario: No granular policies match on the first run

- **Given** a target with no prior generation
- **When** Generate receives only unmapped requirements
- **Then** Generate MUST report failure and MUST NOT create a scan
  configuration or target index entry
