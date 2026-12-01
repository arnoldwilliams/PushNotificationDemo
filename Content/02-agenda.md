# 02 — Agenda and timing

**Slide:** *What we will cover*

## The twelve sections, and why they are in this order

| # | Section | Why it sits here |
| --- | --- | --- |
| 01 | Why push, and what it costs | Establishes the problem and the two-integration tax |
| 02 | The three pillars | Names the services before using them |
| 03 | Architecture and message flow | Gives a map before the detail |
| 04 | Provisioning the hub | Nothing works without a hub and a connection string |
| 05 | FCM v1 and APNs credentials | The two most common setup failures |
| 06 | Android configuration | First platform build |
| 07 | iOS configuration | Second platform build, different rules |
| 08 | Registering installations | Where the client and the server meet |
| 09 | Sending from C# | The payoff: one call per platform |
| 10 | Payloads and app state | Makes delivery feel correct to the user |
| 11 | Tags, templates and targeting | Scales from one device to a segment |
| 12 | Testing, troubleshooting, security | What to do when it does not work |

## Timing

About 25–30 minutes of talking, plus whatever the demo takes.

| Block | Slides | Minutes |
| --- | --- | --- |
| Concepts | 03–07 | 8 |
| Setup | 08–11 | 7 |
| Code | 12–18 | 10 |
| Operations | 19–21 | 5 |
| Close | 22–23 | 2 |

## What the audience should leave with

1. A mental model where the hub owns credentials and the backend owns policy.
2. The exact list of credentials they need from Google and Apple.
3. The installation model, and why it is idempotent.
4. A shortlist of failure modes they can recognise by symptom.

## Slide script

> "Twelve sections, roughly half an hour. The first five are concepts and credentials — no code.
> Code starts at section six. If you only care about Android, the iOS parts are self-contained;
> the server side is identical for both."
