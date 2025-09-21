# TECHNICAL-SPECS.md

## Architecture Overview
- Modular Python CLI/TUI application for managing LLM agents (Claude, Gemini)
- Configuration via YAML files for agents, refiner, LLMs, and prompts
- Prompts tracked with status and execution metadata
- Comprehensive logging for all executions, prompts, responses, and errors
- Fallback and timeout strategies with session continuity support
- Rich/Textual-based TUI for real-time monitoring and control

## Core Components Architecture

### 1. Configuration Manager (`src/core/config/`)
- **ConfigLoader**: Unified YAML configuration loader with validation
- **ConfigValidator**: Schema validation for all configuration files
- **ConfigCache**: In-memory caching for performance optimization

### 2. Command Builder (`src/core/command/`)
- **CommandBuilder**: Base class for constructing LLM CLI commands based on YAML configuration
- **ClaudeCommandBuilder**: Claude-specific command construction with session continuity and format selection
- **GeminiCommandBuilder**: Gemini-specific command construction with format validation
- **CommandValidator**: Validates command parameters and LLM capability compatibility
- **FormatSelector**: Determines optimal output format based on LLM capabilities and request requirements

### 3. Execution Engine (`src/core/execution/`)
- **ExecutionManager**: Orchestrates prompt execution with fallback logic
- **ProcessManager**: Subprocess management for LLM CLI calls
- **SessionManager**: Manages Claude session continuity for per-unit execution
- **OutputParser**: Parses different output formats (JSON, text, partial JSON, stream)
- **SharedLLMEngine**: Unified execution engine for both refiner and executor with timeout handling

### 4. Response Handler (`src/core/response/`)
- **ResponseParser**: Auto-detects response format based on structure patterns:
  - Single JSON object (`type: "result"`) → Basic format
  - JSON array with 3+ elements → Verbose format  
  - Multiple JSON objects per line → Stream format
  - Stream objects with `content_block_delta` → Partial stream format
- **JsonHandler**: Handles basic and verbose JSON responses with `result` object validation
- **TextHandler**: Processes plain text responses and error pattern detection
- **StreamHandler**: Processes both complete stream JSON and partial stream with delta accumulation
- **ErrorDetector**: Identifies errors via `is_error: true`, `subtype: "error"`, and timeout patterns
- **FormatValidator**: Validates response format matches expected LLM capabilities
- **DeltaAccumulator**: Reconstructs complete text from `content_block_delta` fragments

### 5. TUI Interface (`src/tui/`)
- **MainInterface**: Primary TUI application using Rich/Textual with event-driven updates
- **BannerWidget**: Date/time, progress, stats display with real-time execution metrics
- **LogWidget**: Event logging and system monitoring with streaming content visualization
- **StatusWidget**: Real-time execution status with countdown timers and wait progress
- **ResourceMonitor**: System resource monitoring (CPU, RAM, disk) during intensive operations
- **EventSubscriber**: Base class for widgets subscribing to system events

### 6. Event System (`src/core/events/`)
- **EventBus**: Central event distribution system for real-time component communication
- **EventPublisher**: Interface for components that publish events
- **EventSubscriber**: Interface for components that consume events
- **ExecutionEvents**: Event types for LLM execution lifecycle (Started, Completed, Error, Timeout)
- **StreamEvents**: Real-time content streaming events (ContentDelta, StreamCompleted)
- **SystemEvents**: Application lifecycle events (WorkflowStarted, AllCompleted, WaitProgress)

### 7. Orchestration Layer (`src/core/orchestration/`)
- **ExecutionOrchestrator**: High-level workflow management with event publishing
- **WaitScheduler**: Usage limit countdown management with progress events
- **StateManager**: Centralized application state with event-driven updates
- **SessionTracker**: Claude session management across iterations
- **ProgressTracker**: Real-time execution progress monitoring and reporting

### 8. Logging System (`src/core/logging/`)
- **LogManager**: Centralized logging configuration
- **ExecutionLogger**: Logs all LLM executions and responses
- **EventLogger**: System events and state changes
- **ErrorLogger**: Error tracking and analysis
- **WaitLogger**: Tracks usage limit waits and reset times

