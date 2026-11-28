# Smart Bus Tracker

Smart Bus Tracker is a full-stack campus bus tracking application for students and drivers. The project uses a Node.js and Express server, PostgreSQL database, browser Geolocation API, and Google Maps to provide route selection and live bus tracking.

## Project Bio

The application supports a three-part campus transportation workflow:

- Students select a route and journey, then view the latest bus position, route stops, distance, and estimated arrival time.
- Drivers select a route and journey, start a trip, and share location updates from the browser.
- Administrators open a reports view with trip totals and route analytics.

## Work Completed

### Frontend

- Created the application entry page and responsive page layout.
- Added role-based student and driver dashboards.
- Added route and journey selection controls.
- Built a tracking screen with Google Maps integration.
- Added student and bus markers, route-stop markers, and route polylines.
- Added active, inactive, and offline status indicators.
- Added student distance, ETA, approaching, and arrived alerts.
- Added a reports interface for the administrator panel.
- Added a simulated GPS fallback for driver location sharing.
- Added route and journey information updates for the tracking screen.

### Backend

- Created a Node.js server using Express.
- Connected the server to PostgreSQL through `pg`.
- Added static hosting for the browser application.
- Added API endpoints for routes and route stops.
- Added trip creation and active-trip retrieval.
- Added live location storage and latest-location retrieval.
- Added route status detection based on trip activity and location freshness.
- Added a daily trip report endpoint.
- Added an endpoint for supplying the Google Maps API key.
- Added support for both `/...` and `/api/...` API paths.

### Database Integration

The application is structured around these PostgreSQL data areas:

- Routes and route names
- Stops with names and geographic coordinates
- Trips with routes, journey types, states, and timestamps
- Live locations with latitude, longitude, speed, and recording time

The application can retrieve routes, find route stops, create trips, close duplicate active trips, store location updates, identify active locations, and calculate report totals.

### Reporting and Analytics

- Trip counts for each route
- Completed trip counts
- Average bus speed
- Average trip duration
- System-wide total trips
- System-wide completed trips
- System-wide average duration
- System-wide average speed

## Technology Used

| Area | Technology |
| --- | --- |
| Frontend | HTML, CSS, vanilla JavaScript ES modules |
| Mapping | Google Maps JavaScript API |
| Backend | Node.js, Express |
| Database | PostgreSQL |
| Database driver | `pg` |
| Configuration | `dotenv`, environment variables |
| Browser APIs | Geolocation API |

## Project Structure

```text
.
|-- client/
|   |-- index.html              # Application entry page
|   |-- css/                    # Page and component styles
|   |-- js/                     # App routing, API, and map logic
|   `-- views/                  # Student, driver, tracking, and admin views
|-- server/
|   |-- server.js               # Express setup and static file serving
|   |-- routes.js               # REST API routes
|   `-- db.js                   # PostgreSQL connection pool
|-- docs/                        # Project planning documents
|-- assets/                      # Shared project assets
|-- Components/                  # Shared JavaScript components
|-- package.json
`-- LICENSE
```

## Current State

The project has a complete browser-to-server-to-database prototype flow:

1. Routes are loaded from PostgreSQL.
2. A driver creates an active trip.
3. The driver's live position is stored in PostgreSQL.
4. A student polls the server for the latest position.
5. The map and status interface reflect the latest available location.
6. Administrative reports are generated from trip and location data.

The core student tracking and driver sharing features have been implemented, along with route visualization and basic analytics.
