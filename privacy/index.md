---
layout: privacy
lang: en
title: Privacy Policy
---

# Auto Wi-Fi Switcher Privacy Policy

Last updated: 2026-12-03
{: .updated}

Auto Wi-Fi Switcher ("the app") is developed by an individual developer, bcjohn. The app runs entirely on your device. **There is no backend server.** Nothing is uploaded unless you choose to send a problem report (see below).

## Data we access and why

- **Nearby Wi-Fi scan results (name, access point address, signal strength)**: used to decide whether a stronger Wi-Fi is available. Processed in memory only, not stored.
- **Location permission (including background)**: Android requires precise location permission to read Wi-Fi scan results, and with approximate location only the app can’t see nearby Wi-Fi; background location (“Allow all the time”) is required: while monitoring is on, the app keeps scanning nearby Wi-Fi and switching to a stronger network after its screen is closed, and schedules starting monitoring or monitoring resuming after a reboot or after the system stops it need it too; with location allowed only while using the app, monitoring is paused until you change it to “Allow all the time”. The app **never obtains, computes or stores your geographic position**.
- **Wi-Fi passwords you enter in the app (automatic mode only)**: handed to Android so it can connect automatically. Encrypted on device with an AES-GCM key held in the Android Keystore, excluded from cloud backup, never transmitted.
- **Switch log (time, source and target Wi-Fi, signal)**: used to show the latest switch and the switch log. Kept in a local database on device and deleted automatically after 7 days.
- **Purchase state**: used to determine Pro entitlement. Provided by Google Play; the app only caches "is Pro".

## Problem reports (only when you tap Send)

Only when you tap Send under ⋮ → Report a problem does the app send the following to the developer's Google Form (stored in a Google Sheet that only the developer can see), to investigate issues and weigh feature requests:

- What you fill in: report type, description, email (optional), Android version and phone model
- Diagnostics: app version and settings, the names of the Wi-Fi networks you manage (never their passwords) and of the one you are connected to, permission status, monitoring status and schedule, switch results from the last 7 days and the last 10 switches (time, source and target Wi-Fi names, signal strength and outcome), the reasons the system closed the app, and device information (manufacturer and model, Android version and security patch, background restriction and battery saver state, Wi-Fi capabilities and the current connection's frequency and signal, memory, screen, language and time zone, battery level, install source)

Diagnostics **never include** access point addresses, Wi-Fi passwords, your location, the advertising ID or any device identifier; Wi-Fi names are used only to answer your report. Nothing is collected or sent before you tap Send. To have a report you sent deleted, email us.

## Third-party services

- **Google Play Billing**: handles Pro purchases and restores them automatically after a phone change or reinstall, under Google's privacy policy.
- **Google AdMob (free version only)**: shows a banner ad and may collect the advertising ID and device information, and estimate your approximate area (such as your city) from your IP address, to serve ads. This is unrelated to the app’s location permission: the app doesn’t use GPS and never gives Wi-Fi scan results or location data to Google AdMob. Where the law requires it, the app asks for your consent first through Google's User Messaging Platform; you can change your choice any time under Advanced settings → Privacy options. Once you buy Pro, no ad SDK requests are made.

## Deleting your data

Auto Wi-Fi Switcher has no accounts. There are two kinds of data:

1. **Data on your phone**: settings, your managed Wi-Fi list, encrypted Wi-Fi passwords and the switch log stay on your phone and never reach the developer. Uninstall the app, or go to system Settings → Apps → Auto Wi-Fi Switcher → Storage and tap Clear data, to delete all of it.
2. **Problem reports you sent**: email [support@auto-wifi-switcher.bcjohn.com](mailto:support@auto-wifi-switcher.bcjohn.com) with the subject "Delete problem report", the approximate date you sent it, and the email or description you entered so we can find it. We delete it within 30 days and reply to confirm.

Problem reports are used only to answer and fix the issue and are deleted no later than 12 months after the issue is resolved.

## Contact

[support@auto-wifi-switcher.bcjohn.com](mailto:support@auto-wifi-switcher.bcjohn.com)
