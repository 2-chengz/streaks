# Privacy Policy

**Streaks — Shared Habit Tracker**
**Last Updated: February 26, 2026**

## Overview

Streaks ("the App") is a habit-tracking Android application that allows users to create, track, and share recurring tasks with an accountability partner. This Privacy Policy explains how the App collects, uses, and protects your information.

**We are committed to your privacy.** Streaks does not collect personal information, does not use analytics or advertising services, and does not sell or share your data with third parties.

---

## Information We Collect

### Data You Provide

- **Task information** — Task names, intervals (daily/weekly/monthly), and notification preferences you create within the App.
- **Display name** — An optional display name shown to your shared streak partner. This defaults to a generic label ("User") and does not require your real name.
- **Completion records** — Timestamps of when you mark tasks as complete.

### Data Collected Automatically

- **Anonymous identifier** — When you first open the App, a random anonymous user ID is generated through Firebase Anonymous Authentication. This ID is not linked to your name, email, phone number, or any other personal information.

### Data We Do NOT Collect

- Names, email addresses, or phone numbers
- Location data
- Photos, contacts, or files
- Device identifiers or advertising IDs
- Browsing history or app usage analytics
- Financial or payment information

---

## How We Use Your Information

Your data is used solely to provide the App's core functionality:

| Purpose | Data Used |
|---------|-----------|
| Display and manage your tasks | Task names, intervals, completion records |
| Maintain your streaks | Completion timestamps |
| Send reminders | Notification time preferences (processed locally on-device) |
| Enable shared streaks with a partner | Task name, display name, completion status, anonymous ID |

We do not use your data for advertising, profiling, analytics, or any purpose beyond the App's core features.

---

## Data Storage

### Local Storage

Task data, completion history, and notification preferences are stored locally on your device using an encrypted SQLite database. This data remains on your device and is not transmitted unless you create a shared streak.

### Cloud Storage (Shared Streaks Only)

When you share a streak with a partner, the following data is synced to Google Firebase Firestore:

- Task name and interval
- Your display name
- Completion status and streak count
- A randomly generated share code

This data is stored on Google Firebase servers. Only you and your shared streak partner can access your shared streak data.

---

## Third-Party Services

The App uses the following third-party service:

**Google Firebase**
- **Firebase Authentication** — For anonymous user identification (no personal data required)
- **Firebase Cloud Firestore** — For syncing shared streak data between partners

Firebase is operated by Google and is subject to the [Google Privacy Policy](https://policies.google.com/privacy) and [Firebase Terms of Service](https://firebase.google.com/terms).

No other third-party services, SDKs, analytics platforms, or advertising networks are used.

---

## App Permissions

The App requests the following Android permissions:

| Permission | Purpose |
|------------|---------|
| **Internet** | Sync shared streaks via Firebase |
| **Notifications** | Send local task reminders |
| **Exact Alarm** | Schedule reminders at your chosen time |
| **Boot Completed** | Reschedule reminders after device restart |

All permissions are used solely for the stated purposes. No background data collection occurs.

---

## Data Sharing

We do not sell, trade, or share your data with any third parties. Your shared streak data is visible only to you and the partner you explicitly invite via a share code.

---

## Data Retention & Deletion

- **Local data** — Stored on your device. Uninstalling the App removes all local data.
- **Cloud data** — Shared streak data is stored on Firebase for as long as the shared streak is active. You may delete shared streaks from within the App.
- To request deletion of all cloud data associated with your anonymous account, please contact us using the information below.

---

## Children's Privacy

The App is not directed at children under 13 and does not knowingly collect information from children. If you believe a child has provided data through the App, please contact us so we can remove it.

---

## Security

We implement reasonable security measures to protect your information:

- Anonymous authentication (no passwords or credentials stored)
- Local database encryption
- Secure HTTPS connections for all cloud communication
- Minimal data collection by design

---

## Changes to This Policy

We may update this Privacy Policy from time to time. Changes will be posted in this document with an updated "Last Updated" date. Continued use of the App after changes constitutes acceptance of the revised policy.

---

## Contact Us

If you have questions or concerns about this Privacy Policy, please contact us:

- **GitHub**: [Open an Issue](https://github.com/2-chengz/streaks/issues)

---

*This privacy policy applies to the Streaks Android application.*
