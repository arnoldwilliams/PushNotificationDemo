# 08 — What you need before writing code

**Slide:** *What you need before writing code*

## Accounts and services

| Item | Why you need it | Notes |
| --- | --- | --- |
| Azure subscription and a Notification Hub | The broker | Free tier is fine for a spike; Standard adds telemetry, scheduled sends and higher quotas |
| Firebase project | Android identity | One project per environment is easiest to reason about |
| `google-services.json` | Ships inside the Android app | `package_name` must match `ApplicationId` |
| Firebase service account JSON | FCM v1 credentials for the hub | Project ID, client email, private key |
| Apple Developer Program | APNs keys and push-enabled profiles | A free Apple ID cannot create APNs keys |
| App ID with Push capability | Authorises APNs for the bundle | Regenerate the provisioning profile afterwards |
| APNs auth key (`.p8`) | APNs credentials for the hub | Record the Key ID at download time — the file downloads once |

## Tooling and devices

| Item | Why |
| --- | --- |
| .NET 8 or .NET 9 SDK + .NET MAUI workload | Builds the client |
| Visual Studio 2022 17.8+ or VS Code with the C# Dev Kit | MAUI tooling |
| Android device or emulator, API 26+ | Notification channels start at 26; Play services required for FCM |
| A physical iPhone | Microsoft's supported path for APNs; simulator push support varies by Xcode and macOS version |
| A backend host | App Service, Container Apps, or anything that runs ASP.NET Core |
| Key Vault (recommended) | Hub connection strings and service account keys |

## Decisions worth making on day one

1. **Environment strategy.** One hub per environment, or one hub and tag prefixes? Prefer one hub
   per environment: credentials and blast radius stay separate.
2. **Who owns which credential.** FCM service account and APNs key belong in the hub; the hub
   connection string belongs to the backend; nothing belongs in the app.
3. **Identity model.** Is an installation tied to a user, a device, or both? This decides your
   tags and your logout behaviour.
4. **Permission timing.** When will you ask the user? (iOS gives you one prompt.)

## Slide script

> "Two things block most first attempts: the Apple developer account, which is paid, and a
> physical iPhone. Surface both early — everything else can be done on an emulator."
