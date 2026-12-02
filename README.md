# PushNotificationDemo

Demo project for push notifications in .NET MAUI using **Azure Notification Hubs**,
**Firebase Cloud Messaging (v1)** and **Apple Push Notification service (APNs)**.

## Documentation

| File | Description |
| --- | --- |
| [docs/MauiPushNotifications.pptx](docs/MauiPushNotifications.pptx) | 23-slide technical deck: architecture, hub/FCM/APNs provisioning, Android and iOS setup, installation registration, sending from C#, testing and troubleshooting. Speaker notes on every slide. |
| [docs/MauiPushNotifications.pdf](docs/MauiPushNotifications.pdf) | PDF export of the deck for quick reading or sharing. |
| [Content/](Content/README.md) | Written content for every slide: expanded detail, code, pitfalls and a presenter script. One file per slide, each also exported to PDF. |
| [Content/diagrams/](Content/diagrams/README.md) | The two deck diagrams as standalone Mermaid sources (`05-architecture.mmd`, `06-message-flow.mmd`). |

## The path the deck describes

1. The MAUI app receives an FCM token or an APNs device token from the OS.
2. The app posts that handle to your backend, together with a stable installation id and tags.
3. The backend upserts an installation on the notification hub.
4. The backend sends with `SendFcmV1NotificationAsync` or `SendAppleNativeNotificationAsync`, optionally scoped by tag expression.
5. The hub routes to FCM v1 or APNs, which deliver to the device.
