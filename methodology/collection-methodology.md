# Collection Methodology

Researcher: Elarumi Research
Collection date: 14 December 2026

## Objective

Assess public reporting and available threat-intelligence
metadata relating to syslab.sbs, syscore.sbs, and the
separately reported IPv4 address 217.60.183.125.

## Sources consulted

- RDAP domain and IP registration records.
- Google DNS-over-HTTPS JSON responses.
- Certificate Transparency search via crt.sh.
- URLScan public search metadata.
- URLhaus public ASN feed.
- AlienVault OTX indicator general-information API.
- Public GitHub issue and comment records.

## Collection approach

Requests were limited to public registration data,
DNS information, public search metadata, and documented
threat-intelligence interfaces.

The investigation did not retrieve suspected payloads,
execute commands, or interact directly with suspicious
infrastructure.

## Evidence handling

Observations are recorded separately from interpretations.

Third-party classifications are attributed to their
respective providers. Public comments are treated as
allegations unless independently corroborated.

Failed retrievals and access limitations are documented.
A failed lookup is not interpreted as proof that an
indicator is safe or that evidence does not exist.

## Limitations

- URLhaus host-page requests returned browser-verification
  challenges.
- URLScan detailed-result requests returned HTTP 403.
- OTX returned no associated pulses for the queried indicators.
- The original social-media report could not be independently
  retrieved.
- The GitHub issue body did not contain the command referenced
  by its warning comment.
- No payload or successful execution was independently verified.

## Reproducibility

The public notes describe the sources, observations,
collection limitations, and interpretation.

Raw responses and local collection artefacts are excluded
from this public release. No claim is made that this release
contains every record collected during the investigation.
