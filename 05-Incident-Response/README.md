# Module 5 — Phishing Incident Response

## 1. Objective

Document an incident response workflow based on the controlled phishing simulation conducted using GoPhish.

This module brings together the findings from:

- Phishing Simulation
- Email Analysis
- Threat Intelligence Investigation
- IOC Extraction and Documentation

The objective is to demonstrate how a security analyst can identify suspicious email activity, examine supporting evidence, assess potential risks, and recommend appropriate containment, recovery, and prevention measures.

**Scope:** This is an educational incident response exercise based on a controlled simulation. It does not represent a confirmed real-world security breach or an actual account compromise.

## 2. Tools and Investigation Sources

| Tool / Source | Purpose |
|---|---|
| GoPhish | Review phishing campaign activity |
| Gmail | Examine original email and headers |
| Kali Linux | Investigation environment |
| VirusTotal | Review URL reputation |
| MXToolbox | Examine domain and DNS information |
| AbuseIPDB | Review IP reputation |
| PhishTank | Reference the public phishing sample |
| Markdown | Document incident findings and response recommendations |

## 3. Incident Overview

A controlled phishing simulation was conducted using GoPhish to understand how users may interact with phishing emails and how security teams can investigate suspicious email activity.

The test email used Microsoft-themed branding and claimed that suspicious account activity had been detected.

The campaign recorded email delivery, link interaction, and a form-submission event.

Only dummy values were submitted during the simulation. No real account credentials were collected.

### Incident Details

| Attribute | Details |
|---|---|
| Incident Type | Controlled Phishing Simulation |
| Source | GoPhish campaign |
| Target | Authorized test recipient |
| Email Theme | Microsoft account-security alert |
| Email Authentication | SPF, DKIM and DMARC passed |
| Link Destination | Localhost GoPhish landing page |
| Credential Submission | Dummy values only |
| Confirmed Account Compromise | No |
| Investigation Scope | Email, campaign activity, URL and threat intelligence |

## 4. Incident Identification

### Objective

Identify the suspicious email and establish the scope of the investigation.

### Step 1 — Review the Campaign

1. Open the GoPhish administration dashboard.
2. Navigate to the relevant campaign.
3. Examine its results and event timeline.
4. Identify email delivery, opening, click and submission events.
5. Record the available timestamps and event details.

### Step 2 — Review the Email

1. Open the original test email in Gmail.
2. Select **Show original**.
3. Examine the sender, recipient, subject and message headers.
4. Review SPF, DKIM and DMARC results.
5. Identify any suspicious sender or brand mismatches.

### Step 3 — Establish the Investigation Scope

Your original investigation identified:

- Microsoft-themed account-security messaging.
- A Gmail sending identity.
- GoPhish-related email headers.
- A localhost tracking URL.
- Recorded campaign interaction.
- A dummy form-submission event.

### Identification Finding

The message demonstrated phishing characteristics despite passing SPF, DKIM and DMARC authentication.

This established the need for contextual email analysis rather than relying exclusively on authentication results.

## 5. Evidence Collection and Preservation

### Objective

Collect relevant investigation artifacts and maintain a record of their sources.

### Evidence Sources

| Evidence | Source | Investigation Purpose |
|---|---|---|
| Original email | Gmail | Examine sender and message content |
| Email headers | Gmail Show Original | Analyse authentication and delivery path |
| Campaign events | GoPhish | Understand email and user interaction |
| Landing-page URL | Email body | Identify the destination |
| Threat-intelligence reports | VirusTotal | Examine URL reputation |
| DNS results | MXToolbox | Examine domain infrastructure |
| IP reputation | AbuseIPDB | Review associated IP reputation |
| IOC register | Module 4 | Organize investigation indicators |

### Evidence Handling Procedure

1. Preserve the original email where possible.
2. Retain relevant email headers.
3. Record campaign event details and timestamps.
4. Save supporting screenshots.
5. Record the source of each IOC.
6. Redact personal information before public documentation.
7. Distinguish original evidence from anonymized or illustrative values.

Evidence should not be modified in a way that changes its investigative meaning.

## 6. Email and URL Investigation

### 6.1 Email Header Findings

The original email investigation recorded:

| Attribute | Finding |
|---|---|
| SPF | PASS |
| DKIM | PASS |
| DMARC | PASS |
| Sending Application | GoPhish |
| Sender Domain | gmail.com |
| Claimed Brand | Microsoft |
| Delivery Infrastructure | Gmail / Google mail infrastructure |
| Transport Encryption | TLS 1.3 |

**Analysis:**

