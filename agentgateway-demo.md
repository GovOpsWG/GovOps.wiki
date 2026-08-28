# Design Document: GovOps Kernel Integration for AgentGateway

## Overview

This design integrates GovOps' capability framework into AgentGateway by making AgentGateway's **own runtime decisions** observable to governance systems in real-time. The kernel interface exposes a stream of events representing what AgentGateway itself decides and does—routing decisions, authorization decisions, resource access, and capability invocations—enabling governance systems to monitor AgentGateway's behavior as it happens.

**What Gets Observed**: AgentGateway's own runtime behavior:
- **Routing Decisions**: Which MCP server AgentGateway routes a request to
- **Authorization Decisions**: What authorization checks AgentGateway performs and their outcomes
- **Resource Access**: What resources AgentGateway accesses (files, APIs, databases)
- **Capability Invocations**: What capabilities AgentGateway exercises during execution
- **Connection Events**: WebSocket connections, session lifecycle, client interactions

**Platform-Level Event Collection**: The design uses Linux-specific adapters to capture AgentGateway's runtime behavior at the operating system level:
- **Linux**: eBPF, Tetragon, Cilium, auditd for system call tracing, network events, and security audit logs

These adapters observe AgentGateway's own process activity (file access, network calls, process spawns) and translate them into normalized event streams that governance systems can consume.

**Platform Support**: Initial implementation targets Linux only. macOS and Windows adapters are planned for future releases.

**Authorization Context Lifecycle**: The system tracks authorization context metadata for AgentGateway's decisions, including capability identifiers, policy decisions, token identifiers (jti values only—never full JWTs), expiration times, and runtime binding information. Authorization context lifecycle events (created, updated, revoked, expired, completed) provide governance visibility into AgentGateway's authorization decisions.

**Real-Time Event Streaming**: The kernel interface streams events in real-time to governance systems. There is no persistent storage or historical query API—governance systems subscribe to event streams and process events as they occur. This creates a live observability layer where governance can monitor AgentGateway's behavior continuously.

This approach transforms AgentGateway from an opaque conversation relay into an observable runtime where every decision AgentGateway makes is visible to governance systems, enabling real-time oversight, compliance monitoring, and anomaly detection.

## Architecture

```mermaid
graph TB
    subgraph "AgentGateway Runtime Process"
        WS[WebSocket Handler<br/>Routing & Connection Decisions]
        REPL[REPL Conversation Manager<br/>Conversation Flow Decisions]
        MCP_CLIENT[MCP Client<br/>Server Selection & Invocation]
        AUTH[Authorization Layer<br/>Policy & Capability Decisions]
    end
    
    subgraph "Linux Platform Event Sources (Observing AgentGateway)"
        EBPF[eBPF<br/>System Call Tracing]
        TETRAGON[Tetragon<br/>Security Observability]
        CILIUM[Cilium<br/>Network Events]
        AUDITD[auditd<br/>Security Audit Logs]
    end
    
    subgraph "Event Adapter Layer"
        LINUX_ADAPTER[Linux Event Adapter<br/>Captures AgentGateway's syscalls, file access, network]
        
        WS -.observes.-> EBPF
        REPL -.observes.-> EBPF
        MCP_CLIENT -.observes.-> EBPF
        AUTH -.observes.-> EBPF
        
        EBPF --> LINUX_ADAPTER
        TETRAGON --> LINUX_ADAPTER
        CILIUM --> LINUX_ADAPTER
        AUDITD --> LINUX_ADAPTER
    end
    
    subgraph "Kernel Interface Layer"
        ADAPTER_MGR[Adapter Manager<br/>Linux Adapter Lifecycle & Configuration]
        TRANSLATOR[Event Translation Layer<br/>Linux Events → Decision Events]
        AUTH_CTX[Authorization Context Tracker<br/>Capability + Policy + Tokens]
        STREAM_MGR[Event Stream Manager<br/>Real-Time Event Distribution]
        
        LINUX_ADAPTER --> ADAPTER_MGR
        ADAPTER_MGR --> TRANSLATOR
        TRANSLATOR --> AUTH_CTX
        AUTH_CTX --> STREAM_MGR
        
        AUTH --> AUTH_CTX
        MCP_CLIENT --> STREAM_MGR
        WS --> STREAM_MGR
    end
    
    subgraph "GovOps Framework"
        RES[Resource Tree<br/>Hierarchical Resources]
        STREAM_MGR --> RES
    end
    
    subgraph "Governance Systems (Observers)"
        GOV[Governance Oversight<br/>Subscribe to Event Streams]
        AUDIT[Audit Systems<br/>Subscribe to Event Streams]
        MONITOR[Monitoring Dashboards<br/>Subscribe to Event Streams]
    end
    
    STREAM_MGR ==>|Real-Time Event Stream| GOV
    STREAM_MGR ==>|Real-Time Event Stream| AUDIT
    STREAM_MGR ==>|Real-Time Event Stream| MONITOR
    
    subgraph "Remote MCP Servers (NOT OBSERVABLE)"
        MCP_REMOTE[MCP Server 1<br/>Internal behavior NOT visible]
        MCP_REMOTE2[MCP Server 2<br/>Internal behavior NOT visible]
    end
    
    MCP_CLIENT -->|AgentGateway routes to| MCP_REMOTE
    MCP_CLIENT -->|AgentGateway routes to| MCP_REMOTE2
    
    style STREAM_MGR fill:#f9f,stroke:#333,stroke-width:4px
    style ADAPTER_MGR fill:#9cf,stroke:#333,stroke-width:3px
    style TRANSLATOR fill:#9cf,stroke:#333,stroke-width:3px
    style AUTH_CTX fill:#9cf,stroke:#333,stroke-width:3px
    style MCP_REMOTE fill:#ccc,stroke:#999,stroke-width:2px,stroke-dasharray: 5 5
    style MCP_REMOTE2 fill:#ccc,stroke:#999,stroke-width:2px,stroke-dasharray: 5 5
```

### Data Flow Direction

**FROM AgentGateway → TO Platform Adapters:**

AgentGateway executes its normal operations (routing, authorization, resource access). Platform adapters passively observe AgentGateway's process behavior:
- System calls (file access, network connections, process spawns)
- Security-relevant events (authentication attempts, authorization checks)
- Authorization context lifecycle (created, updated, revoked, expired, completed)
- Runtime binding information

