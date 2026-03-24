# 02: System Architecture

## Overview

TLANS is split into four main components:
- Python modules
- API layer
- Simulation engine
- Navigation logic

### Python Modules
- `src/navigation/`: route and ETA logic
- `src/signals/`: traffic signal state machine
- `src/api/`: API clients and mock servers
- `src/core/`: orchestration and telemetry

### API Layer
- Maps API integration for roads and intersections.
- Traffic data API for congestion and signal predictions.
- Mock API endpoints for offline development.
- Provides JSON data in standardized schema.

### Simulation Engine
- Maintains simulated time and vehicle state.
- Runs signal updates at configured intervals.
- Coordinates signal-vehicle interactions.
- Includes logging and metrics.

### Navigation Logic
- Calculates routes from point A to point B.
- Considers distance, travel time, and signal delays.
- Supports configurable heuristic (e.g., fastest vs shortest).

## Data Flow Diagram

```
[User Input] --> [Route Planner] --> [Intersection Mapper] --> [Signal Simulator]
      |                                                       ^
      v                                                       |
[API Module] <---- [Mock/Live API] <---- [Traffic State Provider] <---- [Simulator updates]
      |                                                       |
      v                                                       v
[Visualization + Reports] <-------------------------------- [Vehicle State engine]
```

## Component Interaction

- **API Layer**: Provides map geometry and traffic sensor data.
- **Signal Simulator**: Uses intersection schedule to emit states and countdowns.
- **Navigation Module**: Queries current and predicted signal states to choose route.
- **Orchestrator**: Advances simulation time and executes updates each tick.
