# Module 1 — Phishing Simulation Using GoPhish

## 1. Objective

Configure and conduct a controlled phishing simulation using GoPhish to understand phishing campaign management, email delivery, landing-page configuration, and user interaction tracking.

The simulation is performed in an authorized test environment using a dedicated test recipient and dummy form values.

## 2. Tools and Environment

| Component | Purpose |
|---|---|
| GoPhish | Phishing simulation and campaign tracking |
| Kali Linux | Local testing environment |
| Web Browser | Access the GoPhish dashboard and landing page |
| Gmail | Receive and inspect the test email |

### GoPhish Services

The local environment used the following services:

| Service | Address / Port | Purpose |
|---|---|---|
| GoPhish Admin Server | `https://127.0.0.1:3333` | Campaign and configuration management |
| GoPhish Phishing Server | Port `80` | Landing-page delivery and click tracking |

The administration interface and phishing listener serve different purposes.

## 3. Prerequisites

Before starting the simulation:

- GoPhish should be installed and extracted.
- The GoPhish application should be running.
- An authorized test email account should be available.
- A dedicated test recipient should be configured.
- SMTP settings should be available for the authorized email account.

Never commit SMTP passwords, app passwords, or other authentication secrets to GitHub.

## 4. Environment Setup

1. Start GoPhish using the existing installation.
2. Open the administration interface in a browser.
3. Log in with the configured administrator credentials.
4. Verify that the dashboard loads.
5. Confirm that the required GoPhish services are operational.

**Expected result:** The GoPhish dashboard should be accessible locally.

## 5. Email Template Configuration

1. Navigate to **Email Templates**.
2. Select **New Template**.
3. Provide a descriptive template name.
4. Configure the email subject.
5. Add the educational test email content.
6. Include a tracked link pointing to the locally hosted landing page.
7. Enable the tracking image option when required.
8. Save the template.

### Template Used

The original simulation used a Microsoft-themed account-security notification.

The message was designed to demonstrate:
- Brand impersonation.
- Urgency-based messaging.
- Suspicious link interaction.
- Email tracking.

The simulation was restricted to an authorized test recipient.

## 6. Landing Page Configuration

1. Navigate to **Landing Pages**.
2. Create a new landing page.
3. Configure a simulated login interface.
4. Enable the appropriate campaign tracking options.
5. Save the landing page.

The original test campaign used a locally hosted landing-page URL:

`http://127.0.0.1`

The landing page was used only to demonstrate user interaction and dummy form submission.

**Security note:** Never collect or store real passwords during an educational simulation.

## 7. Sending Profile Configuration

1. Navigate to **Sending Profiles**.
2. Create or select the authorized SMTP profile.
3. Configure the SMTP server and port.
4. Configure the required authentication settings.
5. Use the test email account as the sender.
6. Save the profile.
7. Send a test email to verify delivery.

The original simulation used Gmail SMTP.

SMTP credentials should remain private and must not be included in repository screenshots or configuration files.

## 8. Campaign Configuration

1. Navigate to **Campaigns**.
2. Select **New Campaign**.
3. Enter a campaign name.
4. Select the configured email template.
5. Select the landing page.
6. Enter the local landing-page URL.
7. Select the sending profile.
8. Select the authorized test recipient group.
9. Review the configuration.
10. Launch the campaign.

**Expected result:** GoPhish should initiate the campaign and record its activity.

## 9. Campaign Execution and Verification

After launching the campaign:

1. Open the authorized test mailbox.
2. Verify that the test email was received.
3. Inspect the email content.
4. Open the tracked link in the controlled environment.
5. Use dummy values for the landing-page form test.
6. Return to the GoPhish dashboard.
7. Inspect the campaign results and event timeline.

### Events Observed

| Event | Meaning |
|---|---|
| Campaign Created | Campaign was created |
| Email Sent | GoPhish recorded email delivery activity |
| Email Opened | An email-open tracking event was recorded |
| Clicked Link | A tracked link interaction was recorded |
| Submitted Data | A landing-page form submission was recorded |
| Email Reported | An email reporting event was recorded, when applicable |

These events represent campaign tracking activity. An email-open or click event does not necessarily establish genuine human interaction because automated scanners may also generate requests.

## 10. Observations and Findings

The controlled simulation demonstrated:

- GoPhish administration was accessible locally.
- The email template and landing page were configured.
- The sending profile was used to deliver a test email.
- Campaign activity was visible in the GoPhish results dashboard.
- Link interaction and dummy form submission were demonstrated.

The individual campaign results screenshot records one email sent, one opened, one clicked, and one submitted-data event.

The separate GoPhish dashboard screenshot displays aggregate activity across the campaigns shown in that dashboard. These two views should not be treated as identical campaign-level statistics.

## 11. Evidence and Screenshots

The following screenshots document the simulation:

| Screenshot | Evidence |
|---|---|
| `01-gophish-dashboard.png` | GoPhish dashboard |
| `02-email-template.png` | Configured email template |
| `03-campaign-configuration.png` | Campaign configuration |
| `04-test-email.png` | Received test email |
| `05-landing-page.png` | Local landing page |
| `06-campaign-results.png` | Campaign activity and results |

Screenshot directory:

`01-Phishing-Simulation/01-Phishing-Simulation/screenshots/`

Personal email addresses, recipient information, tracking identifiers, and other sensitive values should be redacted before public sharing.

## 12. Limitations

- The simulation was conducted in a controlled local environment.
- Only an authorized test recipient was used.
- Dummy values were used for form-submission testing.
- No real user credentials were collected.
- Localhost infrastructure was used for the landing page.
- Email-open and click events do not independently establish human interaction.
- No real Microsoft account was targeted or compromised.
- The simulation does not represent a production phishing campaign.

## 13. Conclusion

The GoPhish environment was successfully configured for a controlled phishing simulation.

The exercise demonstrated email template creation, landing-page configuration, SMTP-based email delivery, campaign execution, and tracking of user interaction events.

The resulting campaign evidence provided the starting point for the next stages of the project: email header analysis, threat intelligence investigation, IOC documentation, and incident response.

## Disclaimer

This project was performed for educational purposes in an authorized testing environment. It did not involve unauthorized phishing, real credential collection, or compromise of external accounts.
