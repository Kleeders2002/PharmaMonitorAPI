# PharmaMonitor API

FastAPI + PostgreSQL REST API for **PharmaMonitor**, an end-to-end IoT platform for pharmaceutical cold-chain monitoring — my Computer Engineering thesis at UCAB, graded **19/20**.

## Validated in a real pharmacy

A 7-day live pilot monitored refrigerated insulin storage:

- **1,008 readings** collected with **100% data integrity**
- Critical temperature excursion (8.4 °C) **detected and notified in under 3 seconds**
- Cross-validated by a luminosity jump (3 → 165 lux) when the fridge door opened

## Architecture

API-Led design in 3 layers with an adapter pattern that decouples hardware from business logic:

```
ESP8266 (NodeMCU)  ──►  Ingestion adapters  ──►  Services (business rules)  ──►  Repositories  ──►  PostgreSQL
                        (arduino / simulated)        (alerts, thresholds)         (SQLModel)       (Neon)
```

- **`adapters/`** — Arduino adapter (real ESP8266 nodes) + simulated adapter (testing without hardware)
- **`core/`** — domain models (SQLModel), ports, repositories, JWT handler
- **Routers** — IoT ingestion, auth, dashboard, alerts, storage conditions, pharmaceutical products, monitored products, monitoring data, pharmaceutical forms, logs, image upload (Cloudinary)

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | FastAPI + Uvicorn |
| ORM / DB | SQLModel + PostgreSQL (Neon) |
| Auth | JWT (python-jose) + bcrypt (passlib) |
| Ingestion | ESP8266 nodes posting sensor batches |
| Media | Cloudinary |

## Run locally

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

Requires a `DATABASE_URL` environment variable (see `.env.example`).

## Deployment

Deployed on **Render** (`render.yaml` included). See [README-DEPLOYMENT.md](README-DEPLOYMENT.md).

## Related repos

- [PharmaMonitorWeb](https://github.com/Kleeders2002/PharmaMonitorWeb) — React dashboard
- [PharmaMonitorApp](https://github.com/Kleeders2002/PharmaMonitorApp) — React Native (Expo) mobile app

---

**Kleeders Ortiz** · [vividstudio.dev](https://vividstudio.dev) · kleeders@vividstudio.dev
