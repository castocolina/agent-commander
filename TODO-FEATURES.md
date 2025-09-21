# TODO-FEATURES: Agent Commander Implementation Roadmap

*Based on POC foundation from [POC-PROPOSAL.md](POC-PROPOSAL.md) and full architecture in [TECHNICAL-SPECS.md](TECHNICAL-SPECS.md)*

---

## **Phase 1: Enhanced TUI & Event System** *(Building on POC)*

### **1.1 Advanced Banner Widget**
**Status**: Building on POC Task 2.1  
**Dependencies**: POC Event System, StateManager  
**References**: [ARCHITECTURE-PROPOSAL.md](ARCHITECTURE-PROPOSAL.md) - BannerWidget specification

**Enhanced Features**:
- Real-time execution progress bars for iterative prompts
- LLM chain fallback visualization (Current: claude-sonnet → Fallback: claude-haiku)
- Usage limit countdown timers with reset schedule display
- Average execution time predictions based on historical data
- Resource usage indicators (CPU/RAM spikes during execution)

**Implementation Details**:
```
┌─ Agent Commander ─────────────────────────────────────────────────────┐
│ 2025-09-20 14:30:15 | Current: Unit Analysis [3/12] | ETA: 8m 23s    │
│ LLM: claude-sonnet → claude-haiku (fallback) | Session: abc123-def456  │
│ Stats: 15 completed, 1 running, 2 errors | Avg: 5.2s | CPU: 45%       │
│ Next Reset: Claude 3:30 PM, Gemini 12:00 AM | Queue: 4 prompts        │
└───────────────────────────────────────────────────────────────────────┘
```

---

### **1.2 Advanced Log Area with Stream Visualization**
**Status**: Building on POC Task 2.2  
**Dependencies**: StreamHandler from [TECHNICAL-SPECS.md](TECHNICAL-SPECS.md)  
**References**: [WORKFLOW-DIAGRAMS.md](WORKFLOW-DIAGRAMS.md) - Event-Driven Architecture Flow

**Enhanced Features**:
- Real-time streaming content display with delta accumulation
- Categorized log filtering (Execution, System, Errors, Stream)
- Interactive log search and filtering capabilities  
- Export log sections to files for debugging
- Visual indicators for different event types (colors, icons)

**Stream Processing**:
```
┌─ Execution Log ───────────────────────────────────────────┐
│ 🚀 14:30:10 [EXEC] Unit 3 Analysis - Starting            │
│ 🔧 14:30:12 [SYS]  Using agent: BOOK_ANALYZER             │
│ 🌊 14:30:15 [STRM] ▌Analyzing unit 3 content structure...│
│ 🌊 14:30:16 [STRM] ▌Found 8 sections with 95% completion │
│ ✅ 14:30:18 [DONE] Unit 3 completed in 8.2s - SUCCESS    │
│ ⚠️  14:30:20 [WARN] Claude usage: 4.2h/5h remaining       │
└───────────────────────────────────────────────────────────┘
```

---

### **1.3 Status Widget with Wait Management**
**Status**: New feature  
**Dependencies**: WaitScheduler from [ARCHITECTURE-PROPOSAL.md](ARCHITECTURE-PROPOSAL.md)  
**References**: [TECHNICAL-SPECS.md](TECHNICAL-SPECS.md) - Usage Limit Management

**Features**:
- Usage limit countdown with visual progress bars
- Queue management during waits (show pending prompts)
- Automatic retry scheduling with user override options
- LLM availability status with real-time health checks
- Manual skip/pause controls for long operations

**Wait Management Display**:
```
┌─ Current Status ──────────────────────────────────────────┐
│ ⏸️  WAITING: Claude usage limit reached                   │
│ ⏰ Reset in: 2h 34m 16s (3:30 PM)                        │
│ 📊 Progress: ████████░░ 80% (4h used / 5h limit)         │
│ 📋 Queue: 6 prompts pending | 2 can use Gemini fallback  │
│ 🔄 Auto-resume: ON | Manual controls: [Skip] [Pause]     │
└───────────────────────────────────────────────────────────┘
```

---

## **Phase 2: Advanced Execution Engine** *(Beyond POC)*

### **2.1 Full SharedLLMEngine Implementation**
**Status**: Upgrade from POC SimpleLLMEngine  
**Dependencies**: POC Task 3.1 foundation  
**References**: [TECHNICAL-SPECS.md](TECHNICAL-SPECS.md) - SharedLLMEngine Interface

**Full Features**:
- Complete timeout parsing (`"30s"`, `"1h30m45s"`, etc.) with precedence handling
- LLM capability detection and dynamic output format selection  
- Session continuity management for Claude iterations
- Advanced error classification and recovery patterns
- Stream processing with delta accumulation and partial JSON handling

