# POC-PROPOSAL.md

## Agent Commander - Proof of Concept Implementation

### **POC Objective**
Create a minimal but functional Agent Commander system that validates our core architectural concepts:
- Event-driven TUI with real-time updates
- Basic SharedLLMEngine interface
- Configuration-driven agent management
- Simple iteration handling
- Foundation for full system implementation

### **POC Scope & Limitations**
- **IN SCOPE**: Basic TUI, configuration loading, simple LLM execution, event system foundation
- **OUT OF SCOPE**: Full orchestration layer, complex error recovery, advanced stream processing
- **VALIDATION TARGET**: Prove event-driven architecture works for real-time UI updates

---

## **Phase 1: Core Infrastructure (Priority: HIGH)**

### **Task 1.1: Project Structure Setup**
**Purpose**: Establish clean modular architecture matching our technical specs

**Implementation Details**:
```bash
src/
├── main.py                    # POC entry point
├── core/
│   ├── config/
│   │   ├── __init__.py
│   │   └── config_loader.py   # Basic YAML loading
│   ├── events/
│   │   ├── __init__.py
│   │   ├── event_bus.py       # Simple event distribution
│   │   └── event_types.py     # Basic event classes
│   └── execution/
│       ├── __init__.py
│       └── simple_engine.py   # Basic LLM execution
├── tui/
│   ├── __init__.py
│   ├── main_interface.py      # Rich/Textual TUI
│   └── widgets/
│       ├── __init__.py
│       ├── banner.py          # Stats and progress
│       └── log_area.py        # Event display
└── config/
    ├── agents.yaml            # Sample agent configs
    ├── prompts.yaml           # Sample prompts
    └── settings.yaml          # POC settings
```

**Acceptance Criteria**:
- [ ] All directories created with proper `__init__.py` files
- [ ] Import structure allows `from src.core.config import ConfigLoader`
- [ ] Basic module loading works without circular imports

---

### **Task 1.2: Basic Event System**
**Purpose**: Implement minimal event bus to validate real-time TUI communication

**Technical Requirements**:
```python
# src/core/events/event_types.py
@dataclass
class ExecutionStarted:
    prompt_name: str
    timestamp: str

@dataclass
class ExecutionCompleted:
    prompt_name: str
    duration: float
    success: bool

@dataclass
class SystemStats:
    cpu_percent: float
    memory_percent: float
    timestamp: str
```

**Implementation Details**:
```python
# src/core/events/event_bus.py
class EventBus:
    def __init__(self):
        self._subscribers = {}
    
    def subscribe(self, event_type: type, handler: callable):
        # Add handler to event_type subscribers
    
    def publish(self, event):
        # Notify all subscribers of event_type
```

**Acceptance Criteria**:
- [ ] EventBus can register subscribers for specific event types
- [ ] Events are delivered to all registered handlers
- [ ] No memory leaks or handler accumulation
- [ ] Thread-safe for basic concurrent publishing

---

### **Task 1.3: Configuration Loading Foundation**
**Purpose**: Load and validate YAML configurations matching our schema

**Configuration Schema** (simplified for POC):
```yaml
# config/agents.yaml (POC version)
agents:
  - id: "TEST_AGENT"
    name: "Test Agent"
    description: "POC testing agent"
    llms: ["claude-haiku"]  # Simplified - just one LLM

# config/prompts.yaml (POC version)
prompts:
  - id: "HELLO_WORLD"
    name: "Hello World Test"
    user_request: "Say hello world"
    ready_to_go: true
    edit:
      execution_scope: "single"
      draft_prompt: "Please say hello world"
      agent_id: "TEST_AGENT"
    execution:
      status: "pending"
      runs: []

# config/settings.yaml (POC version)
global:
  timeout: "30s"
  log_level: "INFO"
```

**Implementation Details**:
```python
# src/core/config/config_loader.py
class ConfigLoader:
    @staticmethod
    def load_agents() -> List[dict]:
        # Load and validate agents.yaml
    
    @staticmethod
    def load_prompts() -> List[dict]:
        # Load and validate prompts.yaml
    
    @staticmethod
    def load_settings() -> dict:
        # Load settings.yaml
```

**Acceptance Criteria**:
- [ ] YAML files load without errors
- [ ] Basic validation (required fields present)
- [ ] Graceful error handling for missing/invalid files
- [ ] Configuration objects are properly typed

---

## **Phase 2: Basic TUI Implementation (Priority: HIGH)**

### **Task 2.1: Banner Widget with Real-Time Updates**
**Purpose**: Display execution stats that update via events

**Widget Requirements**:
```
┌─ Agent Commander POC ─────────────────────────────────────┐
│ 2025-09-20 14:30:15 | Current: Hello World Test (1/3)    │
│ Stats: 2 completed, 1 running, 0 errors | Avg: 5.2s      │
└───────────────────────────────────────────────────────────┘
```

