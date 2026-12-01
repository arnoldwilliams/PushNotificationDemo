# 19 — Testing and debugging

**Slide:** *Testing and debugging*

## Test in layers

Each layer proves one thing. Work down the list; do not skip.

| Layer | Test | Proves |
| --- | --- | --- |
| 1 | Portal **Test Send** | Hub credentials for a platform are valid |
| 2 | Your own `POST /api/send-test` | Auth, tag resolution, payload building |
| 3 | Device behaviour | Foreground/background/terminated handling and routing |
| 4 | Metrics | Delivery volume and per-platform errors |

If layer 1 fails, nothing above it can work. Start there.

## Portal test send payloads

Android:

```json
{ "message": { "notification":
    { "title": "Hello", "body": "From ANH" } } }
```

iOS:

```json
{ "aps": { "alert": "Hello from ANH", "sound": "default" } }
```

## Android debugging

```bash
adb logcat | grep -i firebase
```

- Log the token when it arrives; if you never see one, the problem is `google-services.json`,
  the package name, or Play services.
- **Force-stop** the app before each test; a running app handles messages differently.
- Try a **Release** build if a Debug build never registers.
- Check notification permission state on API 33+: `adb shell dumpsys package <pkg> | grep POST_NOTIFICATIONS`.
- Confirm the channel exists; a notification posted to a missing channel is silently dropped.

## iOS debugging

- Use the Xcode device console (Window → Devices) rather than the IDE output.
- Confirm the token looks like 64 hex characters and that the app is using the expected
  environment (development vs distribution build).
- `didFailToRegisterForRemoteNotificationsWithError:` usually states the exact problem.
- Check Settings → your app → Notifications to confirm the permission is actually granted.

## Hub-side checks

- **Metrics**: outgoing messages, successful/failed per platform, PNS feedback.
- **Test Send** results show the PNS error text when a send is rejected.
- Inspect an installation to confirm the handle and tags you think you registered.

## Test matrix worth automating

| Case | Expected |
| --- | --- |
| Token rotation | New handle registered, old one replaced |
| Logout | Installation deleted or user tag removed |
| App killed, notification tapped | Correct screen opened |
| Notification while app open | No duplicate banner |
| Bad tag expression | Send fails loudly, not silently |
| Uninstalled device | `Unregistered` feedback prunes the installation |

## Slide script

> "Test Send proves the hub credentials; your endpoint proves the whole chain. Use both, in that
> order — otherwise you will debug your own API when the actual problem is a wrong APNs key."
