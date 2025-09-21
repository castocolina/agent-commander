# Agent Commander Workflow Diagrams

## CRITICAL MERMAID SYNTAX REQUIREMENT

**⚠️ MANDATORY MERMAID FORMATTING RULE:**
ALL Mermaid diagram nodes and connections MUST use double quotes for text labels to ensure proper rendering:

```mermaid
flowchart TD
    A["Start Program"] --> B{"Check Arguments"}
    B -->|"--refiner-only or no flags"| C["Refiner Mode"]
    B -->|"--execute-only"| D["Skip to Executor"]
```

**CORRECT SYNTAX:**
- Nodes: `A["Node Label"]`, `B{"Decision Node"}`, `C("Process Node")`
- Connections: `A -->|"Connection Label"| B`
- Always use double quotes `"text"` never single quotes or no quotes

**WRONG SYNTAX (will cause rendering issues):**
- `A[Node Label]` ❌ (missing quotes)
- `A -->|Connection Label| B` ❌ (missing quotes)  
- `A['Node Label']` ❌ (single quotes)

This ensures compatibility across all Mermaid renderers and prevents diagram parsing failures.

---

## Refiner Flow

```mermaid
flowchart TD
    A["Start Program"] --> B{"Check Arguments"}
    B -->|"--refiner-only or no flags"| C["Refiner Mode"]
    B -->|"--execute-only"| D["Skip to Executor"]
    
    C --> E["Load prompts.yaml"]
    E --> F["Filter prompts with edit.status empty or 'to_refine'"]
    F --> G{"Any prompts to refine?"}
    G -->|"No"| H["End Refiner"]
    G -->|"Yes"| I["For each prompt to refine"]
    
    I --> J["Load refiner.yaml template"]
    J --> K["Replace {{user_problem}} with prompt.user_request"]
    K --> L["Select LLM from refiner.llms list"]
    L --> M["Build command using LLM capabilities"]
    M --> N["Execute refiner command"]
    
    N --> O{"Check response format"}
    O -->|"Valid YAML"| P["Parse refiner output"]
    O -->|"Invalid/Error"| Q["Log error and retry next LLM"]
    
    P --> R{"Response has questions?"}
    R -->|"Yes - incomplete: false"| S["Mark edit.complete = false"]
    R -->|"No - complete: true"| T["Mark edit.complete = true"]
    
    S --> U["Update prompt.edit with partial data"]
    T --> V["Update prompt.edit with complete data"]
    
    U --> W["Save updated prompts.yaml"]
    V --> W
    W --> X{"More prompts to process?"}
    X -->|"Yes"| I
    X -->|"No"| H
    
    Q --> Y{"More LLMs available?"}
    Y -->|"Yes"| L
    Y -->|"No"| Z["Mark as error and continue"]
    Z --> X
```

## Executor Flow

```mermaid
flowchart TD
    A["Start Executor"] --> B["Load prompts.yaml"]
    B --> C["Filter prompts: ready_to_go=true OR edit.complete=true"]
    C --> D{"Any prompts ready?"}
    D -->|"No"| E["End - Nothing to execute"]
    D -->|"Yes"| F["For each ready prompt"]
    
    F --> G["Load agent from agents.yaml using edit.agent_id"]
    G --> H{"Check execution_scope"}
    H -->|"single"| I["Execute once with draft_prompt"]
    H -->|"iterative"| J["Load iteration_config from edit section"]
    
    J --> K{"Check current_num for resume"}
    K -->|"current_num = 0"| L["Fresh start from iteration 1"]
    K -->|"current_num > 0"| M["Resume from current_num + 1"]
    
    L --> N["Process iteration discovery"]
    M --> N
    N --> O{"discovery_mode?"}
    O -->|"manual"| P["Use iteration_size as-is"]
    O -->|"folder_scan"| Q["Count subdirectories in parent_folder"]
    O -->|"auto"| R["Try pattern match, fallback to folder scan"]
    
    P --> S["Start iteration loop"]
    Q --> S
    R --> S
    S --> T["For iteration i (start_from to iteration_size)"]
    
    T --> U["Replace [X] patterns with iteration number i"]
    U --> V{"Claude and iteration > 1?"}
    V -->|"Yes"| W["Use session_id for continuity"]
    V -->|"No"| X["Fresh execution (no session)"]
    
    W --> Y["Execute with SharedLLMEngine"]
    X --> Y
    I --> Y
    
    Y --> Z["Get agent.llms list (primary + fallbacks)"]
    Z --> AA["For each LLM in agent"]
    AA --> BB["Check LLM capabilities and build command"]
    
    BB --> CC{"LLM supports internal fallback?"}
    CC -->|"Yes - Claude"| DD["Add --fallback parameter"]
    CC -->|"No - Gemini"| EE["Use external fallback logic"]
    
    DD --> FF["Execute command with timeout"]
    EE --> FF
    FF --> GG["Publish ExecutionStarted event"]
    GG --> HH{"Check execution result"}
    
    HH -->|"Success"| II["Parse response and publish ExecutionCompleted"]
    HH -->|"Usage Limit Error"| JJ["Extract reset time, publish LimitReached"]
    HH -->|"Timeout"| KK["Publish ExecutionTimeout, try next LLM"]
    HH -->|"Other Error"| LL["Publish ExecutionError, try next LLM"]
    
    JJ --> MM{"wait_on_limit enabled?"}
    MM -->|"Yes"| NN["Wait until reset time with progress events"]
    MM -->|"No"| KK
    NN --> FF
    
    II --> OO["Store session_id if Claude"]
    OO --> PP["Create execution run entry with metadata"]
    PP --> QQ["Update execution.current_num = i"]
    QQ --> RR["Save prompts.yaml"]
    
    KK --> SS{"More LLMs available?"}
    LL --> SS
    SS -->|"Yes"| AA
    SS -->|"No"| TT["Log execution failure"]
    
    RR --> UU{"More iterations remaining?"}
    UU -->|"Yes (iterative)"| T
    UU -->|"No"| VV["Mark execution.status = completed"]
    TT --> VV
    
    VV --> WW{"More prompts?"}
    WW -->|"Yes"| F
    WW -->|"No"| XX["Publish AllExecutionsCompleted event"]
    XX --> YY["End Executor"]
```

