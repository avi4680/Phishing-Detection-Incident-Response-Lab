# Phishing Detection & Incident Response Lab

A practical cybersecurity investigation lab focused on phishing simulation, email security analysis, threat intelligence, IOC extraction, and incident response.

This project demonstrates a structured phishing investigation workflow using **GoPhish, Gmail, VirusTotal, MXToolbox, AbuseIPDB, and PhishTank**.

> **Project Scope:** This is a manual, investigation-focused cybersecurity lab. It demonstrates phishing simulation, email analysis, threat intelligence, IOC classification, and incident response documentation. It does not implement an automated phishing detection engine or a custom machine-learning model.

---

## Project Overview

Phishing is a social engineering technique used by attackers to deceive users, impersonate trusted organizations, and obtain sensitive information.

The objective of this project was to understand how phishing activity can be simulated, identified, investigated, and documented using commonly used cybersecurity tools.

The work began with a controlled phishing simulation using GoPhish and progressed through email-header analysis, threat intelligence investigation, IOC classification, and incident response documentation.

The project was conducted in an authorized testing environment using a dedicated test recipient and dummy form values.

## Objectives

- Configure and conduct controlled phishing simulations using GoPhish.
- Analyse original email headers and investigate SPF, DKIM, and DMARC authentication.
- Identify suspicious email characteristics, sender mismatches, and embedded URLs.
- Investigate URL reputation, domain information, and IP reputation.
- Extract and classify Indicators of Compromise (IOCs).
- Correlate findings from multiple threat-intelligence sources.
- Document investigation findings, risk assessments, and incident response recommendations.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| GoPhish | Controlled phishing simulation and campaign tracking |
| Kali Linux | Cybersecurity testing environment |
| Gmail | Original email and header inspection |
| VirusTotal | URL reputation and threat intelligence |
| MXToolbox | DNS and email-security record analysis |
| AbuseIPDB | IP reputation investigation |
| PhishTank | Public phishing sample identification |

---

## Investigation Workflow

The project is organized into five modules representing the stages of a phishing investigation.

### Module 1 — Phishing Simulation

**Tool:** GoPhish

- Configured GoPhish locally on Kali Linux.
- Created a Microsoft-themed test email template.
- Configured a landing page and authorized test recipient.
- Configured an SMTP sending profile.
- Launched a controlled phishing simulation.
- Verified email delivery, link tracking, and dummy form submission.

**Outcome:** Established a controlled phishing simulation environment and examined how GoPhish records campaign interactions.

[View Module 1 — Campaign Setup](01-Phishing-Simulation/campaign-setup.md)

[View Module 1 Screenshots](01-Phishing-Simulation/01-Phishing-Simulation/screenshots/)

### Module 2 — Email Analysis

**Tools:** Gmail, GoPhish

- Examined original email headers using Gmail's Show Original feature.
- Analysed SPF, DKIM, and DMARC authentication results.
- Investigated the email delivery path using Received headers.
- Examined SMTP authentication and transport encryption information.
- Identified sender identity and Microsoft brand impersonation indicators.
- Extracted suspicious links and GoPhish-related header information.

**Key Finding:** SPF, DKIM, and DMARC all passed for the controlled test email, even though the message used Microsoft-themed branding with a Gmail sender identity.

**Outcome:** Demonstrated why successful email authentication does not automatically establish that an email is legitimate.

[View Module 2 — Email Analysis](02-Email-Analysis/README.md)

### Module 3 — Threat Intelligence Investigation

**Tools:** PhishTank, VirusTotal, MXToolbox, AbuseIPDB

Two separate investigations were performed.

**Local GoPhish Investigation**

- Extracted the localhost tracking URL.
- Identified the loopback address `127.0.0.1`.
- Analysed the GoPhish `rid` tracking parameter.
- Distinguished local simulation artifacts from external infrastructure.

**Public Phishing URL Investigation**

- Selected a publicly reported phishing URL from PhishTank.
- Investigated URL reputation using VirusTotal.
- Examined DNS and DMARC information using MXToolbox.
- Investigated the associated IP address using AbuseIPDB.
- Correlated findings across the three platforms.

**Original Investigation Findings:**

| Platform | Observation |
|---|---|
| PhishTank | Public phishing sample, entry ID `9566126` |
| VirusTotal | 5 out of 93 security vendors flagged the URL |
| MXToolbox | Domain resolved to `95.85.244.113`; DMARC record not found |
| AbuseIPDB | 0% abuse confidence; no reports listed |

**Outcome:** Identified suspicious URL and domain indicators while keeping the associated hosting IP classified as unconfirmed rather than automatically treating it as malicious.