## Data Flow Architecture

```
[User Request] → [Refiner] → [ConfigManager] → [CommandBuilder] 
     ↓                                                    ↓
[TUI Interface] ← [ResponseHandler] ← [ExecutionEngine] ← [ProcessManager]
     ↓                    ↓                    ↓
[LogSystem] ← [OutputParser] ← [SessionManager] ← [LLM CLI Process]
                    ↓                    ↓
              [ErrorDetector] → [UsageLimitManager] → [WaitScheduler]
```

## Event-Driven Architecture

```
[EventBus] (Central Hub)
    ↓
[ExecutionOrchestrator] → publishes ExecutionStarted, ExecutionCompleted
    ↓
[SharedLLMEngine] → publishes ContentDelta, LimitReached, StreamCompleted
    ↓
[WaitScheduler] → publishes WaitProgress, WaitCompleted
    ↓
[TUI Widgets] → subscribe to relevant events for real-time updates
    ↓
[StateManager] → maintains centralized state with event-driven updates
```

## Real-Time Communication Flow

1. **Execution Start**: Orchestrator publishes `ExecutionStarted` event
2. **Stream Processing**: SharedLLMEngine publishes `ContentDelta` events for live content
3. **Progress Updates**: Widgets update displays based on received events
4. **Error Handling**: Error events trigger appropriate UI notifications
5. **Wait Management**: Usage limit events trigger countdown timers
6. **Completion**: Final events update completion statistics and logs

## Session Continuity (Claude Only)
- **Per-unit Execution**: Uses `--continue` flag to maintain conversation context
- **Session State**: Tracks active sessions per execution scope
- **Context Preservation**: Maintains conversation history across multiple units
- **Fallback Handling**: Session continues even after internal Claude fallbacks

## Output Processing Pipeline

### Claude Output Detection & Parsing:

**Format Detection Logic**:
1. **Basic JSON**: Single JSON object with `type: "result"` field
2. **Verbose JSON**: JSON array containing system, assistant, and result objects
3. **Stream JSON**: Multiple complete JSON objects separated by newlines
4. **Partial Stream JSON**: Stream format with `stream_event` objects containing `content_block_delta`

**Parsing Strategy**:
- **Line-by-line parsing**: Handle stream formats by processing each JSON object separately
- **Delta accumulation**: Collect `text_delta` fragments from `content_block_delta` events
- **Result extraction**: Always look for final `type: "result"` object for execution status
- **Error detection**: Check `is_error: true` and `subtype: "error"` in result objects

**Response Success Determination**:
- Success: `type: "result"`, `subtype: "success"`, `is_error: false`
- Error: `type: "result"`, `subtype: "error"`, `is_error: true` 
- Claude Timeout: Plain text containing "Time reach window"
- Claude Usage Limit: Plain text containing "5-hour limit reached ∙ resets" + time pattern
- Gemini Usage Limit: Plain text matching "reached.*usage limit"

### Gemini Output Types:
1. **JSON Response**: Complete structured output only
2. **Plain Text**: Error messages and fallbacks
3. **Usage Limit Error**: "reached.*usage limit" with 12 AM reset expectation