## Shared LLM Engine (SharedLLMEngine)

```mermaid
flowchart TD
    A["execute_llm_request() called"] --> B["Parse timeout string"]
    B --> C["Validate input parameters"]
    C --> D["Start LLM chain processing"]
    
    D --> E["For each LLM in llm_ids list"]
    E --> F["Load LLM config from llms.yaml"]
    F --> G["Determine optimal output format"]
    G --> H{"LLM supports JSON?"}
    
    H -->|"Yes and requested"| I["Use JSON format"]
    H -->|"No or not requested"| J["Use plain text format"]
    I --> K["Build command with capabilities"]
    J --> K
    
    K --> L{"Session continuity needed?"}
    L -->|"Yes (Claude, iteration 2+)"| M["Add --continue session_id"]
    L -->|"No"| N["Fresh execution"]
    
    M --> O["Execute subprocess with timeout"]
    N --> O
    O --> P["Monitor execution with events"]
    P --> Q{"Execution completed?"}
    
    Q -->|"Success"| R["Parse response by format"]
    Q -->|"Usage Limit"| S["Extract reset time using patterns"]
    Q -->|"Timeout"| T["Log timeout, try next LLM"]
    Q -->|"API Error"| U["Log error, try next LLM"]
    
    S --> V{"Caller type and wait_on_limits?"}
    V -->|"Executor + True"| W["Wait for usage limit reset"]
    V -->|"Refiner + False"| T
    W --> O
    
    R --> X["Return ExecutionResult with success"]
    T --> Y{"More LLMs in chain?"}
    U --> Y
    Y -->|"Yes"| E
    Y -->|"No"| Z["Return ExecutionResult with failure"]
    
    X --> AA["Log successful execution"]
    Z --> BB["Log chain exhaustion"]
```

## Event-Driven Architecture Flow

```mermaid
flowchart TD
    A["System Start"] --> B["Initialize EventBus"]
    B --> C["Start TUI Application"]
    C --> D["Initialize Widgets (Banner, LogArea, Status)"]
    D --> E["Subscribe widgets to relevant events"]
    
    E --> F["Start Refiner/Executor Orchestrator"]
    F --> G["Orchestrator publishes WorkflowStarted event"]
    G --> H["Widgets receive and update display"]
    
    H --> I["SharedLLMEngine executes prompts"]
    I --> J["Engine publishes ExecutionStarted event"]
    J --> K["LogArea displays 'Executing prompt...'"]
    K --> L["Banner updates active executions count"]
    
    L --> M{"Stream output available?"}
    M -->|"Yes"| N["Engine publishes ContentDelta events"]
    M -->|"No"| O["Wait for execution completion"]
    
    N --> P["LogArea accumulates and displays content"]
    P --> Q["Status widget shows progress"]
    Q --> O
    
    O --> R{"Execution result?"}
    R -->|"Success"| S["Publish ExecutionCompleted event"]
    R -->|"Usage Limit"| T["Publish LimitReached event"]
    R -->|"Error"| U["Publish ExecutionError event"]
    R -->|"Timeout"| V["Publish ExecutionTimeout event"]
    
    S --> W["Update widgets with success info"]
    T --> X["Show countdown timer until reset"]
    U --> Y["Display error details in LogArea"]
    V --> Z["Show timeout warning"]
    
    W --> AA{"More executions?"}
    X --> BB["WaitScheduler handles reset timing"]
    Y --> AA
    Z --> AA
    BB --> CC["Publish WaitCompleted when ready"]
    CC --> AA
    
    AA -->|"Yes"| I
    AA -->|"No"| DD["Publish WorkflowCompleted event"]
    DD --> EE["Final status display and cleanup"]
```

