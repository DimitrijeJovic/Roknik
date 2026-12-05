<p align="center">
  <img src="screenshots/icon.png" alt="SubPulse" width="76" />
</p>

<h1 align="center">SubPulse</h1>

<p align="center">
  A local, encrypted app I built to track subscriptions and monthly bills on Android and Windows.
</p>

This repo is a showcase only. The source code and compiled builds are private.

## Why I built it

I wanted one place to see upcoming subscriptions, utility bills, and installments without signing up for an account or sending financial data to a server. Everything stays on the device inside an encrypted SQLite database.

## Screenshots

All preview images below use generic sample data and carry an embedded watermark. They are shown for portfolio review only and may not be copied, cropped, redistributed, or reused without written permission.

<p align="center">
  <img src="screenshots/mobile-overview-dark.png" alt="Android dark mode" width="250" />
  &nbsp;&nbsp;
  <img src="screenshots/mobile-calendar-dark.png" alt="Android calendar view" width="250" />
  &nbsp;&nbsp;
  <img src="screenshots/mobile-overview-light.png" alt="Android light mode" width="250" />
</p>

<p align="center">
  <img src="screenshots/desktop-overview-dark.png" alt="Windows desktop view" width="800" />
</p>

## What it does

- Tracks fixed subscriptions and variable monthly bills (utilities, telecoms, bank fees, installments) with approximate amounts.
- Shows upcoming charges on an overview card, a monthly cost breakdown chart, and a billing calendar.
- Supports EUR, USD, and RSD with automatic daily exchange rates and manual overrides.
- Includes a catalog of 99 services (global platforms plus Serbian utilities, telecoms, retail stores, and banks) alongside custom entries with a full color picker.
- Sends local reminders before each charge using Android exact alarms, optional calendar sync, and a Windows system tray runner.
- Provides an Android home-screen widget showing upcoming charges for the next 30 days.
- Exports and imports encrypted `.subvault` backup files between PC and phone.

## Built with

- **Flutter & Dart** for the shared UI and business logic (Android and Windows from one codebase)
- **Riverpod** for state management
- **Drift + SQLite3MultipleCiphers** for local AES-256 database encryption
- **Android Keystore / Windows DPAPI** for storing encryption keys and optional PIN verification (Argon2id + biometrics)
- **Kotlin** for the Android home-screen widget, `FLAG_SECURE`, and high refresh rate support (60/120 Hz)
- **Win32 C++** for the Windows system tray, single-instance lock, and startup handling
- **AES-256-GCM + Argon2id** for `.subvault` encrypted backups

## Privacy & security

No accounts, no cloud sync, no ads, and no analytics. The only network call fetches daily EUR/USD/RSD exchange rates over HTTPS. Full details are in [PRIVACY.md](PRIVACY.md).

## License

Copyright (c) 2026 Dimitrije Jović. All rights reserved. See [LICENSE](LICENSE).
