# Module 3 — Threat Intelligence Investigation

## 1. Objective

Investigate indicators extracted from the controlled GoPhish simulation and the email analysed in Module 2.

This module also includes an independent investigation of a publicly reported phishing URL using multiple threat-intelligence platforms.

The objective is to:

- Extract URLs, domains and IP addresses.
- Investigate URL reputation.
- Examine domain and DNS information.
- Analyse IP reputation.
- Correlate findings from multiple threat-intelligence sources.
- Classify indicators based on available evidence.

## 2. Tools and Resources

| Tool | Purpose |
|---|---|
| GoPhish | Identify locally generated tracking URLs |
| Gmail Original Message | Extract email indicators |
| PhishTank | Identify publicly reported phishing samples |
| VirusTotal | URL and IP reputation investigation |
| MXToolbox | DNS and email-security configuration analysis |
| AbuseIPDB | IP address reputation investigation |
| Kali Linux | Investigation environment |

## 3. Investigation Methodology

The investigation is divided into two parts:

**Part A — Local GoPhish Investigation**

Extract and classify indicators from the controlled phishing simulation.

**Part B — Public Phishing URL Investigation**

Select a reported phishing URL and investigate its reputation, domain infrastructure and associated IP address using multiple intelligence platforms.

The public phishing website is not opened directly during this investigation.

---

# Part A — Local GoPhish Investigation

## 4. Indicator Extraction

### Objective

Identify useful indicators from the original phishing simulation email and its headers.

### Step 1 — Open the Original Email

1. Open the test email generated during Module 1.
2. Select Gmail's three-dot menu.
3. Select **Show original**.
4. Examine the email headers and embedded URLs.

### Step 2 — Identify Indicators

Look for:

- URLs in the email body.
- Sender domain.
- IP addresses in Received headers.
- Tracking parameters.
- Sending application identifiers.

### Step 3 — Record Extracted Indicators

The original investigation documented the following:

| Indicator | Observed Value | Description |
|---|---|---|
| URL | `http://127.0.0.1/?rid=SAMPLE123` | Local GoPhish landing-page URL |
| IP Address | `127.0.0.1` | Loopback address |
| Tracking Parameter | `rid` | GoPhish recipient tracking identifier |
| Sender Domain | `gmail.com` | Email sender/signing domain |
| Google Outbound Mail Server IP | `209.85.220.65` | Email delivery infrastructure (example/anonymized value) |
| Sending Application | `gophish` | Identified through X-Mailer header |

The tracking identifier is represented using a placeholder.

## 5. Local URL Analysis

### Extracted URL

`http://127.0.0.1/?rid=SAMPLE123`

### Step 1 — Examine the URL Structure

| Attribute | Value |
|---|---|
| Protocol | HTTP |
| Host | `127.0.0.1` |
| Port | 80 |
| Path | `/` |
| Query Parameter | `rid` |

### Step 2 — Understand the Destination

The address `127.0.0.1` is the loopback address.

It refers to the local machine making the request and is not a publicly routable attacker address.

The `rid` parameter is used by GoPhish to associate tracked requests with campaign recipients.

### Step 3 — Classify the URL

**Finding: Local Simulation URL**

The URL was configured for the local GoPhish simulation environment.

A public URL reputation lookup was not meaningful for this localhost address.

The address should not be classified as an external malicious IP.

---

# Part B — Public Phishing URL Investigation

## 6. Investigation Sample and Source

### Objective

Select a publicly reported phishing URL for an independent threat-intelligence investigation.

The original project used a sample from PhishTank.

### Previously Investigated Sample

| Attribute | Details |
|---|---|
| Source | PhishTank |
| PhishTank Entry ID | `9566126` |
| Reported URL | `https://tuilianmeng.com/` |
| Domain | `tuilianmeng.com` |

Reference:

https://phishtank.org/phish_detail.php?phish_id=9566126

### Reproduction Steps

1. Open the PhishTank website.
2. Search for the recorded entry ID or use the original detail-page link.
3. Examine the available submission information.
4. Record the reported URL, entry ID and current verification/online status where displayed.
5. Preserve the source reference.

**Important:** PhishTank's records can change. The original investigation findings below are historical observations, not guaranteed current results.

The website itself was not visited directly during the original investigation.

---

## 7. VirusTotal — URL Reputation Analysis

### Objective

Examine the reputation of the reported phishing URL using VirusTotal.

### Step 1 — Open VirusTotal

Website:

https://www.virustotal.com/

### Step 2 — Search the URL

1. Open VirusTotal.
2. Navigate to the search interface.
3. Enter the full reported URL:

   `https://tuilianmeng.com/`

4. Submit the search.
5. Open the corresponding URL report if available.

The URL should be entered with its protocol (`https://`).

### Step 3 — Examine the Detection Results

Inspect the following fields:

- Detection ratio.
- Security vendor classifications.
- Associated domain.
- Associated IP addresses.
- Last analysis date.
- HTTP response information, if available.

