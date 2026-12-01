# 20 — Troubleshooting matrix

**Slide:** *Troubleshooting matrix*

## By symptom

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| No token on Android | `google-services.json` missing or package name mismatch | Add the file with the GoogleServicesJson build action; match `ApplicationId` |
| 401 or 403 from FCM | Service account lacks Firebase Admin, or the key is stale | Grant the role, regenerate the key, re-save in the hub |
| Hub reports "invalid credential" | Project ID or private key mismatch; legacy credentials still present | Remove legacy GCM values, re-enter FCM v1 fields |
| Nothing arrives on iOS | Sandbox/production mismatch, or missing entitlement | Match `aps-environment` to the build; test on a device |
| Banner shows, no data | Values placed in `notification` instead of `data` | Add data keys and read them in the tap handler |
| Duplicate notifications | A new installation id on every launch | Persist the id in secure storage and upsert |
| Notification only when app is open | Foreground handler missing on Android, or `WillPresent` returns nothing | Show explicitly in `OnMessageReceived`; return `.Banner` |
| Notification appears minutes late | Doze on Android, no priority | `"priority": "high"`, avoid data-only for time-critical |
| Works for one user, not another | Stale handle, or the installation was deleted on logout | Re-register on cold start; check installation exists |
| APNs `BadDeviceToken` | Token from the other environment | Rebuild with the matching profile |
| APNs `Unregistered` | App uninstalled or token invalidated | Delete the installation on feedback |
| APNs `DeviceTokenNotForTopic` | Bundle ID mismatch between hub and app | Align the credential's bundle ID |

## Diagnostic sequence

1. **Is the device registered?** Look up the installation by id; confirm handle and tags.
2. **Is the credential valid?** Portal Test Send to that platform.
3. **Does the payload validate?** Compare against the platform's schema; check size and channel id.
4. **Is the app listening?** Foreground handler, delegate, permission state.
5. **Is the audience right?** Print the tag expression and the count of matching installations.

## Things that are not bugs

- **No notification while the app is open on Android.** Expected unless you display it yourself.
- **Data-only messages delayed or coalesced.** Platform policy, not your code.
- **Notification not delivered to a device that was offline for days.** TTL expired.
- **iOS silent push throttled.** The system budgets background pushes.

## Logging you will want

```csharp
_logger.LogInformation(
    "Push send: installation={InstallationId} platform={Platform} tags={Tags} outcome={Outcome}",
    installationId, platform, string.Join(',', tags), outcome);
```

Log identifiers and outcomes, never full payloads or device tokens.

## Slide script

> "Every row here is a failure mode we have actually hit. The first column is what the developer
> reports; the fix is almost always credentials or identity — rarely the code."