## File Structure
```
src/
├── main.py                          # Application entry point
├── core/
│   ├── config/
│   │   ├── __init__.py
│   │   ├── config_loader.py         # YAML configuration loading
│   │   ├── config_validator.py      # Schema validation
│   │   └── config_cache.py          # Configuration caching
│   ├── command/
│   │   ├── __init__.py
│   │   ├── command_builder.py       # Base command builder
│   │   ├── claude_commands.py       # Claude-specific commands
│   │   ├── gemini_commands.py       # Gemini-specific commands
│   │   └── command_validator.py     # Command validation
│   ├── execution/
│   │   ├── __init__.py
│   │   ├── execution_manager.py     # Main execution orchestrator
│   │   ├── process_manager.py       # Subprocess management
│   │   ├── session_manager.py       # Session continuity
│   │   └── output_parser.py         # Output parsing logic
│   ├── response/
│   │   ├── __init__.py
│   │   ├── response_parser.py       # Response type detection
│   │   ├── json_handler.py          # JSON processing
│   │   ├── text_handler.py          # Text processing
│   │   ├── stream_handler.py        # Stream processing
│   │   └── error_detector.py        # Error detection
│   ├── events/
│   │   ├── __init__.py
│   │   ├── event_bus.py             # Central event distribution
│   │   ├── event_publisher.py       # Event publishing interface
│   │   ├── event_subscriber.py      # Event subscription interface
│   │   ├── execution_events.py      # LLM execution events
│   │   ├── stream_events.py         # Stream processing events
│   │   └── system_events.py         # Application lifecycle events
│   ├── orchestration/
│   │   ├── __init__.py
│   │   ├── execution_orchestrator.py # High-level workflow management
│   │   ├── wait_scheduler.py        # Usage limit countdown management
│   │   ├── state_manager.py         # Centralized state management
│   │   ├── session_tracker.py       # Claude session tracking
│   │   └── progress_tracker.py      # Real-time progress monitoring
│   └── logging/
│       ├── __init__.py
│       ├── log_manager.py           # Logging configuration
│       ├── execution_logger.py      # Execution logging
│       ├── event_logger.py          # Event logging
│       └── error_logger.py          # Error logging
├── tui/
│   ├── __init__.py
│   ├── main_interface.py            # Main TUI application
│   ├── widgets/
│   │   ├── __init__.py
│   │   ├── banner.py                # Banner widget with real-time metrics
│   │   ├── log_area.py              # Log area widget with streaming content
│   │   ├── status.py                # Status widget with countdown timers
│   │   ├── resource_monitor.py      # Resource monitoring widget
│   │   └── event_subscriber.py      # Base event subscriber for widgets
│   └── utils/
│       ├── __init__.py
│       └── tui_helpers.py           # TUI utility functions
└── config/
    ├── agents.yaml                  # Agent definitions
    ├── llms.yaml                    # LLM configurations
    ├── prompts.yaml                 # Prompt definitions
    ├── settings.yaml                # Global settings
    └── refiner.yaml              # Refiner configuration

tests/
├── __init__.py
├── unit/                            # Unit tests (mandatory for each module)
│   ├── test_config/
│   ├── test_command/
│   ├── test_execution/
│   ├── test_response/
│   └── test_logging/
├── integration/                     # Integration tests (mandatory for workflows)
│   ├── test_llm_integration.py
│   ├── test_session_continuity.py
│   └── test_fallback_logic.py
└── tui/                            # TUI tests
    ├── test_widgets.py
    └── test_interface.py

logs/                               # Application logs
├── execution.log                   # Execution history
├── error.log                      # Error tracking
└── system.log                     # System events
```

## Testing Requirements (Mandatory)

### Phase 1: Configuration & Command Building
- Unit tests for all configuration loading and validation
- Command builder tests with mock YAML configurations
- Schema validation tests for all YAML structures

### Phase 2: Execution & Response Handling
- Process manager tests with mock subprocess calls
- Response parser tests with sample Claude/Gemini outputs
- Session continuity tests for per-unit execution

### Phase 3: TUI Integration
- Widget tests for banner, log area, status displays
- Integration tests for TUI responsiveness
- Resource monitoring accuracy tests

### Phase 4: End-to-End Testing
- Complete workflow tests from prompt to execution
- Fallback scenario testing
- Error handling and recovery tests
- Event system integration tests
- Real-time UI responsiveness tests
- Long-running execution scenarios (1-10 minute operations)

### Phase 5: Performance and Stress Testing
- Multiple concurrent executions
- Memory usage during large iterations
- Event bus performance under load
- TUI responsiveness during intensive operations
- Session management under error conditions

## Timeout Precedence
1. Prompt-specific timeout (highest priority)
2. Agent-specific timeout
3. Global default timeout (2 hours)

## LLM Integration Specifications

### Claude Integration
- **Session Continuity**: `--continue` flag for per-unit execution
- **Internal Fallback**: `--fallback-model` support
- **Output Formats**: 
  - Plain text (default)
  - JSON (`--output-format json`)
  - Streaming JSON (`--output-format stream-json --verbose --include-partial-messages`)
