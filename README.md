# SmartLock API

Cloud API and admin dashboard of a smart door lock. It decides who gets in, with a PIN, a temporary QR code or both, and records every attempt.

![Python](https://img.shields.io/badge/Python-3.9+-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3-000000?logo=flask&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Realtime%20Database-DD2C00?logo=firebase&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google-Cloud-4285F4?logo=googlecloud&logoColor=white)

![Analytics page with total entries, success rate, busiest hour and entries per day](docs/analytics.png)

This is one half of the **Smart Access Control System**, built for the IoT and Cloud course. The other half is the device on the door: **[LockAPI-ESP32](https://github.com/Dpinto9/LockAPI-ESP32)**.

**Contents:** [Features](#features) · [Architecture](#architecture) · [Design decisions](#design-decisions) · [Device API](#device-api) · [Getting started](#getting-started) · [Deployment](#deployment) · [Next steps](#next-steps)

## Features

- **PINs:** create, edit, block and delete them from the dashboard.
- **Temporary QR codes:** valid for 1 to 60 minutes, one active at a time, cancelled at any moment.
- **Two-factor mode:** one switch makes the door ask for a PIN *and* a QR code.
- **Access log:** every attempt with date, method and result, filtered by date and type.
- **Analytics:** entries, success rate, busiest hour and denied attempts over the last 30 days, plus a chart of the last 7.

| Access management | Access log |
|---|---|
| ![Page to add, edit and block PINs](docs/pins.png) | ![Table with every access attempt](docs/log.png) |

<sub>Screenshots with sample data.</sub>

## Architecture

```mermaid
flowchart LR
    subgraph Door
        K[Keypad and display] --- E[ESP32]
        P[Phone camera] -->|QR code| E
        E --> S[Servo lock]
    end
    subgraph Cloud
        A[Flask API]
        D[Admin dashboard]
        F[(Firebase Realtime Database)]
        D --- A --- F
    end
    E -->|HTTP + X-API-Key| A
    U[Administrator] --> D
```

The device holds no access rules. It sends what the person typed or scanned and opens only if the API answers `"autorizado": true`.

## Design decisions

**Decisions stay in the cloud.** Blocking a PIN or turning on two-factor mode takes effect at the next attempt, without touching the device.

**Two clients, two ways in.** The device sends an API key in a header. People use a session with CSRF protection. Device routes are exempt from CSRF because they never use cookies.

**Expiry is checked when the code is used.** Old QR codes are also cleaned up in the background, but the door doesn't depend on that: an expired code is refused even if it is still in the database.

**Two-factor attempts are logged once.** The log shows the final result instead of one line for the PIN and another for the QR code.

**Attempts are limited.** 10 per minute on both verification routes, so PINs can't be guessed by brute force.

## Device API

All routes need the header `X-API-Key`.

| Method | Route | Body | Description |
|---|---|---|---|
| `POST` | `/verificar` | `{ "entrada": "48213", "tipo": "pin" }` | Check one credential. `tipo` is `pin` or `qr` |
| `POST` | `/verificar-2fa` | `{ "pin": "48213", "qr": "SMARTLOCK_…" }` | Check both together |
| `GET` | `/status` | | Is the API online? |
| `GET` | `/2factor/status` | | Which methods are active |

```json
{ "autorizado": true, "tentativa_registada": true }
```

In two-factor mode `/verificar` never opens the door. It answers `"2fa_requerido": true` and the device has to use `/verificar-2fa`.

<details>
<summary><strong>Dashboard routes</strong> (need a session)</summary>

| Method | Route | Description |
|---|---|---|
| `GET` `POST` | `/` | Sign in with the admin token |
| `GET` | `/painel` | PIN management |
| `GET` `POST` `PUT` `DELETE` | `/api/pins` | PIN operations |
| `GET` `POST` | `/qrcode` | Create a QR code |
| `GET` | `/qrcode/status` | Active code and time left |
| `POST` | `/qrcode/delete` | Cancel the active code |
| `GET` | `/historico` | Access log |
| `POST` | `/api/logs/clear` | Clear the log |
| `GET` | `/analitica`, `/analitica/dados` | Analytics page and its data |
| `GET` `POST` | `/definicoes`, `/api/settings` | Turn PIN and two-factor mode on or off |

</details>

<details>
<summary><strong>Data model</strong> (Firebase Realtime Database)</summary>

```
smarlock/
├── autorizacoes/pin_<code>     tipo, entrada, autorizado
├── qrcodes/SMARTLOCK_<time>    created_at, expires_at, is_valid
├── logs/<id>                   entrada, tipo, resultado, data
└── settings                    pin_enabled, two_factor_enabled
```

</details>

## Getting started

You need Python 3.9 or later and a Firebase project with a Realtime Database.

```bash
git clone https://github.com/Dpinto9/ApiLock.git
cd "ApiLock/Smart Lock"
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

1. In Firebase, open **Project settings → Service accounts**, generate a key and save it as `Firebase/serviceAccountKey.json`.
2. Create `config.py` next to `app.py`:

   ```python
   SECRET_KEY = "a long random value"     # signs the sessions
   TOKEN_ADMIN = "another random value"   # dashboard sign-in
   API_KEY = "another random value"       # the same one goes in the device
   DATABASE_URL = "https://<project>.firebaseio.com"
   ```

3. Run `python app.py` and open `http://localhost:5000`.

Both files are in `.gitignore`. Never commit them.

`test_basic.py` is a small menu to send PIN, QR and two-factor requests to a running server without the device.

## Deployment

`app.yaml` runs the app on Google App Engine with Gunicorn. It also runs on Cloud Run, since it reads the port from `PORT`. It was online during the course and isn't any more.

## Project structure

```
Smart Lock/
├── app.py               Routes, sessions, API key and rate limits
├── Firebase/            Reads and writes to the database
├── QRcode/              Creates, finds and removes QR codes
├── Templates/           Dashboard pages
├── Static/              Styles and scripts
├── test_basic.py        Manual test menu
└── app.yaml             Google App Engine settings
```

## Next steps

- Make QR codes unguessable. Today their text comes from the creation time.
- Store PINs hashed and hide them in the log.
- Keep rate limits in Redis, so they hold with more than one instance.
- Turn the manual test menu into automated tests.
