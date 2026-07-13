# Traffic Intelligence Backend

Government-oriented traffic analytics on IPCamLive streams using YOLO + Supervision.

## Features

- Vehicle / pedestrian / bicycle counting
- Congestion score (vehicles/minute + queue length)
- Speed bands (slow / normal / fast) — planning-grade
- Near-miss / conflict zone events
- Heavy-truck corridor metrics
- School-zone hour reports
- Camera health (blur / dark / offline)
- Alerts (truck spike, overnight volume, camera issues)
- Incident tagging
- Before/after study snapshots
- CSV + PDF export; optional email to planners
- Public vs internal role access

## Run

```bash
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

Internal demo token: `internal-demo-token` (header `X-Api-Token`).

Optional email: set `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM`, `PLANNER_EMAILS`.