- **Error Detection**: 
  - Time limits: "5-hour limit reached ∙ resets" with reset time extraction
  - Window timeout: "Time reach window" 
  - API rate limits and generic API errors
- **Special Handling**: Partial JSON buffering, stream processing
- **Usage Limit Reset**: Dynamic time extraction from error message (e.g., "1am", "5pm")

### Gemini Integration  
- **No Session Continuity**: Each execution is independent
- **External Fallback**: Refiner handles model switching
- **Output Format**: Plain text only (current limitation)
- **Error Detection**:
  - Usage limits: "reached.*usage limit" pattern matching
  - Rate limits: "rate limit" detection
- **Usage Limit Reset**: Fixed at midnight (12:00:00 AM)
- **Limitation**: No JSON or streaming support

### Dynamic Output Format Selection
The system automatically determines output format based on LLM capabilities defined in `llms.yaml`:

**Command Construction Logic**:
1. Check if LLM supports JSON output (`param_output_json` property)
2. Check if streaming is requested and supported (`param_ouput_stream` property)
3. Fall back to plain text if JSON not supported
4. Apply appropriate command flags based on LLM capabilities

**Response Handler Selection**:
- **TextHandler**: Default for all plain text responses
- **JsonHandler**: Activated when `param_output_json` is available and used
- **StreamHandler**: Activated when `param_ouput_stream` is available and used
- **Automatic Detection**: Response parser identifies format and routes to appropriate handler

## Shared LLM Engine Specification

### SharedLLMEngine Interface

**Purpose**: Unified execution engine used by both Refiner and Executor processes for consistent LLM interaction, timeout handling, and error management.

**Input Parameters**:
```python
execute_llm_request(
    prompt: str,                    # The prompt text to execute
    llm_ids: List[str],            # List of LLM IDs from llms.yaml (fallback chain)
    timeout: str = None,           # "30s", "15m", "1h", "1h10m20s", defaults to settings.yaml
    execution_mode: str,           # "single" or "iterative"
    caller_type: str,              # "refiner" or "executor"
    wait_on_limits: bool = False,  # If True (executor), wait for usage limit resets
    session_id: str = None,        # Claude session continuity (iteration 2+ only)
    output_format: str = "auto"    # "json", "stream", "text", "auto" (based on LLM caps)
) -> ExecutionResult
```

**Timeout Format Parser**:
- **Supported Formats**: `30s`, `15m`, `2h`, `1h30m45s`, `90m`, `3600s`
- **Default Source**: `src/config/settings.yaml` → `global.timeout` if not provided
- **Precedence**: Parameter > Prompt-specific > Agent-specific > Global default

**Execution Flow**:
1. **Timeout Resolution**: Parse timeout string, fallback to settings.yaml if not provided
2. **LLM Chain Processing**: Try each LLM in `llm_ids` list until success or exhaustion
3. **Command Building**: Use LLM capabilities to construct optimal command
4. **Execution**: Subprocess with timeout enforcement
5. **Error Handling**: Usage limits, timeouts, API errors
6. **Wait Logic**: Executor waits for resets, Refiner continues with next LLM

**Return Object**:
```python
@dataclass
class ExecutionResult:
    success: bool
    content: str                   # Parsed response content
    llm_used: str                  # Which LLM succeeded
    execution_time: float          # Duration in seconds
    error_type: str                # "timeout", "usage_limit", "api_error", None
    wait_required: bool            # If usage limit hit and wait_on_limits=False
    reset_time: str                # When usage resets (for wait scheduling)
    raw_output: str                # Complete LLM output
    command_executed: str          # Full command that was run
    session_id: str                # Claude session ID for continuity (if applicable)
```

**Error Handling Strategy**:
- **Usage Limits**: 
  - Refiner: Continue to next LLM immediately 
  - Executor: Wait if `wait_on_limits=True`, otherwise return with `wait_required=True`
- **Timeouts**: Try next LLM in chain, log timeout event
- **API Errors**: Try next LLM, log error details
- **Chain Exhausted**: Return failure with last error details

