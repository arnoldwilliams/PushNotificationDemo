# 05 — Architecture at a glance

**Slide:** *Architecture at a glance*

## The shape

```mermaid
flowchart LR
    A["MAUI app<br/>Android + iOS"] -->|"1. POST installation"| B["Your backend API<br/>ASP.NET Core"]
    B -->|"2. CreateOrUpdateInstallation"| C["Azure Notification Hub"]
    B -->|"3. Send"| C
    C -->|"4a. FCM v1"| D["Google"]
    C -->|"4b. APNs"| E["Apple"]
    D -.->|"5. OS delivery"| A
    E -.->|"5. OS delivery"| A
```

Mermaid source: [`diagrams/05-architecture.mmd`](diagrams/05-architecture.mmd)

## Trust boundaries

| Component | Holds | Must never hold |
| --- | --- | --- |
| MAUI app | Its PNS handle, installation id, user token for *your* API | Hub connection string, FCM service account, APNs key |
| Backend | Hub connection string, send policy, user/device mapping | APNs `.p8`, FCM service account (those live in the hub) |
| Notification Hub | FCM service account, APNs key or certificate | Your business data |

The rule that matters: **the client never talks to the hub.** Registration goes through your API,
where you can authenticate the caller and validate the tags. A hub key inside a mobile binary is
a key on the internet.

## Two directions, two different jobs

- **Registration path** (app → API → hub): happens on launch, on token rotation, and on
  login/logout. Idempotent and cheap.
- **Delivery path** (API → hub → PNS → device): happens per message. Your API decides *who*, the
  hub decides *how*, the PNS does the last mile.

## Deployment variants

- **One hub per environment** (dev / staging / prod), each with its own FCM project and APNs key.
  Recommended: a test notification can never reach production users.
- **Several apps, one hub**: supported, distinguished by installation id and tags. Separate
  credentials are needed only if the apps live under different Firebase projects or Apple teams.
- **Several channels** (chat vs marketing): separate hubs, or one hub with tags. Pick tags unless
  you need different credentials or quotas.

## Slide script

> "Left to right is registration, right to left is delivery. Notice what is missing from the
> client: any credential except its own login. If a mobile app ever needs the hub connection
> string, the design is wrong."
