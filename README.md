# Traffic Intelligence

Live street-camera analytics for planning and operations: congestion, freight, school zones, safety conflicts, and exports.

## Run

### Backend

```bash
cd car-counter
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

### Frontend

```bash
cd "Potholes detection using satellite road data"
npm install
npm run dev
```

Open http://localhost:3000 — use **Internal** mode to start a session and access full tools.

## Built-in government add-ons

- Congestion score (vehicles/minute + queue length)
- CSV / daily & weekly PDF export; optional planner email (`SMTP_*`, `PLANNER_EMAILS`)
- Alerts: truck spike, overnight volume, camera offline/blur
- Near-miss conflict zone (crosswalk)
- Speed bands: slow / normal / fast
- Pedestrian & bicycle counts
- Heavy-truck corridor summary
- Before/after study snapshots
- School-zone hour volumes (default 07–09 & 14–16)
- Incident tagging
- Camera health monitor
- Public vs internal access roles