**Caller-Specific Behavior**:
- **Refiner**: `wait_on_limits=False`, never waits, processes quickly
- **Executor**: `wait_on_limits=True`, waits for resets, maintains sessions

**Claude Session Management**:
- **Session ID**: Only provided for iteration 2+ to maintain conversation context
- **Single Execution**: No session continuity, each execution independent
- **Iterative Execution**: 
  - Iteration 1: Fresh session (no session_id provided)
  - Iteration 2+: Use `-c` flag with stored session_id for context continuity
- **Session Storage**: Store session_id in `prompts.yaml` → `execution.session_id`
- **Future Enhancement**: Individual session tracking per user/prompt to prevent cross-contamination

## Iteration Configuration Specification

**Purpose**: Define how iterative executions should discover and process multiple targets.

**Configuration Fields** (in `prompts.yaml` → `edit.iteration_config`):
```yaml
iteration_config:
  parent_folder: "./src/components"           # Root path for iteration discovery
  pattern: "./src/components/component"       # Base pattern (without [X] suffix)  
  iteration_size: 5                           # Number of iterations (if known)
  replaces_by_x:                              # Text replacement patterns
    - "Component [X]"                         # Becomes "Component 1", "Component 2"
    - "./src/components/component[X]/"        # Becomes "./src/components/component1/"
    - "Unit [X] Analysis"                     # Becomes "Unit 1 Analysis"
  discovery_mode: "auto"                      # "auto", "manual", "folder_scan"
```

**Discovery Modes**:
- **auto**: Use `iteration_size` if > 0, otherwise scan `parent_folder` for matches
- **manual**: Use exact `iteration_size`, no filesystem scanning
- **folder_scan**: Discover by counting subdirectories in `parent_folder`

**Replacement Processing**:
1. **Pattern Recognition**: Find `[X]` placeholders in `draft_prompt` and `replaces_by_x`
2. **Iteration Generation**: Create queue of executions (1 to `iteration_size`)
3. **Text Substitution**: Replace all `[X]` with current iteration number
4. **Path Validation**: Verify generated paths exist (if `discovery_mode` != "manual")

## Execution Flow Specification

### Single Execution Flow
```python
def execute_single_prompt(prompt_config):
    """Execute a single prompt and store result"""
    1. Load draft_prompt from edit section
    2. Execute using SharedLLMEngine with agent's LLMs
    3. Parse response and handle errors/timeouts
    4. Create execution run entry:
       - start: timestamp
       - end: timestamp  
       - short_output_message: brief result summary
       - command: full command executed
       - iteration_num: null (not applicable)
    5. Append run to execution.runs array
    6. Update execution metadata (status, last_execution_end)
    7. Save prompts.yaml
```

