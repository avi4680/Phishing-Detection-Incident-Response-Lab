# Module 4 — IOC Extraction, Analysis & Documentation

## 1. Objective

Extract, classify, analyse, and document Indicators of Compromise (IOCs) identified during the phishing simulation, email analysis, and threat intelligence investigation.

The objective is to organize investigation artifacts into a structured IOC register and distinguish between suspicious indicators, legitimate infrastructure, local simulation artifacts, and unconfirmed indicators.

This module demonstrates how IOC documentation supports security monitoring, threat investigation, and incident response.

## 2. Tools and Sources

| Tool / Source | Purpose |
|---|---|
| GoPhish | Identify simulation-related artifacts |
| Gmail Original Message | Extract email headers and embedded URLs |
| Kali Linux | Investigation environment |
| PhishTank | Identify reported phishing URLs |
| VirusTotal | Investigate URL reputation |
| MXToolbox | Examine domain and DNS information |
| AbuseIPDB | Investigate IP reputation |
| Markdown | Maintain the IOC register |

## 3. IOC Extraction Methodology

Indicators are extracted from the evidence collected during the previous project modules.

### Step 1 — Review Email Evidence

Open the original email and inspect:

- Sender and recipient information.
- Email subject.
- Embedded URLs.
- Received headers.
- Sending application identifiers.
- Authentication results.

### Step 2 — Extract URL Components

Examine each suspicious URL and identify:

- Protocol.
- Domain or IP address.
- URL path.
- Query parameters.
- Tracking identifiers.

### Step 3 — Review Threat Intelligence Findings

Use the results documented in Module 3 to identify:

- Reported phishing URLs.
- Associated domains.
- Resolved IP addresses.
- Reputation classifications.
- Additional infrastructure information.

### Step 4 — Record the Source

Every indicator should have a documented source.

An indicator without supporting context should not automatically be classified as malicious.

---

## 4. IOC Register

The following register contains the artifacts identified during the project's investigations.

| IOC ID | Indicator Type | Indicator Value | Source | Classification |
|---|---|---|---|---|
| IOC-001 | URL | `http://127.0.0.1/?rid=SAMPLE123` | Simulation email | Local simulation |
| IOC-002 | IP Address | `127.0.0.1` | Extracted URL | Loopback |
| IOC-003 | Tracking Parameter | `rid=SAMPLE123` | Email body | Simulation metadata |
| IOC-004 | Domain | `gmail.com` | Email headers | Legitimate email infrastructure |
| IOC-005 | IP Address | `209.85.220.65` | Received header | Email infrastructure; illustrative value |
| IOC-006 | Application Identifier | `gophish` | X-Mailer header | Simulation application |
| IOC-007 | Email Subject | `Urgent: Suspicious Activity on your Microsoft Account` | Email header | Phishing simulation characteristic |
| IOC-008 | URL | `https://tuilianmeng.com/` | PhishTank / VirusTotal | Suspicious |
| IOC-009 | Domain | `tuilianmeng.com` | URL analysis / MXToolbox | Suspicious |
| IOC-010 | IP Address | `95.85.244.113` | VirusTotal / MXToolbox | Unconfirmed |

**Important:** Some email-related values are anonymized or illustrative placeholders. They must not be treated as independently verified operational indicators.

The public phishing sample was recorded as PhishTank entry `9566126`.

Source: https://phishtank.org/phish_detail.php?phish_id=9566126

---

## 5. Indicator Analysis and Classification

### 5.1 IOC-001 — Local Phishing Simulation URL

**Value:** `http://127.0.0.1/?rid=SAMPLE123`

**Source:** Original GoPhish simulation email.

**Analysis:**

- Uses HTTP.
- Points to the loopback address.
- Contains a GoPhish tracking parameter.
- Was configured for the local landing page.

**Classification:** Local Simulation Artifact.

**Recommended Action:**

Keep the simulation URL restricted to the authorized testing environment. Do not classify it as an external malicious URL.

### 5.2 IOC-002 — Loopback IP Address

**Value:** `127.0.0.1`

**Source:** Extracted URL.

**Analysis:**

The address is reserved for loopback communication and refers to the local machine.

It is not a publicly routable attacker IP address.

**Classification:** Loopback / Local Infrastructure.

**Recommended Action:**

Do not treat this address as external malicious infrastructure or use it as a malicious-IP blocking indicator.

### 5.3 IOC-003 — GoPhish Tracking Parameter

**Value:** `rid=SAMPLE123`

