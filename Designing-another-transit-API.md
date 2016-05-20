What would a better transit API look like?

## Design goals

- Offline-able. Give it a GTFS zip file URL, download and store it locally, and be able to make requests for local data and remote data seamlessly.
- Normalized, like the OneBusAway references section.
- Get all polylines, stops, and vehicle positions for active trips in one request.
- Get all routes with respective directions in one request.
- Get all trips for route with polylines,stops, and schedules in one request.
- Get all scheduled stops for stop in one request.