# Detailed Step-by-Step Process

## Refiner Process

### Phase 1: Initialization
1. **Parse Command Arguments**: Check for `--refine-only`, `--execute-only`, or no flags
2. **Load Configuration**: Read `prompts.yaml`, `refiner.yaml`, `llms.yaml`, `agents.yaml`
3. **Filter Target Prompts**: Find prompts where `edit.status` is empty or `"to_refine"`

### Phase 2: Prompt Processing
4. **Template Loading**: Load the strategic prompt template from `refiner.yaml`
5. **Variable Replacement**: Replace `{{user_problem}}` with `prompt.user_request`
6. **LLM Selection**: Choose first available LLM from `refiner.llms` list
7. **Command Construction**: Use shared command builder with LLM capabilities

### Phase 3: Execution & Response Handling
8. **Execute Command**: Run LLM with timeout and error handling
9. **Response Validation**: Check if response is valid YAML format
10. **Parse Output**: Extract `agent_id`, `agent_name`, `execution_scope`, `short_description`, `improved_request`, `draft_prompt`, `complete` flag
11. **Completeness Check**: Determine if refiner needs more information (questions present = incomplete)

### Phase 4: State Update
12. **Update Prompt**: Save refiner output to `prompt.edit` section
13. **Timestamp**: Record processing timestamp
14. **Persistence**: Write updated `prompts.yaml`
15. **Continuation**: Process next prompt or end

## Executor Process  

### Phase 1: Prompt Selection
1. **Load Ready Prompts**: Filter prompts with `ready_to_go=true` OR `edit.complete=true`
2. **Agent Resolution**: Load agent configuration using `edit.agent_id`
3. **Scope Determination**: Check `edit.execution_scope` (single vs iterative)

## Iterative Execution Deep Dive

### Phase 1: Iteration Discovery Process
1. **Configuration Loading**: Extract `iteration_config` from `edit` section
2. **Resume Logic**: Check `execution.current_num` to determine start point
3. **Discovery Strategy**: Based on `discovery_mode` setting:
   - **manual**: Use `iteration_size` explicitly (no filesystem validation)
   - **folder_scan**: Count subdirectories in `parent_folder`
   - **auto**: Try pattern matching first, fallback to folder scanning
4. **Validation**: Verify discovered iterations make sense (> 0, reasonable limit)

### Phase 2: Pattern Replacement Algorithm
5. **Placeholder Detection**: Find all `[X]` patterns in `draft_prompt` and `replaces_by_x`
6. **Iteration Loop**: For each iteration number (start_from to iteration_size):
   - Replace `[X]` in draft_prompt with current iteration number
   - Process each pattern in `replaces_by_x` list
   - Apply all replacements to create final prompt for iteration
7. **Path Validation**: Verify generated paths exist (unless `discovery_mode = "manual"`)

### Phase 3: Session Continuity Management (Claude Only)
8. **Session Creation**: First iteration creates new session
9. **Session Storage**: Store `session_id` in `execution.session_id` after successful iteration
10. **Session Continuation**: Iteration 2+ uses stored `session_id` with `--continue` flag
11. **Context Preservation**: Each iteration builds on previous conversation context
12. **Fallback Handling**: Session maintains even after internal Claude fallbacks

### Phase 4: Execution State Tracking
13. **Run Entries**: Each iteration creates entry in `execution.runs` array:
    ```yaml
    runs:
      - start: "2025-09-20T14:30:00Z"
        end: "2025-09-20T14:32:15Z"
        short_output_message: "Component 1 refactored successfully"
        command: "claude -p '...' --continue session_id"
        iteration_num: 1
        session_id: "abc123-def456"
    ```
14. **Progress Tracking**: Update `current_num` after each successful iteration
15. **Resume Capability**: System can restart from `current_num + 1` if interrupted
16. **Completion Status**: Mark `status = "completed"` when all iterations done

