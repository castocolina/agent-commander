# Agent Commander Event-Driven Architecture Proposal

## Executive Summary

This proposal outlines a comprehensive event-driven architecture for the Agent Commander system to provide real-time feedback during LLM executions, especially for long-running prompts (1-10 minutes) and iterative workflows. The system addresses the need for transparent user communication during complex execution chains, fallback scenarios, and stream processing.

## Architecture Overview Diagram

```mermaid
flowchart TB
    %% User Interface Layer
    subgraph UI ["🎨 User Interface Layer"]
        TUI["🖥️ TUI Interface"]
        Banner["📊 Banner Widget"]
        LogArea["📋 Log Area"]
        Status["🔄 Status Widget"]
    end
    
    %% Event System Layer  
    subgraph Events ["📡 Event System"]
        EventBus["🎯 Event Bus<br/>(Thread-Safe)"]
        EventQueue["📬 Event Queue"]
        EventWorker["⚙️ Background Worker"]
        Publisher[Event Publisher]
        Subscriber[Event Subscriber]
    end
    
    %% Orchestration Layer
    subgraph Orchestration ["🎯 Orchestration Layer"]
        RefinerOrch["🔍 Refiner Orchestrator"]
        ExecutorOrch["⚡ Executor Orchestrator"]
        StateManager["📊 State Manager<br/>(Thread-Safe)"]
        WaitScheduler["⏰ Wait Scheduler"]
    end
    
    %% Execution Layer
    subgraph Execution ["⚙️ Execution Layer"]
        SharedEngine["🚀 Shared LLM Engine<br/>(Stateless)"]
        ProcessManager["🔧 Process Manager"]
        CommandBuilder["🛠️ Command Builder"]
        ResponseHandler["📝 Response Handler"]
    end
    
    %% Configuration Layer
    subgraph Config ["📋 Configuration Layer"]
        ConfigManager[Config Manager]
        PromptsYAML["📄 prompts.yaml"]
        LLMsYAML["🤖 llms.yaml"]
        AgentsYAML["👥 agents.yaml"]
    end
    
    %% LLM Providers
    subgraph Providers ["🌐 LLM Providers"]
        Claude["🤖 Claude CLI"]
        Gemini["💎 Gemini CLI"]
    end
    
    %% Event Flow Connections (Green)
    SharedEngine -.->|Publishes Events| EventBus
    RefinerOrch -.->|Publishes Events| EventBus
    ExecutorOrch -.->|Publishes Events| EventBus
    WaitScheduler -.->|Publishes Events| EventBus
    StateManager -.->|Publishes Events| EventBus
    
    EventBus --> EventQueue
    EventQueue --> EventWorker
    
    EventWorker -.->|Real-time Updates| TUI
    EventWorker -.->|Real-time Updates| Banner
    EventWorker -.->|Real-time Updates| LogArea
    EventWorker -.->|Real-time Updates| Status
    
    %% Control Flow Connections (Blue)
    RefinerOrch -->|Executes| SharedEngine
    ExecutorOrch -->|Executes| SharedEngine
    ExecutorOrch -->|Schedules Waits| WaitScheduler
    
    SharedEngine -->|Manages Processes| ProcessManager
    SharedEngine -->|Session Continuity| SessionManager
    ProcessManager -->|Builds Commands| CommandBuilder
    ProcessManager -->|Handles Responses| ResponseHandler
    
    %% Configuration Connections (Orange)
    CommandBuilder -->|Loads Config| ConfigManager
    ResponseHandler -->|Loads Config| ConfigManager
    
    ProcessManager --> Claude
    ProcessManager --> Gemini
    
    %% State Management
    RefinerOrch --> StateManager
    ExecutorOrch --> StateManager
    StateManager --> EventBus

    %% Configuration Access
    ConfigManager --> PromptsYAML
    ConfigManager --> LLMsYAML
    ConfigManager --> AgentsYAML
    
    %% LLM Provider Connections (Red)
    ProcessManager -->|CLI Calls| Claude
    ProcessManager -->|CLI Calls| Gemini
    
    %% State Management (Purple)
    RefinerOrch <-->|State Sync| StateManager
    ExecutorOrch <-->|State Sync| StateManager
    
   
    class TUI,Banner,LogArea,Status uiLayer
    class EventBus,EventQueue,EventWorker,Publisher,Subscriber eventLayer
    class RefinerOrch,ExecutorOrch,StateManager,WaitScheduler orchLayer
    class SharedEngine,ProcessManager,CommandBuilder,ResponseHandler,SessionManager execLayer
    class ConfigManager,PromptsYAML,LLMsYAML,AgentsYAML configLayer
    class Claude,Gemini providerLayer
```

