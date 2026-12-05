# Privacy Policy

**Updated:** 2026-12-05

## Overview

SubPulse runs locally on your device. It does not use accounts, cloud storage, analytics, crash reporting, or ads. No personal or subscription data leaves your phone or PC.

## Local storage

- Subscriptions, bills, settings, and cached exchange rates are stored in a local SQLite database encrypted with AES-256.
- The database key is kept in Android Keystore or Windows DPAPI.
- If you enable a PIN, only a salted Argon2id hash is stored. Biometric checks are handled by the operating system.
- Android Auto Backup is disabled. Moving data between devices is done manually through password-protected `.subvault` files (AES-256-GCM + Argon2id).

## Network access

The app makes one anonymous HTTPS GET request (at most once every 24 hours) to fetch EUR, USD, and RSD exchange rates:

- `https://open.er-api.com/v6/latest/EUR`
- Fallback: `https://cdn.jsdelivr.net/npm/@fawazahmed0/currency-api@latest/v1/currencies/eur.json`

No cookies, user IDs, or subscription details are sent.

## Optional features

- **Notifications:** Android stores scheduled reminder text locally so alarms can fire while the app is locked. You can turn on **Hide details in notifications** in Settings to remove service names and amounts from reminders.
- **Calendar sync:** Off by default. Syncing to an account-backed calendar (such as Google Calendar) follows that provider's sync rules.
- **Home-screen widget:** Cached only while a SubPulse widget is placed on the Android home screen, and deleted as soon as the widget is removed.

## Deleting data

Uninstalling the app on Android, or deleting `%LOCALAPPDATA%\SubPulse` and `%APPDATA%\com.subpulse\subpulse` on Windows, removes all stored data permanently.

## Contact

Dimitrije Jović ([GitHub](https://github.com/DimitrijeJovic))
