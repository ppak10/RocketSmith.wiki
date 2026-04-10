# Installation

RocketSmith integrates with AI coding tools through their native **plugin/extension interfaces** for MCP. A `uv` package is also available for CLI usage and direct API access.

## Gemini CLI (extension)

### Install

```bash
gemini extensions install https://github.com/ppak10/RocketSmith
```

The extension is resolved from the GitHub repository. It registers the MCP server, the orchestrator agent, three domain subagents, and the action skills automatically. No separate `uv install` or MCP configuration is needed — the extension interface handles everything.

### First use

Start a new session:

```
@rocketsmith design and simulate a simple rocket for a D12 motor
```

The orchestrator will create an `.ork` file, build a minimal component tree, assign the motor, run the simulation, and report max altitude, max velocity, and stability margin.

## Claude Code (MCP server)

Add the MCP server to your Claude Code configuration (project or global `settings.json`):

```json
{
  "mcpServers": {
    "rocketsmith": {
      "command": "uvx",
      "args": ["--from", "rocketsmith", "rocketsmith-mcp"]
    }
  }
}
```

The agent definitions (`agents/*.md`) and skills (`skills/*/SKILL.md`) are loaded via Claude Code's `CLAUDE.md` include mechanism. The full tool surface, agents, and skills are available.

## CLI / API

```bash
uv tool install rocketsmith
```

This installs the `rocketsmith` CLI for direct command-line usage and makes the Python API available for scripting. Use this for automation, CI pipelines, or standalone workflows independent of any AI coding tool.

## Other clients

The MCP server works with any MCP-compatible client. Point it at the `rocketsmith-mcp` entry point as shown in the Claude Code section above.

## Requirements

### OpenRocket version

RocketSmith uses [orhelper](https://github.com/SilentSys/orhelper), which targets the `net.sf.openrocket` Java package present in **OpenRocket 23.09 and earlier**. OpenRocket 24+ reorganised its packages to `info.openrocket` and is not currently supported.

### Java version

Any JDK 8+ will work. Install via your platform's package manager:

| Platform | Command |
|----------|---------|
| macOS | `brew install openjdk` |
| Linux | `apt install default-jre` |
| Windows | `winget install Temurin.JDK` |

### OpenRocket 23.09

Download the JAR from the [OpenRocket release archive](https://sourceforge.net/projects/openrocket/files/openrocket/23.09/). Place it at:

| Platform | Path |
|----------|------|
| macOS / Linux | `~/.local/share/openrocket/OpenRocket.jar` |
| Windows | `~/AppData/Local/OpenRocket/OpenRocket.jar` |

### PrusaSlicer

Optional — only needed if you want the pipeline to take a design all the way through CAD and slicing. The simulation and CAD phases work without PrusaSlicer, but the mass-calibration loop cannot run without real printed-part weights, which means the design remains "simulation-verified only" and not "flight-ready".

## Troubleshooting

### "OpenRocket JAR not found"

Verify the JAR exists at the expected platform path listed above. If you installed OpenRocket to a custom location, set the `OPENROCKET_JAR` environment variable to point to it.

### "JVM startup failed"

Java is either not installed or not on the system PATH. Verify with `java -version`. If it's installed but not found, add it to your PATH or create a symlink.

### MCP tools error out

Ensure the MCP server is running. For Claude Code, check that the `mcpServers` entry in `settings.json` is correct. For Gemini CLI, verify the extension installed successfully with `gemini extensions list`.