**Source:** Embedded URL parameter.

**Analysis:**

The `rid` parameter is used by GoPhish to associate tracked requests with campaign recipients.

**Classification:** Simulation Metadata.

**Recommended Action:**

Use tracking information only within the authorized simulation. Avoid publishing actual recipient-specific tracking identifiers.

### 5.4 IOC-004 — Sender and Signing Domain

**Value:** `gmail.com`

**Source:** Email sender and DKIM authentication information.

**Analysis:**

Gmail was used as the sender and signing infrastructure for the controlled simulation email.

The presence of a legitimate email-service domain does not establish that the message content or claimed brand identity is legitimate.

**Classification:** Legitimate Email Infrastructure.

**Recommended Action:**

Do not classify or block the domain based solely on its appearance in the simulation email. Investigate the sender identity and message context separately.

### 5.5 IOC-005 — Outbound Mail Server IP

**Value:** `209.85.220.65`

**Source:** Received header in the original email investigation.

**Analysis:**

The address was recorded as associated with Google outbound mail infrastructure in the original documentation.

This is an illustrative/anonymized value and should not be treated as a verified IOC without checking the original message evidence.

**Classification:** Email Infrastructure Artifact.

**Recommended Action:**

Do not classify the address as malicious based solely on its appearance in the email header.

### 5.6 IOC-006 — Sending Application Identifier

**Value:** `gophish`

**Source:** `X-Mailer` header.

**Analysis:**

The header identifies GoPhish as the application used to generate and submit the controlled simulation email.

**Classification:** Informational Application Identifier.

**Recommended Action:**

Use this artifact to understand the origin of the controlled test email.

### 5.7 IOC-007 — Suspicious Email Subject

**Value:** `Urgent: Suspicious Activity on your Microsoft Account`

**Source:** Original email subject header.

**Analysis:**

The message uses urgency and Microsoft-themed account-security messaging.

These are characteristics commonly used in phishing-themed communication.

**Classification:** Phishing Simulation Characteristic.

**Recommended Action:**

Encourage recipients to verify unexpected account-security messages through official channels.

### 5.8 IOC-008 — Public Phishing URL

**Value:** `https://tuilianmeng.com/`

**Source:** PhishTank and VirusTotal investigation.

**Original Findings:**

- Listed in the documented PhishTank sample.
- VirusTotal detection ratio: 5/93.
- Five displayed security vendors classified the URL as phishing or malicious.
- Associated IP: `95.85.244.113`.

**Classification:** Suspicious URL.

**Recommended Action:**

Treat the URL as suspicious based on the original intelligence findings. Recheck its current reputation before using it in an operational blocking decision.

### 5.9 IOC-009 — Public Domain

**Value:** `tuilianmeng.com`

**Source:** VirusTotal and MXToolbox.

**Original Findings:**

- The domain was associated with the investigated public URL.
- MXToolbox returned an A record.
- The A record resolved to `95.85.244.113`.
- A DMARC record was not found during the original lookup.

**Classification:** Suspicious Domain.

**Recommended Action:**

Retain the domain as an investigation indicator. The missing DMARC record is a configuration observation, not independent proof of malicious activity.

### 5.10 IOC-010 — Associated Hosting IP

**Value:** `95.85.244.113`

**Source:** VirusTotal and MXToolbox.

**Original Findings:**

- Associated with the public URL in VirusTotal.
- Resolved by MXToolbox through the domain's A record.
- AbuseIPDB confidence score: 0%.
- No abuse reports were listed at the time of investigation.

**Classification:** Unconfirmed IP.

**Recommended Action:**

Do not automatically classify the IP as malicious. Maintain its relationship to the suspicious URL and domain, and seek additional evidence before making a blocking decision.

---

## 6. IOC Classification Framework

Indicators are classified according to the evidence available during the investigation.

| Classification | Meaning | Example from Project |
|---|---|---|
| Malicious | Sufficient evidence establishes malicious activity | No external IP confirmed malicious in this investigation |
| Suspicious | Associated with suspicious activity or threat-intelligence detections | `tuilianmeng.com` |
| Unconfirmed | Evidence is insufficient to establish maliciousness | `95.85.244.113` |
| Benign / Infrastructure | Identified as legitimate service infrastructure in the investigation context | Gmail infrastructure |
| Local Simulation | Created as part of the authorized lab | `127.0.0.1` |
| Informational | Useful investigation context but not inherently malicious | `gophish` header |

