# 01 — Title, audience and scope

**Slide:** *Push notifications in .NET MAUI — one backend, three clouds*

## What this deck is

A build-along guide to shipping remote push notifications in a .NET MAUI app using three
services that each do a different job:

| Service | Job |
| --- | --- |
| **Azure Notification Hubs** | Broker: one API, one registration model, fan-out to every platform |
| **Firebase Cloud Messaging (v1)** | Transport for Android, over Google Play services |
| **Apple Push Notification service (APNs)** | Transport for iOS, over Apple's infrastructure |

The emphasis is on the *path that works in production*, not on a minimal sample: credentials,
installation identity, app-state handling, and the failure modes that cost teams days.

## Audience

- Mobile developers writing the MAUI client.
- Backend developers owning the send API.
- Anyone who has to explain why "the notification did not arrive".

## Assumed baseline

You are comfortable with C#, async/await, ASP.NET Core minimal APIs or controllers, and the
general MAUI project layout (`Platforms/Android`, `Platforms/iOS`, `MauiProgram.cs`).

## In scope

- Android and iOS delivery through ANH → FCM v1 / APNs.
- Registration (installation) management from a backend.
- Sending from C#, including tag-targeted sends.
- Payload design for foreground, background and terminated states.
- Testing, troubleshooting, and security.

## Out of scope (mentioned only in passing)

- Windows (WNS) and Mac Catalyst, beyond noting they ride the same hub.
- Rich notifications: media attachments, notification service extensions, custom UI.
- Notification action buttons and categories in depth.
- In-app messaging, analytics, A/B testing of campaigns.
- Marketing automation and audience segmentation tooling.

## Slide script

> "This is the whole path for push in MAUI today: your backend talks to one hub, and the hub
> talks to Google and Apple for you. We will build it end to end — credentials first, then the
> client, then the send, then the things that break at 2 a.m. Everything is on GitHub
> afterwards, including these notes."
