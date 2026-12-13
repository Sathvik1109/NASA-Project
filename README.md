# NASA Mission Control

A NASA-themed mission control dashboard built with React and Express. Choose a destination from Kepler exoplanet data, schedule a simulated launch, and track missions in the Upcoming and History views.

## Features

- **Launch** — Schedule a mission by entering a date, mission name, rocket, and destination.
- **Upcoming** — View scheduled missions and click ✖ to abort a launch.
- **History** — View launches marked as no longer upcoming. Aborted missions are shown in red.

The server loads [the bundled Kepler dataset](server/data/kepler_data.csv) at startup and filters it for confirmed planets that meet the app’s size and stellar radiation criteria. Launches are stored in an in-memory JavaScript `Map`, so restarting the server resets the list to its initial sample launch.

## Run locally

Install Node.js and npm, then run these commands from the repository root.

```bash
npm install
npm run watch
```

Open [http://localhost:3000](http://localhost:3000) for the React dashboard. The Express API runs at [http://localhost:8000](http://localhost:8000).

To build the client and serve it from Express, stop the development servers and run `npm run deploy`. Open [http://localhost:8000](http://localhost:8000) for the built dashboard.

## API endpoints

| Method | Path | Behavior |
| --- | --- | --- |
| `GET` | `/planets` | Return the filtered Kepler planets used as launch destinations. |
| `GET` | `/launches` | Return all launches, including aborted missions. |
| `POST` | `/launches` | Schedule a launch using `mission`, `rocket`, `launchDate`, and `target`. |
| `DELETE` | `/launches/:id` | Abort the launch with the given flight number. |

Aborting a mission sets `upcoming` and `success` to `false` and keeps the record in the map. The dashboard fetches the updated list and shows the mission in History.
