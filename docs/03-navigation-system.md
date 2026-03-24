# 03: Navigation System

## Vehicle Movement Simulation

- Represent vehicle as a state object: position, speed, and heading.
- Update per tick using fixed time step (e.g., 1 second).
- Use route segments to progress vehicle along road graph.

### Route Calculation Concept

- Build graph from road network nodes and edges.
- Assign weights: distance, speed limit, signal delay.
- Use Dijkstra or A* for best path from A to B.

## Point A → Point B Logic

1. Validate origin and destination nodes.
2. Perform pathfinding on graph.
3. Generate ordered list of waypoints and intersections.
4. Simulate movement as vehicle traverses edges.

## Distance and Path Simulation

- Edge distance from map data.
- Estimated travel time = distance / speed.
- At each segment: check signal intersections and apply wait.

## Integration with Traffic Signals

- On approach to intersection: query signal state and countdown.
- If red/yellow, compute stopping position and delay.
- If green, continue movement.
- Update ETA and route progress.
