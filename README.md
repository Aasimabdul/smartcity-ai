# Smart City AI — Infrastructure Dashboard Prototype

Smart City AI is a Node.js and Express demo for visualising city-infrastructure indicators in a dark dashboard. The current server exposes sample data for pothole reports, flood points, street-light mode, waste-bin alerts, and air-quality indicators, with a Leaflet map in the web interface.

> **Important status note:** this repository currently uses in-memory sample/demo data and simulated behaviour. It is not connected to verified live city sensors or a real AI inference pipeline.

## Current demo functionality

- Express server serving a dashboard page.
- `GET /api/city-data` returns the current demo city data.
- `POST /api/report-pothole` adds a generated sample pothole record.
- `POST /api/toggle-lights` switches the demo street-light mode.
- Leaflet-based map visualisation.
- Example metrics for potholes, flood risk, waste-bin fill level, and air quality.

The sample coordinates and measurements are illustrative. Do not use them for emergency response, public-safety decisions, or operational city management.

## Tech stack

- Node.js
- Express
- HTML, Tailwind CSS, and JavaScript
- Leaflet map library

## Run locally

Requirements: a supported Node.js LTS release and npm.

```bash
git clone https://github.com/Aasimabdul/smartcity-ai.git
cd smartcity-ai
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000) in a browser.

## API routes

| Method | Route | Purpose |
|---|---|---|
| GET | `/api/city-data` | Return sample infrastructure data |
| POST | `/api/report-pothole` | Add a generated demo pothole |
| POST | `/api/toggle-lights` | Toggle the simulated street-light mode |

## Limitations and next steps

- Data is held in server memory and resets when the process restarts.
- There is no verified connection to city sensors, authoritative AQI feeds, or a trained AI model.
- Add input validation, authentication and authorisation before exposing write routes.
- Use environment configuration for the port and other deployment settings.
- A production version would need a persistent database, validated data sources, observability, tests, and a documented privacy/security model.

## Contributing

Report issues with reproduction steps and expected versus actual behaviour. Clearly distinguish simulated results from measured or externally sourced data.

## License

Check the repository's license files before redistribution.
