# 11 — Connect Apple Push Notification service

**Slide:** *Connect Apple Push Notification service*

## Token key or certificate

| | `.p8` token key | `.p12` certificate |
| --- | --- | --- |
| Expires | Never | Every 12 months |
| Scope | All apps in the team | One bundle ID (or wildcard) |
| Setup | Key ID + Team ID + Bundle ID | Upload cert + password |
| Recommended | **Yes** | Only for legacy constraints |

## Create the key

1. Apple Developer portal → *Certificates, Identifiers & Profiles* → **Keys** → **+**.
2. Name it, tick **Apple Push Notifications service (APNs)**, continue, register.
3. **Download the `.p8` once.** Apple will not let you download it again. Store it in Key Vault
   or a password manager immediately.
4. Record the **Key ID** (10 characters, next to the key).

## Collect the identifiers

| Value | Where it comes from |
| --- | --- |
| Key ID | Shown next to the key in the portal |
| Team ID | Membership details, top right of the developer portal |
| Bundle ID | Your app's identifier, e.g. `com.contoso.pushdemo` |
| Environment | Sandbox for development builds, Production for TestFlight and App Store |

## Configure the hub

Hub → *Settings* → **Apple (APNs)** → choose **Token** → paste the `.p8` contents → fill Key ID,
Team ID and Bundle ID → set the environment → **Save**.

## Environment is not cosmetic

- A build signed with a **development** provisioning profile registers with the **sandbox**.
- A build signed for **distribution** registers with **production**.
- If the hub credential and the build disagree, APNs accepts the request and drops the delivery
  — everything looks correct and nothing arrives.

## APNs errors worth recognising

| Reason | Meaning |
| --- | --- |
| `BadDeviceToken` | Token is for the other environment, or malformed |
| `Unregistered` | App uninstalled, or token invalidated — delete the installation |
| `DeviceTokenNotForTopic` | Token belongs to a different bundle ID |
| `BadCertificate` / `InvalidProviderToken` | Credential is wrong or expired |

## Slide script

> "Sandbox versus production is the single most common iOS failure: everything looks configured,
> nothing arrives. Tie the hub credential to the exact build you are testing."