### Iterative Execution Flow
```python
def execute_iterative_prompt(prompt_config):
    """Execute iterative prompt with discovery and replacement"""
    
    # Phase 1: Iteration Discovery
    iteration_config = prompt_config.edit.iteration_config
    
    if iteration_config.iteration_size > 0:
        # Size provided explicitly
        total_iterations = iteration_config.iteration_size
    else:
        # Discover iterations based on discovery_mode
        if discovery_mode == "folder_scan":
            total_iterations = count_subdirectories(iteration_config.parent_folder)
        elif discovery_mode == "pattern_match":
            total_iterations = find_pattern_matches(iteration_config.pattern)
        elif discovery_mode == "auto":
            # Try pattern_match first, fallback to folder_scan
            total_iterations = discover_automatically(iteration_config)
    
    # Phase 2: Resume Logic  
    current_iteration = prompt_config.execution.current_num
    if current_iteration == 0:
        # Fresh start
        start_from = 1
    else:
        # Resume from where we left off
        start_from = current_iteration + 1
    
    # Phase 3: Iteration Execution Loop
    for i in range(start_from, total_iterations + 1):
        # Text replacement for current iteration
        current_prompt = replace_iteration_placeholders(
            draft_prompt=prompt_config.edit.draft_prompt,
            replaces_by_x=iteration_config.replaces_by_x,
            iteration_number=i
        )
        
        # Session continuity for Claude (iteration 2+)
        session_id = None
        if i > 1 and is_claude_agent(prompt_config.edit.agent_id):
            session_id = prompt_config.execution.session_id
        
        # Execute current iteration
        result = execute_with_shared_engine(
            prompt=current_prompt,
            llm_ids=get_agent_llms(prompt_config.edit.agent_id),
            session_id=session_id,
            iteration_number=i
        )
        
        # Store session_id for next iteration (Claude only)
        if result.session_id and is_claude_agent(prompt_config.edit.agent_id):
            prompt_config.execution.session_id = result.session_id
        
        # Create execution run entry
        run_entry = {
            "start": result.start_time,
            "end": result.end_time,
            "short_output_message": truncate(result.content, 200),
            "command": result.command_executed,
            "iteration_num": i,
            "session_id": result.session_id if result.session_id else ""
        }
        
        # Append to runs and update metadata
        prompt_config.execution.runs.append(run_entry)
        prompt_config.execution.current_num = i
        prompt_config.execution.last_execution_end = result.end_time
        
        # Save progress after each iteration
        save_prompts_yaml(prompt_config)
        
        # Handle execution errors
        if not result.success:
            if result.error_type == "usage_limit" and result.wait_required:
                # Wait for reset and continue
                wait_until_reset(result.reset_time)
                # Retry same iteration (don't increment i)
                i -= 1
                continue
            else:
                # Other errors - log and continue to next iteration
                log_execution_error(result, i)
                continue
    
    # Mark execution as completed
    prompt_config.execution.status = "completed"
    save_prompts_yaml(prompt_config)
```

### Text Replacement Logic
```python
def replace_iteration_placeholders(draft_prompt, replaces_by_x, iteration_number):
    """Replace all [X] placeholders with current iteration number"""
    
    # Start with the draft prompt
    result_prompt = draft_prompt
    
    # Replace [X] in the prompt itself
    result_prompt = result_prompt.replace("[X]", str(iteration_number))
    
    # Process each replacement pattern
    for pattern in replaces_by_x:
        # Create the replacement text
        replaced_text = pattern.replace("[X]", str(iteration_number))
        
        # Find the original pattern in the prompt and replace it
        original_pattern = pattern  # Keep [X] as placeholder in prompt
        result_prompt = result_prompt.replace(original_pattern, replaced_text)
    
    return result_prompt
    
    # Examples:
    # draft_prompt: "Analyze Component [X] in ./src/components/component[X]/"
    # replaces_by_x: ["Component [X]", "./src/components/component[X]/"]
    # iteration_number: 3
    # result: "Analyze Component 3 in ./src/components/component3/"
```

### Iteration Discovery Algorithms
```python
def count_subdirectories(parent_folder):
    """Count direct subdirectories matching expected pattern"""
    import os
    subdirs = [d for d in os.listdir(parent_folder) 
              if os.path.isdir(os.path.join(parent_folder, d))]
    return len(subdirs)

def find_pattern_matches(pattern):
    """Find files/folders matching pattern with numbers"""
    import glob
    # Convert pattern[X] to pattern* for glob
    glob_pattern = pattern.replace("[X]", "*")
    matches = glob.glob(glob_pattern)
    return len(matches)

def discover_automatically(iteration_config):
    """Auto-discover iteration count using multiple strategies"""
    
    # Strategy 1: Pattern matching
    if iteration_config.pattern:
        count = find_pattern_matches(iteration_config.pattern)
        if count > 0:
            return count
    
    # Strategy 2: Folder scanning
    if iteration_config.parent_folder:
        count = count_subdirectories(iteration_config.parent_folder)
        if count > 0:
            return count
    
    # Strategy 3: Explicit numbering scan
    # Look for numbered items (1, 2, 3, etc.) in parent folder
    numbered_items = find_numbered_items(iteration_config.parent_folder)
    if numbered_items > 0:
        return numbered_items
    
    # Default fallback
    return 1
```

### Practical Execution Examples

