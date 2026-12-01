# 16 — Send from the backend

**Slide:** *Send from the backend*

## The two calls

```csharp
// Android — FCM v1 payload
var fcm = """
{ "message": { "token": "{handle}",
    "notification": { "title": "Build finished", "body": "Pipeline #482 passed" },
    "data": { "route": "/pipelines/482" } } }
""";
await _hub.SendFcmV1NotificationAsync(fcm, tagExpression: "user:42");

// iOS — APNs payload
var apns = """
{ "aps": { "alert": { "title": "Build finished", "body": "Pipeline #482 passed" },
    "sound": "default", "badge": 1 }, "route": "/pipelines/482" }
""";
await _hub.SendAppleNativeNotificationAsync(apns, tagExpression: "user:42");
```

- The payload is **your** JSON. The hub does not reshape it — if the schema is wrong, the PNS
  rejects it and the hub reports a per-platform error.
- When you address a **single device**, put its handle in the payload and omit the tag
  expression. When you address a **segment**, use `tagExpression` and a payload that does not
  hard-code a token.

## Choosing the audience

| Audience | How |
| --- | --- |
| One device | Handle inside the payload |
| One user | `tagExpression: "user:42"` |
| A segment | `tagExpression: "region:eu && plan:pro"` |
| Everyone | `tagExpression: null` (sends to every active installation) |
| Mixed platforms | Template send, or two calls |

## Template send

```csharp
await _hub.SendTemplateNotificationAsync(
    new Dictionary<string, string>
    {
        ["title"] = "New order",
        ["body"]  = "Order #1042 is ready",
        ["route"] = "/orders/1042"
    },
    tagExpression: "user:42");
```

One platform-neutral payload, one call; each installation expands it with its own template. See
[18](18-tags-and-templates.md).

## Operational rules

1. **Never send from a request thread the user is waiting on.** Queue it (a `BackgroundService`,
   a queue message, a job).
2. **Handle partial failure.** A tag expression can match thousands of devices; the outcome tells
   you accepted vs failed per platform.
3. **Log the notification id**, not the payload — you will need to trace "did we send this".
4. **Rate-limit per user.** Nothing is more effective at getting notifications disabled than a
   burst.
5. **Set a TTL** on time-sensitive alerts so a phone that was offline for two days does not show
   "Your code expires in 10 minutes" a day late.

## Scheduled sends

The Standard tier supports scheduled notifications: enqueue the send with a delivery time and
the hub handles it. Useful for digests and reminders where you do not want to run your own timer.

## Slide script

> "This is the whole send surface for most apps: two calls. Note the payloads differ — FCM wraps
> everything in `message`, APNs uses `aps`."
