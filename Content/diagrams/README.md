# Diagrams — Mermaid sources

The deck has exactly two diagrams. Each is kept here as a standalone Mermaid file so it can be
re-rendered, edited, or dropped into another document without copying it out of a Markdown page.

| File | Diagram | Used on |
| --- | --- | --- |
| [`05-architecture.mmd`](05-architecture.mmd) | Component map: app → API → hub → FCM/APNs | Slide 05, [05-architecture.md](../05-architecture.md) |
| [`06-message-flow.mmd`](06-message-flow.mmd) | Sequence: token → registration → send → delivery | Slide 06, [06-message-flow.md](../06-message-flow.md) |

Both use the same palette as the deck: azure `#0078d4` for the client, navy `#0b1f33` for server
components, amber `#e8a33d` for the platform push services.

## Preview

The previews below mirror the `.mmd` files. If you edit a `.mmd`, update its preview here too, or
render the file directly with one of the tools in the next section.

### 05 — Architecture at a glance

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#e8f2fb", "primaryTextColor": "#0b1f33", "primaryBorderColor": "#0078d4", "lineColor": "#5a6f83", "fontFamily": "Segoe UI, Helvetica, Arial, sans-serif"}}}%%
flowchart LR
    app["MAUI app<br/>Android + iOS"]
    api["Backend API<br/>ASP.NET Core"]
    hub["Azure Notification Hub<br/>installations + tags"]
    fcm["FCM v1<br/>Android transport"]
    apns["APNs<br/>iOS transport"]

    app -->|"1. POST installation"| api
    api -->|"2. CreateOrUpdateInstallation"| hub
    api -->|"3. Send"| hub
    hub -->|"4a"| fcm
    hub -->|"4b"| apns
    fcm -.->|"5. OS delivery"| app
    apns -.->|"5. OS delivery"| app

    classDef client fill:#e8f2fb,stroke:#0078d4,stroke-width:1.5px,color:#0b1f33
    classDef server fill:#f4f7fa,stroke:#0b1f33,stroke-width:1px,color:#0b1f33
    classDef pns fill:#fff4e5,stroke:#e8a33d,stroke-width:1.5px,color:#0b1f33

    class app client
    class api,hub server
    class fcm,apns pns
```

### 06 — End-to-end message flow

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#e8f2fb", "primaryTextColor": "#0b1f33", "primaryBorderColor": "#0078d4", "lineColor": "#5a6f83", "fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "actorBkg": "#e8f2fb", "actorBorder": "#0078d4", "actorTextColor": "#0b1f33", "signalColor": "#5a6f83", "signalTextColor": "#0b1f33", "noteBkgColor": "#eef5fc", "noteBorderColor": "#0078d4", "noteTextColor": "#0b1f33", "sequenceNumberColor": "#ffffff"}}}%%
sequenceDiagram
    autonumber
    participant App as MAUI app
    participant API as Backend API
    participant Hub as Notification Hub
    participant PNS as FCM / APNs

    App->>PNS: register with the OS
    PNS-->>App: token / device token
    App->>API: POST /api/installations
    Note right of API: id, platform, handle, tags
    API->>Hub: CreateOrUpdateInstallationAsync
    API->>Hub: Send…NotificationAsync(tagExpression)
    Hub->>PNS: platform-specific payload
    PNS-->>App: notification
    Note over App,PNS: foreground · background · terminated
```

## Rendering

**GitHub** renders `mermaid` fences inside Markdown automatically — that is what the previews
above rely on. A `.mmd` file itself is shown as plain text, which is why this page embeds copies.

**Mermaid Live Editor** — paste a `.mmd` file into <https://mermaid.live> and export PNG or SVG.

**CLI** — render to SVG or PNG:

```bash
npx @mermaid-js/mermaid-cli -i 05-architecture.mmd -o 05-architecture.svg
npx @mermaid-js/mermaid-cli -i 06-message-flow.mmd -o 06-message-flow.png -w 1600
```

## Note on the PDFs

The PDFs in the parent folder do not embed Mermaid. WeasyPrint cannot execute JavaScript, so the
converter substitutes hand-built equivalents: slide 05 becomes a boxed pipeline, slide 06 becomes
a numbered sequence table. The `.mmd` files here are the canonical source for both.
