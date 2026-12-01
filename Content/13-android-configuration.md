# 13 — Android: manifest and messaging service

**Slide:** *Android: manifest and messaging service*

## `google-services.json`

- Location: `Platforms/Android/google-services.json`.
- Build action: **GoogleServicesJson** (the Google Services MSBuild target reads it and generates
  `Resource.designer` entries at build time).
- `package_name` in the file must match `ApplicationId` exactly, suffix included. If debug builds
  use `com.contoso.pushdemo.debug` and the Firebase app is registered as
  `com.contoso.pushdemo`, no token is ever issued.

## Manifest essentials

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

<application android:label="PushDemo">
  <service android:name=".PushMessagingService"
           android:exported="false">
    <intent-filter>
      <action android:name="com.google.firebase.MESSAGING_EVENT" />
    </intent-filter>
  </service>
</application>
```

- `POST_NOTIFICATIONS` is a runtime permission from **API 33**; you must request it.
- The service registration is what routes FCM messages to your class.
- `android:exported="false"` is required on modern target SDKs.

Optional: declare
`com.google.firebase.messaging.default_notification_channel_id` as meta-data, or set
`android.notification.channel_id` in the payload. Without a valid channel, notifications on
Android 8+ are dropped.

## Notification channel

```csharp
var channel = new NotificationChannel(
    "default_channel", "General", NotificationImportance.Default);
var manager = (NotificationManager)Platform.AppContext
    .GetSystemService(Context.NotificationService)!;
manager.CreateNotificationChannel(channel);
```

Channels are immutable after creation: importance and sound cannot be changed later. Choose the
name and importance deliberately.

## The service

```csharp
[Service(Exported = false)]
public class PushMessagingService : FirebaseMessagingService
{
    public override void OnNewToken(string token)
    {
        // tokens rotate: re-register every time
        _ = PushRegistrar.RegisterAsync(token);
    }

    public override void OnMessageReceived(RemoteMessage message)
    {
        var data = message.Data;
        NotificationHelper.Show(
            data.GetValueOrDefault("title", "Update"),
            data.GetValueOrDefault("body", ""));
    }
}
```

- `OnNewToken` fires on first registration and on rotation.
- `OnMessageReceived` fires for data messages and for messages received while the app is in the
  foreground. When the app is in the background, the system tray handles `notification` payloads
  and your code only sees the tap.

## Build and device requirements

- Target API 26+ for channels; test on a device image **with Play services**.
- If nothing arrives in a debug build, try a Release build or force-stop and relaunch — FCM
  registration can be skipped in some debug configurations.
- The small notification icon must be a monochrome silhouette; a colour icon renders as a white
  square.

## Slide script

> "The service is the only Android-specific piece. Two overrides: one for the token, one for
> messages that arrive while you are in the foreground."
