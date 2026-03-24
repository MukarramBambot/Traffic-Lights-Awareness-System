# 04: Traffic Signal System

## Signal Simulation Logic

- Each intersection has a control object with cycle configuration.
- States: Red, Yellow, Green.
- Timers drive transitions in fixed intervals.

### Signal States

- **Red**: stop vehicles.
- **Yellow**: caution state, prepare to stop.
- **Green**: permit vehicles to proceed.

### Timer-based Switching Concept

- Use configurable durations: red_duration, green_duration, yellow_duration.
- State machine cycle: Red -> Green -> Yellow -> Red.
- Implement transition events each tick.

## Multiple Signal Coordination

- Manage intersections as groups for green-wave.
- At initialization: set offsets by route direction.
- Synchronize via shared clock in simulation engine.

## Intersection Logic

- Each intersection holds approach lanes and detector logic.
- Determine first arrive-first serve or fixed phase.
- Optionally include priority for main route and emergency.
- Provide API for current state and countdown.
