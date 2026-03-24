# 05: API Integration

## Supported API Types

- **Maps APIs**: road network, geocoding, directions.
- **Traffic Data APIs**: congestion, travel speed, incident feeds.
- **Signal Prediction APIs**: phase times for intersections.

## Mock vs Real APIs

- **Mock APIs**:
  - Local endpoints for offline simulation.
  - Fixed or randomized response patterns.
  - Easier for testing and intern learning.

- **Real APIs**:
  - Google Maps, OpenStreetMap, TomTom, HERE.
  - Requires keys and rate limits.
  - Higher fidelity data.

## Data Format (JSON Examples)

### Map network response

```json
{
  "nodes": [{"id": "n1", "lat": 40.0, "lon": -74.0}],
  "edges": [{"from": "n1", "to": "n2", "distance": 110, "speed_limit": 50}]
}
```

### Signal status response

```json
{
  "intersection_id": "i1",
  "state": "RED",
  "countdown": 17
}
```

## API Interaction Flow

1. Query map API for road geometry.
2. Retrieve intersection metadata.
3. Request traffic/signal status.
4. Feed data to simulation.
5. Periodically refresh and reconcile with local timing.
