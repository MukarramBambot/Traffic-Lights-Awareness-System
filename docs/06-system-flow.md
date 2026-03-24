# 06: System Flow

## Step-by-step Working Flow

1. **User selects source & destination**
   - Input coordinates or named locations.

2. **System calculates route**
   - Call pathfinding engine with map graph.
   - Compute base travel time and distance.

3. **Traffic signals are mapped**
   - Identify intersections along route.
   - Initialize signal objects with timings.

4. **Signal status is updated**
   - Start simulation cycle.
   - Update each intersection state per tick.

5. **Vehicle movement is simulated**
   - Advance along route edges.
   - Apply delays from signal stops.
   - Track ETA and route progress.

## Data Flow Explanation

```
User Input -> Route Planner -> Map/Traffic API (mock/live)
          -> Signal Simulator -> Vehicle Simulator -> Results
          -> Metrics/Logs/Reports
```

- Temporal sequence controlled by simulation clock.
- Data passes through validation and state updates.

## System States

- **Idle**: waiting for inputs.
- **Planning**: route found.
- **Simulating**: active time steps and updates.
- **Complete**: destination reached / report generated.
