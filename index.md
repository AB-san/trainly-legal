---
title: Trainly privacy policy
---

# Trainly privacy policy

**Effective date:** 11 December 2026
**Who we are:** Trainly is an Android app provided by Ansuman Behera ("we"). Contact: [trainly.app.support@gmail.com](mailto:trainly.app.support@gmail.com).

## The short version
- Trainly works fully **without an account**. Your workouts stay on your phone until you choose to sign in.
- If you sign in with Google, we store your **email address, name** and your **workout data** to back it up and sync
  it between your devices. Nothing else.
- No ads, no analytics or tracking SDKs, and we never sell or share your data for advertising.
- You can **export** your data as CSV and **delete your account and all data** from inside the app at any time.
- If you also use another app from Ansuman Behera with the same Google account, those apps share one account
  (your email and name), but each app's data stays separate. Deleting your account in Trainly deletes Trainly's
  data; your email and name are deleted too once you no longer use any of our apps.

## What we collect and why

| Data | When | Why |
|---|---|---|
| Workout data: sessions, exercises (including ones you create), sets, weight, reps, times | Always on your phone; on our servers only if you sign in | To record your training; to back up and sync it when signed in |
| Email address and name (from your Google account) | Only if you sign in | To identify your account and show who is signed in |
| A Google account identifier | Only if you sign in | To recognise you when you sign in again |
| App settings (weight unit, theme) | On your phone only | To show the app the way you chose |

We do **not** collect your location, contacts, photos, health-platform data, device advertising IDs or usage analytics.
To protect the service, our servers also keep limited technical records: our hosting provider's request logs include
the IP address of each request and are kept for up to 30 days, and rate-limit counters hold an IP address for about a
minute. We use these only for security and troubleshooting, never to identify you or for advertising.

## How it is stored and protected
- **On your phone:** in the app's private storage. Sign-in tokens are encrypted with a key held in Android Keystore.
- **On our servers** (only when signed in): our service runs on Google Cloud (Cloud Run, Singapore) and stores data in
  a PostgreSQL database hosted by Neon on Amazon Web Services (Singapore). Data travels only over encrypted
  connections (HTTPS/TLS). Each account can access only its own data.
- **Google Sign-In:** when you sign in, Google confirms your identity to us. Google's handling of your Google
  account is governed by Google's privacy policy.
- Trainly does not use Android's cloud backup. Your server account is your backup.

## How long we keep it
- While your account exists, we keep your synced workout data so you can use it on your devices.
- When you **delete your account** (Settings > Delete account and data), we delete your account, your workout
  data and your sign-in records from our database immediately, and the app removes all of your data from that
  phone. Request logs expire within 30 days. Database backups kept by our hosting provider for point-in-time
  recovery are overwritten within its retention window (at most 7 days).
- If you only sign out, your data stays in your account and is removed from that phone.

## Your choices and rights
- **Use without an account**: everything works offline, with no data sent to us.
- **Export**: Settings > Export as CSV gives you every completed set in an open format.
- **Delete**: Settings > Delete account and data, or follow the steps on our
  [account deletion page](delete-account) if you no longer have the app.
- Depending on where you live (for example under the GDPR, the CCPA or India's DPDP Act), you may also have rights to
  access, correct or restrict the processing of your data. Contact us at
  [trainly.app.support@gmail.com](mailto:trainly.app.support@gmail.com) and we will respond within 30 days.

## Children
Trainly is not directed at children under 13 (or the minimum age in your country), and we do not knowingly collect
their data. If you believe a child has created an account, contact us and we will delete it.

## Changes
If we change this policy we will update the effective date above, and tell you in the app if the change is significant.
