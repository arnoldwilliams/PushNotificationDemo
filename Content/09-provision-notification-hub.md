# 09 — Provision Azure Notification Hub

**Slide:** *Provision Azure Notification Hub*

## Namespace versus hub

A **namespace** is the billing and DNS container (`<name>.servicebus.windows.net`). A
**notification hub** lives inside it and is the unit you register devices against and send to.
Most teams create one hub per environment inside one namespace, unless separate tiers are needed.

## Tiers

| Tier | Use it for |
| --- | --- |
| Free | Spikes and proofs of concept. Limited hub count, active devices and telemetry |
| Standard | Telemetry, scheduled sends, higher quotas, more hubs — the normal production choice |

Check the current pricing page before you commit: quotas change. What does not change is that
**telemetry only exists above Free**, and telemetry is how you debug delivery.

## Portal steps

1. **Create a namespace.** Resource group → Create → *Notification Hub Namespace* → pick a region
   close to your backend → choose the tier.
2. **Add a hub.** Inside the namespace → *Notification Hubs* → **+** → name it. The hub name is
   part of the send API and of every installation you create.
3. **Copy an access policy.** *Access policies* → `DefaultFullSharedAccessSignature` for sending.
   Create a separate **listen** policy for anything that only needs reads.
4. **Store it outside the repo.** Key Vault plus managed identity in Azure; user-secrets locally.

## CLI equivalent

```bash
az notification-hub namespace create \
  --resource-group rg-push --name push-demo-ns \
  --location westeurope --sku Standard

az notification-hub create \
  --resource-group rg-push --namespace-name push-demo-ns \
  --name push-demo-hub --location westeurope

az notification-hub authorization-rule list-keys \
  --resource-group rg-push --namespace-name push-demo-ns \
  --notification-hub-name push-demo-hub \
  --name DefaultFullSharedAccessSignature
```

Flag names move between CLI versions; confirm with `az notification-hub --help` if a command is
rejected.

## Using the connection string

```csharp
var hub = new NotificationHubClient(
    configuration["NotificationHub:ConnectionString"],
    configuration["NotificationHub:Name"]);
```

Register `NotificationHubClient` as a singleton for the process lifetime. Creating one per
request throws away connection pooling and adds latency.

## Slide script

> "The hub is the only component that holds PNS credentials. Treat its connection string like a
> database password: server side only, rotated on a schedule, never in a mobile binary."
