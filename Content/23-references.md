# 23 — References

**Slide:** *References*

## Primary sources

| Topic | Link |
| --- | --- |
| MAUI push notifications with Notification Hubs (end-to-end tutorial) | https://learn.microsoft.com/dotnet/maui/data-cloud/push-notifications |
| Configure PNS settings in Notification Hubs (FCM v1, APNs, WNS) | https://learn.microsoft.com/azure/notification-hubs/configure-notification-hub-portal-pns-settings |
| Migrate from legacy FCM APIs to HTTP v1 | https://firebase.google.com/docs/cloud-messaging/migrate-v1 |
| Registering your app with APNs | https://developer.apple.com/documentation/usernotifications/registering_your_app_with_apns |
| `Microsoft.Azure.NotificationHubs` on NuGet | https://www.nuget.org/packages/Microsoft.Azure.NotificationHubs |
| Sample MAUI app (PushNotificationsDemo) | https://github.com/dotnet/maui-samples |

## Also worth reading

| Topic | Where to look |
| --- | --- |
| Installation management from a backend | *Registration management* in the Notification Hubs docs |
| Templates | *Notification Hubs templates* |
| Tag expressions | *Routing and tag expressions* |
| APNs payload keys | *Generating a remote notification* in Apple's docs |
| FCM message structure | *FCM HTTP v1 message reference* |
| Android notification channels | *Create and manage notification channels* |
| `UNUserNotificationCenter` | Apple's User Notifications framework reference |

## Version notes

- FCM **v1 is the only supported API**; the legacy server key was retired in June 2024.
- Notification Hubs **4.x** is the current SDK line for .NET; the client-side Xamarin bindings are
  still the way MAUI reaches FCM on Android.
- APNs prefers **token-based (.p8)** authentication; certificates still work but expire yearly.

Always check the current docs before pinning versions — these SDKs and portals change faster than
most .NET libraries.

## Slide script

> "The MAUI tutorial is the canonical walkthrough; the Firebase migration guide explains the v1
> credential model; the Apple doc is the only place the APNs payload keys are authoritative."
