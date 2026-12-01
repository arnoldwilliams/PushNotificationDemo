# 14 — iOS: entitlements and app delegate

**Slide:** *iOS: entitlements and app delegate*

## The three files

**1. `Platforms/iOS/Entitlements.plist`**

```xml
<key>aps-environment</key>
<string>development</string>
```

Use `production` for TestFlight and App Store builds. In practice the provisioning profile
decides the value; the entitlement must be present or APNs will refuse to issue a token.

**2. `Platforms/iOS/Info.plist`**

```xml
<key>UIBackgroundModes</key>
<array>
  <string>remote-notification</string>
</array>
```

Only needed for silent/data pushes and for reliable handling in the background.

**3. Capabilities**

In Visual Studio or Xcode, enable **Push Notifications** and (optionally) **Background Modes →
Remote notifications** for the target. Then regenerate the provisioning profile, because the
profile is what carries the push entitlement.

## App delegate

```csharp
public override bool FinishedLaunching(
    UIApplication app, NSDictionary options)
{
    UNUserNotificationCenter.Current.Delegate =
        new NotificationDelegate();
    return base.FinishedLaunching(app, options);
}

[Export("application:didRegisterForRemoteNotifications" +
        "WithDeviceToken:")]
public void Registered(
    UIApplication app, NSData token)
{
    var handle = string.Concat(token.ToArray()
        .Select(b => b.ToString("x2")));

    _ = PushRegistrar.RegisterAsync(handle);
}
```

Also worth overriding:

| Selector | Why |
| --- | --- |
| `didFailToRegisterForRemoteNotificationsWithError:` | Shows the real reason (simulator, missing entitlement, bad profile) |
| `WillPresentNotification` | Decide whether to show a banner while the app is in the foreground |
| `DidReceiveNotificationResponse` | Route the tap into your navigation stack |

## Asking permission

```csharp
var (approved, _) = await UNUserNotificationCenter.Current
    .RequestAuthorizationAsync(UNAuthorizationOptions.Alert |
                               UNAuthorizationOptions.Badge |
                               UNAuthorizationOptions.Sound);
```

Ask in context — after the user has done something worth being notified about. On iOS you get
one prompt; a "no" is permanent until the user goes into Settings.

## Common failures

| Symptom | Cause |
| --- | --- |
| `didFailToRegister…` "no valid aps-environment entitlement" | Capability not enabled, or profile not regenerated |
| Token issued, no delivery | Sandbox/production mismatch |
| Nothing at all on a simulator | Simulators do not reliably receive APNs tokens; use a device |
| Banner only when app is open | Expected — background banners come from the system |

## Slide script

> "Two files carry the iOS configuration: the entitlement that authorises APNs, and the delegate
> that hands you the token. Everything else is the same C# as Android."
