# SysLab / SysCore Campaign — Evidence Assessment

Date: 2026-12-14
Researcher: Elarumi Research

## 1. Executive assessment

Public threat-intelligence records associate syscore.sbs
and syslab.sbs with malware-download classifications.

URLhaus provides the strongest direct threat-intelligence
classification currently collected. Its ASN feed includes
ClickFix and PowerShell-related tags for syscore.sbs.

A public GitHub comment retrieved directly from issue #610
confirms that a warning about syslab.sbs was posted on
2026-12-10. The comment alleges that a command attributed
to another account downloads and executes a virus. The
retrieved issue body does not contain that command, so the
allegation cannot be independently validated from the
retrieved issue record.

AlienVault OTX returned no associated pulses for either
domain or the reported IP address.

The available evidence supports treating both domains as
suspicious infrastructure. It does not establish the exact
payload, successful execution, the operator's identity, or
a definitive connection between the reported IP and either
domain.

## 2. Evidence matrix

### URLhaus

Observation:
- syscore.sbs appears in the ASN 13335 feed.
- Its entries are classified as malware_download.
- Associated tags include ClickFix, iex-irm, Powershell
  and ua-ps.
- Feed timestamp: 2026-12-10 10:03:22.
- syslab.sbs appears in the same feed.
- Its entries are classified as malware_download.
- Feed timestamp: 2026-12-14 06:05:39.
- The syslab entries are marked offline.
- The feed lists Cloudflare ASN 13335 addresses for
  these domain entries.

Assessment:
Useful threat-intelligence corroboration. These are
provider classifications, not independent proof of
payload execution or operator attribution.

The listed Cloudflare addresses are not confirmed origin
server addresses and must not be conflated with the
separately reported IP address 217.60.183.125.

### GitHub public report

Source:
https://github.com/windows-GPU-UNLOCK/Windows-GPU-UNLOCK/issues/610

Relevant comment:
https://github.com/windows-GPU-UNLOCK/Windows-GPU-UNLOCK/issues/610#issuecomment-7602161474

Observation:
- Issue #610 was created by marcpinet at
  2026-12-10 21:58:03 UTC.
- The issue body contains a hardware compatibility
  inventory.
- A comment by marcpinet was created at
  2026-12-10 22:11:04 UTC.
- The comment warns readers not to execute a command
  attributed to @CorporalFeel.
- The comment explicitly mentions syslab.sbs.
- The comment alleges that the command downloads and
  executes a virus.
- The comment also describes the account as recently
  created and alleges bot activity.

Limitations:
- The retrieved issue body does not contain the command
  referenced by the comment.
- The comment is a public user's warning and allegation,
  not a forensic analysis or malware verdict.
- The command's original context and content have not
  been independently verified from the retrieved issue.
- The account-age and bot-activity claims have not been
  independently verified.
- The comment does not establish successful execution,
  infection, or a relationship with syscore.sbs.
- The original X post has not been independently verified.

Assessment:
This confirms that a public warning about syslab.sbs
was posted. It adds context to the reported activity but
does not independently prove the alleged command's
behaviour or the presence of malware on a user's device.

### AlienVault OTX

Observation:
- All three indicator requests returned HTTP 200.
- Both domains returned zero pulses.
- The IP returned zero pulses and reputation 0.

Assessment:
No associated OTX pulses were returned at collection time.
This does not establish that the indicators are benign.
The IP reputation value of zero is not proof of benign
activity.

### URLScan

Observation:
- Public scan records exist for both domains.
- Public scan records exist for 217.60.183.125.
- Domain scans show Cloudflare-facing infrastructure.
- Some scans have automated-analysis tags.
- The IP scan records an HTTP 200 response from its root path.
- Detailed result retrieval attempts returned HTTP 403.

Assessment:
Useful historical scan metadata, but automated-analysis
tags are not standalone malware verdicts. The available
records do not verify the alleged /bin/u payload endpoint.
The root-path scan does not establish what that separate
endpoint served.

### RDAP and DNS

Observation:
- syscore.sbs registration: 2026-12-09.
- syslab.sbs registration: 2026-12-10.
- Both use Cloudflare nameservers.
- 217.60.183.125 belongs to a registered network associated
  with ExpressHost Ltd.

Assessment:
These are infrastructure and registration observations.
They do not identify an operator or establish common ownership.
Cloudflare-facing DNS records do not establish the origin
server address of either domain.

## 3. Timeline

2026-12-09
- RDAP records show registration of syscore.sbs.

2026-12-10
- RDAP records show registration of syslab.sbs.
- URLhaus ASN feed records syscore.sbs as malware_download.
- URLScan records include automated-analysis tags for
  both domains.
- GitHub issue #610 is created at 21:58:03 UTC.
- A warning comment mentioning syslab.sbs is posted at
  22:11:04 UTC.

2026-12-11
- URLScan records a public scan of 217.60.183.125.

2026-12-14
- URLhaus ASN feed records syslab.sbs as malware_download
  and offline.
- Additional public URLScan records appear for both domains.
- OTX lookups return zero pulses for all three indicators.

## 4. Unresolved questions

1. Did 217.60.183.125/bin/u serve the reported payload?
2. Is there a verifiable relationship between syscore.sbs
   and syslab.sbs beyond timing and threat-intelligence records?
3. Are there independent records identifying the exact
   malware family or payload hash?
4. Can the original social-media claims and the GitHub
   comment's allegations be independently corroborated?
5. What is the reliable first-seen and last-seen window
   for each indicator?
6. Is there evidence that anyone successfully executed
   the command mentioned in the GitHub comment?

## 5. Attribution and confidence

Domain threat classification:
Supported by URLhaus records.

ClickFix / PowerShell association:
Supported for syscore.sbs by URLhaus feed tags.

Public warning about syslab.sbs:
Verified as a GitHub comment. Its malware claims remain
allegations rather than independently established findings.

Specific payload delivery through /bin/u:
Not independently verified.

Successful execution or infection:
Not established.

Relationship between the two domains:
Unresolved.

Relationship between the reported IP and the domains:
Unresolved.

Operator identity:
Unknown.

## 6. Research limitations

- URLhaus individual host pages returned browser challenges.
- URLScan detailed-result retrieval returned HTTP 403.
- OTX returned no associated pulses.
- The retrieved GitHub issue body does not contain the
  command referenced by its warning comment.
- The original X post remains unverified.
- No suspicious infrastructure was accessed directly.
- No payload was downloaded or executed.
- No CAPTCHA or access-control bypass was attempted.

## 7. Conclusion

The collected evidence supports a cautious warning about
syscore.sbs, syslab.sbs, and reported ClickFix-related
activity.

URLhaus provides threat-intelligence classifications for
both domains. A public GitHub comment confirms that a
warning about syslab.sbs was posted, but its claims about
the referenced command and malware behaviour have not
been independently verified.

The evidence does not justify identifying a particular
person or organisation as the operator. It also does not
establish successful execution, infection, or the exact
payload delivered through the reported endpoint.

Further conclusions require independently verifiable
payload, endpoint, or campaign evidence.
