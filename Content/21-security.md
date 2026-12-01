# 21 — Security and good practice

**Slide:** *Security and good practice*

## Threat model

| Threat | Consequence | Control |
| --- | --- | --- |
| Hub connection string in the app | Anyone can push to your users | Client never talks to the hub |
| Unauthenticated registration endpoint | Attackers attach their device to your users | Authenticate every registration call |
| Unvalidated tags | Tag injection: attacker subscribes to a segment they should not see | Allow-list tags server side |
| PII or secrets in payloads | Leak through Google/Apple infrastructure and lock screens | Send ids and routes, fetch details via API |
| Spoofed deep links | Payload routes opened without authorisation checks | Validate route + re-check entitlement in the app |
| Shared credentials across environments | Test sends reach production users | One hub, one credential set per environment |

## Protecting the pipe

- **Keys live on the server.** Hub connection string in Key Vault, accessed with managed identity.
- **Least privilege.** Use a listen-only policy where reads are enough; keep the full key to the
  sender service.
- **Authenticate registration.** Tie the installation to the signed-in user and refuse anonymous
  upserts.
- **Rotate on a schedule.** FCM service accounts and APNs keys are bearer credentials for every
  device you own.
- **Separate environments.** Different hubs, different FCM projects, different APNs keys.

## Protecting the user

- **Ask in context.** On iOS you get one prompt; a badly timed ask is a permanent no.
- **No sensitive content in payloads.** They traverse third parties and appear on lock screens.
- **4 KB budget.** Assume anything larger must be fetched.
- **Honour preferences.** Per-channel opt-out and quiet hours, enforced by your sender — not by
  the client.
- **Re-register on rotation, delete on logout.** A device that changed hands should not keep
  receiving the previous user's notifications.

## Code-level checklist

```csharp
// 1. Validate tags against an allow-list before they reach the hub
static readonly string[] Allowed =
    ["news", "sports", "beta", "region:eu", "region:us"];

var safeTags = d.Tags.Where(Allowed.Contains).ToArray();

// 2. Never log handles or payloads in full
_logger.LogInformation("Registered {InstallationId} as {Platform}",
    d.InstallationId, d.Platform);
```

## Payload hygiene

| Do | Do not |
| --- | --- |
| `{"route": "/orders/42", "id": "42"}` | `{"cardNumber": "…"}` |
| Localise on the server | Send raw internal error text to users |
| Use short-lived ids | Send invite links that never expire |

## Slide script

> "The two mistakes I see most: shipping the hub key in the app, and trusting client-supplied
> tags. Both are exploitable, and both are a one-line fix if you catch them early."