#### Example 1: Single Execution
```yaml
# prompts.yaml entry
- id: "SINGLE_TASK"
  name: "Fix Navigation Bug"
  user_request: "Fix the navigation menu alignment issue"
  ready_to_go: true
  edit:
    execution_scope: "single"
    draft_prompt: "Fix the navigation alignment issue in the header component"
    agent_id: "VD04"
  execution:
    runs: []  # Will contain one entry after execution
```

**Execution Result**:
```yaml
execution:
  status: "completed"
  current_num: 0  # Not applicable for single
  runs:
    - start: "2025-09-20T14:30:00Z"
      end: "2025-09-20T14:32:15Z"  
      short_output_message: "Fixed CSS flexbox alignment in header.svelte"
      command: "claude -p 'Fix the navigation alignment issue...' --output-format json"
      iteration_num: null
```

#### Example 2: Iterative Execution - Known Size
```yaml
- id: "UNIT_ANALYSIS"
  name: "Analyze Book Units"  
  user_request: "Analyze each unit for content completeness"
  edit:
    execution_scope: "iterative"
    draft_prompt: "Analyze Unit [X] for content completeness in ./book/unit[X]/"
    agent_id: "EE01"
    iteration_config:
      parent_folder: "./book"
      pattern: "./book/unit"
      iteration_size: 12  # Known size
      replaces_by_x:
        - "Unit [X]"
        - "./book/unit[X]/"
      discovery_mode: "manual"
  execution:
    current_num: 0  # Will track progress
    runs: []  # Will contain 12 entries
```

**Execution Progress** (after 3 iterations):
```yaml
execution:
  status: "running"
  current_num: 3
  session_id: "abc123-def456-789"  # Claude session for continuity
  runs:
    - start: "2025-09-20T15:00:00Z"
      end: "2025-09-20T15:05:30Z"
      short_output_message: "Unit 1 analysis complete - 85% content coverage"
      command: "claude -p 'Analyze Unit 1 for content completeness...' -c"
      iteration_num: 1
    - start: "2025-09-20T15:05:35Z" 
      end: "2025-09-20T15:11:20Z"
      short_output_message: "Unit 2 analysis complete - 92% content coverage"
      command: "claude -p 'Analyze Unit 2 for content completeness...' -c abc123-def456-789"
      iteration_num: 2
    - start: "2025-09-20T15:11:25Z"
      end: "2025-09-20T15:17:10Z"  
      short_output_message: "Unit 3 analysis complete - 78% content coverage"
      command: "claude -p 'Analyze Unit 3 for content completeness...' -c abc123-def456-789"
      iteration_num: 3
```

#### Example 3: Iterative Execution - Auto Discovery
```yaml
- id: "COMPONENT_REFACTOR"
  name: "Refactor Components"
  edit:
    execution_scope: "iterative"
    draft_prompt: "Refactor Component [X] to use Svelte 5 runes in ./src/components/widget[X].svelte"
    iteration_config:
      parent_folder: "./src/components"
      pattern: "./src/components/widget"
      iteration_size: 0  # Will be auto-discovered
      replaces_by_x:
        - "Component [X]"
        - "./src/components/widget[X].svelte"
      discovery_mode: "folder_scan"
```

**Discovery Process**:
1. Scan `./src/components` for subdirectories
2. Find: `widget1/`, `widget2/`, `widget3/`, `widget4/`
3. Set `iteration_size = 4`
4. Execute 4 iterations with replacements:
   - "Component 1" → "./src/components/widget1.svelte"
   - "Component 2" → "./src/components/widget2.svelte" 
   - etc.

### Resume Functionality
If execution is interrupted (usage limits, errors, manual stop):

```python
# Resume logic in executor
if execution.current_num > 0:
    print(f"Resuming from iteration {execution.current_num + 1}")
    start_iteration = execution.current_num + 1
else:
    start_iteration = 1

# Continue from where we left off, maintaining session continuity
```

This architecture provides robust iteration handling with automatic discovery, progress tracking, session continuity, and resume capabilities.

