# Installation

RocketSmith is distributed as a **Gemini CLI extension**. The extension bundles the MCP server, the orchestrator agent, three domain subagents, and five action skills.

## Gemini CLI

### Install

```bash
gemini extensions install https://github.com/ppak10/RocketSmith
```

That's it. The extension is resolved from the GitHub repository and installed into your local Gemini CLI agent directory. The MCP server is registered, and all agent/skill files are loaded into context the next time you start a Gemini CLI session.

### First use

Start a new session and ask the agent to check dependencies:

```
@rocketsmith check dependencies
```

The agent will run `rocketsmith_setup(action="check")` and report the status of:

- **Java runtime** — required by OpenRocket
- **OpenRocket 23.09** — the JAR used for simulation
- **PrusaSlicer** — required only if you want to take the design all the way through the slicing and mass-calibration stages

If anything is missing, ask the agent to install it:

```
@rocketsmith install missing dependencies
```

It will run `rocketsmith_setup(action="install")`, which handles each platform automatically:

| Platform | Java | OpenRocket | PrusaSlicer |
|----------|------|-----------|-------------|
| macOS | Homebrew (`brew install openjdk`) | Direct JAR download to `~/.local/share/openrocket/` | Homebrew cask |
| Linux | `apt install default-jre` | Direct JAR download | Homebrew or AppImage |
| Windows | `winget install Temurin.JDK` | Direct JAR download to `~/AppData/Local/OpenRocket/` | winget |

### Verify

Ask for a one-shot test run:

```
@rocketsmith design and simulate a simple rocket for a D12 motor
```

The orchestrator will create an `.ork` file, build a minimal component tree, assign the motor, run the simulation, and report max altitude, max velocity, and stability margin.

## Requirements

### OpenRocket version

RocketSmith uses [orhelper](https://github.com/SilentSys/orhelper), which targets the `net.sf.openrocket` Java package present in **OpenRocket 23.09 and earlier**. OpenRocket 24+ reorganised its packages to `info.openrocket` and is not currently supported.

If you have a newer OpenRocket installed system-wide, the dependency installer will still download 23.09 into a RocketSmith-specific location and use it without touching your existing install.

### Java version

Any JDK 8+ will work. The installer picks Temurin or the platform default.

### PrusaSlicer

Optional — only needed if you want the pipeline to take a design all the way through CAD and slicing. The simulation and CAD phases work without PrusaSlicer, but the mass-calibration loop cannot run without real printed-part weights, which means the design remains "simulation-verified only" and not "flight-ready".

## Troubleshooting

### `gemini extensions install` fails

Make sure you're on a Gemini CLI version that supports the `extensions install` subcommand. Older versions used a different installation path (`rocketsmith mcp install gemini-cli`) — that path still works but is no longer the documented one.

### "OpenRocket JAR not found" after install

On macOS and Linux, the JAR lives at `~/.local/share/openrocket/OpenRocket.jar`. On Windows, it's at `~/AppData/Local/OpenRocket/OpenRocket.jar`. If the agent can't find it, re-run `rocketsmith_setup(action="install")` or download the 23.09 JAR from the [OpenRocket release archive](https://sourceforge.net/projects/openrocket/files/openrocket/23.09/) manually.

### "JVM startup failed"

Java is either not installed or not on the system PATH. The installer will handle this on a fresh machine; on an existing machine with a broken Java install, you may need to uninstall the old JDK and let the installer lay down a clean one.

### Dependency check passes but tools error out

Run `rocketsmith_setup(action="check")` again and look for any status string that is not `ready`. If all three are `ready` but a specific tool still fails, the failure is probably not a dependency issue — capture the error code and filename from the tool response and open an issue.

## Other clients

**Claude Code** and **Codex** support is planned but not yet documented. The MCP server itself works against any MCP-compatible client; the piece that needs work is the agent/skill packaging and install path for each client.

For now, if you want to use RocketSmith from a non-Gemini client, you can point that client's MCP configuration at the `rocketsmith.mcp` module directly:

```
uv run --directory /path/to/RocketSmith python -m rocketsmith.mcp
```

This gives you the tool surface but not the orchestrator agent or skills — you'll have to prompt the agent manually at each pipeline stage.