## Core Design Principles

### 1. Separation of Responsibilities
- **SharedLLMEngine**: Stateless, single LLM execution only
- **Orchestrators**: Handle complex workflows, fallbacks, iterations
- **Event System**: Decoupled real-time communication
- **State Manager**: Thread-safe centralized state

### 2. Event-Driven Communication
- **No Polling**: Push-based updates to UI components
- **Real-Time Feedback**: Immediate user notification of execution status
- **Thread-Safe**: Background event processing without blocking UI
- **Granular Events**: Specific events for each execution phase

### 3. Stream Processing Support
- **Delta Events**: Real-time streaming content display
- **Buffer Management**: Efficient handling of large streams
- **Error Recovery**: Robust stream error handling
- **Progress Tracking**: Visual feedback for long streams

## Event System Architecture

### Event Types and Data Structures

```python
from dataclasses import dataclass
from typing import Any, Dict, Optional
from enum import Enum
from datetime import datetime

class EventType(Enum):
    # LLM Engine Events
    LLM_CHAIN_START = "llm_chain_start"
    LLM_ATTEMPT_START = "llm_attempt_start"
    LLM_ATTEMPT_SUCCESS = "llm_attempt_success"
    LLM_ATTEMPT_FAILED = "llm_attempt_failed"
    LLM_FALLBACK_TRIGGERED = "llm_fallback_triggered"
    LLM_CHAIN_EXHAUSTED = "llm_chain_exhausted"
    
    # Stream Events
    STREAM_START = "stream_start"
    STREAM_DELTA = "stream_delta"
    STREAM_COMPLETE = "stream_complete"
    STREAM_ERROR = "stream_error"
    
    # Usage Limit Events
    USAGE_LIMIT_HIT = "usage_limit_hit"
    WAIT_START = "wait_start"
    WAIT_PROGRESS = "wait_progress"
    WAIT_COMPLETE = "wait_complete"
    
    # Execution Flow Events
    EXECUTION_START = "execution_start"
    EXECUTION_PROGRESS = "execution_progress"
    EXECUTION_COMPLETE = "execution_complete"
    EXECUTION_ERROR = "execution_error"
    
    # Iteration Events
    ITERATION_START = "iteration_start"
    ITERATION_COMPLETE = "iteration_complete"
    ITERATION_DISCOVERY = "iteration_discovery"

@dataclass
class Event:
    type: EventType
    timestamp: datetime
    data: Dict[str, Any]
    source: str  # "shared_engine", "orchestrator", "refiner", "executor"
    prompt_id: Optional[str] = None
    iteration_num: Optional[int] = None
```

### Event Bus Implementation

```python
import queue
import threading
from typing import Dict, List, Callable

class EventBus:
    """Thread-safe event bus for real-time communication"""
    
    def __init__(self):
        self._subscribers: Dict[EventType, List[Callable]] = {}
        self._lock = threading.Lock()
        self._event_queue = queue.Queue()
        self._running = False
        self._worker_thread = None
    
    def subscribe(self, event_type: EventType, callback: Callable[[Event], None]):
        """Subscribe to specific event types"""
        with self._lock:
            if event_type not in self._subscribers:
                self._subscribers[event_type] = []
            self._subscribers[event_type].append(callback)
    
    def publish(self, event: Event):
        """Publish event to all subscribers"""
        self._event_queue.put(event)
    
    def start_worker(self):
        """Start background worker thread for event processing"""
        self._running = True
        self._worker_thread = threading.Thread(target=self._process_events, daemon=True)
        self._worker_thread.start()
    
    def _process_events(self):
        """Background worker to process events"""
        while self._running:
            try:
                event = self._event_queue.get(timeout=0.1)
                with self._lock:
                    subscribers = self._subscribers.get(event.type, [])
                
                for callback in subscribers:
                    try:
                        callback(event)
                    except Exception as e:
                        print(f"Error in event callback: {e}")
                
            except queue.Empty:
                continue
```

## SharedLLMEngine - Stateless Execution