The email used Microsoft-themed branding while originating from a Gmail sender identity.

Although email authentication passed, the message's claimed identity and content still required investigation.

### 6.2 Campaign Activity

The controlled GoPhish campaign recorded:

- Email Sent
- Email Opened
- Clicked Link
- Submitted Data

The form-submission event involved dummy test values only.

These events demonstrate tracked activity within the simulation. They do not establish real credential disclosure or account compromise.

### 6.3 URL Investigation

The local simulation URL was:

`http://127.0.0.1/?rid=SAMPLE123`

The investigation established that:

- `127.0.0.1` is the loopback address.
- The `rid` parameter is GoPhish tracking metadata.
- The URL was configured for local simulation.
- It was not a publicly accessible phishing website.

**Finding:** The URL was classified as a local simulation artifact rather than external malicious infrastructure.

## 7. Threat Intelligence Assessment

### Objective

Review the independent public phishing URL investigation performed in Module 3.

**Important:** This was a separate threat-intelligence exercise. The public phishing sample was not the infrastructure used in the local GoPhish simulation.

### Public Sample Details

| Attribute | Original Finding |
|---|---|
| Source | PhishTank |
| Entry ID | `9566126` |
| URL | `https://tuilianmeng.com/` |
| Domain | `tuilianmeng.com` |
| Associated IP | `95.85.244.113` |

### Cross-Platform Findings

| Platform | Original Observation |
|---|---|
| PhishTank | Reported phishing sample |
| VirusTotal | 5/93 security vendor detections |
| MXToolbox | Domain resolved to `95.85.244.113` |
| MXToolbox DMARC | No record found |
| AbuseIPDB | 0% abuse confidence, no reports |

### Analysis

The public URL received suspicious reputation classifications from multiple VirusTotal vendors and was listed in PhishTank.

MXToolbox independently resolved the domain to the IP associated with the VirusTotal investigation.

However, AbuseIPDB reported no abuse reports for the associated IP at the time of the original lookup.

**Assessment:**

- Public URL and domain: Suspicious based on available intelligence.
- Associated hosting IP: Unconfirmed as malicious.
- Missing DMARC record: Email-security configuration observation.

The public sample's findings should not be treated as evidence that the local GoPhish simulation used the same infrastructure.

## 8. Risk Assessment

### Objective

Assess the security implications of the observed phishing characteristics.

| Risk Area | Observation | Assessment |
|---|---|---|
| Brand Impersonation | Microsoft-themed message | Demonstrated phishing technique |
| Sender Identity | Gmail sender address | Brand and sender mismatch |
| Email Authentication | SPF, DKIM and DMARC passed | Authentication does not guarantee trustworthiness |
| Link Interaction | GoPhish recorded a click | Interaction demonstrated |
| Form Submission | Dummy values submitted | No real credential exposure |
| Account Compromise | No supporting evidence | Not established |
| Public URL Reputation | Multiple intelligence detections | Suspicious |
| Public Hosting IP | AbuseIPDB reported 0% | Unconfirmed |

### Risk Assessment Principles

During a real investigation, analysts should consider:

- Number of recipients affected.
- Whether users clicked the link.
- Whether sensitive information was submitted.
- Whether real credentials were exposed.
- Whether unauthorized account access occurred.
- Whether suspicious activity continued after the interaction.

The presence of a phishing email alone does not establish a successful compromise.

## 9. Incident Response Workflow

This section documents the recommended response to a real phishing incident.

The following response actions are recommendations from the exercise, not containment or remediation actions performed against a real external incident.

### 9.1 Identification and Triage

- Confirm the suspicious email.
- Identify affected recipients.
- Examine original email headers.
- Extract embedded URLs and domains.
- Review authentication and sender information.
- Establish the scope of potential exposure.

### 9.2 Containment Recommendations

For an actual phishing incident:

- Identify and quarantine similar emails.
- Remove confirmed malicious messages from affected mailboxes where authorized.
- Block confirmed malicious URLs and domains where appropriate.
- Preserve the original message and headers.
- Review mail gateway and security monitoring logs.
- Identify users who interacted with the message.

Do not block legitimate infrastructure based only on an unverified indicator.

### 9.3 Account Protection Recommendations

If real credentials were submitted:

- Initiate a password reset.
- Revoke suspicious active sessions.
- Review recent account activity.
- Investigate unusual login attempts.
- Enable or enforce multifactor authentication.
- Check for unauthorized changes to account settings.

### 9.4 Eradication Recommendations

After confirming malicious activity:

