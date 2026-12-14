# SysLab / SysCore Campaign Investigation

**Elarumi Security Research**
**Research date: 14 December 2026**

An evidence-led, passive investigation into public reports and
threat-intelligence records concerning two suspicious domains:

- `syslab[.]sbs`
- `syscore[.]sbs`

## Executive summary

URLhaus public threat-intelligence records classify both
domains as malware-download indicators. Its ASN feed includes
ClickFix and PowerShell-related tags for `syscore[.]sbs`.

A public GitHub comment posted on 10 December 2026 warns
readers about a command allegedly associated with
`syslab[.]sbs`. The command itself was not present in the
retrieved issue body, so its contents and behaviour could not
be independently verified from that record.

These records support treating both domains as suspicious.
However, the available evidence does not establish the exact
payload, successful execution, infection, common ownership,
or operator identity. URLhaus is one intelligence provider;
its classifications are not independent forensic confirmation.

## Investigation contents

- [Evidence assessment](notes/evidence-assessment.md)
- [Initial findings](notes/initial-findings.md)
- [GitHub report review](notes/github-report-review.md)
- [AlienVault OTX findings](notes/otx-findings.md)
- [URLhaus retrieval limitations](notes/urlhaus-host-page-limitations.md)
- [URLScan retrieval limitations](notes/urlscan-retrieval-limitations.md)
- [Collection methodology](methodology/collection-methodology.md)

## Safety and scope

This project uses passive public-source research.

- No suspicious payload was downloaded or executed.
- No direct connection to the reported download endpoint was made.
- No CAPTCHA or access-control bypass was attempted.
- No executable commands are reproduced.
- No attribution is made against a person or organisation.

Third-party scan metadata was reviewed without treating it
as proof of direct researcher interaction with the infrastructure.

Do not run commands copied from unsolicited replies or
comments. Verify technical instructions independently.

## Evidence standards

This investigation distinguishes:

1. Directly observed public records.
2. Third-party threat-intelligence classifications.
3. Public allegations that remain unverified.
4. Questions for which evidence is not currently available.

A provider classification is not equivalent to independent
forensic confirmation. Absence of a report from one provider
does not establish that an indicator is benign.

## Research transparency

The public release contains reviewed notes and methodology.
Raw collection responses, local backups, and working files
are deliberately excluded.

Findings reflect the sources and collection period documented
in the reports. They may change as new evidence becomes
available.

## Researcher

**Elarumi Security Research**

Beyond the Game. Beyond expectations.
