# 03 — Why push notifications still matter

**Slide:** *Why push notifications still matter*

## Definition

A remote push notification is a message your server hands to a platform push notification
service (PNS) — FCM or APNs — which delivers it to a specific app on a specific device. Your app
does not need to be running, and you do not need a socket open.

## Why teams still build it

- **Reach outside the app.** The notification is rendered by the operating system, so it works
  when your app is backgrounded or fully closed.
- **No polling, no persistent connections.** The OS maintains one shared connection per device.
  You do not run a socket farm, and the device does not hold a TCP connection per app.
- **Battery and data friendly.** APNs and FCM store-and-forward, coalesce, and throttle. They
  wake the radio when it suits the device.
- **Native UX.** Banners, notification centre entries, app badges, sounds, action buttons — all
  free of charge once delivery works.

## The four jobs push actually does

| Job | Example | Notes |
| --- | --- | --- |
| Transactional | "Order #1042 is ready" | Must be timely and correct; never batched away |
| Conversational | New chat message | Usually paired with an in-app sync on open |
| Marketing | Weekly digest | Rate-limited, opt-in, often scheduled |
| Background sync | "Refresh your inbox" | Data-only, no visible banner; wakes the app briefly |

## The cost, stated honestly

- Two platform integrations, each with its own token model, payload schema, error codes and
  environment rules.
- Two sets of credentials that expire or get rotated, and both fail *silently* when wrong.
- A user permission prompt on iOS that you get exactly once.
- Hard payload limits (4 KB) and no guaranteed ordering.

That cost is the reason for the middle layer in the next slide.

## When push is the wrong tool

- **Live in-app data** (tickers, collaborative editing): use SignalR or a WebSocket. Push is not
  a real-time channel.
- **Large payloads**: send a short notification, then have the app call your API. 4 KB is not a
  content channel.
- **Guaranteed delivery to a specific user right now**: push is best-effort. Use an in-app inbox
  or email for anything that must not be missed.

## Slide script

> "Push is the only way to reach a user who is not in your app, and it costs two integrations.
> Android speaks FCM, iOS speaks APNs — different tokens, different payloads, different error
> codes. Multiply that by every environment you ship, and you understand why everyone puts a
> broker in the middle."
