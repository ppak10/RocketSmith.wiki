# Skills

Skills are behavioral guides injected into the agent's current context. Unlike agents (which spin up an isolated subprocess with their own turns), skills tell the agent how to approach a specific task inline — no separate context needed.

## Structure

Each skill lives in its own directory under `skills/` with a `SKILL.md` file:

```
skills/
├── stability-analysis/SKILL.md
├── motor-selection/SKILL.md
├── cad-handoff/SKILL.md
├── print-preparation/SKILL.md
└── mass-calibration/SKILL.md
```

## SKILL.md Format

Skills follow the format established by [obra/superpowers](https://github.com/obra/superpowers):

```markdown
---
name: skill-name
description: One-line trigger description — shown in skill index
---

# Skill Title

## Overview
Brief summary and core principle.

## When to Use
Clear trigger conditions.

## Steps
Step-by-step process.

## Red Flags
What to stop and check when things go wrong.

## Quick Reference
Summary table or checklist.
```

The `description` frontmatter field is what appears in the skill index shown to the agent. Make it specific enough to trigger the right skill at the right time.

## Loading into Context

Skills are loaded via `@` includes in `GEMINI.md`:

```markdown
@./skills/stability-analysis/SKILL.md
@./skills/motor-selection/SKILL.md
@./skills/cad-handoff/SKILL.md
@./skills/print-preparation/SKILL.md
@./skills/mass-calibration/SKILL.md
```

Gemini CLI resolves each `@` path and injects the file content into the agent's context at session start. This means all five skills are always available without the agent needing to call a tool.

## Available Skills

### stability-analysis
**Trigger:** `min_stability_cal` outside 1.0–1.5, or null after simulation.

Guides the agent through diagnosing and fixing stability issues — reading CP/CG from `openrocket_inspect`, computing stability manually when null, and applying targeted fixes (fin resizing, mass repositioning) one change at a time.

### motor-selection
**Trigger:** User wants motor recommendations, or initial motor selection for a design.

Covers estimating required impulse from target apogee, querying the motor database with the right filters, checking thrust-to-weight ratio off the launch rod, and simulating candidates before committing.

### cad-handoff
**Trigger:** Simulation confirmed stable (1.0–1.5 cal), ready to generate STEP files.

Walks through running `openrocket_cad_handoff` for mm-scaled component parameters, mapping to build123d variables, and verifying each generated part with `build123d_render` and `build123d_extract`. The `openrocket_cad_handoff` MCP tool handles the metre → millimetre conversion, identifies the motor mount, and emits a `handoff_notes` list with red-flag reminders (fin integration rule, coupler wall sizing).

### print-preparation
**Trigger:** STEP files are ready, user wants to prepare parts for printing.

Covers per-part print orientation, infill settings, material selection (PETG vs PLA), and calling `prusaslicer_slice`. Includes guidance on avoiding common mistakes like printing body tubes flat or using full infill on nose cones. After every part is sliced, hands off to `mass-calibration` to feed real filament weights back into the simulation.

### mass-calibration
**Trigger:** STEP files have been sliced, `filament_used_g` values are available, and the design needs to be re-verified before committing to a build.

Closes the simulation → CAD → slicer loop. Printed PLA/PETG parts routinely weigh 2–4× the OpenRocket material defaults (usually cardboard), so a design that simulated stable with defaults can become unstable once built. The skill walks through collecting measured weights per printed part, applying each as an `override_mass_kg` via `openrocket_component` update (dividing grams by 1000), re-running `openrocket_simulate`, and comparing baseline vs. calibrated stability. Documents the kg-vs-g gotcha, the OpenRocket persistence quirk around disabled overrides, and common fixes when calibration pushes stability out of range.

## RAG Hookpoints

Four of the action skills (`stability-analysis`, `motor-selection`, `cad-handoff`, `print-preparation`) include an optional step that queries a shared RAG reference collection before falling back to the static heuristic in the skill itself. The goal is to replace generic rule-of-thumb responses with real-world data when available, without breaking anything when the collection is empty.

| Skill | Collection queried | When |
|-------|-------------------|------|
| `stability-analysis` | `stability_notes` | Step 1.5, before generic diagnosis |
| `motor-selection` | `motor_reviews` | Step 5, before simulating candidates |
| `cad-handoff` | `cad_examples` | Step 5.5, only for non-trivial parts (transitions, compound fins, unusual shapes) |
| `print-preparation` | `print_gotchas` | Step 2.5, only for unusual parts (thin walls, overhangs, bridge-heavy geometry) |

Each hookpoint uses the generic `rag_reference` MCP tool:

```
rag_reference(
    action="search",
    collection="<name>",
    query=f"<situation-specific query>",
    n_results=3,
)
```

**Graceful-empty contract:** every hookpoint explicitly says "If the search returns no results, proceed to the heuristic. If the search errors (collection not indexed), proceed silently." Empty-collection behaviour is part of the skill spec — no collection has to exist for the skills to work.

**Indexing is a separate concern.** Collections are populated via `rag_reference(action="index", hf_repo="...", collection="<name>")`, typically once per repository setup. Until a collection is indexed, every query hits the fallback heuristic in the skill itself. This is deliberate: the skills ship with safe defaults that always work, and get progressively smarter as collections come online.

**Why only four skills?** `mass-calibration` is a numeric operation (grams → kilograms, re-simulate, compare). There's no heuristic for a reference collection to improve. The other four skills all involve design judgment — exactly the situations where real-world data beats a static rule of thumb.

## Skills vs Agents

| | Skills | Agents |
|---|--------|--------|
| Context | Injected into current session | Isolated subprocess |
| Turns | Inline — no separate turn budget | Own `max_turns` budget |
| Best for | Focused decisions and workflows | Long multi-step pipelines |
| Invocation | Always in context via GEMINI.md | Explicitly delegated to |

The three domain agents (`openrocket`, `build123d`, `prusaslicer`) handle full pipeline phases. Skills handle specific decisions that come up within a session — stability diagnosis, motor selection, dimension translation, or slice settings.