**Examples**:
```yaml
# Example 1: Folder-based iteration
iteration_config:
  parent_folder: "./src/book"
  pattern: "./src/book/folder"
  iteration_size: 0                    # Will be discovered automatically
  replaces_by_x:
    - "Folder [X]"
    - "./src/book/folder[X]/"
  discovery_mode: "folder_scan"        # Count subdirs: folder1/, folder2/, etc.

# Example 2: Unit-based iteration  
iteration_config:
  parent_folder: "./units"
  pattern: "./units/unit"
  iteration_size: 12                   # Manually specified
  replaces_by_x:
    - "Unit [X]"
    - "./units/unit[X]/"
    - "Unit [X] Implementation"
  discovery_mode: "manual"             # Use exact count: 1-12

# Example 3: Component-based iteration
iteration_config:
  parent_folder: "./src/components" 
  pattern: "./src/components/widget"
  iteration_size: 0                    # Auto-discover
  replaces_by_x:
    - "Widget [X]"
    - "./src/components/widget[X].svelte"
  discovery_mode: "auto"               # Try iteration_size first, then scan
```

## Advanced Iteration Discovery and Resume Functionality

### Iteration Discovery Strategies

**Discovery Modes Deep Dive**:
1. **manual**: Uses exact `iteration_size` with no validation
   - Best for known quantities (e.g., book chapters, predetermined units)
   - No filesystem operations, fastest execution
   - Assumes all iterations are valid

2. **folder_scan**: Counts subdirectories in `parent_folder`
   - Ideal for component/module iteration
   - Validates existence before execution
   - Pattern: `parent_folder/item1/`, `parent_folder/item2/`, etc.

3. **auto**: Intelligent discovery with fallbacks
   - Try pattern matching first using `pattern` field
   - Fallback to folder scanning if pattern yields no results
   - Fallback to manual mode with `iteration_size` if both fail
   - Most flexible but potentially slower

### Resume Logic and State Management

**Current State Tracking**:
```yaml
execution:
  status: "running" | "completed" | "failed" | "paused"
  current_num: 3              # Last completed iteration
  total_iterations: 12        # Total discovered/configured iterations
  session_id: "abc123"        # Claude session for continuity
  last_execution_end: "2025-09-20T15:17:10Z"
  runs: []                    # Array of execution run entries
```

**Resume Process**:
1. **State Detection**: Check `current_num` value on startup
2. **Resume Point**: Start from `current_num + 1` if > 0
3. **Session Continuity**: Use stored `session_id` for Claude iterations
4. **Progress Preservation**: All previous runs remain in `runs` array
5. **Error Recovery**: Skip failed iterations or retry based on configuration

### Advanced Pattern Replacement

**Multi-Level Replacement System**:
```yaml
replaces_by_x:
  - "Component [X]"                    # Simple text replacement
  - "./src/components/widget[X]/"      # Path replacement
  - "Unit [X] Implementation"          # Context replacement
  - "Test Suite [X] - Version 2.0"    # Complex replacement patterns
```

**Replacement Algorithm**:
1. **Global Scan**: Find all `[X]` patterns in `draft_prompt`
2. **Pattern Processing**: Apply each `replaces_by_x` pattern sequentially
3. **Number Substitution**: Replace all `[X]` with current iteration number
4. **Validation**: Verify paths exist if applicable (unless `discovery_mode = "manual"`)

### Error Handling and Recovery Patterns

**Usage Limit Recovery**:
```python
# Enhanced error recovery logic
if result.error_type == "usage_limit":
    if caller_type == "executor" and wait_on_limits:
        # Wait with progress events for user feedback
        wait_with_progress_updates(result.reset_time)
        # Retry same iteration (don't increment counter)
        retry_current_iteration()
    else:
        # Refiner or no-wait mode: try next LLM immediately
        try_next_llm_in_chain()
```

**Session Recovery for Claude**:
```python
# Maintain session even through errors
if result.session_id and is_claude_agent:
    # Store session for next iteration even if current failed
    prompt_config.execution.session_id = result.session_id
    # Next iteration will use --continue with this session
```

**Iteration Skip Logic**:
```python
# Future enhancement: Skip problematic iterations
if consecutive_failures > threshold:
    log_iteration_skip(current_iteration, error_details)
    mark_iteration_skipped(current_iteration)
    continue_to_next_iteration()
```