- Remove identified phishing messages.
- Review suspicious browser or endpoint activity.
- Investigate malicious persistence mechanisms if present.
- Remove confirmed malicious artifacts through approved procedures.
- Verify that affected systems and accounts are no longer exposed.

### 9.5 Recovery Recommendations

- Restore affected accounts and systems to a trusted state.
- Revalidate account access.
- Review authentication activity after remediation.
- Verify that security controls are functioning.
- Monitor for repeated phishing attempts.

### 9.6 Prevention and Awareness

- Educate users about brand impersonation.
- Encourage reporting of suspicious emails.
- Strengthen email-security controls.
- Review SPF, DKIM and DMARC configurations for organizational domains.
- Monitor suspicious domains, URLs and authentication activity.

## 10. Lessons Learned

The controlled simulation and related investigations demonstrated several important security concepts:

1. Email authentication passing does not guarantee that an email is trustworthy.
2. Brand impersonation can make fraudulent messages appear convincing.
3. GoPhish can record email delivery, link interactions and form-submission events.
4. Form-submission events require careful interpretation and investigation.
5. Threat-intelligence platforms provide different perspectives on URLs, domains and IP addresses.
6. A zero AbuseIPDB score does not prove that an IP address is safe.
7. IOC classifications must be supported by evidence.
8. Incident response requires identification, analysis, containment, eradication, recovery and prevention.
9. Clear documentation supports investigation continuity and communication.

## 11. Investigation Report Structure

The findings from the project can be summarized in a structured incident investigation report.

| Report Section | Information to Include |
|---|---|
| Incident Summary | Type and context of the incident |
| Scope | Systems, accounts and recipients examined |
| Methodology | Investigation procedures and tools |
| Evidence | Email headers, campaign results and intelligence reports |
| Technical Findings | Authentication, URL and IOC analysis |
| Risk Assessment | Potential exposure and observed impact |
| Response Recommendations | Containment, eradication and recovery actions |
| Lessons Learned | Security observations and improvement opportunities |
| Limitations | What could and could not be established |

## 12. Evidence and Screenshots

The following evidence should be retained where available:

| Evidence | Purpose |
|---|---|
| GoPhish campaign results | Demonstrate controlled campaign activity |
| Original email headers | Support authentication findings |
| Email content | Demonstrate sender and brand comparison |
| URL analysis | Support destination investigation |
| VirusTotal report | Support URL reputation findings |
| MXToolbox results | Support DNS and DMARC observations |
| AbuseIPDB report | Support IP reputation assessment |
| IOC register | Document indicator classification |
| Final report | Consolidate investigation findings |

Suggested folder structure:

```text
05-Incident-Response/
├── README.md
└── screenshots/
    ├── incident-summary.png
    ├── campaign-evidence.png
    ├── email-analysis.png
    ├── threat-intelligence-summary.png
    └── ioc-assessment.png
```

Only include screenshots from the original investigation. Redact personal information and sensitive identifiers before publishing.

## 13. Limitations

- The GoPhish exercise was conducted in a controlled local environment.
- Only dummy values were submitted; no real credentials were collected.
- No real Microsoft account was targeted or compromised.
- The public phishing sample was investigated separately from the local simulation.
- The public website was not directly visited during this investigation.
- VirusTotal results reflect vendor assessments at the time of the original lookup and may change.
- AbuseIPDB reported no abuse records for the associated hosting IP at the time of investigation.
- The associated hosting IP was not confirmed malicious.
- The exercise did not involve actual containment or remediation of an external security incident.
- The investigation was limited to the available email headers, campaign results and threat-intelligence evidence.

## 14. Conclusion

The incident response exercise brought together the findings from phishing simulation, email-header analysis, threat-intelligence investigation and IOC documentation.

The controlled simulation demonstrated how suspicious email activity can be identified and investigated using campaign tracking and original email headers.

The independent public phishing sample investigation demonstrated how multiple threat-intelligence sources can be correlated while maintaining appropriate distinctions between suspicious URLs and unconfirmed hosting infrastructure.

The exercise provided practical experience in phishing investigation, evidence analysis, IOC classification, risk assessment and incident response documentation.

Although the simulation recorded link interaction and dummy form submission, no real credentials were exposed and no account compromise was established.

## Disclaimer

This project was conducted as an authorized educational cybersecurity simulation and investigation.

The GoPhish exercise used a controlled test recipient and dummy form values. The public phishing sample was investigated using third-party threat-intelligence services without directly accessing the website or submitting credentials.

No unauthorized access, real credential collection or confirmed account compromise was involved.