### Core Interface
```python
@dataclass
class ExecutionResult:
    success: bool
    content: str
    llm_used: str
    execution_time: float
    error_type: Optional[str] = None
    wait_required: bool = False
    reset_time: Optional[str] = None
    raw_output: str = ""
    command_executed: str = ""
    session_id: Optional[str] = None

class SharedLLMEngine:
    """Unified LLM execution engine with real-time event reporting"""
    
    def execute_llm_request(
        self,
        prompt: str,
        llm_ids: List[str],
        timeout: str = None,
        execution_mode: str = "single",
        caller_type: str = "executor",
        wait_on_limits: bool = False,
        session_id: str = None,
        output_format: str = "auto",
        prompt_id: str = None,
        iteration_num: int = None
    ) -> ExecutionResult:
        """Execute LLM request with real-time progress reporting"""
```

### Key Features
- **Single Responsibility**: Only executes one LLM call
- **Event Publishing**: Emits detailed progress events
- **Stream Support**: Real-time delta event publishing
- **Error Reporting**: Granular error classification and reporting

## Orchestration Layer

### Execution Orchestrator
```python
class ExecutionOrchestrator:
    """Coordinates complex execution workflows"""
    
    def __init__(self):
        self.engine = SharedLLMEngine()
        self.state_manager = StateManager()
        self.wait_scheduler = WaitScheduler()
    
    def execute_prompt(self, prompt_config):
        """Main entry point for prompt execution"""
        if prompt_config.edit.execution_scope == "iterative":
            return self._execute_iterative(prompt_config)
        else:
            return self._execute_single(prompt_config)
    
    def _execute_iterative(self, prompt_config):
        """Handle iterative execution with discovery and session continuity"""
        # Discovery phase
        iteration_config = prompt_config.edit.iteration_config
        total_iterations = self._discover_iterations(iteration_config)
        
        # Resume logic
        start_from = prompt_config.execution.current_num + 1
        
        # Execution loop with event publishing
        for i in range(start_from, total_iterations + 1):
            # Update global state
            self.state_manager.update_state(
                current_iteration=i,
                total_iterations=total_iterations,
                status=f"Processing iteration {i}/{total_iterations}"
            )
            
            # Execute with fallback chain
            result = self._execute_with_fallback(
                current_prompt, 
                prompt_config.agent_llms,
                session_id=self._get_session_id(prompt_config, i)
            )
            
            # Handle results and errors
            self._process_iteration_result(result, prompt_config, i)
```

### State Manager
```python
from dataclasses import dataclass
import threading
import copy

@dataclass
class ExecutionState:
    current_prompt_id: str = ""
    current_prompt_name: str = ""
    current_iteration: int = 0
    total_iterations: int = 0
    current_llm: str = ""
    current_phase: str = "Ready"
    execution_start_time: Optional[datetime] = None
    progress_message: str = ""
    last_stream_event: str = ""

class StateManager:
    """Thread-safe global state management"""
    
    def __init__(self):
        self._state = ExecutionState()
        self._lock = threading.Lock()
        self._observers = []
    
    def update_state(self, **kwargs):
        """Update state and notify observers"""
        with self._lock:
            for key, value in kwargs.items():
                setattr(self._state, key, value)
            
            # Publish state change event
            event_bus.publish(Event(
                type=EventType.STATE_CHANGE,
                timestamp=datetime.now(),
                data={"state": self.get_state()},
                source="state_manager"
            ))
    
    def get_state(self) -> ExecutionState:
        """Get thread-safe copy of current state"""
        with self._lock:
            return copy.deepcopy(self._state)
```

## TUI Integration - Event-Driven Widgets

