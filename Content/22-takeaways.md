# 22 — Key takeaways

**Slide:** *Key takeaways*

## 1. Three clouds, one call

The hub fans out to FCM v1 and APNs, so your backend stays platform-agnostic. One
`NotificationHubClient`, one credential store, one set of metrics.

*What good looks like:* the send code has no `if (android)` in it, and onboarding a new platform
is a credential, not a rewrite.

## 2. Installations, not registrations

One idempotent document per device, carrying its handle, tags and templates. Upsert on token
rotation and on cold start; delete on logout.

*What good looks like:* calling `CreateOrUpdateInstallationAsync` is safe to repeat from
anywhere, and there is no cleanup job for stale registrations.

## 3. Credentials are the usual suspect

FCM v1 service account with the Firebase Admin role; APNs `.p8` key with matching Key ID, Team
ID, bundle ID and environment. Torch the legacy server key and the yearly certificate.

*What good looks like:* a 401 or a silent iOS drop sends the team straight to the credential
page, not to the payload builder.

## 4. Design for every app state

Foreground, background and terminated each need their own handler, and each platform differs in
who displays what.

*What good looks like:* a notification tapped from a cold start opens the right screen, and a
message received while the app is open does not vanish.

---

## Decision checklist before you ship

- [ ] One hub per environment, with its own FCM project and APNs key
- [ ] Registration endpoint authenticated, tags allow-listed
- [ ] Installation id persisted; upsert on token change and cold start
- [ ] Delete or de-scope the installation on logout
- [ ] Foreground handler tested on both platforms
- [ ] Payloads under 4 KB, no PII, routes validated
- [ ] Rate limiting and quiet hours in the sender
- [ ] Metrics and error codes wired to alerts
- [ ] Credential rotation written down, with an owner

## Slide script

> "If the audience remembers nothing else: the hub is the seam, installations are the unit of
> identity, and credentials are what break. Everything else is detail."
