# 10: Folder Structure

## Recommended Project Structure

```
/traffic-lights-awareness-system
│
├── /docs
│   ├── 01-project-overview.md
│   ├── 02-system-architecture.md
│   ├── 03-navigation-system.md
│   ├── 04-traffic-signal-system.md
│   ├── 05-api-integration.md
│   ├── 06-system-flow.md
│   ├── 07-ui-concept.md
│   ├── 08-future-enhancements.md
│   ├── 09-intern-guidelines.md
│   ├── 10-folder-structure.md
│   └── README.md
│
├── /src
│   ├── /navigation
│   ├── /signals
│   ├── /api
│   └── /core
│
├── /tests
│
├── README.md
└── .gitignore
```

## Description

- **docs/**: all documentation files.
- **src/navigation/**: pathfinding and route calculation.
- **src/signals/**: signal timing and intersection logic.
- **src/api/**: API clients and mock servers.
- **src/core/**: orchestrator and simulation clock.
- **tests/**: unit and integration tests.

## Notes

- Keep module responsibilities separated.
- Document schema and data exchange.
- Add helper README files in each folder as needed.