### Step 4 — Record the Original Findings

Your original investigation recorded:

| Attribute | Result |
|---|---|
| Domain | `tuilianmeng.com` |
| Associated IP | `95.85.244.113` |
| HTTP Status | `200` |
| Content Type | `text/html; charset=utf-8` |
| Detection Ratio | `5/93` |
| Report Date | 27 November 2026 |

### Security Vendor Detections

The following vendors flagged the URL:

| Security Vendor | Classification |
|---|---|
| Emsisoft | Phishing |
| Fortinet | Phishing |
| LevelBlue | Phishing |
| Netcraft | Malicious |
| Webroot | Malicious |

The other displayed vendors in the original screenshot showed clean results.

### Step 5 — Interpret the Results

Five out of 93 security vendors flagged the URL as phishing or malicious.

This provides a suspicious reputation signal, but the detection ratio alone does not establish universal agreement among security vendors.

The HTTP 200 response indicates that the server returned a successful HTTP response. It does not establish that the website is safe.

### Finding

Multiple security vendors flagged the investigated URL. The associated domain and IP address were extracted for further investigation.

Original VirusTotal report:

https://www.virustotal.com/gui/url/6c8a57a56498f826db72749cf4284dfd401216acdf06e9712daf8a1d737f7ec1/detection

**Evidence to capture:**

- URL search result.
- Detection ratio.
- Security vendor classifications.
- Associated IP information.

---

## 8. MXToolbox — Domain and DNS Investigation

### Objective

Examine the domain's DNS configuration and email-security records.

### Step 1 — Open MXToolbox

Website:

https://mxtoolbox.com/

Open the SuperTool interface.

### Step 2 — Perform an A Record Lookup

1. Enter the investigated domain:

   `tuilianmeng.com`

2. Select the DNS lookup or A record lookup option.
3. Execute the lookup.
4. Record the resolved IP address and TTL.

### Step 3 — Examine the Results

Your original investigation recorded:

| Attribute | Result |
|---|---|
| Record Type | A |
| Domain | `tuilianmeng.com` |
| Resolved IP | `95.85.244.113` |
| TTL | 10 minutes |
| DNS Record | Published |

### Step 4 — Perform a DMARC Lookup

1. Enter the domain.
2. Select the DMARC lookup option.
3. Execute the lookup.
4. Examine whether a DMARC record is published.

### Original DMARC Finding

MXToolbox displayed a warning indicating that a DMARC record was not found.

DMARC enables domain owners to publish policies governing how receivers should handle messages that fail DMARC authentication.

### Step 5 — Interpret the Results

The domain's A record resolved to `95.85.244.113`, matching the IP associated with the URL in the VirusTotal report.

The missing DMARC record is an email-security configuration observation.

It does not independently prove that the domain is malicious.

### Finding

DNS resolution was successful, and the domain was associated with the same IP identified during the VirusTotal investigation.

MXToolbox also displayed a DMARC-related warning.

**Evidence to capture:**

- A record lookup.
- Resolved IP address.
- TTL.
- DMARC lookup result.

---

## 9. AbuseIPDB — IP Reputation Investigation

### Objective

Determine whether the IP address identified during the previous investigations has been associated with reported abusive activity.

### Step 1 — Open AbuseIPDB

Website:

https://www.abuseipdb.com/

### Step 2 — Search the Associated IP

Enter:

`95.85.244.113`

Open the corresponding IP check result.

### Step 3 — Examine the Results

Inspect:

- Abuse confidence score.
- Number of abuse reports.
- ISP.
- Usage type.
- ASN.
- Country and city.
- Last reported activity, where available.

### Step 4 — Record the Original Findings

Your original investigation recorded:

| Attribute | Result |
|---|---|
| IP Address | `95.85.244.113` |
| Abuse Confidence Score | `0%` |
| Abuse Reports | None |
| ISP | Noyobzoda Faridduni Saidilhom |
| Usage Type | Data Center/Web Hosting/Transit |
| ASN | AS208885 |
| Country | Czechia |
| City | Veseli nad Moravou |
| Domain Name | Unknown |

### Step 5 — Interpret the Results

AbuseIPDB reported no abuse reports for the IP address at the time of the original lookup.

The abuse confidence score was 0%.

A zero score does not guarantee that an IP address is safe. It only describes the information available in the AbuseIPDB database at the time of the lookup.

### Finding

No abuse reports were listed for this IP address at the time of investigation.

The IP was associated with data center/web hosting/transit infrastructure according to the displayed lookup result.

**Evidence to capture:**

- IP search result.
- Abuse confidence score.
- Number of reports.
- Network and hosting information.

---

# 10. Cross-Platform Indicator Correlation

## Objective

Correlate findings from VirusTotal, MXToolbox and AbuseIPDB to develop a more complete assessment of the investigated URL and its associated infrastructure.

