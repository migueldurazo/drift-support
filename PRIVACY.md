# Staura Privacy Policy

**Effective date:** November 14, 2026

Staura (previously called Drift; "we", "our", "us") respects your privacy. This Privacy Policy explains how Staura handles data.

## 1. Data We Use

Staura uses:

- **Microphone audio** (with your permission)
- **Speech recognition** (with your permission)

This is used only to power in-app features like phrase detection, sound effects, and background music selection.

## 2. Audio and Speech Handling

Staura listens while you actively use the listening feature.

- We do **not** create user accounts.
- We do **not** store raw recordings in app storage for later playback.
- Our usage metrics and crash-reporting backend do **not** receive microphone recordings or speech-recognition transcripts.
- We do **not** sell your personal data.

## 3. Data Collection and Tracking

Staura does not use advertising SDKs, serve ads, or use data for cross-app advertising tracking.

We collect limited operational usage metrics to understand how the app works and improve reliability. These can include app/build versions, language, app launches, book and page identifiers, rounded reading duration, listening and sound activity, purchase/restore outcomes and product identifiers, and bounded technical error codes.
Usage timestamps are stored at day precision. The backend replaces device and session identifiers with secret-keyed, app-scoped codes before storage; no raw device identifier or reversible lookup table is retained. New app builds also obfuscate the vendor-scoped device identifier before transmission. A stable device code lets us recognize the same device over time. This is pseudonymous data, not anonymous data, and it is not an advertising identifier.
If you explicitly submit story feedback, we receive the rating, selected topics, and optional comment. Draft feedback events from older app versions are discarded. Submitted feedback is stored separately without device or session identifiers. We redact common email addresses, phone numbers, and links, and encrypt comments separately in storage. Automated redaction cannot reliably remove every personal detail, including names. Please do not include children's names or other personal information in feedback.
Starting with version 1.4.18, Staura also receives crash diagnostics from Apple's MetricKit framework and sends a limited report to our backend. These reports contain app/build and OS versions, device model, numeric crash codes, and stack addresses and binary identifiers used to locate software faults. They may include a small trail of recent navigation, page-turn, listening, music, app-state and memory-warning events, with timestamps, page numbers and screen orientation where available.

Crash reports do not include audio recordings, transcripts, story text, free-form application logs, names, account details, or persistent device identifiers. Their launch identifiers are randomly generated for each launch. We use these reports to diagnose crashes, not to identify users or link them to other datasets. Apple controls when diagnostic reports are delivered; recent event trails are possible context within a diagnostic time window, not a complete recording of an app session.

## 4. Data Sharing

We do not sell or rent personal information.

We use Cloudflare to host our metrics and crash-reporting backend and database. Operational data described above is processed there to provide the service. Apple provides platform services including speech recognition, purchases and MetricKit diagnostics under Apple's applicable privacy terms. We may also disclose information when legally required or to protect rights and safety.

## 5. Children’s Privacy

Staura is designed for shared family reading. We do not ask children to create accounts or provide names or contact details. The operational usage and diagnostic data described above may be generated during family use of the app. Parents or guardians can contact us with privacy questions or concerns.

## 6. Data Retention

Staura processes listening data during use and does not save raw microphone recordings for later playback. No user account is required for core functionality.

For crash reporting, the app keeps a bounded local history of up to 64 events per launch across up to 8 launches and up to 8 pending reports. Older prior-launch histories and pending reports expire after 7 days when the app next processes the journal. These files are excluded from device backups. Reports are removed from the upload queue after the backend acknowledges them.

The live database retains usage metrics and crash reports for up to 30 days and submitted story feedback for up to 7 days. Expired records are excluded from application access, and an hourly cleanup deletes expired rows. Historical raw identifiers and draft feedback have been removed from the live dataset as part of this upgrade.
Cloudflare's managed D1 Time Travel recovery history has a separate retention window: 7 days on its Free plan or 30 days on its Paid plan. Deleted or replaced data can remain in those restricted recovery copies until that window expires. We do not export raw usage history for this cleanup.

## Security

App submissions use a submission-only credential that cannot read stored data. Administrator access requires owner-restricted Cloudflare Access login with multi-factor authentication and 30-minute sessions. The backend validates signed application tokens and records administrator access without app-user content or identifiers. Browser session cookies are protected against script access and scoped to the administrator path.
We use HTTPS for transmission and Cloudflare D1 encryption at rest. Submitted feedback comments also use application-level encryption with a separate server key. We enforce payload size limits, allowed event/property schemas, and request quotas. Our application database does not store request IP addresses; short-lived rate-limit keys are daily keyed digests. Worker invocation logging is disabled.
These measures reduce unauthorized access and identification risk; they do not make retained data inaccessible to authorized administrators or guarantee that voluntary free-form comments cannot identify someone.

## 7. Your Choices

You can control permissions at any time in iOS Settings:

- Microphone
- Speech Recognition

If you disable these permissions, listening-based features may not work.

Microphone and speech-recognition permissions control listening features; they do not disable operational usage metrics or crash reporting. You can remove locally stored app data by deleting the app. For questions about information already sent to our backend, contact us using the address below. Because crash reports do not include persistent user or device identifiers, we may not be able to associate a particular report with you. Do not send recordings or transcripts with a privacy or support request.

## 8. Changes to This Policy

We may update this Privacy Policy from time to time.  
Updates will be posted on this page with a new effective date.

## 9. Contact

For privacy questions, contact:

**Email:** driftappsupport@gmail.com