### Log Area Widget
```python
class LogArea:
    """Real-time log area with event-driven updates"""
    
    def __init__(self, max_events: int = 100):
        self.events = deque(maxlen=max_events)
        self._subscribe_to_events()
    
    def _subscribe_to_events(self):
        """Subscribe to all relevant execution events"""
        event_types = [
            EventType.LLM_ATTEMPT_START,
            EventType.LLM_ATTEMPT_SUCCESS,
            EventType.LLM_ATTEMPT_FAILED,
            EventType.LLM_FALLBACK_TRIGGERED,
            EventType.STREAM_DELTA,
            EventType.USAGE_LIMIT_HIT,
            EventType.WAIT_PROGRESS,
            EventType.ITERATION_START,
        ]
        
        for event_type in event_types:
            event_bus.subscribe(event_type, self._handle_event)
    
    def _handle_event(self, event: Event):
        """Process and display events in real-time"""
        formatted_event = self._format_event(event)
        self.events.append(formatted_event)
        self._refresh_display()
    
    def _format_event(self, event: Event) -> Dict[str, Any]:
        """Format events for user-friendly display"""
        if event.type == EventType.LLM_ATTEMPT_START:
            return {
                "timestamp": event.timestamp.strftime("%H:%M:%S"),
                "message": f"🔄 Starting {event.data['llm_name']} (attempt {event.data['attempt_number']}/{event.data['total_attempts']})",
                "style": "cyan"
            }
        elif event.type == EventType.LLM_FALLBACK_TRIGGERED:
            return {
                "timestamp": event.timestamp.strftime("%H:%M:%S"),
                "message": f"🔀 Fallback: {event.data['from_llm']} → {event.data['to_llm']} ({event.data['reason']})",
                "style": "yellow"
            }
        # ... (more event formatting)
```

### Banner Widget
```python
class BannerWidget:
    """Real-time status banner with execution metrics"""
    
    def __init__(self):
        self.current_state = ExecutionState()
        self.stats = ExecutionStats()
        
        # Subscribe to state changes
        event_bus.subscribe(EventType.STATE_CHANGE, self._handle_state_change)
        event_bus.subscribe(EventType.LLM_ATTEMPT_SUCCESS, self._update_stats)
        event_bus.subscribe(EventType.LLM_ATTEMPT_FAILED, self._update_stats)
    
    def _handle_state_change(self, event: Event):
        """Update banner with current execution state"""
        self.current_state = event.data["state"]
        self._refresh_display()
    
    def get_display_content(self) -> Group:
        """Generate Rich display content with current metrics"""
        # Progress calculation
        if self.current_state.total_iterations > 0:
            progress = (self.current_state.current_iteration / self.current_state.total_iterations) * 100
        else:
            progress = 0
        
        # Create status table
        table = Table(show_header=False, expand=True)
        table.add_row("📋 Prompt:", self.current_state.current_prompt_name)
        table.add_row("📊 Progress:", f"{self.current_state.current_iteration}/{self.current_state.total_iterations} ({progress:.1f}%)")
        table.add_row("🤖 Current LLM:", self.current_state.current_llm)
        table.add_row("🔄 Phase:", self.current_state.current_phase)
        
        return Panel(table, title="🎯 Agent Commander Status")
```

## Benefits and Use Cases

### 1. Long-Running Execution Visibility
- **Progress Tracking**: Visual progress bars for iterative executions
- **Time Estimates**: Average execution time and remaining time predictions
- **Phase Indicators**: Clear indication of current execution phase

### 2. Fallback Chain Transparency
- **LLM Failures**: Immediate notification when an LLM fails
- **Fallback Visualization**: Clear indication of fallback chain progression
- **Error Classification**: Detailed error types (timeout, usage limit, API error)

### 3. Usage Limit Management
- **Wait Countdowns**: Visual countdown during usage limit waits
- **Reset Schedules**: Clear indication of when limits reset
- **Progress During Waits**: Periodic updates during long waits

### 4. Stream Processing
- **Real-Time Content**: Live display of streaming responses
- **Delta Visualization**: Incremental content updates
- **Stream Health**: Monitoring of stream connection status

### 5. Gemini Reliability Handling
- **Failure Patterns**: Track and display Gemini failure rates
- **Automatic Fallbacks**: Seamless fallback to alternative LLMs
- **Retry Logic**: Intelligent retry strategies for transient failures

## Implementation Phases

### Phase 1: Core Event System
1. Implement EventBus and Event classes
2. Create basic event publishing in SharedLLMEngine
3. Build simple TUI event subscribers

### Phase 2: Orchestration Integration
1. Implement ExecutionOrchestrator with event publishing
2. Add StateManager for centralized state
3. Create WaitScheduler for usage limit handling

### Phase 3: Advanced UI Features
1. Implement LogArea with real-time event display
2. Create BannerWidget with execution metrics
3. Add stream visualization and progress indicators

### Phase 4: Error Handling & Recovery
1. Implement comprehensive error classification
2. Add retry logic and fallback visualization
3. Create usage limit prediction and optimization

This architecture provides a robust, scalable solution for real-time LLM execution monitoring with excellent user experience for both quick and long-running operations.