# 04 — Three services, three jobs

**Slide:** *Three services, three jobs*

## Azure Notification Hubs — the broker

Owns the relationship with every PNS. You register a device once and send once.

- Single send API for Android, iOS, Windows and others.
- **Installations**: one document per device carrying its handle, tags and templates.
- **Tags** for audience selection, **templates** for platform-neutral payloads.
- Retries, per-platform feedback, telemetry, and scale to millions of devices.

What it does *not* do: it does not render anything, and it does not guarantee delivery. It is a
router with bookkeeping.

## Firebase Cloud Messaging v1 — the Android transport

- Delivery runs over Google Play services, which is why a device without Play services cannot
  receive FCM.
- Identity is a **registration token**, one per app installation.
- Authentication is **OAuth2 with a service account** (project ID, client email, private key).
  The legacy server-key API was retired in June 2024 and is no longer an option.
- Payloads are wrapped in a `message` envelope, 4 KB limit.

## Apple Push Notification service — the iOS transport

- Identity is a **device token**, per device *and* per app.
- Authentication is either a **`.p8` token key** (recommended: no expiry, one key can serve every
  app in the team) or a legacy **`.p12` certificate** (expires yearly).
- Two environments: **sandbox** and **production**. Mixing them up is the single most common
  iOS failure.
- Payloads are structured around the `aps` dictionary, 4 KB limit.

## Why put a hub in the middle

| Without a hub | With Notification Hubs |
| --- | --- |
| Two send implementations | One `NotificationHubClient` |
| Your database stores device tokens | Hub stores installations; you store tags or ids |
| You build fan-out and retry | Built in |
| No per-platform delivery feedback | Metrics and PNS feedback per platform |
| Credential rotation in your code | Rotation in one portal setting |

## When you might skip the hub

Single platform, a few thousand devices, and a team that enjoys owning retry logic. Even then,
the credential-isolation argument usually wins.

## Windows and Mac Catalyst

WNS is the third transport, with its own credential (package SID and secret). The same hub and
the same send call cover it — worth mentioning, rarely worth demoing.

## Slide script

> "One broker, two transports. The hub is the only component that holds Google and Apple
> credentials, and the only one your backend needs to know about."