**FROM Platform Adapters → TO Kernel Interface:**

Platform adapters translate raw OS events into normalized decision events:
- **Routing Decision Event**: "AgentGateway routed request to MCP server X"
- **Authorization Decision Event**: "AgentGateway checked capability Y, result: ALLOW"
- **Resource Access Event**: "AgentGateway accessed resource /workspace/file.txt with action Read"
- **Connection Event**: "AgentGateway accepted WebSocket connection from client Z"
- **Capability Invocation Event**: "AgentGateway invoked capability approve:invoice"

**FROM Kernel Interface → TO Governance Systems:**

Kernel interface streams events in real-time to subscribed governance systems:
- **Decision Streams**: Live feed of routing, authorization, and resource access decisions
- **Authorization Context Streams**: Lifecycle events for authorization contexts
- **Connection Streams**: WebSocket connections and session events
- **Capability Streams**: Capability invocations and outcomes

**Key Principles:**
- The kernel interface is a **one-way observability stream**
- Adapters observe AgentGateway's own process behavior passively
- Governance systems consume event streams in real-time
- Governance systems do not push events or control execution
- **Remote MCP servers are NOT observable**—only AgentGateway's decision to route to them
- No persistent storage of events—streams only
- Authorization context metadata is tracked but authorization enforcement is optional
- Clear separation between event collection (adapters), normalization (translator), and streaming (governance)

### Architecture Components

The architecture introduces a **Linux-based event collection system** with adapters that observe AgentGateway's own runtime behavior, normalize decision events, and stream them to governance systems in real-time:

1. **WebSocket Handler** - Existing component whose routing and connection decisions become observable
2. **REPL Conversation Manager** - Existing component whose conversation flow decisions become observable
3. **MCP Client** - Existing component whose server selection and invocation decisions become observable
4. **Authorization Layer** - Existing component whose policy and capability decisions become observable
5. **Adapter Manager** (NEW) - Manages lifecycle and configuration of Linux event adapters observing AgentGateway
6. **Event Translation Layer** (NEW) - Translates Linux-specific events (syscalls, eBPF events, network events, auditd logs) into normalized decision events
7. **Authorization Context Tracker** (NEW) - Tracks authorization context metadata (capability ID, policy ID, authorization decisions, token jti values, expiration) for AgentGateway's decisions
8. **Event Stream Manager** (NEW) - Streams decision events in real-time to subscribed governance systems
9. **GovOps Resource Tree** - Tracks resources that AgentGateway accesses and exposes resource access patterns to governance systems

