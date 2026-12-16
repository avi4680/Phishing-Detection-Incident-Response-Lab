# Module 2 — Email Analysis

## 1. Objective

Investigate a controlled phishing simulation email by examining its original email headers, tracing its delivery path, and analysing email authentication mechanisms such as SPF, DKIM, and DMARC.

The objective is to understand email authentication and identify suspicious characteristics that may indicate phishing activity.

## 2. Tools Used

| Tool | Purpose |
|---|---|
| Gmail | Original email access and header inspection |
| GoPhish | Source of the controlled simulation email |
| Kali Linux | Investigation environment |
| Manual Header Analysis | Examine email metadata and authentication results |

## 3. Investigation Prerequisites

- A test email generated during Module 1.
- Access to the recipient mailbox.
- Access to Gmail's original-message feature.
- The original email headers.

Use the original message rather than a forwarded copy because forwarding can change or add header information.

## 4. Email Overview

The investigated email was generated as part of the controlled GoPhish phishing simulation conducted in Module 1.

### Observed Email Information

| Attribute | Observed Value |
|---|---|
| Sender | Anonymized test sender |
| Recipient | Anonymized test recipient |
| Subject | Urgent: Suspicious Activity on your Microsoft Account |
| Sending Application | GoPhish |
| X-Mailer | `gophish` |
| Content Type | `text/html` |
| Email Classification | Gmail Spam |

The email used Microsoft-themed branding and claimed that suspicious login activity had occurred on the recipient's account.

Values are anonymized where necessary to protect personal information.

## 5. Reproducing the Email Header Investigation

### Step 1 — Open the Original Email

1. Open Gmail.
2. Locate the test email generated during Module 1.
3. Open the message.
4. Select the three-dot menu next to the reply option.
5. Select **Show original**.

**Expected result:** Gmail displays the original message headers and authentication results.

### Step 2 — Examine Authentication Results

Locate the `Authentication-Results` header.

Identify the reported results for:

- SPF
- DKIM
- DMARC

Your original investigation recorded:

| Mechanism | Result | Observed Details |
|---|---|---|
| SPF | PASS | Sending IP authorized by Gmail sender domain |
| DKIM | PASS | Signing domain: `gmail.com` |
| DMARC | PASS | Visible From domain aligned with authenticated domain |

These results describe the original test email at the time of investigation. A new email may produce different results.

## 6. Email Authentication Analysis

### 6.1 SPF — Sender Policy Framework

**Result: PASS**

Relevant header information:

- Envelope sender domain: `gmail.com`
- Sending server IP: `209.85.220.65` (anonymized/example value)

SPF checks whether the sending server is authorized by the envelope-sender domain's published SPF policy.

The receiving Gmail server reported that the sending IP was authorized under the sender domain's SPF policy.

**Investigation procedure:**

1. Locate the SPF result in `Authentication-Results`.
2. Identify the SPF result and envelope-sender domain.
3. Examine the sending IP from the relevant authentication or Received headers.
4. Record the observed result.

### 6.2 DKIM — DomainKeys Identified Mail

**Result: PASS**

Relevant header information:

- Signing domain (`d=`): `gmail.com`
- Selector (`s=`): `20260707`
- Algorithm: `rsa-sha256`

DKIM uses a cryptographic signature to help verify that signed portions of an email have not been modified and that the signature corresponds to the signing domain.

The receiving Gmail server successfully validated the DKIM signature.

**Investigation procedure:**

1. Locate the `DKIM-Signature` header.
2. Identify the `d=` parameter.
3. Identify the `s=` selector.
4. Examine the DKIM result under `Authentication-Results`.
5. Record whether signature validation passed or failed.

### 6.3 DMARC — Domain-based Message Authentication, Reporting and Conformance

**Result: PASS**

Relevant authentication details:

- Visible From domain: `gmail.com`
- DMARC policy (`p`): `none`
- Subdomain policy (`sp`): `quarantine`
- Disposition (`dis`): `none`

DMARC evaluates whether SPF or DKIM authentication aligns with the domain shown in the visible From address.

In this investigation, DMARC passed because the authenticated domain aligned with the visible sender domain.

The `p=none` policy means the domain owner requested monitoring rather than enforcement through quarantine or rejection for messages failing DMARC.

**Investigation procedure:**

1. Identify the visible From domain.
2. Examine the DMARC result in `Authentication-Results`.
3. Compare the visible From domain with the authenticated SPF and DKIM identities.
4. Examine the published DMARC policy when available.
5. Record the result and relevant domain alignment.

**Important observation:** Passing SPF, DKIM, and DMARC does not establish that an email's content or claimed brand identity is legitimate.

## 7. Email Delivery Path Analysis

### Step 1 — Examine Received Headers

Locate the `Received` headers in the original message.

These headers provide information about the mail servers involved in message delivery.

Received headers are generally read from the bottom upward to reconstruct the earlier stages of the delivery path, while considering which entries belong to trusted mail infrastructure.

### Step 2 — Identify the Sending Infrastructure

Examine the available header information for:

