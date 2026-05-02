# Privacy Policy

**Social Stories Creator**

*Last updated: 2 May 2026*

## 1. Introduction

Social Stories Creator ("the App") is a mobile application that helps users create, organise, and share visual social stories. This Privacy Policy explains what information the App collects, how it is used, and the choices you have.

## 2. Information We Collect

### 2.1 Account Information

When you sign in with Google or Apple, we receive:

- Your **name** and **email address** from the identity provider
- A unique **user identifier** (Firebase UID)

We do not receive or store your password.

### 2.1a Subscription Information

To manage premium subscriptions, we process limited subscription metadata, including:

- Your app user identifier (Firebase UID)
- Subscription tier/status (free, premium, lifetime)
- Subscription product ID and expiry (when provided)
- Purchase event identifiers used for webhook deduplication and fraud prevention

Payment card and billing details are handled by Apple App Store / Google Play and are not stored by us.

### 2.1b Privacy Policy Acceptance

When you first sign in, you are asked to review and accept this Privacy Policy. If you accept:

- Your **acceptance date** is stored in our database for compliance and audit purposes
- Your cloud account is created and you can use all features normally

If you decline:

- **No cloud account is created** and no data is sent to our servers
- You can continue using the App in **local-only mode** with all content stored on your device
- You can sign out and sign back in to be prompted again if you change your mind

### 2.2 Content You Create

The App stores the social stories, images, and associated metadata (titles, descriptions, tags, persons) that you create. This content is stored:

- **Locally** on your device in an SQLite database and the app's file storage
- **In the cloud** (if you are a premium subscriber and have cloud sync enabled) on Amazon Web Services (AWS) infrastructure — specifically Amazon S3 for images and Amazon RDS (PostgreSQL) for metadata

If you request a cloud data export, the generated export file can include your account metadata and cloud content metadata, plus associated asset files (subject to export limits).

### 2.3 Device Permissions

| Permission | Purpose | When Requested |
|---|---|---|
| **Photo Library / Media** | Selecting images from your device to use in social stories | When you tap to add an image |

The App does **not** access your camera directly, GPS location, contacts, microphone, or any other device sensors.

### 2.4 Automatically Collected Information

We do not use advertising SDKs or third-party analytics trackers.

To operate and secure the service, we collect limited operational data, including:

- API usage counters (for example API call categories, image upload/download counts, scan-call counts) associated with your user ID
- Sync and audit records required to deliver cross-device sync correctly
- Standard server/infrastructure logs (which may include technical request metadata such as timestamps and IP addresses)

We do not collect browsing history from your device.

## 3. How We Use Your Information

| Purpose | Data Used |
|---|---|
| **Authentication** | Account information (name, email, Firebase UID) to identify you and secure your account |
| **Cloud Sync** | Stories, images, and metadata — synced to our cloud backend so you can access your content across devices (premium subscribers only) |
| **Content Moderation** | Uploaded images are scanned by AWS Rekognition to detect inappropriate content and maintain a safe environment |
| **Subscription Management** | Firebase UID, subscription status, product identifiers, and webhook event metadata to determine feature access and prevent duplicate processing |
| **Operations & Security** | Minimal service metrics and logs to maintain reliability, enforce limits, diagnose failures, and investigate abuse |

## 4. Content Moderation

Images uploaded to the cloud are automatically scanned by AWS Rekognition (a machine learning service) to detect potentially inappropriate or harmful content. Images that are flagged are rejected and deleted. No human reviews flagged images.

## 5. Data Storage and Security

- **Local data** is stored on-device using SQLite and the app's sandboxed file system. It is protected by your device's built-in security (passcode, biometrics, encryption).
- **Cloud data** is stored in AWS infrastructure in the **us-east-1** (N. Virginia) region:
  - Images are stored in Amazon S3 with server-side encryption (AES-256)
  - Metadata is stored in Amazon RDS PostgreSQL within a private subnet with no public internet access
  - Database credentials are managed by AWS Secrets Manager
  - All data in transit is encrypted via TLS
- **Authentication tokens** are stored securely on your device using the platform's secure storage (Keychain on iOS, EncryptedSharedPreferences on Android).

## 6. Data Sharing

We do **not** sell, rent, or share your personal information with third parties. Your data is only processed by the following services as part of the App's core functionality:

| Service | Purpose | Data Shared |
|---|---|---|
| **Firebase Authentication** (Google) | Sign-in and identity verification | Email, name, UID |
| **RevenueCat** | Subscription entitlement management and purchase event processing | App user ID, subscription status/entitlements, store transaction metadata |
| **Amazon Web Services (AWS)** | Cloud storage, database, content moderation, queueing, and infrastructure logging | Stories, images, metadata, operational logs/metrics |
| **Google Play / Apple App Store** | Subscription billing and store-level subscription state | Managed by the platform/store; we do not store full payment card details |

We do not share your data with advertising networks.

## 7. Data Retention

- **Local data** remains on your device until you delete it or uninstall the App.
- **Cloud data** (premium subscribers) is retained while your subscription is active. If you downgrade to the free tier, your cloud data is retained for **30 days** and then permanently deleted.
- **Usage metrics and sync logs** are retained for up to **90 days** for operations and troubleshooting, then pruned.
- **Cloud export files** are short-lived and automatically deleted after a limited retention window.
- **Account and subscription records** are retained while your account is active. You can request deletion at any time (see Section 9).

## 8. Children's Privacy

The App is not directed at children under 13. We do not knowingly collect personal information from children under 13. If you believe a child under 13 has provided us with personal information, please contact us and we will delete it.

## 9. Your Rights

You have the right to:

- **Access** your data — all your content is visible within the App
- **Export** your cloud data — data export includes account/content metadata and associated cloud asset files (subject to export limits)
- **Delete** your content — delete individual stories, images, and local data on your device
- **Request account deletion** — contact us at the email below and we will delete your account and all associated cloud data within 30 days

If you are in the EU/EEA, you also have rights under the GDPR including the right to data portability, the right to restrict processing, and the right to lodge a complaint with a supervisory authority.

## 10. Changes to This Policy

We may update this Privacy Policy from time to time. The "Last updated" date at the top will be revised accordingly. If material changes are made, you may be asked to re-accept the updated policy within the App.

## 11. Contact

If you have questions about this Privacy Policy or wish to exercise your data rights, please contact:

**Email:** graham@grahamgreen.dev

---

*This privacy policy applies to the Social Stories Creator app available on the Google Play Store and Apple App Store.*
