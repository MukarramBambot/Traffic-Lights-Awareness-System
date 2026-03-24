# 🚦 Traffic Lights Awareness & Navigation System (TLANS)

## Project Introduction

Traffic Lights Awareness & Navigation System (TLANS) is a Python-based simulation platform that models traffic signal behavior and vehicle navigation in urban environments. It focuses on real-time signal status, countdown timing, routing decisions, and API-based or mocked traffic inputs.

## Vision and Goal

- Enable interns to build a software-first traffic signal and navigation simulation.
- Provide a learning environment for system architecture, simulation engines, and API workflows.
- Create a modular platform that supports extension to smart city and autonomy features.

## System Overview

TLANS includes:
- Python backend modules for navigation and traffic signals.
- A simulation engine for vehicle movement and signal timing.
- API integration layer (real or mocked) for map and traffic data.
- Conceptual visualization logic (no frontend code required).

## Key Features

- Traffic signal state simulation (Red/Yellow/Green)
- Signal countdown and state transitions
- Route planning from point A to point B
- API layers supporting maps and traffic feeds
- Modular data flow for simulation and performance evaluation

## High-level Architecture (Text Diagram)

```
+-------------------+      +-------------------+      +----------------+
| 1) API Layer      | <--> | 2) Simulation     | <--> | 3) Navigation  |
| - Maps            |      | Engine            |      | Logic          |
| - Traffic data    |      | - Signals         |      | - Route calc   |
| - Mocked endpoints|      | - Vehicle state   |      | - ETA          |
+-------------------+      +-------------------+      +----------------+
      ^                              |                      |
      |                              v                      v
      +------------------------> +-----------------------------+
                                   | 4) Data Processing       |
                                   | - Decision rules         |
                                   | - Logging/metrics        |
                                   +-----------------------------+
```

## Folder Structure

```
/traffic-lights-awareness-system
│── /docs
│── /src
│   │── /navigation
│   │── /signals
│   │── /api
│── /tests
│── README.md
```

## How Interns Should Approach the Project

1. Start with **docs/01-project-overview.md** to align on vision.
2. Study **docs/02-system-architecture.md** for components and interactions.
3. Build simulation and control logic in **src/** modules.
4. Use **docs/06-system-flow.md** to implement step-by-step flow.
5. Validate using **tests/** and maintain good documentation in **docs/**.