These are historical observations from the original investigation, not guaranteed current reputation results.

[View Module 3 — Threat Intelligence](03-Threat-Intelligence/README.md)

### Module 4 — IOC Extraction & Documentation

**Focus:** Indicator extraction, classification, and correlation.

- Extracted indicators from email headers and message content.
- Documented URLs, IP addresses, domains, and application identifiers.
- Created a structured IOC register.
- Classified indicators based on their investigation context and available evidence.
- Distinguished local simulation artifacts from legitimate infrastructure and suspicious public indicators.
- Documented supporting sources and recommended investigation actions.

**Outcome:** Created an evidence-based IOC register and demonstrated why indicators must be classified according to their context rather than reputation alone.

[View Module 4 — IOC Documentation](04-IOC-Analysis/README.md)

### Module 5 — Incident Response

**Focus:** Incident investigation, risk assessment, and response recommendations.

- Reviewed findings from the previous investigation modules.
- Assessed phishing-related risks and potential impact.
- Documented evidence collection and preservation considerations.
- Prepared containment and account-protection recommendations.
- Documented eradication, recovery, and prevention measures.
- Consolidated investigation findings into an incident response workflow.

**Outcome:** Demonstrated how findings from phishing simulation, email analysis, and threat intelligence can support structured incident investigation and response recommendations.

**Note:** This module documents a response workflow based on a controlled simulation. It does not claim that a real-world compromised account was contained or remediated.

[View Module 5 — Incident Response](05-Incident-Response/README.md)

---

## Key Investigation Findings

The investigations demonstrated several important cybersecurity concepts:

**1. Email Authentication Does Not Guarantee Trustworthiness**

SPF, DKIM, and DMARC can all pass even when an email contains suspicious content or impersonates another organization.

**2. Context Matters During Email Analysis**

The sender address, claimed organization, email content, embedded URLs, and delivery headers must be examined together.

**3. Threat Intelligence Requires Correlation**

VirusTotal, MXToolbox, and AbuseIPDB provide different perspectives on URLs, domains, and IP addresses. Their results should be evaluated collectively.

**4. Suspicious Indicators Are Not Automatically Malicious**

An IP address associated with a suspicious URL should not automatically be classified as malicious without additional supporting evidence.

**5. Evidence-Based IOC Classification Helps Reduce False Positives**

Local simulation artifacts, legitimate infrastructure, suspicious indicators, and unconfirmed indicators should be documented separately.

---

## Project Structure

```text
Phishing-Detection-Incident-Response-Lab/
│
├── 01-Phishing-Simulation/
│   ├── campaign-setup.md
│   └── 01-Phishing-Simulation/
│       └── screenshots/
│           ├── 01-gophish-dashboard.png
│           ├── 02-email-template.png
│           ├── 03-campaign-configuration.png
│           ├── 04-test-email.png
│           ├── 05-landing-page.png
│           └── 06-campaign-results.png
│
├── 02-Email-Analysis/
│   └── README.md
│
├── 03-Threat-Intelligence/
│   └── README.md
│
├── 04-IOC-Analysis/
│   └── README.md
│
├── 05-Incident-Response/
│   └── README.md
│
└── README.md
```

---

## Key Learning Outcomes

Through this project, I gained practical exposure to:

- Phishing campaign configuration and tracking.
- Email-header analysis and authentication mechanisms.
- Sender identity and brand impersonation investigation.
- DNS and email-security record analysis.
- URL, domain, and IP reputation investigation.
- Threat intelligence correlation.
- IOC extraction and evidence-based classification.
- Incident investigation, risk assessment, and response documentation.

## Limitations

- The GoPhish simulation was conducted in a controlled local environment.
- Only an authorized test recipient was used.
- Dummy values were submitted during the simulation; no real credentials were collected.
- No real accounts were compromised.
- The public phishing sample was investigated using third-party threat-intelligence services.
- Threat-intelligence results represent observations at the time of investigation and may change.
- The associated public hosting IP was not independently confirmed as malicious.
- No direct interaction with the public phishing website was performed.
- The project represents a manual investigation workflow, not an automated phishing detection platform.
- Incident response actions are documented recommendations rather than actions performed during a real-world compromise.

## Disclaimer

This project is intended strictly for educational and authorized cybersecurity testing and investigation.

The GoPhish simulation was conducted in a controlled environment using an authorized test recipient. The public phishing URL was investigated through third-party threat-intelligence platforms without directly visiting the website or submitting credentials.

No unauthorized access, real credential theft, or real-world account compromise was conducted or established.

---

**Project Focus:** Phishing Simulation | Email Security | Threat Intelligence | IOC Analysis | Incident Response
