# RocketSmith

RocketSmith is an end-to-end rocket design, simulation, CAD, and slicing toolchain exposed as an MCP extension. It orchestrates **OpenRocket** (simulation), **cadsmith** (parametric CAD), and **PrusaSlicer** (FDM slicing) behind a single agent, and closes the build loop by feeding real printed-part weights back into the simulation for post-build stability verification.

Gemini CLI and Claude Code are the supported entry points, integrated through their native plugin/extension interfaces. A `uv` package is also available for CLI usage and direct API access.

## Pipeline Overview

```
 Design ──► Simulate ──► Report ──► CAD (interactive) ──► Slice ──► Calibrate ──► Report ──► Build
 openrocket   openrocket  openrocket  cadsmith             prusaslicer  openrocket  openrocket   hardware
```

Each stage hands off its outputs to the next. **The CAD stage is interactive** — the agent pauses for user feedback after rendering complex features (fillets, revolves, polar arrays, fused geometry), all modifications (holes, pockets), and full assembly compositions. Simple features (plain cylinders, extrudes) are verified autonomously. This ensures the user can catch design-intent mismatches early rather than discovering them after all parts are generated.

**Every conversation that changes a structural component must end with a flight report** — the `openrocket_report` tool generates a Markdown + PDF report with 6 plots (altitude, velocity, acceleration, stability, thrust/mass, drag/Mach) so the user can visually confirm the design's flight characteristics. A design is **not flight-ready** until the final **calibration** stage has re-verified stability against the real printed part weights reported by the slicer.

## Project Layout

```
<project_dir>/
├── openrocket/                    ← OpenRocket design + flight reports
│   ├── <rocket_name>.ork
│   └── reports/
│       └── <timestamp>_<sim>/     ← chronologically ordered
│           ├── report.md
│           ├── report.pdf
│           └── *.png              ← 6 flight plots
├── parts_manifest.json
├── cadsmith/                     ← parametric Python scripts
├── CAD/                           ← .step files
├── visualizations/                ← .png renders of each part
└── gcode/                         ← .gcode files (after slicing)
```

## Documentation

- [Installation](Installation.md) — Gemini CLI setup and dependency bootstrap
- [Skills](Skills.md) — stability analysis, motor selection, CAD handoff, print preparation, mass calibration. Includes notes on the RAG hookpoints baked into the action skills.
- [Hooks](Hooks.md) — shell hooks that run on session start, prompt submit, and tool events

## Domain Agents

| Agent | Responsibility |
|-------|---------------|
| `openrocket` | Motor database, rocket design (.ork), flight simulation, stability analysis, mass overrides |
| `cadsmith` | Parametric CAD scripts, STEP generation, render and geometry verification |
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
- `openrocket_report` — run simulations and generate flight reports (Markdown + PDF with altitude, velocity, acceleration, stability, thrust/mass, and drag/Mach plots)
- `openrocket_database` — query the motor and component preset databases

**cadsmith**
- `cadsmith_script` — execute a build123d Python script in an isolated `uv` env
- `cadsmith_extract` — volume, bounding box, centre of mass from a STEP file
- `cadsmith_render` — render a STEP file as PNG (`format="image"`) or ASCII art (`format="ascii"`)

**PrusaSlicer**
- `prusaslicer_slice` — slice a STEP/STL into gcode and return print time, filament weight, and layer count
- `prusaslicer_config` — manage slicer `.ini` configurations
- `prusaslicer_database` — discover printer/filament presets
