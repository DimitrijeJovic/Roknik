# Privacy Policy

**Version 1.2, updated 2026-12-23.** Applies to Roknik (formerly SubPulse) for Android and Windows, from version 1.2.1.

## 1. Summary
Roknik is a local subscription tracker. Subscriptions, bills, amounts, history and the PIN stay on the user's device; the database is encrypted, while attached payment receipts are ordinary files (section 2). The app has no accounts, no third-party analytics and no ads.

The author of the app receives only a technical device record (random ID, model, version, launch count) and the reports a user chooses to send. Section 3 describes those records and section 6 how to have them deleted.

This policy is written with regard to the EU General Data Protection Regulation 2016/679 (GDPR) and the Personal Data Protection Act of the Republic of Serbia (Official Gazette RS No. 87/2018, ZZPL).

## 2. Data stored on the device
| Data | Location | Protection |
|---|---|---|
| Subscriptions (name, plan, price, currency, date, period, colour) | local SQLite database | AES-256 (SQLCipher 4 compatible) |
| User name (local profile, no account) | same database | AES-256 |
| Settings (theme, lock, reminders, calendar) | same database | AES-256 |
| Downloaded exchange rates | same database | AES-256 |
| Payment history and notes | same database | AES-256 |
| Payment receipts (PDFs and images the user attaches) | `Documents/Roknik/Potvrde/` | **not encrypted**, so they can be opened from a file manager |
| Random device ID (section 3) | system secure storage | Android Keystore / Windows DPAPI |
| Database key | Android Keystore / Windows DPAPI | system secure storage |
| PIN | only an Argon2id verifier with a random salt, never the PIN itself | system secure storage |
| Biometrics | the app never sees or stores biometric data; the operating system performs the check | n/a |

On Android the database lives in the app's private directory, on Windows in `%LOCALAPPDATA%\SubPulse`. Cloud backup (Android Auto Backup) and device-to-device transfer are disabled for all app data. Moving data to another device is possible only through a `.subvault` file that the user exports and protects with a password of their choice (AES-256-GCM, Argon2id). Receipt files are not part of that export.

On Android 10 and later the receipts folder is in the shared Documents folder, on Windows in the user's Documents folder. On Android 7–9 it is inside the app's own folder, `Android/data/com.subpulse.subpulse/files/Documents/Roknik/Potvrde/`. Other apps and programs with access to those folders can read the receipts.

## 3. Network traffic
Every request uses HTTPS (TLS 1.2 or later), carries no cookies and does not follow redirects. None contains subscriptions, bills, amounts, history, receipts, the user name or the PIN.

**Exchange rates (EUR, USD, RSD).** An anonymous GET without a user or device identifier:
- `https://open.er-api.com/v6/latest/EUR` (ExchangeRate-API), the primary source,
- `https://cdn.jsdelivr.net/npm/@fawazahmed0/currency-api@latest/v1/currencies/eur.json` (jsDelivr CDN), the fallback,
- `https://kurs.resenje.org/api/v1/currencies/{eur,usd}/rates/today`, only when an NBS or bank rate is selected.

Rates are downloaded automatically at most once every 24 hours; until they have been downloaded once, at most once every 30 minutes. They are also downloaded when the user refreshes them by hand or changes the source.

**Update check and device record (`/sync`).** On launch and on return to the app, the author's server (Cloudflare) receives a random device ID, the platform, the device model, the app version and the number of launches since the last contact. The ID is generated randomly in the app and is not derived from a serial number, phone number or account. The server also keeps the total launch count, the number of active days, the times of first and last contact and the access status. When the user downloads a new version through the app, the device ID, the version and the time are recorded. The data is used to deliver updates, to control access to the beta and to see which versions are in use.

**Bug report or suggestion (`/feedback`).** Only when the user sends one: the message text, the report type, the device ID, the device model and the app version.

Like any server on the internet, the server receiving a request necessarily sees the device's IP address and the standard `User-Agent` header (`Dart/<version> (dart:io)`). The exchange-rate operators and Cloudflare process that IP address under their own privacy policies.

