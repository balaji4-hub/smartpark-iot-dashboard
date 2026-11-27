# SmartPark IoT

A real-time smart parking dashboard with an interactive 3D digital twin, live sensor simulation and a small REST/WebSocket backend. The project is split into `frontend/` and `backend/` so each side can be edited independently.

## What is included

- Animated 3D parking garage hero scene.
- Interactive 3D lot with 48 clickable bays across three zones.
- Live occupancy, sensor status, reservations and activity feed.
- Automatic demo simulation when the backend is offline.
- REST API and WebSocket stream for IoT hardware integration.

## Project structure

```text
smartpark-iot/
├── frontend/
│   ├── index.html
│   ├── vite.config.js
│   └── src/
│       ├── App.jsx
│       ├── config.js
│       ├── styles.css
│       ├── components/
│       │   ├── Architecture.jsx
│       │   ├── CTA.jsx
│       │   ├── Features.jsx
│       │   ├── Footer.jsx
│       │   ├── Hero.jsx
│       │   ├── LiveDashboard.jsx
│       │   ├── LiveMap.jsx
│       │   ├── Navbar.jsx
│       │   ├── Reveal.jsx
│       │   ├── Scene3D.jsx
│       │   ├── SectionHeading.jsx
│       │   └── StatsStrip.jsx
│       ├── data/fallback.js
│       └── hooks/useParkingStream.js
├── backend/
│   └── src/
│       ├── lot.js
│       ├── server.js
│       └── simulator.js
└── package.json
```

## Quick start

Requires Node.js 20 or newer.

```bash
npm run install:all
npm run dev
```

- Frontend: http://localhost:5173
- Backend: http://localhost:4000
- Live sensor stream: `ws://localhost:4000/ws`

For a production-style run:

```bash
npm run build
npm start
```

The backend then serves the built frontend from `frontend/dist` on port 4000.

## Configuration

| Variable | Where | Default | Purpose |
| --- | --- | --- | --- |
| `PORT` | backend | `4000` | Backend HTTP/WebSocket port |
| `VITE_API_URL` | frontend | `http://localhost:4000` in dev | REST API base URL |
| `VITE_WS_URL` | frontend | `ws://localhost:4000/ws` in dev | WebSocket endpoint |

## API

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/health` | Service status and uptime |
| `GET` | `/api/lot` | Full snapshot: spots, zones, stats, activity |
| `GET` | `/api/spots` | Raw spot list |
| `GET` | `/api/stats` | Aggregate statistics |
| `GET` | `/api/zones` | Zone occupancy summaries |
| `GET` | `/api/activity` | Recent sensor events |
| `POST` | `/api/spots/:id/reserve` | Reserve an available bay |
| `POST` | `/api/spots/:id/release` | Release a bay |
| `POST` | `/api/inquiries` | Store a demo request |

Every state change is broadcast to connected clients over `/ws`.

## Connecting real hardware

The backend currently uses an in-memory simulator. To connect real devices:

1. Replace the `tick()` method in `backend/src/simulator.js` with data from MQTT, LoRaWAN, a serial gateway or your own API.
2. Keep the spot shape defined in `backend/src/lot.js` so the frontend does not need changes.
3. Call `simulator.emit()` after a sensor update to broadcast the change to the dashboard.
4. Adjust zone layout and bay count in `backend/src/lot.js`.
5. Adjust the 3D bay styling in `frontend/src/components/LiveMap.jsx`.

The frontend automatically falls back to a local simulation if the backend cannot be reached, so the website still works during development or demos.

## Notes

- `node_modules/` and `dist/` are generated and excluded by `.gitignore`.
- No database is required; the simulator keeps state in memory.
- Source files are intentionally kept small and grouped by role for easy editing.
