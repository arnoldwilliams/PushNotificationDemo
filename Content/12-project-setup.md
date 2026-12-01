# 12 — Project setup and packages

**Slide:** *Project setup and packages*

## Solution shape

```
PushDemo.sln
├── PushDemo.App          .NET MAUI (net9.0-android; net9.0-ios)
├── PushDemo.Api          ASP.NET Core (registration + send)
└── PushDemo.Contracts    shared DTOs (DeviceInstallation)
```

Keep the contracts in a shared project so the client and the backend cannot drift.

## Packages

**Client**

```xml
<ItemGroup>
  <!-- Android only -->
  <PackageReference Include="Xamarin.Firebase.Messaging" Version="124.1.0.1" />
  <PackageReference Include="Plugin.LocalNotification" Version="*" />
</ItemGroup>
```

- `Xamarin.Firebase.Messaging` is the Android binding that hosts `FirebaseMessagingService`.
- `Plugin.LocalNotification` is optional: it gives you notification channels, permission
  prompting and display helpers so you do not hand-roll them.

**Server**

```xml
<PackageReference Include="Microsoft.Azure.NotificationHubs" Version="4.*" />
```

The hub SDK is **server-only**. Referencing it from the MAUI app is the first step towards
shipping a connection string in a binary.

## Wiring in `MauiProgram.cs`

```csharp
builder.Services
    .AddSingleton<IPushService, PushService>();

builder.Services
    .AddHttpClient<IRegistrationClient>(c =>
        c.BaseAddress = new Uri(ApiBaseUrl));
```

`ApiBaseUrl` comes from build configuration, not from a hard-coded string.

## One interface, two implementations

```csharp
public interface IPushService
{
    Task<string?> GetHandleAsync();
    event EventHandler<string>? HandleChanged;
}
```

Implement it with partial classes (`PushService.android.cs`, `PushService.ios.cs`) so the shared
app code never sees `#if ANDROID`.

## What each platform actually needs

| Platform | Extra package | What you add |
| --- | --- | --- |
| Android | `Xamarin.Firebase.Messaging` | `google-services.json`, a `FirebaseMessagingService` subclass |
| iOS | none | An entitlement, an `Info.plist` key, and `AppDelegate` overrides |

## Slide script

> "Keep the hub SDK on the server. The MAUI app only ever holds a platform token and a URL to
> your API — that is the whole security model in one sentence."
