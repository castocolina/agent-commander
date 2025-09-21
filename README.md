# Agent Commander

A sophisticated Python CLI/TUI application for managing multiple LLM agents (Claude, Gemini) with event-driven architecture, advanced iteration handling, session continuity, and real-time user feedback during long-running operations.

## Key Features

### 🎯 **Multi-Agent LLM Management**
- Configure agents with specific personas, roles, and LLM chains
- Automatic fallback between multiple LLMs per agent
- Dynamic output format selection based on LLM capabilities

### 🔄 **Advanced Execution Modes** 
- **Single Execution**: Standard one-time prompt execution
- **Iterative Execution**: Batch processing with pattern replacement and auto-discovery
- **Resume Capability**: Continue interrupted workflows from last completed iteration

### ⚡ **Event-Driven Real-Time UI**
- Live execution progress with streaming content display
- Usage limit countdown timers with automatic wait management  
- Resource monitoring during intensive operations
- Interactive TUI with banner, logs, and status widgets

### 🧠 **Intelligent Prompt Refinement**
- Strategic prompt analysis and improvement via refiner agent
- Automatic agent selection based on problem analysis
- Completion validation with iterative refinement

### 🔧 **Session Continuity & Error Recovery**
- Claude session management across iterations for context preservation
- Robust error handling with retry logic and fallback chains
- Usage limit detection with dynamic reset time extraction

## Documentation

| Document | Purpose | Key Contents |
|----------|---------|-------------|
| **[TECHNICAL-SPECS.md](TECHNICAL-SPECS.md)** | Complete technical architecture | Component specs, event system, SharedLLMEngine interface, iteration algorithms |
| **[WORKFLOW-DIAGRAMS.md](WORKFLOW-DIAGRAMS.md)** | Visual process flows | Mermaid diagrams for refiner/executor flows, event architecture, iteration patterns |
| **[PROPOSAL.md](PROPOSAL.md)** | Architectural proposal | Executive summary, implementation phases, event-driven design rationale |

## Quick Start Architecture Overview

### Core Components
- **SharedLLMEngine**: Unified execution engine for both refiner and executor processes
- **EventBus**: Central communication hub for real-time UI updates
- **ExecutionOrchestrator**: High-level workflow management with progress tracking
- **TUI Widgets**: Event-driven interface components for live feedback

### Configuration Files
- `src/config/agents.yaml`: Agent definitions with personas, roles, and LLM chains
- `src/config/llms.yaml`: LLM configurations with capabilities, error patterns, and timeouts
- `src/config/prompts.yaml`: Prompt management with execution metadata and iteration configs
- `src/config/refiner.yaml`: Strategic prompt refinement templates
- `src/config/settings.yaml`: Global application settings and defaults

### Execution Flow
```
User Request → Refiner Analysis → Agent Selection → LLM Execution → Real-time UI Updates
     ↓              ↓                  ↓               ↓                    ↓
Event Publishing → Pattern Processing → Session Mgmt → Stream Processing → Progress Display
```

## LLM Integration Capabilities

| Feature | Claude | Gemini | Notes |
|---------|--------|--------|-------|
| **Output Formats** | JSON, Stream, Text | Text only | Claude supports streaming with delta accumulation |
| **Session Continuity** | ✅ `--continue` flag | ❌ | Context preservation across iterations |
| **Internal Fallback** | ✅ `--fallback-model` | ❌ | External fallback via refiner |
| **Usage Limit Reset** | Dynamic extraction | Fixed 12:00 AM | Claude extracts reset time from errors |
| **Error Patterns** | 5+ specific patterns | 2 patterns | Detailed in `llms.yaml` |

## Iterative Execution Examples

### Component Refactoring (Auto-Discovery)
```yaml
iteration_config:
  parent_folder: "./src/components"
  discovery_mode: "folder_scan"      # Auto-count subdirectories  
  replaces_by_x:
    - "Component [X]"                # → "Component 1", "Component 2"
    - "./src/components/widget[X]/"  # → "./src/components/widget1/"
```

### Book Analysis (Known Size)
```yaml
iteration_config:
  iteration_size: 12                 # 12 chapters
  discovery_mode: "manual"
  replaces_by_x:
    - "Chapter [X] Analysis"         # → "Chapter 1 Analysis"
    - "./book/chapter[X]/"           # → "./book/chapter1/"
```

*See [TECHNICAL-SPECS.md](TECHNICAL-SPECS.md) for complete iteration patterns and discovery algorithms.*

## Event-Driven Architecture

The system uses a sophisticated event bus for real-time communication between components:

### Key Event Types
- **ExecutionEvents**: `ExecutionStarted`, `ExecutionCompleted`, `ExecutionError`, `ExecutionTimeout`
- **StreamEvents**: `ContentDelta`, `StreamCompleted` (for live content updates)
- **SystemEvents**: `WorkflowStarted`, `AllCompleted`, `WaitProgress` (for usage limit countdowns)

### TUI Responsiveness
- **BannerWidget**: Live execution metrics, completion stats, elapsed time
- **LogArea**: Real-time event streaming, content visualization, error alerts
- **StatusWidget**: Current operation display, countdown timers, progress indicators

*See [WORKFLOW-DIAGRAMS.md](WORKFLOW-DIAGRAMS.md) for complete event flow diagrams.*

## Implementation Status

### ✅ **Completed Architecture Design**
- Event-driven system specification
- SharedLLMEngine interface design
- Iteration discovery algorithms
- Session continuity patterns
- Error recovery strategies

### 🚧 **Ready for Implementation**
- **Phase 1**: Event system and basic TUI components
- **Phase 2**: Orchestration layer and state management  
- **Phase 3**: Advanced widgets and real-time visualization
- **Phase 4**: Integration testing and performance optimization

*See [PROPOSAL.md](PROPOSAL.md) for detailed implementation phases and timeline.*

## Getting Started

### Prerequisites
- Python 3.8+
- Claude CLI tool installed and configured
- Gemini CLI tool installed and configured

### Configuration
1. **Set up LLM configurations** in `src/config/llms.yaml`
2. **Define agents** with personas and LLM chains in `src/config/agents.yaml`
3. **Configure global settings** in `src/config/settings.yaml`
4. **Add prompts** to `src/config/prompts.yaml`

### Usage
```bash
# Refine and execute all prompts
python src/main.py

# Refine only (no execution)
python src/main.py --refiner-only

# Execute only (skip refinement)
python src/main.py --execute-only
```

*For detailed usage examples and advanced configuration, see [TECHNICAL-SPECS.md](TECHNICAL-SPECS.md).*
