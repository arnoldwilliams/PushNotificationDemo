# 10 — Connect Firebase Cloud Messaging v1

**Slide:** *Connect Firebase Cloud Messaging v1*

## Why v1 and not the server key

Google retired the legacy FCM server-key API in **June 2024**. Any hub still configured with an
API key has to move to **FCM v1**, which authenticates with a Google service account over OAuth2.
If you are starting today, v1 is the only path.

## The four steps

**1. Generate a service account key.**
Firebase console → *Project settings* → *Service accounts* → **Generate new private key**. You
get a JSON file containing `project_id`, `client_email` and `private_key`.

**2. Enable the v1 API.**
Google Cloud console → *APIs and services* → confirm **Firebase Cloud Messaging API (V1)** is
enabled for the project. A disabled API returns the same authentication error as a bad key.

**3. Paste into the hub.**
Azure portal → your hub → *Settings* → **Google (FCM v1)** → enter **Project ID**,
**Client Email** and **Private Key** → **Save**.

**4. Ship `google-services.json` with the app.**
Android project → `Platforms/Android/google-services.json` → build action
**GoogleServicesJson**. Its `package_name` must equal your `ApplicationId`, including any suffix
on debug builds.

## Two different files — do not confuse them

| File | Lives | Contains | Audience |
| --- | --- | --- | --- |
| `google-services.json` | Inside the Android app | API key, project id, app id | Client |
| Service account JSON | In the hub (and your secret store) | Private key, client email | Server only |

The service account file is a bearer credential for every device in the project. It must never
ship in an app bundle.

## Failure modes

| Symptom | Cause | Fix |
| --- | --- | --- |
| 401 / 403 from FCM | Service account lacks the **Firebase Admin** role | Grant the role, then regenerate the key |
| Hub: "invalid credential" | Project ID or private key mismatch | Re-enter values; remove any legacy GCM credentials first |
| Delivery works in console, not via hub | Legacy key still configured | Delete legacy settings, keep only FCM v1 |
| No token on device | `google-services.json` missing or wrong package | Fix build action and `package_name` |

## Slide script

> "FCM v1 is OAuth2 with a service account — there is no server key any more. Most 'invalid
> credential' tickets end at the IAM role, not at the key itself."
