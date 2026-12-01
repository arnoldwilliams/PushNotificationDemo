# 17 — Payloads and app state

**Slide:** *Payloads and app state*

## Two schemas, 4 KB each

**FCM v1**

```json
{ "message": { "token": "...",
    "notification": { "title": "Hi", "body": "Hello" },
    "data": { "route": "/orders/42" } } }
```

**APNs**

```json
{ "aps": { "alert": { "title": "Hi", "body": "Hello" },
    "sound": "default", "badge": 1 },
  "route": "/orders/42" }
```

Everything outside `aps` is a custom key delivered to your app. Everything inside `message` on
FCM is part of the platform contract.

## Notification versus data

| | Contains `notification`/`aps.alert` | Data only |
| --- | --- | --- |
| OS shows a banner | Yes | No |
| App is woken | On tap | Immediately (with the right flags) |
| Foreground delivery | `OnMessageReceived` / `WillPresent` | Same |
| Use for | Anything the user should see | Silent sync, background refresh |

On Android, data-only messages need `"priority": "high"` and can still be delayed by Doze. On
iOS, data-only needs `"content-available": 1` and is throttled by the system; never rely on it
for time-critical work.

## App state matrix

| App state | Android | iOS |
| --- | --- | --- |
| Foreground | `OnMessageReceived` fires; nothing is displayed automatically | `WillPresent` is called; return `.Banner` to show |
| Background | System tray shows the notification; data arrives when the user taps | APNs displays the banner; `DidReceiveRemoteNotification` on tap |
| Terminated | Tray tap launches the app with intent extras | Cold start with launch options carrying the payload |

The trap: a `notification` payload in the foreground disappears silently on Android unless you
handle it, and on iOS unless `WillPresent` returns a presentation option.

## Routing from the payload

```csharp
// Android: tap → intent extras
var route = intent?.GetStringExtra("route");

// iOS: response → userInfo
var route = response.Notification.Request.Content.UserInfo["route"]?.ToString();

if (route is not null)
    await Shell.Current.GoToAsync(route);
```

Validate the route before navigating — deep links from a payload are user-influenced input.

## Design guidance

- Keep payloads small and stable: `title`, `body`, `route`, plus an id for reconciliation.
- Put anything the app must act on in **data**, not only in the visible text.
- Use `collapse_key` / `apns-collapse-id` for messages that supersede each other ("3 new
  messages" rather than three banners).
- Localise on the server, keyed by the user's stored language, or send keys and localise in the
  app for offline safety.

## Slide script

> "Foreground handling is on you: Android does not draw a notification when the app is visible,
> and iOS calls `WillPresent`. Design all three states, not just the happy path."
