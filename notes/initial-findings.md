# Elarumi Cybersecurity Investigation
## Initial Findings

Collection date: 14 December 2026
Researcher: Elarumi Research
Method: Passive public-source intelligence

### Reported indicators

- syslab[.]sbs
- syscore[.]sbs
- 217[.]60[.]183[.]125
- Reported download path: /bin/u

### Domain registration

syslab.sbs:
- RDAP registration: 2026-12-10
- Nameservers: Cloudflare
- Expiration: 2027-12-10

syscore.sbs:
- RDAP registration: 2026-12-09
- Nameservers: Cloudflare
- Expiration: 2027-12-09

### IP registration

- Address: 217.60.183.125
- Network: 217.60.183.0/24
- Registered organisation: ExpressHost Ltd
- Country in RDAP: Germany

Network registration identifies the network organisation.
It does not identify the customer or the operator of any
reported activity.

### Collection limitations

- The syslab.sbs certificate query timed out.
- The syscore.sbs certificate query returned HTTP 404.
- URLScan detailed-result retrieval returned HTTP 403.
- Individual URLhaus host pages returned browser-verification
  challenges.
- The reported download endpoint was not directly accessed.

### Confidence

Domain registration and IP allocation:
Observed in RDAP responses.

Malicious activity:
Supported by third-party threat-intelligence classifications
and a public warning, with limitations documented separately.

Common ownership:
Not established.

Attribution:
Not established.
