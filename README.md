# CrowdSense – Intelligent Crowd Movement Prediction & Public Safety Platform

A CPU-friendly, local full-stack prototype for crowd monitoring, congestion awareness, route planning, video-based pedestrian estimation, incident logging and operational analytics.

## Run on Windows
1. Extract the ZIP.
2. Install Python 3.10+.
3. Double-click `run_windows.bat`.
4. Wait for installation and the message that Flask is running.
5. Open http://127.0.0.1:5000.
6. Keep the terminal open while using the app.

The first run creates `instance/crowdsense.db` and inserts demo zones, an alert and an incident.

## Features
- Live simulated zone occupancy updates every five seconds
- Venue digital-twin style map with zone status markers
- Occupancy, utilization, high-risk-zone and active-alert KPIs
- Zone-level density and risk scoring
- Congestion-aware route recommendation
- OpenCV HOG pedestrian estimation from uploaded MP4/AVI/MOV/MKV video
- Incident desk with severity and details
- Alert resolution workflow
- Occupancy trend and zone load charts
- CSV export endpoint: http://127.0.0.1:5000/api/export
- SQLite database via Flask-SQLAlchemy

## Database
File: `instance/crowdsense.db`
Tables: `zone`, `reading`, `alert`, `incident`

Open it with DB Browser for SQLite:
- Open Database → select `instance/crowdsense.db`
- Browse Data → choose a table

## Technology stack
- Python / Flask REST endpoints
- Flask-SQLAlchemy / SQLite
- OpenCV HOG pedestrian detector (CPU)
- JavaScript / HTML / CSS
- Leaflet for venue map visualization
- Chart.js for charts
- Congestion-aware graph search for route planning

## Important limitations and responsible use
This is an academic demonstration prototype, not a certified safety system.
- Live readings are simulated; no physical CCTV, IoT sensors or external feeds are connected.
- The venue map is an illustrative coordinate layout, not a surveyed geographic map.
- Video analysis uses a classical OpenCV HOG person detector. It is an estimate and can miss or double-count people, especially in dense/occluded scenes.
- Risk scoring uses transparent occupancy thresholds, not a validated ML model or forecast.
- Route planning uses a simplified complete-graph venue model. Real deployment needs verified walkways, gates, capacity, accessibility, one-way rules and human validation.
- No emergency services are contacted. Do not use this prototype for real-world evacuation decisions.

## Suggested next development phase
1. Replace simulated readings with authorised CCTV/IoT gateway streams.
2. Train and validate a crowd-counting model on suitable, licensed datasets.
3. Add a calibrated spatiotemporal prediction model and evaluation metrics.
4. Build a surveyed venue graph with verified exits, barriers and accessible routes.
5. Add authentication, role-based access, audit logs and secure deployment.
6. Integrate approved notification services and operator escalation workflows.