**Classification principle:** An indicator's classification should be based on its context, source, supporting evidence, and level of confidence.

An IP address associated with a suspicious domain should not automatically inherit the domain's malicious classification.

---

## 7. Cross-Platform Correlation

The indicators from Module 3 were compared to establish relationships between the public phishing URL, domain, and associated IP.

| Indicator | Supporting Source | Observation |
|---|---|---|
| `https://tuilianmeng.com/` | PhishTank | Listed phishing sample |
| `https://tuilianmeng.com/` | VirusTotal | 5/93 detections |
| `tuilianmeng.com` | MXToolbox | A record found |
| `95.85.244.113` | VirusTotal | Associated IP |
| `95.85.244.113` | MXToolbox | Same A record IP |
| `95.85.244.113` | AbuseIPDB | 0% abuse confidence |

### Correlation Findings

1. VirusTotal associated the investigated URL with `95.85.244.113`.
2. MXToolbox resolved the domain to the same IP address.
3. The original DMARC lookup displayed a warning.
4. AbuseIPDB reported no abuse reports for the IP at the time of investigation.

### Overall Assessment

The URL and domain were classified as suspicious based on the available PhishTank and VirusTotal evidence.

The associated hosting IP remained unconfirmed because AbuseIPDB did not independently identify it as abusive.

This distinction prevents a domain's reputation from being incorrectly attributed to every piece of infrastructure associated with it.

---

## 8. IOC Handling and Investigation Recommendations

When maintaining an IOC register, the following practices should be followed:

### Evidence Preservation

- Preserve the original email and headers.
- Record where each indicator was extracted.
- Retain supporting threat-intelligence reports.
- Record the date and time of external lookups.

### Classification

- Separate suspicious indicators from confirmed malicious indicators.
- Distinguish simulation artifacts from public infrastructure.
- Reassess classifications when new evidence becomes available.
- Avoid relying exclusively on reputation scores.

### Security Monitoring

- Monitor suspicious domains and URLs where appropriate.
- Correlate indicators with available endpoint and network logs.
- Investigate related account and authentication activity.
- Avoid blocking legitimate infrastructure without supporting evidence.

### Documentation

Every IOC should contain:

- Unique identifier.
- Indicator type.
- Indicator value.
- Source.
- Context.
- Classification.
- Supporting evidence.
- Recommended action.

---

## 9. Evidence and Screenshots

Evidence should demonstrate how indicators were extracted and classified.

Suggested screenshot organization:

```text
04-IOC-Analysis/
├── README.md
└── screenshots/
    ├── extracted-email-indicators.png
    ├── local-gophish-url.png
    ├── public-url-reputation.png
    ├── domain-ip-correlation.png
    └── ioc-register.png
```

The screenshots should support the original investigation rather than present fabricated or reconstructed lookup results.

Redact personal email addresses, tracking identifiers, and other sensitive values before uploading.

---

## 10. Investigation Limitations

- The original GoPhish simulation used localhost infrastructure.
- Some simulation-related values are illustrative or anonymized.
- The public phishing sample was investigated through third-party intelligence platforms.
- VirusTotal results represent vendor assessments at the time of the original lookup.
- MXToolbox results represent the DNS and DMARC configuration observed at the time.
- AbuseIPDB showed no abuse reports for the associated IP during the original investigation.
- A zero abuse score does not prove that an IP is safe.
- The associated hosting IP was not confirmed malicious.
- No direct interaction with the public phishing website was performed.
- No production blocking, remediation, or automated IOC-enrichment system was implemented as part of this module.

---

## 11. Conclusion

This module organized the artifacts collected during the phishing simulation, email-header investigation, and public threat-intelligence assessment into a structured IOC register.

The investigation distinguished between local simulation artifacts, legitimate infrastructure, suspicious indicators, and unconfirmed infrastructure.

The public phishing sample was classified as suspicious based on the original PhishTank and VirusTotal findings, while its associated IP remained unconfirmed because the available AbuseIPDB results did not establish malicious activity.

The module demonstrates the importance of evidence-based IOC classification and cross-platform intelligence correlation.

Maintaining accurate IOC records helps analysts communicate findings, reduce false positives, and support appropriate security investigation and incident response decisions.

## Disclaimer

This IOC register was created as part of an authorized educational cybersecurity investigation.

It documents controlled GoPhish simulation artifacts and findings from a separate public phishing URL investigation. It does not claim that the associated hosting IP or email-service infrastructure was confirmed malicious.
