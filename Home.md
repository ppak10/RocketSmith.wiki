# RocketSmith

RocketSmith is an end-to-end rocket design, simulation, CAD, and slicing toolchain exposed as an MCP extension for Claude Code, Gemini CLI, and Codex. It orchestrates **OpenRocket** (simulation), **build123d** (parametric CAD), and **PrusaSlicer** (FDM slicing) behind a single agent.

## Pipeline Overview

```
 Design ──► Simulate ──► CAD ──► Slice ──► Calibrate ──► Build
 openrocket   openrocket  build123d  prusaslicer  openrocket   hardware
```

Each stage hands off its outputs to the next. A design is not considered flight-ready until the final **calibration** stage has re-verified stability against the real printed part weights reported by the slicer.

## Documentation

- [Skills](Skills.md) — behavioural guides loaded into the agent's context (stability, motor selection, CAD handoff, print preparation, mass calibration).
- [Hooks](Hooks.md) — shell hooks that run on session start, prompt submit, and tool events.

## Domain Agents

| Agent | Responsibility |
|-------|---------------|
| `openrocket` | Motor database, rocket design (.ork), flight simulation, stability analysis, mass overrides |
| `build123d` | Parametric CAD scripts, STEP generation, render and geometry verification |
| `prusaslicer` | STEP → gcode slicing, print time and filament weight extraction |
| `rocketsmith` | Orchestrator that sequences the three domain agents into a full pipeline |

## MCP Tools (high level)

The extension exposes MCP tools under three namespaces:

**OpenRocket**
- `openrocket_new` — create a new `.ork` design file
- `openrocket_component` — CRUD rocket components; supports mass overrides (`override_mass_kg`) for post-print calibration
- `openrocket_inspect` — dump the component tree plus an ASCII side profile
- `openrocket_cad_handoff` — convert an `.ork` into mm-scaled CAD parameters with derived motor mount and body tube dimensions
- `openrocket_flight` — assign a motor, create a simulation
- `openrocket_simulate` — run all simulations in a design file and return summaries
- `openrocket_database` — query the motor and component preset databases

**build123d**
- `build123d_script` — execute a build123d Python script in an isolated `uv` env
- `build123d_extract` — volume, bounding box, centre of mass from a STEP file
- `build123d_render` — 3-panel PNG render of a STEP file
- `build123d_visualize` — ASCII art and storyboard views for quick agent-readable inspection

**PrusaSlicer**
- `prusaslicer_slice` — slice a STEP/STL into gcode and return print time, filament weight, and layer count
- `prusaslicer_config` — manage slicer `.ini` configurations
- `prusaslicer_database` — discover printer/filament presets