### Step 1 — Compare the URL, Domain and IP

| Indicator | VirusTotal | MXToolbox | AbuseIPDB |
|---|---|---|---|
| URL | 5/93 detections | Not assessed | Not assessed |
| Domain | `tuilianmeng.com` | A record found | Domain name unknown |
| IP Address | `95.85.244.113` | `95.85.244.113` | `95.85.244.113` |
| Reputation | Multiple vendor detections | DNS and DMARC findings | 0% abuse confidence |

### Step 2 — Identify Relationships

The original investigation established the following relationships:

1. VirusTotal associated the investigated URL with `95.85.244.113`.
2. MXToolbox independently resolved the domain to the same IP address through its A record lookup.
3. MXToolbox displayed a warning indicating that no DMARC record was found.
4. AbuseIPDB returned a 0% abuse confidence score and no abuse reports for the IP.

### Step 3 — Assess the Evidence

The results should be interpreted together.

**URL reputation:**

The URL received phishing or malicious classifications from five out of 93 VirusTotal vendors and was recorded as a public phishing sample in PhishTank.

**Domain infrastructure:**

MXToolbox resolved the domain to the IP address associated with the VirusTotal report.

**Email-security configuration:**

The missing DMARC record is an additional configuration observation, not proof of maliciousness.

**IP reputation:**

AbuseIPDB did not report abusive activity for the associated IP at the time of the original lookup.

### Overall Assessment

The investigated URL had suspicious reputation signals based on the available PhishTank and VirusTotal findings.

The domain and associated IP were correlated through the VirusTotal and MXToolbox results.

However, AbuseIPDB did not independently identify the IP as abusive.

**Final classification:**

- URL/domain: Suspicious based on available threat-intelligence evidence.
- Associated IP: Unconfirmed as malicious.
- Local GoPhish URL: Controlled simulation artifact.

This investigation demonstrates why analysts should correlate multiple intelligence sources rather than relying on one reputation score.

---

# 11. Investigation Summary

| Investigation | Original Result |
|---|---|
| Local GoPhish URL analysis | Completed |
| PhishTank sample identification | Completed |
| VirusTotal URL investigation | 5/93 detections |
| Domain DNS lookup | A record found |
| DMARC lookup | Warning displayed |
| Associated IP extraction | Completed |
| AbuseIPDB IP investigation | 0%, no reports |
| Cross-platform correlation | Completed |

---

# 12. Evidence and Screenshots

The following screenshots should be maintained as evidence:

| Screenshot | Evidence |
|---|---|
| `phishtank-sample.png` | Public phishing sample identification |
| `virustotal-url-report.png` | URL detection results |
| `mxtoolbox-dns-lookup.png` | Domain A record lookup |
| `mxtoolbox-dmarc-lookup.png` | DMARC lookup |
| `abuseipdb-ip-report.png` | IP reputation results |
| `ioc-correlation.png` | Cross-platform findings summary |

Suggested directory structure:

```text
03-Threat-Intelligence/
├── README.md
└── screenshots/
    ├── phishtank-sample.png
    ├── virustotal-url-report.png
    ├── mxtoolbox-dns-lookup.png
    ├── mxtoolbox-dmarc-lookup.png
    ├── abuseipdb-ip-report.png
    └── ioc-correlation.png
```

Redact API keys, account details, personal information and any private investigation identifiers before uploading screenshots.

---

# 13. Limitations

- The local GoPhish URL was not publicly accessible.
- The public phishing URL was investigated through external threat-intelligence platforms rather than by directly visiting the website.
- VirusTotal detection results represent the reporting engines at the time of the original lookup.
- MXToolbox DNS and DMARC findings represent the lookup results at the time of testing.
- AbuseIPDB had no abuse reports for the associated IP at the time of lookup.
- A lack of IP abuse reports does not establish that an IP address is safe.
- No malicious activity was independently confirmed on the hosting server.
- Threat-intelligence results can change over time.
- The original findings should not be represented as current results without conducting fresh lookups.

---

# 14. Conclusion

This module investigated indicators from both the controlled GoPhish simulation and a separate public phishing URL sample.

The local investigation identified the localhost URL, tracking parameter, sender domain, and email delivery IP.

The public investigation used PhishTank as the sample source and VirusTotal, MXToolbox, and AbuseIPDB to examine URL reputation, DNS configuration, and IP reputation.

Multiple VirusTotal vendors flagged the public URL, MXToolbox resolved its domain to the associated IP and displayed a DMARC warning, while AbuseIPDB reported no abuse records for that IP at the time of investigation.

The investigation demonstrated the importance of combining multiple threat-intelligence sources and interpreting their findings together rather than relying on a single reputation score.

## Disclaimer

This project was conducted for educational and authorized cybersecurity investigation purposes.

The original GoPhish simulation was performed in a controlled local environment. The public URL was investigated using third-party threat-intelligence services without directly visiting the website or submitting credentials.
