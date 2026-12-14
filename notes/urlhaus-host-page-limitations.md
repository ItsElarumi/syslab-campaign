# URLhaus Host Page Retrieval Limitations

Date: 2026-12-14
Researcher: Elarumi Research

## Collection results

The ASN 13335 feed was retrieved successfully and contained
entries for syscore.sbs and syslab.sbs.

Three individual host-page requests returned HTTP 200 but
the response bodies contained URLhaus browser-verification
pages with an hCaptcha challenge.

Affected pages:
- syscore.sbs
- syslab.sbs
- 217.60.183.125

## Evidence interpretation

HTTP 200 confirms that a webpage was returned. It does not
confirm that a host intelligence report was retrieved.

The three HTML responses were retained as retrieval evidence
in the private research workspace. They are not host
intelligence reports and are not included in this public release.

The ASN feed entries remain usable as observations of what
URLhaus published at collection time.

## Limitations

- Individual host reports were not obtained.
- No CAPTCHA bypass was attempted.
- No suspicious infrastructure was contacted.
- The ASN feed entries do not establish origin-server IPs.
- The available records do not independently establish
  common ownership or campaign attribution.

## Next steps

Use documented public data interfaces and other independent
threat-intelligence sources.
