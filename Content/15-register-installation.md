# 15 — Register the installation

**Slide:** *Register the installation*

## Installations, not registrations

Notification Hubs has two models. Use **installations** for new work:

| | Registrations (legacy) | Installations |
| --- | --- | --- |
| Shape | One per handle *and* tag set — may be several per device | One document per device |
| Update | Create/delete individual registrations | Replace the whole document |
| Identity | PNS handle | Your installation id |
| Templates | Separate registration per template | `Templates` dictionary on one document |

One document per device means no duplicate-registration bugs and no cleanup job.

## Client side

```csharp
var installation = new DeviceInstallation
{
    InstallationId = _installationId,  // stable
    Platform = DeviceInfo.Platform
        == DevicePlatform.iOS ? "apns" : "fcmv1",
    PushChannel = handle,  // FCM or APNs token
    UserId = _auth.UserId,
    Tags = ["news", "region:eu"]
};

await _api.PostAsJsonAsync(
    "api/installations", installation);
```

- `_installationId` is a GUID created on first launch and kept in secure storage. It survives
  token rotation, app updates and re-login; it does not survive a reinstall, which is correct.
- Registration is fire-and-forget from the UI's point of view: retry with backoff, never block a
  screen on it.

## Server side

```csharp
public async Task UpsertAsync(
    DeviceInstallation d, CancellationToken ct)
{
    var installation = new Installation
    {
        InstallationId = d.InstallationId,
        Platform = _platforms[d.Platform],
        PushChannel = d.PushChannel,
        Tags = d.Tags
            .Append($"user:{d.UserId}")
            .ToArray()
    };

    await _hub.CreateOrUpdateInstallationAsync(
        installation, ct);
}
```

`CreateOrUpdateInstallationAsync` is an upsert: calling it twice replaces the document. That is
the whole idempotency story.

## Endpoint design

```
POST   /api/installations           authenticated; upsert
DELETE /api/installations/{id}      on logout
POST   /api/installations/{id}/tags optional: replace tag set
```

Rules for the endpoint:

1. **Authenticate.** An anonymous registration endpoint lets anyone register a device to anyone.
2. **Validate tags** against an allow-list before they reach the hub.
3. **Never trust the platform string** — map it to `NotificationPlatform` server side.
4. **Return quickly.** Queue the hub call if it is slow; the client should not retry on latency.

## Lifecycle

| Event | Action |
| --- | --- |
| Token callback | Upsert with the new handle |
| Cold start | Upsert with the cached handle (idempotent safety net) |
| Login | Upsert, adding `user:{id}` |
| Logout | Delete the installation, or strip the user tag |
| Reinstall | New installation id; the old one ages out via PNS feedback |

## Slide script

> "Installation ids are upserted, so calling this twice replaces the document instead of creating
> a duplicate. Persist the id, reuse it for the life of the install, and delete it on logout."