**Implementation Priorities**:
```python
# Core interface from TECHNICAL-SPECS.md
def execute_llm_request(
    prompt: str,
    llm_ids: List[str],            # Fallback chain
    timeout: str = None,           # "30s", "15m", "1h10m20s"
    execution_mode: str,           # "single" or "iterative" 
    caller_type: str,              # "refiner" or "executor"
    wait_on_limits: bool = False,  # Executor waits, Refiner continues
    session_id: str = None,        # Claude session continuity
    output_format: str = "auto"    # Auto-detect based on LLM caps
) -> ExecutionResult
```

---

### **2.2 Iteration Discovery & Pattern Replacement**
**Status**: New feature  
**Dependencies**: SharedLLMEngine, ConfigLoader  
**References**: [TECHNICAL-SPECS.md](TECHNICAL-SPECS.md) - Iteration Configuration Specification

**Discovery Algorithms**:
- **folder_scan**: Count subdirectories automatically
- **pattern_match**: Use glob patterns to find numbered items
- **auto**: Intelligent fallback strategy with multiple approaches
- **manual**: Use explicit iteration_size with validation

**Pattern Replacement Engine**:
```yaml
# Example from TECHNICAL-SPECS.md
iteration_config:
  parent_folder: "./src/components"
  pattern: "./src/components/widget"
  iteration_size: 0  # Auto-discover
  replaces_by_x:
    - "Component [X]"                    # → "Component 1", "Component 2"
    - "./src/components/widget[X].svelte" # → "./src/components/widget1.svelte"
  discovery_mode: "folder_scan"
```

---

### **2.3 Session Continuity System (Claude)**
**Status**: New feature  
**Dependencies**: SharedLLMEngine, SessionManager  
**References**: [TECHNICAL-SPECS.md](TECHNICAL-SPECS.md) - Claude Session Management

**Claude-Specific Features**:
- Session creation and storage across iterations
- Context preservation with `--continue` flag usage
- Session recovery through errors and fallbacks
- Cross-contamination prevention with session isolation

**Session Flow**:
```
Iteration 1: claude -p "Analyze Unit 1..." → session_id: abc123-def456
Iteration 2: claude -p "Analyze Unit 2..." -c abc123-def456 → continues context
Iteration 3: claude -p "Analyze Unit 3..." -c abc123-def456 → builds on previous
```

---

## **Phase 3: Configuration & Command Building**

### **3.1 Advanced Configuration Management**
**Status**: Building on POC Task 1.3  
**Dependencies**: POC ConfigLoader  
**References**: [TECHNICAL-SPECS.md](TECHNICAL-SPECS.md) - Configuration Manager Architecture

**Enhanced Features**:
- Schema validation with detailed error reporting
- Configuration hot-reloading without restart
- Configuration versioning and migration support
- Environment-specific configuration overrides
- Configuration template generation for new projects

**Configuration Files** (from TECHNICAL-SPECS.md):
```
src/config/
├── agents.yaml      # Agent definitions with personas and LLM chains
├── llms.yaml        # LLM configurations with capabilities and error patterns  
├── prompts.yaml     # Prompt management with execution metadata
├── refiner.yaml     # Strategic prompt refinement templates
└── settings.yaml    # Global application settings
```

---

### **3.2 Dynamic Command Building**
**Status**: New feature  
**Dependencies**: Configuration Manager, LLM capabilities  
**References**: [TECHNICAL-SPECS.md](TECHNICAL-SPECS.md) - Command Builder Architecture

**LLM-Specific Command Construction**:
- **Claude**: JSON/stream support, internal fallback, session continuity
- **Gemini**: Text-only, external fallback, fixed reset times
- **Format Selection**: Automatic JSON/stream/text based on LLM capabilities
- **Parameter Validation**: Ensure commands match LLM limitations

**Command Builder Chain**:
```
LLM Request → Check Capabilities → Select Format → Build Command → Validate → Execute
     ↓              ↓                   ↓              ↓           ↓        ↓
  "claude"    JSON supported      --output-format    Full cmd    Valid    subprocess
```

---

## **Phase 4: Response Processing & Error Handling**

### **4.1 Advanced Response Parser**
**Status**: New feature  
**Dependencies**: SharedLLMEngine output  
**References**: [TECHNICAL-SPECS.md](TECHNICAL-SPECS.md) - Response Handler Architecture

**Format Detection & Processing**:
- **Basic JSON**: Single object with `type: "result"` 
- **Verbose JSON**: Array with system/assistant/result objects
- **Stream JSON**: Multiple objects per line with real-time processing
- **Partial Stream**: `content_block_delta` accumulation with live display

**Success/Error Classification**:
```python
# From TECHNICAL-SPECS.md
Success: type: "result", subtype: "success", is_error: false
Error: type: "result", subtype: "error", is_error: true
Claude Timeout: "Time reach window"
Claude Usage Limit: "5-hour limit reached ∙ resets" + time extraction
Gemini Usage Limit: "reached.*usage limit" pattern
```

---

### **4.2 Error Recovery & Fallback Strategies**
**Status**: New feature  
**Dependencies**: Response Parser, LLM chains  
**References**: [WORKFLOW-DIAGRAMS.md](WORKFLOW-DIAGRAMS.md) - Fallback Logic Diagrams

