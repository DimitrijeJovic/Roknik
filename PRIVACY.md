# Privacy Policy

**Updated:** 2026-12-09

## Overview

Roknik runs locally on your device. It does not use user accounts, cloud sync, advertising, or third-party analytics. Your subscriptions, bills, custom reminders, amounts, and notes stay on your phone or PC.

## Local storage

- Subscriptions, bills, custom categories, settings, and cached exchange rates are stored in a local SQLite database encrypted with AES-256 (`SQLite3MultipleCiphers`).
- The database encryption key is stored in Android Keystore or Windows DPAPI.
- If you enable a PIN, Roknik stores only a salted Argon2id hash. Biometric authentication runs through the operating system.
- Android Auto Backup is disabled. Moving data between devices uses manual, password-protected `.subvault` export files encrypted with AES-256-GCM and Argon2id.

## Network access

Roknik makes network requests only for the following limited purposes:

1. **Exchange rates (at most once every 24 hours):** Anonymous HTTPS GET requests to fetch EUR, USD, and RSD exchange rates:
   - `https://open.er-api.com/v6/latest/EUR`
   - Fallback: `https://cdn.jsdelivr.net/npm/@fawazahmed0/currency-api@latest/v1/currencies/eur.json`
   No cookies, account identifiers, or financial entries are sent.
2. **Private tester updates (private distribution builds only):** Checks a private release service for newer builds using a randomly generated per-install ID, app version, and device model, then verifies downloaded packages with SHA-256 before installation. No subscription or financial data is transmitted.
3. **In-app bug and feature reports (user-initiated only):** When you submit a report from Settings, Roknik sends only the category, your typed message, app version, and device model.

## Optional device features

- **Local reminders:** Android schedules notifications on the device so alarms fire while the app is locked. Enable **Hide details in notifications** in Settings to omit service names and amounts from notification text.
- **Calendar sync:** Disabled by default. If you export reminders to an account-backed system calendar, that calendar provider's privacy terms apply.

## Deleting data

Uninstalling Roknik on Android, or deleting its local application data directory on Windows, permanently removes all stored records and keys.

## Contact

Dimitrije Jović ([GitHub](https://github.com/DimitrijeJovic))