**Abuse protection.** To limit the number of requests from one network, the author's server briefly stores only a cryptographic hash of the IP address (made with a secret key) and a request count, never the IP address itself. A record is valid until its time window ends, at most 1 hour, and expired records are deleted automatically by later requests. The hash is not linked to the device ID.

There are no other network calls: no third-party analytics, crash reports or ads.

## 4. Android permissions
| Permission | Purpose | When requested |
|---|---|---|
| `INTERNET` | the network calls in section 3 | automatically, no dialog |
| `REQUEST_INSTALL_PACKAGES` | installs a new version downloaded through the app | only when the user starts an update |
| `POST_NOTIFICATIONS` | reminder one day before a charge | after an explanation during setup or in Settings; may be refused |
| `SCHEDULE_EXACT_ALARM` | reminder at the exact time, also in Doze; without it reminders arrive approximately | from Settings, after an explanation |
| `RECEIVE_BOOT_COMPLETED` | reschedules reminders after a reboot | automatically, no dialog |
| `USE_BIOMETRIC` (and `USE_FINGERPRINT` from the library, for older Android versions) | optional fingerprint or face unlock; the PIN remains the fallback | only when the user enables biometrics |
| `READ_CALENDAR`, `WRITE_CALENDAR` | optional: writes the next charge as an event to a chosen calendar | only when the user enables calendar sync |
| `VIBRATE` (from the notification library) | vibration with a reminder | automatically |

**Calendar warning.** If the user picks a calendar that belongs to an account (for example Google), the operating system and that account's app synchronise the events (subscription name, amount, time) to the account's server. A local calendar stays on the phone. The app states this before the feature is switched on.

The app does not request location, contacts, camera, microphone, shared storage, phone, SMS or the list of installed apps. The user picks a payment receipt in the system file picker, so the app sees only the chosen file.

## 5. Notifications
The Android notification library stores the text of scheduled reminders (up to 128) unencrypted in the app's private storage, because the system must be able to show it while the app is locked. **Settings → Security → Hide details in notifications** replaces that text with a generic message ("Tomorrow at 18:00 a subscription charge is due"), without the service name or the amount. The option applies at once to every scheduled reminder not yet delivered; a notification already on screen stays in the notification shade until the user dismisses it. Reminders use `private` visibility: on a secure lock screen the system, depending on the phone's settings, shows only that a reminder arrived, not its text.

## 6. Deleting data and user rights
- **Android:** when the app is uninstalled, Android 10 and later offers to keep its data (`hasFragileUserData`). If the user accepts, the database and the keys stay on the phone and are available again after a reinstall. The data is deleted permanently by uninstalling without keeping it, or with "Clear data" in the app's system settings before uninstalling.
- **Windows:** the database is in `%LOCALAPPDATA%\SubPulse` and the encrypted key in `%APPDATA%\com.subpulse\subpulse`. Deleting both directories and the app folder removes the data permanently. The `SubPulse` value in `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` (start with Windows) is switched off in Settings or deleted by hand.
- Receipts in `Documents/Roknik/Potvrde/`, exported `.subvault` files and calendar events remain where they were saved or written and are deleted separately. On Android 7–9 the receipts folder is removed together with the app.
- **Server:** deletion of the device record and of sent reports is requested with a message through **Settings → Prijavi bag ili predlog** (report a bug or suggestion), before the app is removed. The report carries the device ID by which the records are found; without it the author cannot link a record to a user. If the app is started again afterwards, a new record begins.

For data on the device, the user exercises the rights under the GDPR and the ZZPL (access, rectification, erasure, portability) directly: viewing and editing in the app, portability through `.subvault` export, erasure as above. For data on the server, a request is sent the same way as a deletion request.

## 7. Children
The app is not directed at children under 16.

## 8. Changes
Changes are published in this file with a new version and date. Should the app ever introduce any new processing of data, it would be described here before that version is released.

## 9. Contact
Dimitrije Jović ([GitHub](https://github.com/DimitrijeJovic))