**Recovery Patterns**:
- **Usage Limits**: Dynamic wait scheduling with progress indicators
- **API Errors**: Intelligent retry with exponential backoff  
- **Timeouts**: Fallback chain progression with session preservation
- **Network Issues**: Connection retry with user notification

**Fallback Visualization**:
```
Primary: claude-sonnet [USAGE_LIMIT] → claude-haiku [SUCCESS]
Primary: gemini-pro [API_ERROR] → claude-haiku [TIMEOUT] → gemini-flash [SUCCESS]
```

---

## **Phase 5: Orchestration & Workflow Management**

### **5.1 Execution Orchestrator**
**Status**: New feature  
**Dependencies**: SharedLLMEngine, Event System  
**References**: [ARCHITECTURE-PROPOSAL.md](ARCHITECTURE-PROPOSAL.md) - Orchestration Layer

**Workflow Coordination**:
- Multi-prompt batch processing with dependencies
- Parallel execution support for independent prompts
- Resource-aware scheduling (CPU/memory constraints)
- Priority queuing with user override capabilities
- Workflow pause/resume with state preservation

---

### **5.2 Wait Scheduler & Usage Optimization**
**Status**: New feature  
**Dependencies**: Usage Limit Detection, State Manager  
**References**: [TECHNICAL-SPECS.md](TECHNICAL-SPECS.md) - Advanced Error Recovery

**Intelligent Wait Management**:
- Predictive scheduling based on usage patterns
- Multi-LLM optimization (use available LLMs during waits)
- Queue reordering to maximize throughput
- User notification with estimated completion times
- Automatic resume with health checks

---

## **Phase 6: Advanced Features & Polish**

### **6.1 Performance Monitoring & Analytics**
**Status**: Building on POC Task 4.1  
**Dependencies**: POC SystemMonitor  

**Advanced Metrics**:
- LLM performance comparisons and reliability scores
- Execution time trends and optimization suggestions  
- Resource usage optimization recommendations
- Cost tracking and budget management (if applicable)
- Export analytics to CSV/JSON for external analysis

---

### **6.2 Interactive Controls & User Experience**
**Status**: New feature  
**Dependencies**: TUI Framework, Event System

**Interactive Features**:
- Keyboard shortcuts for common operations (pause, skip, retry)
- Context menus for prompt management
- Live editing of configuration files through TUI
- Prompt history and favorites management
- Custom dashboard layouts and themes

---

## **Phase 7: Integration & Testing**

### **7.1 Comprehensive Testing Suite**
**Status**: Building on POC Task 5.1  
**References**: [TECHNICAL-SPECS.md](TECHNICAL-SPECS.md) - Testing Requirements

**Test Coverage** (from TECHNICAL-SPECS.md):
- **Phase 1**: Configuration & Command Building unit tests
- **Phase 2**: Execution & Response Handling integration tests  
- **Phase 3**: TUI Integration and responsiveness tests
- **Phase 4**: End-to-end workflow testing with real LLMs
- **Phase 5**: Performance and stress testing with concurrent executions

---

### **7.2 Documentation & Examples**
**Status**: Continuous  
**Dependencies**: All implemented features

**Documentation Suite**:
- User guide with configuration examples
- Developer guide for extending the system
- Troubleshooting guide for common issues
- Video tutorials for complex workflows
- API documentation for programmatic usage

---

## **Implementation Priority Matrix**

### **Critical Path (Must Have)**
1. **Phase 1.1-1.3**: Enhanced TUI with real-time updates
2. **Phase 2.1**: Full SharedLLMEngine with all LLM integrations
3. **Phase 3.1**: Advanced configuration management
4. **Phase 4.1-4.2**: Response processing and error handling

### **High Value (Should Have)**  
5. **Phase 2.2-2.3**: Iteration discovery and session continuity
6. **Phase 5.1-5.2**: Orchestration and wait management
7. **Phase 7.1**: Comprehensive testing

### **Nice to Have (Could Have)**
8. **Phase 6.1-6.2**: Performance monitoring and interactive controls
9. **Phase 7.2**: Advanced documentation and tutorials

---

## **Success Metrics**

### **Functional Requirements**
- [ ] Execute single prompts with real-time feedback
- [ ] Handle iterative workflows with 10+ iterations smoothly
- [ ] Manage usage limits gracefully with transparent wait periods
- [ ] Process streaming responses with live content display
- [ ] Recover from LLM failures using fallback chains

### **Performance Requirements**  
- [ ] TUI remains responsive during 10-minute executions
- [ ] Event system handles 100+ events/second without lag
- [ ] Memory usage remains stable during large iterations
- [ ] Configuration hot-reload completes within 2 seconds

### **User Experience Requirements**
- [ ] Clear visual feedback for all execution states
- [ ] Intuitive controls for pause/resume/skip operations
- [ ] Comprehensive error messages with actionable solutions
- [ ] Export capabilities for logs and execution results

*This roadmap builds systematically on the POC foundation while incorporating all architectural concepts from our comprehensive documentation suite.*