- Originating host.
- SMTP server.
- Sending server IP.
- Recipient mail server.
- Connection and encryption details.

### Step 3 — Document the Observed Delivery Route

Your original investigation identified this sequence:

1. **Originating machine:** The message originated from the local machine identified as `auto-bots`.
2. **Gmail SMTP:** GoPhish submitted the email through Gmail's authenticated SMTP service (`smtp.gmail.com`).
3. **Google outbound server:** Gmail transmitted the message through a Google mail server.
4. **Recipient mail server:** Google's receiving infrastructure accepted the message.

Additional observations:

| Attribute | Observed Result |
|---|---|
| SMTP Authentication | `ESMTPSA` |
| Transport Encryption | TLS 1.3 |
| Cipher Suite | `TLS_AES_128_GCM_SHA256` |

This showed that the test email was submitted through Gmail's authenticated mail infrastructure rather than being sent directly from the local machine to the recipient's mail server.

Transport encryption protects the SMTP connection between participating servers; it does not establish the trustworthiness of the email content.

## 8. Phishing Indicators Identified

### 8.1 Brand Impersonation

The email used Microsoft-themed branding and a subject suggesting suspicious Microsoft account activity.

However:

- The actual sender used a Gmail address.
- The DKIM signing domain was `gmail.com`.
- The email did not establish that it originated from Microsoft's official mail infrastructure.

This mismatch between the claimed brand and actual sender identity was identified as a phishing indicator.

### 8.2 Suspicious Link Destination

The email contained a tracked link pointing to:

`http://127.0.0.1/?rid=SAMPLE123`

The message also contained a tracking image:

`http://127.0.0.1/track?rid=SAMPLE123`

Analysis:

| Attribute | Value |
|---|---|
| Protocol | HTTP |
| Host | `127.0.0.1` |
| Path | `/` |
| Tracking Parameter | `rid` |
| Tracking Identifier | `SAMPLE123` (placeholder) |

The address `127.0.0.1` is the loopback address, which refers to the local machine making the request.

The `rid` parameter was used by GoPhish for campaign tracking.

The destination did not correspond to an official Microsoft website.

### 8.3 GoPhish Identification

The following header was present:

`X-Mailer: gophish`

This identifies GoPhish as the application that generated and submitted the test email.

## 9. Spam Classification Observation

Although SPF, DKIM, and DMARC all passed, Gmail classified the test email as spam.

This demonstrates that successful email authentication does not guarantee inbox placement.

Spam filtering can consider additional signals, including:

- Sender reputation.
- Message content.
- Sending patterns.
- Recipient feedback.
- Other filtering signals.

The exact reason for this particular spam classification cannot be established from the available headers alone.

## 10. Investigation Findings

| Investigation Area | Finding |
|---|---|
| Email Authentication | SPF, DKIM, and DMARC passed |
| Sending Application | GoPhish |
| Actual Sender Domain | gmail.com |
| Claimed Brand | Microsoft |
| Delivery Route | GoPhish → Gmail SMTP → Google mail infrastructure |
| SMTP Encryption | TLS 1.3 |
| Suspicious Link | Localhost tracking URL |
| Spam Classification | Classified as spam by Gmail |

## 11. Evidence and Screenshots

Evidence for this module should include:

| Evidence | Purpose |
|---|---|
| Gmail original-message view | Show the original email and header inspection |
| Authentication results | Support SPF, DKIM, and DMARC findings |
| Received headers | Support delivery-path analysis |
| Sender and message details | Demonstrate brand and sender comparison |
| Suspicious URL | Demonstrate link extraction and analysis |
| Spam classification | Document Gmail's observed classification |

Store evidence in a dedicated location, for example:

`02-Email-Analysis/screenshots/`

Redact personal email addresses, message identifiers, and sensitive header information before making screenshots public.

## 12. Limitations

- The investigation was conducted using a controlled test email.
- Authentication results establish the sending domain's authentication status, not the legitimacy of the email's claims.
- The exact reason for Gmail's spam classification could not be determined from the available headers.
- The investigation does not establish that a real Microsoft account was targeted or compromised.
- Some email addresses, IP addresses, and tracking identifiers in the public documentation are anonymized or illustrative.
- No real-world malicious email campaign was investigated in this module.

## 13. Conclusion

The email header investigation demonstrated how SPF, DKIM, and DMARC can be used to evaluate email authentication and sender-domain alignment.

All three authentication mechanisms passed because the test email was sent through Gmail's authorized infrastructure using a Gmail sender identity.

However, the message used Microsoft-themed branding while originating from a Gmail address and contained a GoPhish tracking link pointing to localhost.

The investigation highlights an important security principle:

**An authenticated email is not necessarily a trustworthy email.**

This module establishes the foundation for further threat intelligence investigation, IOC identification, and incident response analysis.

## Disclaimer

This investigation was performed as part of an authorized educational phishing simulation in a controlled environment. No real Microsoft accounts were targeted.

Email addresses, IP addresses, and tracking identifiers in this public documentation are anonymized or illustrative where necessary and do not necessarily represent the original captured values.