**Implementation Details**:
```python
# src/tui/widgets/banner.py
class BannerWidget(Static):
    def __init__(self):
        super().__init__()
        self.stats = {"completed": 0, "running": 0, "errors": 0}
        # Subscribe to execution events
        
    def update_stats(self, event):
        # Update internal stats based on event type
        self.refresh()
```

**Event Integration**:
- Subscribe to `ExecutionStarted` → increment running count
- Subscribe to `ExecutionCompleted` → update completed/error counts
- Subscribe to timer events → update timestamp display

**Acceptance Criteria**:
- [ ] Banner displays current time (updates every second)
- [ ] Shows current prompt name and progress
- [ ] Stats update in real-time when events are published
- [ ] Handles edge cases (no prompts, all completed)

---

### **Task 2.2: Log Area Widget with Event Display**
**Purpose**: Show real-time execution events and system monitoring

**Widget Requirements**:
```
┌─ Execution Log ───────────────────────────────────────────┐
│ 14:30:10 [START] Executing: Hello World Test             │
│ 14:30:12 [INFO]  Using agent: TEST_AGENT                 │
│ 14:30:15 [DONE]  Completed in 5.2s - SUCCESS            │
│ 14:30:15 [SYS]   CPU: 25% | RAM: 45% | Disk: 12%        │
│ 14:30:20 [START] Executing: Next Prompt                  │
└───────────────────────────────────────────────────────────┘
```

**Implementation Details**:
```python
# src/tui/widgets/log_area.py
class LogAreaWidget(ScrollableContainer):
    def __init__(self):
        super().__init__()
        self.max_lines = 100  # Prevent memory buildup
        
    def add_log_entry(self, event):
        timestamp = datetime.now().strftime("%H:%M:%S")
        log_line = f"{timestamp} [{event.type}] {event.message}"
        # Add to scrollable content
```

**Event Integration**:
- Subscribe to all execution events
- Subscribe to system stats events (every 5 seconds)
- Format events into readable log lines

**Acceptance Criteria**:
- [ ] Events appear in real-time as they're published
- [ ] Scrollable content with automatic scroll-to-bottom
- [ ] System stats appear every 5 seconds
- [ ] Log lines are properly formatted and readable

---

### **Task 2.3: Main TUI Application**
**Purpose**: Orchestrate widgets and event system integration

**Implementation Details**:
```python
# src/tui/main_interface.py
class AgentCommanderApp(App):
    def compose(self):
        yield BannerWidget()
        yield LogAreaWidget()
    
    def on_mount(self):
        # Initialize event bus
        # Start system monitoring timer
        # Begin prompt processing
```

**Acceptance Criteria**:
- [ ] TUI launches without errors
- [ ] Widgets are properly positioned and sized
- [ ] Event system is initialized and connected
- [ ] Graceful shutdown on Ctrl+C

---

## **Phase 3: Basic LLM Integration (Priority: MEDIUM)**

### **Task 3.1: Simple LLM Engine**
**Purpose**: Execute basic LLM commands and return results

**Interface Design** (simplified from SharedLLMEngine):
```python
# src/core/execution/simple_engine.py
@dataclass
class ExecutionResult:
    success: bool
    content: str
    execution_time: float
    error_message: str = ""

class SimpleLLMEngine:
    def execute_prompt(self, prompt: str, llm_id: str) -> ExecutionResult:
        # Basic subprocess call to claude/gemini
        # Parse response and return structured result
```

**Implementation Requirements**:
- Execute subprocess calls to Claude CLI
- Basic timeout handling (30 seconds for POC)
- Simple error detection (non-zero exit codes)
- Return structured results

**Acceptance Criteria**:
- [ ] Can execute `claude -p "hello world"` successfully
- [ ] Handles command failures gracefully
- [ ] Returns execution time measurements
- [ ] Basic timeout enforcement works

---

### **Task 3.2: Prompt Processor**
**Purpose**: Load prompts from config and execute them sequentially

**Implementation Details**:
```python
# src/core/execution/prompt_processor.py
class PromptProcessor:
    def __init__(self, event_bus: EventBus):
        self.event_bus = event_bus
        self.engine = SimpleLLMEngine()
    
    async def process_prompts(self):
        prompts = ConfigLoader.load_prompts()
        for prompt in ready_prompts:
            # Publish ExecutionStarted
            result = self.engine.execute_prompt(...)
            # Publish ExecutionCompleted
```

**Event Publishing**:
- Publish `ExecutionStarted` before each prompt
- Publish `ExecutionCompleted` with results
- Update prompt status in configuration

**Acceptance Criteria**:
- [ ] Processes all ready prompts sequentially
- [ ] Publishes events at correct times
- [ ] Updates prompt configuration with results
- [ ] Handles execution errors without crashing