**Linux Event Adapter** (Observes AgentGateway's OS-level behavior):
- Integrates with eBPF, Tetragon, Cilium, auditd to capture AgentGateway's system calls, security events, network activity, and audit logs

**Key Adapter Capabilities**:
- **Passive Observation**: Observe AgentGateway's process behavior without interfering
- **Event Collection**: Subscribe to Linux-specific event streams (eBPF programs, Tetragon, Cilium, auditd) filtered to AgentGateway's process
- **Event Filtering**: Filter events by type, resource pattern to reduce noise
- **Event Translation**: Map Linux events to decision events (syscall → "AgentGateway accessed resource", network → "AgentGateway connected to MCP server")
- **Authorization Context Extraction**: Extract authorization metadata from AgentGateway's runtime when available
- **Real-Time Streaming**: Forward events immediately to governance systems with minimal buffering
- **Health Monitoring**: Report adapter health status to governance systems

**What Is NOT Observable**:
- Remote MCP server internal behavior (only AgentGateway's decision to route to them)
- LLM provider internal operations (only AgentGateway's API calls to them)
- External service internals (only AgentGateway's interactions with them)

## Sequence Diagrams

### Platform Event Collection and Translation Flow

```mermaid
sequenceDiagram
    participant AGW as AgentGateway Process<br/>(Makes Decisions)
    participant OS as Operating System<br/>(Platform Events)
    participant Adapter as Linux Event Adapter<br/>(Observes AGW)
    participant Translator as Event Translator
    participant AuthCtx as Authorization Context Tracker
    participant Stream as Event Stream Manager
    participant GovSys as Governance System
    
    Note over AGW: AgentGateway accesses file<br/>(syscall: open)
    AGW->>OS: syscall: open("/workspace/file.txt", READ)
    OS->>Adapter: event: SYSCALL_OPEN(pid=AGW, path="/workspace/file.txt", mode=READ)
    
    Adapter->>Adapter: filter_event(event) → keep (is AgentGateway process)
    Adapter->>Translator: translate_to_decision_event(platform_event)
    
    Note over Translator: Map syscall to decision event
    Translator->>Translator: map_syscall_to_decision(open, READ)<br/>→ ResourceAccessDecision
    Translator->>Translator: extract_resource_path(path)<br/>→ /workspace/file.txt
    
    Translator->>AuthCtx: lookup_auth_context(pid=AGW)
    AuthCtx-->>Translator: AuthorizationContext (if available)
    
    Translator-->>Stream: decision_event(ResourceAccessDecision, resource, auth_ctx)
    
    Note over Stream: Stream event to governance
    Stream->>GovSys: event_stream → ResourceAccessDecision(path="/workspace/file.txt", action=Read, source=AgentGateway)
    
    Note over GovSys: Governance observes<br/>AgentGateway's decision in real-time
```

### Authorization Context Lifecycle Tracking

```mermaid
sequenceDiagram
    participant AGW as AgentGateway<br/>(Authorization Layer)
    participant AuthCtx as Authorization Context Tracker
    participant Stream as Event Stream Manager
    participant GovSys as Governance System
    
    Note over AGW: AgentGateway performs authorization check
    AGW->>AuthCtx: create_auth_context(capability_id, policy_id, decision=ALLOW, tokens)
    AuthCtx->>AuthCtx: store_context(ctx_id, metadata)<br/>→ capability, policy, token jti, expiration
    AuthCtx->>Stream: stream_event(AUTH_CONTEXT_CREATED, ctx_id, metadata)
    Stream->>GovSys: event_stream → AuthContextCreated(ctx_id, capability, policy, decision)
    
    Note over AGW: AgentGateway performs operations with context
    AGW->>AGW: perform_operation_with_context(ctx_id)
    
    Note over AGW: Authorization context expires
    AGW->>AuthCtx: expire_auth_context(ctx_id)
    AuthCtx->>AuthCtx: mark_expired(ctx_id)
    AuthCtx->>Stream: stream_event(AUTH_CONTEXT_EXPIRED, ctx_id)
    Stream->>GovSys: event_stream → AuthContextExpired(ctx_id)
    
    Note over GovSys: Governance observes authorization lifecycle in real-time
```

### AgentGateway Routing Decision Observability

```mermaid
sequenceDiagram
    participant Client as CLI Client
    participant AGW as AgentGateway<br/>(Routing Logic)
    participant Stream as Event Stream Manager
    participant MCP as Remote MCP Server<br/>(NOT OBSERVABLE)
    participant GovSys as Governance System
    
    Client->>AGW: WebSocket: Execute capability X
    
    Note over AGW: AgentGateway decides routing
    AGW->>AGW: select_mcp_server(capability) → server_id="mcp-123"
    AGW->>Stream: stream_decision_event(ROUTING_DECISION, capability, server_id, timestamp)
    Stream->>GovSys: event_stream → RoutingDecision(capability=X, target="mcp-123", source=AgentGateway)
    
    Note over AGW: AgentGateway invokes MCP server
    AGW->>MCP: MCP request to server mcp-123
    
    Note over MCP: MCP server processes internally<br/>(THIS IS NOT OBSERVABLE)
    
    MCP-->>AGW: MCP response
    
    Note over AGW: AgentGateway decision complete
    AGW->>Stream: stream_decision_event(ROUTING_COMPLETE, capability, result, duration)
    Stream->>GovSys: event_stream → RoutingComplete(capability=X, result=success, duration=250ms)
    
    AGW-->>Client: Response to client
    
    Note over GovSys: Governance observes AgentGateway's routing decision,<br/>NOT what MCP server did internally
```

## Components and Interfaces

### Component 1: Event Stream Manager

**Purpose**: Stream AgentGateway's decision events in real-time to subscribed governance systems

**Interface**:
```pascal
INTERFACE EventStreamManager
  // Event Streaming (to Governance Systems - PRIMARY)
  PROCEDURE subscribe_to_stream(filters: StreamFilter, callback: EventCallback): SubscriptionID
  PROCEDURE unsubscribe(subscription_id: SubscriptionID): Result
  PROCEDURE list_active_subscriptions(): [SubscriptionInfo]
  
  // Event Publishing (from AgentGateway internal components)
  PROCEDURE publish_routing_decision(target_server: ServerID, capability: CapabilityID, timestamp: Timestamp): Result
  PROCEDURE publish_authorization_decision(capability: CapabilityID, policy: PolicyID, decision: Decision, timestamp: Timestamp): Result
  PROCEDURE publish_resource_access(resource: ResourcePath, action: Action, timestamp: Timestamp): Result
  PROCEDURE publish_connection_event(event_type: ConnectionEventType, client_info: ClientInfo, timestamp: Timestamp): Result
  
  // Stream Management
  PROCEDURE get_stream_health(): StreamHealthStatus
  PROCEDURE get_event_throughput_stats(): ThroughputStats
END INTERFACE

STRUCTURE StreamFilter
  event_types: Option<[EventType]>       // Filter by event type
  resource_patterns: Option<[String]>    // Filter by resource pattern
  capability_ids: Option<[CapabilityID]> // Filter by capability
  time_window: Option<TimeWindow>        // Filter by time window
END STRUCTURE

ENUM EventType
  ROUTING_DECISION
  AUTHORIZATION_DECISION
  RESOURCE_ACCESS
  CONNECTION_EVENT
  AUTH_CONTEXT_LIFECYCLE
END ENUM

TYPE EventCallback = PROCEDURE(event: DecisionEvent): Unit
```

**Responsibilities**:
- Accept event publications from AgentGateway's internal components (routing, authorization, resource access)
- Stream events in real-time to subscribed governance systems
- Support filtering at subscription time to reduce bandwidth
- Handle backpressure from slow governance subscribers
- Track active subscriptions and their health
- Provide stream health monitoring for governance systems
- No persistent storage—events are streamed only

### Component 2: Event Translation Layer

**Purpose**: Translate Linux-specific events (syscalls, eBPF events, network events, auditd logs) into normalized decision events about AgentGateway's behavior

**Interface**:
```pascal
INTERFACE EventTranslator
  // Event Translation (from Linux Event Adapter - PRIMARY)
  PROCEDURE translate_syscall_event(event: SyscallEvent): Option<DecisionEvent>
  PROCEDURE translate_network_event(event: NetworkEvent): Option<DecisionEvent>
  PROCEDURE translate_security_event(event: SecurityEvent): Option<DecisionEvent>
  PROCEDURE translate_ebpf_event(event: EBPFEvent): Option<DecisionEvent>
  PROCEDURE translate_auditd_event(event: AuditdEvent): Option<DecisionEvent>
  
  // Decision Event Types
  PROCEDURE create_routing_decision_event(source: EventSource, target: ServerID, capability: CapabilityID): DecisionEvent
  PROCEDURE create_resource_access_event(source: EventSource, resource: ResourcePath, action: Action): DecisionEvent
  PROCEDURE create_authorization_event(source: EventSource, capability: CapabilityID, decision: Decision): DecisionEvent
  
  // Translation Configuration
  PROCEDURE configure_translation_rules(rules: [TranslationRule]): Result
  PROCEDURE get_translation_stats(): TranslationStats
END INTERFACE

STRUCTURE SyscallEvent
  pid: ProcessID
  syscall_name: String            // Linux syscall name (e.g., "open", "connect", "execve")
  parameters: JSON
  timestamp: Timestamp
  return_value: Integer
END STRUCTURE

STRUCTURE EBPFEvent
  pid: ProcessID
  event_type: String              // eBPF event type
  data: JSON                      // eBPF program-specific data
  timestamp: Timestamp
END STRUCTURE

STRUCTURE AuditdEvent
  pid: ProcessID
  audit_type: String              // auditd event type
  record: JSON                    // Audit record data
  timestamp: Timestamp
END STRUCTURE

STRUCTURE DecisionEvent
  event_type: EventType
  source: EventSource               // Always AgentGateway
  decision_data: JSON               // Type-specific decision data
  timestamp: Timestamp
  auth_context: Option<AuthorizationContext>
END STRUCTURE

STRUCTURE EventSource
  source_type: SourceType           // Always AGENT_GATEWAY
  process_id: ProcessID
  hostname: String
END STRUCTURE

ENUM SourceType
  AGENT_GATEWAY                     // Only AgentGateway events
END ENUM
```

**Responsibilities**:
- Receive Linux-specific events from adapter (filtered to AgentGateway's process)
- Translate syscalls into decision events (e.g., open() → ResourceAccessDecision)
- Translate network events into decision events (e.g., connect() → RoutingDecision)
- Translate eBPF events from Tetragon and Cilium into decision events
- Translate auditd security events into authorization decision events
- Extract authorization context from events when available
- Filter out irrelevant events
- Normalize event formats for governance consumption
- Track translation metrics for observability

### Component 3: Resource Tree

**Purpose**: Track resources that AgentGateway accesses and provide resource-centric views for governance oversight

**Interface**:
```pascal
INTERFACE ResourceTree
  // Resource Access Tracking (from Event Translation Layer)
  PROCEDURE track_resource_access(path: ResourcePath, action: Action, timestamp: Timestamp): Result
  PROCEDURE resolve_resource(path: ResourcePath): Option<ResourceHandle>
  PROCEDURE create_resource_entry(path: ResourcePath, metadata: JSON): ResourceHandle
  
  // Resource Query (for Governance Systems via Event Streams)
  PROCEDURE get_resource_metadata(path: ResourcePath): ResourceMetadata
  PROCEDURE list_children(path: ResourcePath): [ResourcePath]
  PROCEDURE get_parent(path: ResourcePath): Option<ResourcePath>
  PROCEDURE match_pattern(pattern: String): [ResourcePath]
  
  // Hierarchy Navigation
  PROCEDURE get_resource_tree_view(root: ResourcePath): ResourceTreeView
END INTERFACE

STRUCTURE ResourceMetadata
  path: ResourcePath
  resource_type: String
  created_at: Timestamp
  last_accessed: Timestamp
  access_count: Integer
END STRUCTURE
```

**Responsibilities**:
- Track resources that AgentGateway accesses during execution
- Maintain hierarchical resource structure
- Support pattern matching for resource queries
- Provide resource metadata for governance analysis
- Enable resource-centric event filtering
- **NO** resource access log storage—access events are streamed only

### Component 4: Authorization Context Tracker

**Purpose**: Track authorization contexts for AgentGateway's decisions and stream lifecycle events to governance systems

**Interface**:
```pascal
INTERFACE AuthorizationContextTracker
  // Context Lifecycle Management (from AgentGateway Authorization Layer)
  PROCEDURE create_auth_context(capability_id: CapabilityID, policy_id: PolicyID, decision: Decision, tokens: TokenInfo): ContextID
  PROCEDURE update_auth_context(ctx_id: ContextID, updates: ContextUpdates): Result
  PROCEDURE expire_auth_context(ctx_id: ContextID): Result
  PROCEDURE revoke_auth_context(ctx_id: ContextID, reason: String): Result
  
  // Context Lookup (for Event Translation)
  PROCEDURE lookup_context(ctx_id: ContextID): Option<AuthorizationContext>
  PROCEDURE find_active_contexts(): [AuthorizationContext]
  
  // Lifecycle Event Streaming (to Event Stream Manager)
  PROCEDURE stream_lifecycle_event(event_type: ContextLifecycleEvent, ctx_id: ContextID): Result
END INTERFACE

STRUCTURE AuthorizationContext
  context_id: ContextID
  capability_id: CapabilityID
  policy_id: PolicyID
  decision: Decision
  tokens: TokenInfo                  // Only jti values, never full JWTs
  expiration: Timestamp
  created_at: Timestamp
  status: ContextStatus
END STRUCTURE

STRUCTURE TokenInfo
  access_token_jti: Option<String>
  transaction_token_jti: Option<String>
  id_token_jti: Option<String>
END STRUCTURE

ENUM ContextLifecycleEvent
  CREATED
  UPDATED
  REVOKED
  EXPIRED
  COMPLETED
END ENUM

ENUM ContextStatus
  ACTIVE
  EXPIRED
  REVOKED
  COMPLETED
END ENUM
```

**Responsibilities**:
- Track authorization contexts created by AgentGateway's authorization layer
- Store authorization metadata (capability, policy, decision, token jti values)
- Stream lifecycle events (created, updated, revoked, expired, completed) to governance
- Provide context lookup for event translation
- **Never** expose full JWTs or token claims—only jti identifiers
- Track context status for governance observability
- **NO** historical context storage—lifecycle events are streamed only

## Data Models

### Model 1: DecisionEvent

```pascal
STRUCTURE DecisionEvent
  event_id: EventID                 // Unique event identifier
  event_type: EventType             // Type of decision event
  source: EventSource               // Always AgentGateway
  decision_data: JSON               // Type-specific decision data
  resource_path: Option<ResourcePath>  // Resource involved (if applicable)
  capability_id: Option<CapabilityID>  // Capability involved (if applicable)
  timestamp: Timestamp              // When decision occurred
  auth_context: Option<AuthorizationContext>  // Authorization context (if available)
  duration_ms: Option<Integer>      // Decision duration (if measurable)
END STRUCTURE

ENUM EventType
  ROUTING_DECISION                  // AgentGateway routes to MCP server
  AUTHORIZATION_DECISION            // AgentGateway performs auth check
  RESOURCE_ACCESS                   // AgentGateway accesses resource
  CONNECTION_EVENT                  // WebSocket connection event
  AUTH_CONTEXT_LIFECYCLE            // Authorization context lifecycle
END ENUM

STRUCTURE EventSource
  source_type: SourceType           // Always AGENT_GATEWAY
  process_id: ProcessID             // AgentGateway's process ID
  hostname: String                  // Host running AgentGateway
END STRUCTURE

ENUM SourceType
  AGENT_GATEWAY                     // Only AgentGateway events
END ENUM
```

**Validation Rules**:
- `event_id` must be unique
- `event_type` must be one of the defined types
- `source.source_type` must always be AGENT_GATEWAY
- `timestamp` must be in the past or present
- If `event_type` is RESOURCE_ACCESS, `resource_path` must be present
- If `event_type` is ROUTING_DECISION or AUTHORIZATION_DECISION, `capability_id` must be present

### Model 2: Action

```pascal
ENUM Action
  Create    // Create new resources
  Read      // Read existing resources
  Update    // Modify existing resources
  Delete    // Remove resources
  Execute   // Run operations on resources
  List      // Enumerate resources in a path
END ENUM
```

### Model 3: ResourcePath

```pascal
STRUCTURE ResourcePath
  segments: [String]            // Path components (e.g., ["workspace", "project-a", "file.txt"])
  full_path: String             // Canonical string representation (e.g., "/workspace/project-a/file.txt")
END STRUCTURE
```

**Validation Rules**:
- `segments` must not be empty
- Each segment must be non-empty and contain only valid path characters
- `full_path` must match the concatenation of segments with `/` separator

### Model 4: SessionContext

```pascal
STRUCTURE SessionContext
  session_id: String            // Unique session identifier
  connection_info: ConnectionInfo  // WebSocket connection details
  metadata: JSON                // Additional session context (user agent, etc.)
  started_at: Timestamp         // Session start time
END STRUCTURE

STRUCTURE ConnectionInfo
  remote_addr: String           // Client address
  protocol_version: String      // WebSocket protocol version
  custom_headers: JSON          // Custom headers from connection
END STRUCTURE
```

**Validation Rules**:
- `session_id` must be non-empty and unique
- `started_at` must be in the past
- `session_id` must be non-empty and unique
- `started_at` must be in the past

### Model 5: AuthorizationContext

```pascal
STRUCTURE AuthorizationContext
  context_id: ContextID
  capability_id: CapabilityID
  policy_id: PolicyID
  decision: Decision
  tokens: TokenInfo              // Only jti values, never full JWTs
  expiration: Timestamp
  created_at: Timestamp
  status: ContextStatus
END STRUCTURE

STRUCTURE TokenInfo
  access_token_jti: Option<String>
  transaction_token_jti: Option<String>
  id_token_jti: Option<String>
END STRUCTURE

ENUM Decision
  ALLOW
  DENY
  CHALLENGE
END ENUM

ENUM ContextStatus
  ACTIVE
  EXPIRED
  REVOKED
  COMPLETED
END ENUM
```

**Validation Rules**:
- `context_id` must be unique
- `capability_id` and `policy_id` must be non-empty
- `tokens` must contain at least one jti value
- **Never** store full JWTs or token claims—only jti identifiers
- `expiration` must be in the future when context is created
- `created_at` must be in the past

### Model 6: StreamFilter

```pascal
STRUCTURE StreamFilter
  event_types: Option<[EventType]>       // Filter by event type
  resource_patterns: Option<[String]>    // Filter by resource pattern (wildcards supported)
  capability_ids: Option<[CapabilityID]> // Filter by capability
  time_window: Option<TimeWindow>        // Filter by time window
  min_duration_ms: Option<Integer>       // Filter by minimum decision duration
END STRUCTURE

STRUCTURE TimeWindow
  start: Timestamp
  end: Timestamp
END STRUCTURE
```

**Validation Rules**:
- If `time_window` is present, `end` must be after `start`
- If `min_duration_ms` is present, it must be non-negative
- `resource_patterns` support wildcards (* and ?)

### Model 7: SubscriptionInfo

```pascal
STRUCTURE SubscriptionInfo
  subscription_id: SubscriptionID
  filters: StreamFilter
  subscriber_info: SubscriberInfo
  created_at: Timestamp
  event_count: Integer           // Events delivered to this subscription
  last_event_at: Option<Timestamp>  // Last event delivery time
  status: SubscriptionStatus
END STRUCTURE

STRUCTURE SubscriberInfo
  subscriber_id: String
  subscriber_type: String        // "governance", "audit", "monitoring"
  endpoint: String               // Where events are delivered
END STRUCTURE

ENUM SubscriptionStatus
  ACTIVE
  PAUSED
  DISCONNECTED
  ERROR
END ENUM
```

**Validation Rules**:
- `subscription_id` must be unique
- `event_count` must be non-negative
- If `last_event_at` is present, it must be after or equal to `created_at`

## Correctness Properties

### Property 1: Event Streaming Completeness

**Statement**: All decision events made by AgentGateway are streamed to subscribed governance systems in real-time.

**Formal Expression**:
```
∀ D ∈ AgentGatewayDecisions:
  ∃ E ∈ EventStream: E.decision_data represents D ∧ E.source.source_type = AGENT_GATEWAY
```

### Property 2: Event Source Integrity

**Statement**: Every decision event correctly identifies AgentGateway as the source.

**Formal Expression**:
```
∀ E ∈ EventStream:
  E.source.source_type = AGENT_GATEWAY ∧
  E.source.process_id = AgentGateway.process_id
```

### Property 3: Authorization Context Lifecycle Observability

**Statement**: Every authorization context created by AgentGateway has observable lifecycle events.

**Formal Expression**:
```
∀ C ∈ AuthorizationContexts:
  ∃ E_created ∈ EventStream: E_created.event_type = AUTH_CONTEXT_LIFECYCLE ∧ E_created.decision_data.lifecycle_event = CREATED ∧
  ∃ E_terminal ∈ EventStream: E_terminal.event_type = AUTH_CONTEXT_LIFECYCLE ∧ E_terminal.decision_data.lifecycle_event ∈ {EXPIRED, REVOKED, COMPLETED}
```

### Property 4: Resource Access Event Completeness

**Statement**: Every resource access by AgentGateway generates a corresponding resource access event.

**Formal Expression**:
```
∀ A ∈ AgentGatewayResourceAccesses:
  ∃ E ∈ EventStream:
    E.event_type = RESOURCE_ACCESS ∧
    E.resource_path = A.resource_path ∧
    E.decision_data.action = A.action
```

### Property 5: Routing Decision Observability

**Statement**: Every routing decision by AgentGateway is observable to governance systems.

**Formal Expression**:
```
∀ R ∈ AgentGatewayRoutingDecisions:
  ∃ E ∈ EventStream:
    E.event_type = ROUTING_DECISION ∧
    E.decision_data.target_server = R.target_server ∧
    E.capability_id = R.capability_id
```

### Property 6: Event Timestamp Ordering

**Statement**: Events are streamed in temporal order based on when decisions occurred.

**Formal Expression**:
```
∀ E1, E2 ∈ EventStream:
  (E1 streamed before E2) ⟹ E1.timestamp ≤ E2.timestamp
```

### Property 7: Token Privacy

**Statement**: Authorization contexts never expose full JWTs or token claims—only jti identifiers.

**Formal Expression**:
```
∀ C ∈ AuthorizationContexts, T ∈ C.tokens:
  T contains only jti values ∧
  T does NOT contain full JWT ∧
  T does NOT contain token claims
```resource_path ∧
      A.execution_record_id = R.record_id ∧
      A.action = R.action
```

### Property 7: Token Privacy

**Statement**: Authorization contexts never expose full JWTs or token claims—only jti identifiers.

**Formal Expression**:
```
∀ C ∈ AuthorizationContexts, T ∈ C.tokens:
  T contains only jti values ∧
  T does NOT contain full JWT ∧
  T does NOT contain token claims
```

## Error Handling

### Error Scenario 1: Linux Adapter Failure

**Condition**: Linux event adapter (eBPF, Tetragon, Cilium, auditd) fails to collect events from AgentGateway's process
**Response**:
- Adapter manager detects adapter failure through health checks
- Failed adapter is marked as DISCONNECTED status
- Event stream manager notifies governance subscribers of reduced observability
- Adapter attempts automatic restart with exponential backoff
**Recovery**:
- Adapter reconnects to Linux event source
- Missing events during outage are NOT recoverable (stream-only, no storage)
- Governance systems receive adapter_reconnected event
- Observability gap is logged for governance awareness

### Error Scenario 2: Governance Subscriber Slow Consumer

**Condition**: Governance subscriber cannot keep up with event stream rate
**Response**:
- Event stream manager detects backpressure from slow subscriber
- Subscription is marked as PAUSED status
- New events are dropped for that subscriber (no buffering to prevent memory exhaustion)
- Slow subscriber receives dropped_events_count metric
**Recovery**:
- Subscriber must acknowledge readiness to resume
- Subscription is marked as ACTIVE again
- Event streaming resumes from current point (dropped events are lost)
- Governance system is responsible for handling gaps

### Error Scenario 3: Authorization Context Lookup Miss

**Condition**: Event translation layer cannot find authorization context for AgentGateway's decision
**Response**:
- Event is published without authorization context metadata
- `auth_context` field in DecisionEvent is None
- Missing context is logged for investigation
**Recovery**:
- Event still flows to governance subscribers (decision observability preserved)
- Governance systems can identify events lacking auth context
- Pattern analysis may reveal context tracking bugs

### Error Scenario 4: Resource Path Resolution Failure

**Condition**: AgentGateway accesses resource with malformed or invalid path
**Response**:
- Event translation layer attempts to normalize path
- If normalization fails, event is published with raw path string
- Validation error is flagged in event metadata
**Recovery**:
- Governance systems receive event with validation warnings
- Resource tree may reject malformed paths
- Pattern analysis informs path validation improvements

### Error Scenario 5: Event Stream Manager Overload

**Condition**: Event rate from AgentGateway exceeds stream manager's capacity
**Response**:
- Stream manager activates backpressure mechanisms
- Low-priority event types may be sampled or dropped
- Overload condition is streamed as system event to governance
- Overload metrics are exposed for monitoring
**Recovery**:
- Automatic scaling of stream processing capacity (if supported)
- Governance subscribers notified of potential event gaps
- System returns to normal when load decreases
- Overload patterns inform capacity planning

## Testing Strategy

### Unit Testing Approach

**Event Stream Manager**:
- Test event subscription and filtering
- Test real-time event delivery to governance subscribers
- Test backpressure handling for slow consumers
- Test subscription lifecycle (subscribe, pause, resume, unsubscribe)
- Test event throughput with varying loads

**Event Translation Layer**:
- Test syscall event translation to decision events
- Test network event translation to routing decisions
- Test eBPF event translation (Tetragon, Cilium) to decision events
- Test auditd event translation to authorization decisions
- Test authorization context extraction from Linux events
- Test event filtering and normalization

**Resource Tree**:
- Test resource access tracking from Linux platform events
- Test hierarchy navigation (parent, children, pattern matching)
- Test resource metadata management
- Test wildcard pattern matching edge cases

**Authorization Context Tracker**:
- Test context lifecycle management (create, update, expire, revoke)
- Test context lookup by ID
- Test lifecycle event streaming to governance
- Test token privacy (only jti values, never full JWTs)

### Property-Based Testing Approach

**Property Test Library**: fast-check (for Rust, use proptest or quickcheck)

**Property Tests**:

1. **Event Streaming Completeness**: All AgentGateway decisions generate events
   ```
   Property: ∀ D ∈ agw_decisions: 
     ∃ E ∈ event_stream: E.decision_data represents D
   ```

2. **Event Source Integrity**: All events identify AgentGateway as source
   ```
   Property: ∀ R ∈ action_records: 
     R.trace.steps.length > 0 ∧ 
     R.record_id is unique ∧
     R.source ∈ {MCP_SERVER, LLM_AGENT}
   ```

3. **Source Attribution Integrity**: Every action correctly identifies its source
   ```
   Property: ∀ R ∈ action_records: 
     R.source.source_type ∈ {MCP_SERVER, LLM_AGENT} ∧
     R.source.source_id ≠ "" ∧
     (R.source.source_type = MCP_SERVER ⟹ R.source.source_id ∈ registered_servers)
   ```

4. **Action History Idempotence**: Querying action history multiple times returns same results
   ```
   Property: get_action_history(F) ≡ get_action_history(F) for same filter F
   ```

5. **Resource Access Tracking Consistency**: Action records and resource access logs are consistent
   ```
   Property: ∀ R ∈ action_records with resource_path: 
     ∃ A ∈ resource_access_log: 
       A.execution_record_id = R.record_id ∧ 
       A.resource_path = R.resource_path
   ```
   Property: ∀ E ∈ event_stream: 
     E.source.source_type = AGENT_GATEWAY
   ```

3. **Authorization Context Lifecycle**: Every context has created and terminal events
   ```
   Property: ∀ C ∈ auth_contexts: 
     ∃ E_created, E_terminal ∈ event_stream: 
       E_created.lifecycle_event = CREATED ∧ 
       E_terminal.lifecycle_event ∈ {EXPIRED, REVOKED, COMPLETED}
   ```

4. **Resource Access Observability**: Every AgentGateway resource access generates event
   ```
   Property: ∀ A ∈ agw_resource_accesses: 
     ∃ E ∈ event_stream: 
       E.event_type = RESOURCE_ACCESS ∧ 
       E.resource_path = A.resource_path
   ```

5. **Event Timestamp Monotonicity**: Events are ordered by timestamp
   ```
   Property: ∀ E1, E2 ∈ event_stream where E1 before E2: 
     E1.timestamp ≤ E2.timestamp
   ```

6. **Token Privacy**: Auth contexts never expose full JWTs
   ```
   Property: ∀ C ∈ auth_contexts: 
     C.tokens contains only jti values ∧ 
     C.tokens does NOT contain full JWTs
   ```

### Integration Testing Approach

**End-to-End Flows**:
- Test complete flow from AgentGateway decision to governance subscriber receiving event
- Test platform adapter observing AgentGateway's syscalls and translating to decision events
- Test routing decision observability (AgentGateway routes to MCP server)
- Test authorization decision observability with full context lifecycle
- Test concurrent event streams to multiple governance subscribers

**Cross-Component Integration**:
- Test event flow across Linux adapter → translator → stream manager → governance subscriber
- Test resource access tracking from Linux platform events to resource tree
- Test authorization context tracking from creation to expiration with event streaming
- Test subscription filtering at various granularities

**WebSocket Integration**:
- Test governance subscriber connections via WebSocket
- Test real-time event streaming to governance clients
- Test handling of slow governance subscribers (backpressure)
- Test subscription lifecycle (connect, subscribe, pause, resume, disconnect)

## Performance Considerations

### Event Streaming Throughput

**Challenge**: AgentGateway may make thousands of decisions per second

**Approach**:
- Use async, non-blocking event publication
- Implement efficient pub/sub mechanism for event distribution
- Use zero-copy serialization where possible
- Support event batching for high-throughput scenarios
- Use efficient serialization formats (e.g., Protocol Buffers, MessagePack)
- No persistent storage overhead—streams only

### Platform Adapter Efficiency

**Challenge**: Linux event adapter (eBPF, Tetragon, Cilium, auditd) must observe AgentGateway with minimal overhead

**Approach**:
- Use efficient Linux-specific APIs (eBPF maps, Tetragon sensors, Cilium event streams, auditd subscriptions)
- Filter events at the source (only AgentGateway's process)
- Use sampling for high-volume event types when appropriate
- Minimize event copying and serialization overhead
- Run adapter in separate thread/process to avoid blocking AgentGateway

### Governance Subscriber Scalability

**Challenge**: Multiple governance systems subscribing to event streams

**Approach**:
- Use WebSocket connections for efficient real-time streaming
- Implement per-subscriber filtering at stream manager to reduce bandwidth
- Support filtering at subscription time (not per-event)
- Use binary protocols for efficient serialization
- Implement backpressure handling for slow governance clients
- Support multiple concurrent governance subscribers without impacting AgentGateway performance

### Resource Tree Performance

**Challenge**: Fast resource path lookups for event enrichment

**Approach**:
- Use efficient data structures (radix trees) for resource path indexing
- Cache frequently accessed resource metadata
- Minimize resource tree updates (track access counts efficiently)
- Support concurrent reads for resource metadata

## Security Considerations

### Threat Model

**Threat 1: Information Disclosure via Event Streams**
- **Risk**: Unauthorized governance entities gain access to sensitive decision events
- **Mitigation**: 
  - Implement authentication and authorization for governance subscribers
  - Redact sensitive parameters from decision events for certain governance roles
  - Audit all subscription requests from governance systems
  - Support tiered governance access (public, internal, restricted)
  - Filter event streams by governance system permissions

**Threat 2: Event Stream Tampering**
- **Risk**: Malicious actors attempt to inject false events or modify event streams
- **Mitigation**:
  - Use secure channels (TLS) for all event streaming
  - Sign critical decision events for verification by governance systems
  - Implement cryptographic event integrity checks
  - Alert on any tampering detection
  - Stream events over authenticated, encrypted WebSocket connections

**Threat 3: Linux Adapter Compromise**
- **Risk**: Malicious code interferes with Linux event adapter to hide AgentGateway behavior
- **Mitigation**:
  - Run adapter with appropriate privileges (e.g., CAP_BPF for eBPF)
  - Monitor adapter health and integrity
  - Use Linux kernel security mechanisms (eBPF verifier, auditd integrity)
  - Detect adapter tampering through health checks
  - Alert governance systems if adapter observability is compromised

**Threat 4: Denial of Service via Event Flooding**
- **Risk**: AgentGateway behavior causes excessive event generation
- **Mitigation**:
  - Implement rate limiting at event stream manager
  - Use event sampling for high-volume event types
  - Implement circuit breakers for overloaded components
  - Monitor event rates and alert on anomalies
  - Provide backpressure signals to prevent memory exhaustion

**Threat 5: Privacy Leakage through Decision Events**
- **Risk**: Decision events leak sensitive information (secrets, PII) to governance systems
- **Mitigation**:
  - Sanitize parameter values in decision events (mask secrets, PII)
  - Support configurable event verbosity levels
  - Provide fine-grained access controls for governance observability data
  - Scan for common secret patterns and redact automatically
  - **Never** expose full JWTs or token claims—only jti identifiers

**Threat 6: Subscriber-Based Denial of Service**
- **Risk**: Malicious governance subscriber attempts to overload event streams
- **Mitigation**:
  - Implement rate limiting per governance subscriber
  - Use subscription complexity limits
  - Implement circuit breakers for slow subscribers
  - Monitor for unusual subscription patterns and throttle suspicious clients
  - Provide subscription limits per governance system

**Threat 7: Observability Blind Spots**
- **Risk**: Attacker disables Linux event adapter to hide malicious AgentGateway behavior
- **Mitigation**:
  - Monitor adapter health continuously
  - Alert governance systems immediately if adapter fails
  - Use multiple adapter sources for redundancy (eBPF + auditd on Linux)
  - Implement adapter watchdog process
  - Fail-secure: governance systems assume compromise if observability is lost

### Secure Design Principles

- **Defense in Depth**: Multiple layers of validation (adapter, translator, stream manager)
- **Fail-Secure Defaults**: Governance alerted immediately if observability is compromised
- **Complete Mediation**: Validate all inputs at component boundaries
- **Open Design**: Security mechanisms are documented and auditable by governance systems
- **Least Privilege**: Governance observability data access follows need-to-know principle
- **Separation of Concerns**: Different components handle different aspects of security
- **Passive Observability**: Adapters observe AgentGateway without interfering with execution
- **Fail-Secure**: Governance alerted immediately if observability is compromised

## Dependencies

### External Libraries

**Rust Crates**:
- `tokio` - Async runtime for WebSocket and event streaming
- `serde` / `serde_json` - JSON serialization for decision events
- `chrono` - Timestamp handling for decision events
- `uuid` - Unique identifier generation for sessions, events, and contexts
- `dashmap` - Concurrent hash map for context tracker and subscriptions
- `tracing` - Structured logging and observability instrumentation
- `metrics` - Metrics collection for event streaming performance and throughput
- `async-stream` - Real-time event streaming to governance clients
- `ring` or `sha2` - Cryptographic hashing and signing for event integrity

**Platform-Specific Libraries**:
- **Linux**: `libbpf`, `aya` (eBPF), Tetragon SDK, Cilium SDK, `audit` crate

**Note**: macOS and Windows support (Endpoint Security Framework, ETW, Windows Security APIs) is planned for future releases.

### GovOps Framework Components

- **GovOps Core**: Action and resource definitions, capability model
- **GovOps Resource Tree**: Hierarchical resource management

### AgentGateway Integration Points

- **WebSocket Handler**: Existing component modified to:
  - Accept connections from governance subscribers for event streaming
  - Inject event stream manager into session context for governance clients
  - Publish connection events to event stream
- **REPL Conversation Manager**: Existing component modified to:
  - Publish routing decision events when selecting MCP servers
  - Integrate with event stream manager for decision observability
- **MCP Client**: Existing component modified to:
  - Publish routing decision events when invoking MCP servers
  - Track routing decisions for governance observability
- **Authorization Layer**: New or modified component to:
  - Publish authorization decision events
  - Create and manage authorization contexts
  - Stream context lifecycle events to governance

## Implementation Roadmap

### Phase 1: Core Event Streaming Infrastructure (Weeks 1-2)

**Deliverables**:
- Define Rust traits for `EventStreamManager`, `EventTranslator`, `AuthorizationContextTracker`
- Implement event stream manager with subscription management and real-time delivery
- Create authorization context tracker with lifecycle event streaming
- Implement resource tree for AgentGateway's resource access tracking
- Add observability instrumentation (metrics, tracing) for governance monitoring

**Testing**: Unit tests for each component with 80% code coverage

### Phase 2: Linux Event Adapter Foundation (Weeks 3-4)

**Deliverables**:
- Implement adapter manager for lifecycle and configuration
- Create Linux event adapter (eBPF integration, filter to AgentGateway's PID)
- Integrate Tetragon SDK for security observability
- Integrate Cilium SDK for network event monitoring
- Integrate auditd for security audit logs
- Implement event translation layer for Linux events → decision events

**Testing**: Integration tests with real Linux adapters, verify AgentGateway-only filtering

**Note**: macOS (Endpoint Security Framework) and Windows (ETW, Windows Security APIs) adapters are planned for future releases.

### Phase 3: Decision Event Translation (Weeks 5-6)

**Deliverables**:
- Implement syscall → resource access decision translation
- Implement network event → routing decision translation
- Implement auditd security event → authorization decision translation
- Implement eBPF event (Tetragon, Cilium) → decision event translation
- Add authorization context extraction from Linux platform events
- Build decision event normalization and enrichment

**Testing**: Unit tests for translation logic, integration tests with real Linux platform events

### Phase 4: AgentGateway Integration (Weeks 7-8)

**Deliverables**:
- Modify WebSocket handler to:
  - Accept governance subscriber connections for event streaming
  - Inject event stream manager into session context for governance clients
  - Publish connection events (connect, disconnect) to event stream
- Modify REPL conversation manager to:
  - Publish routing decision events when selecting MCP servers
  - Integrate with event stream manager
- Modify MCP client to:
  - Publish routing decision events when invoking MCP servers
  - Track routing outcomes for governance observability
- Add comprehensive logging for all decision events

**Testing**: End-to-end tests from AgentGateway decision to governance subscriber receiving event

### Phase 5: Governance Observability APIs (Weeks 9-10)

**Deliverables**:
- Implement governance subscription APIs (subscribe, filter, unsubscribe)
- Build WebSocket-based event streaming to governance clients
- Add real-time event delivery with filtering
- Implement backpressure handling for slow subscribers
- Add subscription health monitoring
- Build governance observability dashboards (example implementations)

**Testing**: Governance-focused tests, event delivery verification, performance tests for streaming

### Phase 6: Authorization Integration (Weeks 11-12)

**Deliverables**:
- Integrate authorization layer with context tracker
- Implement authorization decision event publication
- Add authorization context lifecycle event streaming
- Implement token privacy (only jti values, never full JWTs)
- Add capability and policy metadata to authorization events
- Build authorization observability for governance

**Testing**: Authorization decision observability tests, context lifecycle verification, token privacy verification

### Phase 7: Performance Optimization (Weeks 13-14)

**Deliverables**:
- Optimize event stream manager for high throughput
- Add efficient event serialization and deserialization
- Optimize Linux adapter filtering and translation
- Add event batching for high-volume scenarios
- Implement efficient resource tree lookups
- Optimize authorization context lookups

**Testing**: Load testing with governance subscribers, benchmark suite, performance regression tests

### Phase 8: Production Readiness (Weeks 15-16)

**Deliverables**:
- Comprehensive documentation (API docs for governance systems, Linux adapter configuration guide, governance observability guide)
- Monitoring and alerting integration for governance oversight
- Linux adapter health monitoring and watchdog process
- Production deployment scripts
- Rollback procedures
- Security hardening and event integrity verification for governance systems

**Testing**: Chaos testing, Linux adapter failure drills, production smoke tests with governance observation

**Future Work**: macOS and Windows adapter implementation for cross-platform support.
