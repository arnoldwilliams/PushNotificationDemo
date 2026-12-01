# 07 — Where the device handle comes from

**Slide:** *Where the device handle comes from*

## Android — FCM registration token

- Issued by Firebase through Google Play services, per **app installation**.
- Arrives in `FirebaseMessagingService.OnNewToken(string token)`; the current token can also be
  read with `FirebaseMessaging.getInstance().GetToken()`.
- Requires `google-services.json` in the Android project whose `package_name` matches
  `ApplicationId` exactly, and a device image that includes Play services.
- **Rotates** on reinstall, restore to a new device, and app data being cleared.

```csharp
[Service(Exported = false)]
public class PushMessagingService : FirebaseMessagingService
{
    public override void OnNewToken(string token)
        => _ = PushRegistrar.RegisterAsync(token);
}
```

## iOS — APNs device token

- Issued by APNs, per **device and per app**.
- Arrives in `application:didRegisterForRemoteNotificationsWithDeviceToken:` after you call
  `RegisterForRemoteNotifications()`.
- Arrives as opaque bytes; convert to hex before sending it to your backend.
- Requires the `aps-environment` entitlement, a provisioning profile generated after enabling
  Push on the App ID, and a **physical device**.

```csharp
var handle = string.Concat(token.ToArray().Select(b => $"{b:x2}"));
```

## Windows — WNS channel URI

`PushNotificationChannelManager.CreatePushNotificationChannelForApplicationAsync()` returns a
channel URI that **expires** and must be refreshed on every launch. Included for completeness;
the hub handles it with the same installation model.

## The rule: handles are not stable

| Event | FCM token | APNs token |
| --- | --- | --- |
| App reinstall | New | New |
| Restore to a new device | New | New |
| OS update | Usually same | May change |
| App data cleared | New | Same |
| Long inactivity | May be recycled | May be invalidated |

So:

1. Re-register on **every** token callback.
2. Re-register on **every** cold start — it is cheap and idempotent.
3. Key the installation on your own id, never on the handle.
4. Delete the installation on logout; let PNS feedback clean up the rest.

## Slide script

> "The handle is a moving target. If you cache a token on the server and treat it as permanent,
> you will ship a bug that only appears weeks later, on someone else's phone."
