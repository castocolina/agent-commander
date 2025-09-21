# GitHub Copilot Instructions

This project is a modular CLI/TUI application for managing LLM agents (Claude, Gemini) with advanced prompt dispatching, fallback, and logging. All technical details and architecture are described in [TECHNICAL-SPECS.md](../TECHNICAL-SPECS.md).

## Project Context
- Manages multiple LLM agents (Claude, Gemini) via TOML configuration files
- Supports prompt execution, fallback logic, and error handling
- Tracks prompt status, execution date, and logs all events
- TUI displays real-time stats, logs, and resource monitoring
- See [TECHNICAL-SPECS.md](../TECHNICAL-SPECS.md) for architecture, data flow, and integration details

## LLM Usage
- Claude: Supports JSON and stream output, internal fallback
- Gemini: Supports JSON output, external/manual fallback
- Agents and LLMs are defined in TOML files for flexible configuration

For any code generation, follow the architecture and standards described in [TECHNICAL-SPECS.md](../TECHNICAL-SPECS.md).