---

## **Phase 4: System Monitoring & Polish (Priority: LOW)**

### **Task 4.1: System Resource Monitoring**
**Purpose**: Monitor CPU, RAM, disk usage during execution

**Implementation Details**:
```python
# src/core/monitoring/system_monitor.py
class SystemMonitor:
    def __init__(self, event_bus: EventBus):
        self.event_bus = event_bus
    
    async def start_monitoring(self):
        while True:
            stats = self.collect_stats()
            self.event_bus.publish(SystemStats(**stats))
            await asyncio.sleep(5)
    
    def collect_stats(self):
        # Use psutil to collect CPU, RAM, disk usage
```

**Acceptance Criteria**:
- [ ] Stats collected every 5 seconds
- [ ] Events published to event bus
- [ ] Accurate measurements using psutil
- [ ] Minimal performance overhead

---

### **Task 4.2: Configuration Persistence**
**Purpose**: Save prompt execution results back to YAML files

**Implementation Details**:
```python
# Add to ConfigLoader
def save_prompts(prompts: List[dict]):
    # Update prompts.yaml with execution results
    # Preserve formatting and comments where possible
```

**Acceptance Criteria**:
- [ ] Execution results saved to prompts.yaml
- [ ] File structure and comments preserved
- [ ] Atomic writes to prevent corruption
- [ ] Handles concurrent access gracefully

---

## **Phase 5: Integration & Testing (Priority: HIGH)**

### **Task 5.1: End-to-End POC Testing**
**Purpose**: Validate complete POC workflow

**Test Scenarios**:
1. **Happy Path**: Load config → Display TUI → Execute prompts → Show results
2. **Error Handling**: Invalid config, LLM failures, timeout scenarios
3. **Event System**: Verify events flow correctly between components
4. **TUI Responsiveness**: Ensure UI remains responsive during execution

**Manual Test Checklist**:
- [ ] POC starts with sample configuration
- [ ] TUI displays correctly with proper layout
- [ ] Banner shows real-time updates
- [ ] Log area shows execution events
- [ ] System stats appear every 5 seconds
- [ ] Prompts execute and complete successfully
- [ ] Results are saved back to configuration
- [ ] Application exits cleanly

---

### **Task 5.2: POC Documentation**
**Purpose**: Document POC learnings and next steps

**Documentation Requirements**:
- Architecture decisions made during POC
- Performance observations
- Areas that need enhancement for full system
- Recommendations for Phase 2 implementation

**Deliverables**:
- [ ] `POC-RESULTS.md` with learnings and metrics
- [ ] Updated `TODO-FEATURES.md` based on POC insights
- [ ] Code comments explaining key architectural choices

---

## **POC Success Criteria**

### **Must Have (MVP)**
- [ ] TUI launches and displays correctly
- [ ] Event system delivers events to widgets
- [ ] Can execute at least one LLM command successfully
- [ ] Real-time updates work in banner and log areas
- [ ] Configuration loading works for basic scenarios

### **Should Have (Enhanced)**
- [ ] Multiple prompts execute in sequence
- [ ] System monitoring displays in TUI
- [ ] Error handling prevents crashes
- [ ] Results are persisted to configuration files

### **Could Have (Polish)**
- [ ] Smooth animations and transitions
- [ ] Comprehensive error messages
- [ ] Performance metrics collection
- [ ] Code is well-documented and maintainable

---

## **Implementation Notes for Another Agent**

### **Key Architectural Principles**
1. **Event-Driven Design**: All communication between TUI and backend goes through EventBus
2. **Modular Structure**: Each component has clear responsibilities and interfaces
3. **Configuration-Driven**: Behavior controlled by YAML files, not hardcoded
4. **Graceful Degradation**: System continues working even if individual components fail

### **Critical Dependencies**
- **Rich/Textual**: For TUI implementation (install via `pip install textual`)
- **PyYAML**: For configuration loading (`pip install pyyaml`)
- **psutil**: For system monitoring (`pip install psutil`)

### **Development Approach**
1. Start with Task 1.1 (project structure) - foundation for everything else
2. Implement Task 1.2 (event system) - critical for TUI communication
3. Build TUI components (Tasks 2.1-2.3) - provides visual feedback
4. Add LLM integration (Tasks 3.1-3.2) - core functionality
5. Polish and test (Phases 4-5) - ensure robustness

### **Common Pitfalls to Avoid**
- **Threading Issues**: EventBus must be thread-safe for concurrent publishing
- **Memory Leaks**: Unsubscribe event handlers when components are destroyed
- **Blocking UI**: Use async/await for LLM execution to keep TUI responsive
- **Configuration Validation**: Always validate YAML structure before using

This POC validates our core concepts while remaining simple enough to implement quickly and serve as a foundation for the full system.
