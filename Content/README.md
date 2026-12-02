# Content pack — Push notifications in .NET MAUI

This folder holds the written content behind every slide of
[`docs/MauiPushNotifications.pptx`](../docs/MauiPushNotifications.pptx).

Each file maps one-to-one to a slide, in deck order. Together they are three things at once:

- the **expanded content** for the slide (the detail that does not fit on screen),
- a **presenter script** you can read almost verbatim,
- a **developer reference** you can hand to someone implementing the feature.

## Index

| # | File | Slide topic |
| --- | --- | --- |
| 01 | [01-title-and-scope.md](01-title-and-scope.md) | Title, audience and scope |
| 02 | [02-agenda.md](02-agenda.md) | Agenda and timing |
| 03 | [03-why-push-notifications.md](03-why-push-notifications.md) | Why push notifications still matter |
| 04 | [04-three-services.md](04-three-services.md) | Three services, three jobs |
| 05 | [05-architecture.md](05-architecture.md) | Architecture at a glance |
| 06 | [06-message-flow.md](06-message-flow.md) | End-to-end message flow |
| 07 | [07-device-handles.md](07-device-handles.md) | Where the device handle comes from |
| 08 | [08-prerequisites.md](08-prerequisites.md) | What you need before writing code |
| 09 | [09-provision-notification-hub.md](09-provision-notification-hub.md) | Provision Azure Notification Hub |
| 10 | [10-configure-fcm-v1.md](10-configure-fcm-v1.md) | Connect Firebase Cloud Messaging v1 |
| 11 | [11-configure-apns.md](11-configure-apns.md) | Connect Apple Push Notification service |
| 12 | [12-project-setup.md](12-project-setup.md) | Project setup and packages |
| 13 | [13-android-configuration.md](13-android-configuration.md) | Android: manifest and messaging service |
| 14 | [14-ios-configuration.md](14-ios-configuration.md) | iOS: entitlements and app delegate |
| 15 | [15-register-installation.md](15-register-installation.md) | Register the installation |
| 16 | [16-send-notifications.md](16-send-notifications.md) | Send from the backend |
| 17 | [17-payloads-and-app-state.md](17-payloads-and-app-state.md) | Payloads and app state |
| 18 | [18-tags-and-templates.md](18-tags-and-templates.md) | Targeting with tags and templates |
| 19 | [19-testing-and-debugging.md](19-testing-and-debugging.md) | Testing and debugging |
| 20 | [20-troubleshooting.md](20-troubleshooting.md) | Troubleshooting matrix |
| 21 | [21-security.md](21-security.md) | Security and good practice |
| 22 | [22-takeaways.md](22-takeaways.md) | Key takeaways |
| 23 | [23-references.md](23-references.md) | References |

## Diagrams

The deck has two diagrams, and both are kept as standalone Mermaid sources in
[`diagrams/`](diagrams/README.md) so they can be re-rendered or edited on their own:

| Diagram | Source | Used on |
| --- | --- | --- |
| Architecture at a glance | [diagrams/05-architecture.mmd](diagrams/05-architecture.mmd) | Slide 05 |
| End-to-end message flow | [diagrams/06-message-flow.mmd](diagrams/06-message-flow.mmd) | Slide 06 |

## PDF versions

Every document in this folder also ships as a PDF with the same base name
(`01-title-and-scope.md` → `01-title-and-scope.pdf`), so the pack can be printed, attached to a
ticket, or read offline. The PDFs are generated from the Markdown with WeasyPrint, so links stay
clickable and the layout is A4 with running headers and page numbers. The Markdown remains the
source of truth — edit the `.md`, then regenerate.

## Conventions used in the code samples

The samples are illustrative, not a compilable project. They assume:

- **Client:** .NET 9 / .NET MAUI, C# 12 or later, targeting `net9.0-android` and `net9.0-ios`.
- **Server:** ASP.NET Core, `Microsoft.Azure.NotificationHubs` 4.x, and a
  `NotificationHubClient` field named `_hub`.
- **`handle`** is whatever the platform gave you: an FCM registration token on Android, an
  APNs device token on iOS.
- **`_installationId`** is a GUID persisted on the device and reused for the life of the install.
- Package versions move. Treat every version number here as "whatever is current on NuGet"
  and pin it in your own `Directory.Packages.props`.

## Related

- Slide deck: [`docs/MauiPushNotifications.pptx`](../docs/MauiPushNotifications.pptx)
- PDF export: [`docs/MauiPushNotifications.pdf`](../docs/MauiPushNotifications.pdf)