### Phase 5: Error Recovery Strategies
17. **Usage Limit Handling**: 
    - Extract reset time (dynamic for Claude, fixed for Gemini)
    - Wait with progress indicators if `wait_on_limits = True`
    - Retry same iteration after reset (don't increment counter)
18. **API Error Recovery**: Log error, continue to next iteration
19. **Timeout Recovery**: Try fallback LLM, then next iteration if all fail
20. **Session Recovery**: Maintain session even through errors and retries

### Phase 3: SharedLLMEngine Integration
21. **Unified Execution Interface**: Both refiner and executor use same engine
22. **Caller-Specific Behavior**:
    - **Refiner**: `wait_on_limits=False`, quick processing, no sessions
    - **Executor**: `wait_on_limits=True`, maintains sessions, waits for resets
23. **Timeout Handling**: Parse timeout strings (`"30s"`, `"1h30m"`, etc.)
24. **LLM Chain Processing**: Try each LLM until success or chain exhaustion
25. **Event Publishing**: Real-time events for TUI updates during execution

### Phase 4: Event-Driven Real-Time Updates
26. **ExecutionStarted**: Published when LLM execution begins
27. **ContentDelta**: Published for streaming responses (partial content)
28. **LimitReached**: Published when usage limits hit with reset time
29. **ExecutionCompleted**: Published with full results and metadata
30. **WaitProgress**: Published during usage limit countdown timers
31. **AllExecutionsCompleted**: Published when entire workflow finishes

### Phase 5: TUI Integration & User Experience
32. **Banner Widget**: Shows active executions, completion stats, time elapsed
33. **LogArea Widget**: Real-time execution logs, streaming content display
34. **Status Widget**: Current operation, wait timers, error alerts
35. **Resource Monitor**: CPU, memory, disk usage during intensive operations
36. **Interactive Controls**: Pause, resume, skip iterations (future enhancement)

## Advanced Execution Patterns

### Pattern 1: Component Refactoring Example
```yaml
iteration_config:
  parent_folder: "./src/components"
  pattern: "./src/components/widget"
  iteration_size: 0  # Auto-discover
  replaces_by_x:
    - "Widget [X]"
    - "./src/components/widget[X].svelte" 
    - "Component [X] Implementation"
  discovery_mode: "folder_scan"
```
**Result**: Executes on widget1/, widget2/, widget3/ with context-aware prompts

### Pattern 2: Book Unit Analysis Example  
```yaml
iteration_config:
  parent_folder: "./book/units"
  pattern: "./book/units/unit"
  iteration_size: 12  # Known chapters
  replaces_by_x:
    - "Unit [X] Analysis"
    - "./book/units/unit[X]/"
    - "Chapter [X] Content"
  discovery_mode: "manual"
```
**Result**: Analyzes chapters 1-12 with session continuity for context

### Pattern 3: Testing Suite Example
```yaml
iteration_config:
  parent_folder: "./tests"
  pattern: "./tests/test"
  iteration_size: 0  # Discover automatically
  replaces_by_x:
    - "Test Suite [X]"
    - "./tests/test[X].py"
    - "Module [X] Testing"
  discovery_mode: "auto"
```
**Result**: Runs tests with intelligent discovery and pattern matching

## Shared Components Integration

### SharedLLMEngine Interface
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
    session_id: str                # Claude session ID for continuity
```

### Command Builder Module
- **Dynamic Format Selection**: Automatically choose JSON/stream based on LLM capabilities
- **LLM Capability Detection**: Check `param_output_json`, `param_ouput_stream` flags
- **Parameter Assembly**: Build command with required flags, session continuity, fallback settings
- **Validation**: Ensure command compatibility with LLM limitations and requirements

### Response Handler Module  
- **Auto-Format Detection**: Identify JSON, stream, or plain text responses automatically
- **Error Pattern Matching**: Use LLM-specific `error_patterns` for precise detection
- **Delta Accumulation**: Handle streaming responses with incremental content building
- **Success Determination**: Check `is_error` flags, result objects, and completion signals

### Session Manager Module (Claude-Specific)
- **Per-Unit Execution**: Maintain conversation context across iterations using `--continue`
- **Session State Tracking**: Store and retrieve session IDs for continuity
- **Context Preservation**: Ensure conversation history flows between iterations
- **Session Recovery**: Handle fallbacks and errors while maintaining session integrity

### Event System Architecture
```python
class EventBus:
    """Central event distribution system for real-time communication"""
    
class ExecutionOrchestrator:
    """Manages workflow execution with event publishing"""
    
class WaitScheduler:
    """Handles usage limit waits with progress events"""
    
class StateManager:
    """Centralized state with event-driven updates"""
```

### Response Processing Pipeline
1. **Response Detection**: Auto-identify format (JSON/stream/text)
2. **Content Extraction**: Parse according to detected format
3. **Error Analysis**: Check for timeouts, limits, API errors
4. **Success Validation**: Verify completion and extract results
5. **Event Publishing**: Notify TUI components of status changes
6. **State Updates**: Persist execution metadata and progress

This enhanced architecture provides comprehensive iterative execution with resume capabilities, session continuity, real-time user feedback, and robust error handling for long-running LLM operations.