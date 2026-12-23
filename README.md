<p align="center">
  <img src="screenshots/icon.png" alt="Roknik" width="80" />
</p>

<h1 align="center">Roknik</h1>

<p align="center">
  A local, encrypted app I built to track subscriptions, monthly bills, and recurring reminders on Android and Windows.
</p>

> **Showcase repository.** Source code, compiled binaries, and private backend services are not published.

## Why I built it

I wanted one reliable place to track fixed subscriptions, variable utility bills, installments, and custom annual reminders without creating an account or storing personal finances on a third-party server. All records stay on the device inside a locally encrypted SQLite database.

Roknik started as *SubPulse* and evolved into a dedicated cross-platform tool for daily use on both Android (`arm64-v8a`, ~23 MB) and Windows.

## Preview

Every preview below uses fictional sample items with generic monograms and an embedded diagonal watermark. Images are published for portfolio review only and may not be copied, cropped, redistributed, or reused without written permission.

<p align="center">
  <img src="screenshots/mobile-overview-dark.png" alt="Android overview in dark theme" width="210" />
  &nbsp;&nbsp;
  <img src="screenshots/mobile-calendar-dark.png" alt="Android calendar timeline with category filters" width="210" />
  &nbsp;&nbsp;
  <img src="screenshots/mobile-chart-dark.png" alt="Android comparative monthly spend chart" width="210" />
  &nbsp;&nbsp;
  <img src="screenshots/mobile-overview-light.png" alt="Android overview in light theme" width="210" />
</p>

<p align="center">
  <img src="screenshots/desktop-overview-dark.png" alt="Windows desktop split view" width="860" />
</p>

## Key features

- **Subscriptions, variable bills, and custom kinds:** Track fixed subscriptions, approximate monthly bills (utilities, telecoms, bank packages, insurance), and user-defined categories such as birthdays or vehicle maintenance. Custom categories allow optional fields and zero-cost reminders that stay out of spending totals.
- **Payment tracking, history, and receipts:** Mark an upcoming charge as paid ahead of schedule, log a missed previous cycle in the same step, and keep per-entry history with actual payment dates, amounts, notes, and PDF or image receipt attachments, copied in the background through Android MediaStore so large files do not block the interface. History updates run in a single database transaction. Paid dates clear from the Calendar, and deleting a logged payment restores the previous due date.
- **Overview, comparative chart, and calendar:** Swipe through upcoming charges on the hero card, filter by category across both Overview and Calendar, sort by date, name, or price, group multiple plans under the same service, and inspect a non-cumulative monthly cost comparison across all priced items.
- **Multi-currency and bank exchange rates:** Track items in EUR, USD, and RSD with daily exchange rates, selectable National Bank of Serbia (NBS) and 10 Serbian bank rate profiles, automatic conversion when switching currencies in the editor, and manual rate overrides.
- **247-service catalog with diacritic-insensitive search and A–Z index:** Browse 247 built-in services (global platforms plus Serbian regional utilities, district heating, water providers, ISPs, 19 banks, insurers, fuel and toll providers, and retail chains) with a quick A–Z index rail and search that finds Serbian names typed without diacritics, or add custom items with a `#RRGGBB` and 2D HSV color picker.
- **Local and quick reminders:** Set default or per-item lead times (from exact time up to 30 days ahead) and create standalone quick reminders with one-time, daily, yearly, or weekday (Mon–Sun) repeat schedules. Android uses exact alarms with reboot recovery and optional OS calendar sync; Windows runs a native Win32 C++ system tray companion with single-instance locking and optional autostart.
- **Encrypted cross-device backups:** Export and import password-protected `.subvault` files (`AES-256-GCM` + `Argon2id`) to move entries, payment history, custom categories, and app settings between PC and phone without cloud storage.
- **Private tester updates and admin dashboard:** Private test builds check a self-hosted release endpoint, verify downloaded packages against SHA-256 checksums before handing them to the Android installer, and include an in-app form for bug reports and service requests managed through a private web dashboard.

## Architecture and security

- **Layered Flutter codebase:** Clean separation between UI, Riverpod controllers, domain logic, and Drift persistence so Android and Windows share business rules and tests.
- **Encrypted local storage:** `SQLite3MultipleCiphers` (SQLCipher mode, AES-256) with keys wrapped in Android Keystore and Windows DPAPI. Nine forward-tested schema versions (`v1` to `v9`) handle upgrades without data loss.
- **App lock and privacy controls:** Optional 6-digit PIN hashed with salted `Argon2id`, OS biometric unlock, configurable inactivity timeout with clock-rollback protection, PIN lockout hardened with a monotonic clock on Android, Android `FLAG_SECURE`, masked notification text, and fail-closed startup.
- **Platform performance and hardening:** Native Kotlin 60/120 Hz display refresh rate setup (`Surface.setFrameRate` plus resolution-matched display mode), `arm64-v8a` ABI trimming (~61 MB reduced to ~23 MB), Android `hasFragileUserData` uninstall prompt, R8 code obfuscation on Android, and ASLR, DEP, CFG, and CET on Windows.
- **Automated verification:** Covered by **593 Flutter tests** (unit rules, cryptography, UI widgets, and SQLite schema migrations), **6 Kotlin unit tests**, **29 Worker security tests**, and **8 catalog validator tests**, alongside a zero-warning static analysis baseline.

## Stack and tools

| Layer | Technologies |
|---|---|
| App framework | Flutter 3, Dart 3 |
| State management | Riverpod |
| Local database | Drift ORM, SQLite3MultipleCiphers (AES-256) |
| Cryptography & lock | AES-256-GCM, Argon2id (`cryptography`), Android Keystore, Windows DPAPI, `local_auth` |
| Android native | Kotlin (`Surface.setFrameRate`, `FLAG_SECURE`, `MediaStore`, `FileProvider`, Exact Alarms, `BootReceiver`) |
| Windows native | Win32 C++ (system tray, single-instance lock, startup registration) |
| Private release pipeline | Cloudflare Workers, Cloudflare R2, Cloudflare D1, PowerShell build automation |
| Quality & testing | Flutter test (593 unit, widget, crypto, and migration tests), JUnit (6), Node.js test runner (29), Python unittest (8), `flutter analyze` |

## Privacy

Roknik stores financial entries locally and never requires an account. Full details on local storage, exchange rate requests, tester update checks, and data deletion are in [PRIVACY.md](PRIVACY.md).

## License

Copyright (c) 2026 Dimitrije Jović. All rights reserved. See [LICENSE](LICENSE).
