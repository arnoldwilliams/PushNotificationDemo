# 06 — End-to-end message flow

**Slide:** *End-to-end message flow*

```mermaid
sequenceDiagram
    participant App as MAUI app
    participant API as Backend API
    participant Hub as Notification Hub
    participant PNS as FCM / APNs
    App->>PNS: register with the OS
    PNS-->>App: token / device token
    App->>API: POST /api/installations {id, platform, handle, tags}
    API->>Hub: CreateOrUpdateInstallationAsync
    API->>Hub: Send…NotificationAsync(tagExpression)
    Hub->>PNS: platform-specific payload
    PNS-->>App: notification (foreground / background / terminated)
```

Mermaid source: [`diagrams/06-message-flow.mmd`](diagrams/06-message-flow.mmd)

## Step by step

**1. Get the handle.** The OS issues an FCM registration token (Android) or an APNs device token
(iOS). It arrives asynchronously — sometimes seconds after launch, sometimes never if the
platform is misconfigured. Details in [07](07-device-handles.md).

**2. Register with your API.** The app posts its installation id, platform string, handle and
tags, authenticated as the current user. Your API is the only component that decides whether
this device is allowed to receive anything.

**3. Upsert the installation.** The backend maps the platform string to a `NotificationPlatform`
and calls `CreateOrUpdateInstallationAsync`. Calling it twice is safe and replaces in place.

**4. Send.** The backend builds a payload per platform and calls `SendFcmV1NotificationAsync` or
`SendAppleNativeNotificationAsync`, optionally with a tag expression.

**5. Route.** The hub authenticates with the stored credentials, translates the call into the
platform's API, and records per-platform feedback.

**6. Deliver and handle.** The PNS delivers; the OS decides whether to show a banner. Your app
handles the tap, the foreground case, and any data payload.

## Where each step fails, and what you see

| Step | Failure | Symptom |
| --- | --- | --- |
| 1 | `google-services.json` missing or package mismatch | No token callback at all |
| 1 | Wrong APNs environment | Token issued, delivery rejected |
| 2 | API unreachable or unauthenticated | Device silently never registered |
| 3 | Wrong hub name or key | 401 from the hub |
| 4 | Invalid FCM or APNs credentials | Hub reports "invalid credential" |
| 5 | Payload schema wrong | PNS rejects with a validation error |
| 6 | No foreground handler | Notification arrives but nothing appears |

## Design consequences

- Registration must be **retryable and idempotent**; treat it as a background sync, not a
  critical section.
- Sending must be **decoupled** from the user's request. Nobody waits on a push.
- Everything before delivery is **your code**; everything after it is best-effort.

## Slide script

> "Six steps. Steps one and two are client work, three to five are server work, six is the client
> again. Everything after step two is platform-agnostic — that is the whole point of the hub."
