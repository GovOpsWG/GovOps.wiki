# Design Document: GovOps Kernel Integration for AgentGateway

## Overview

This design integrates GovOps' Authorization Capability Catalog (ACC) framework into AgentGateway by making AgentGateway's **own runtime decisions** observable to governance systems through **capability_id** lookups. Every observable event in AgentGateway is mapped to an **(action, resource)** pair, which is then looked up in the ACC to obtain a stable **capability_id** for governance tracking.

**What Gets Observed**: AgentGateway's own runtime behavior mapped to capabilities:
- **MCP Tool Calls**: `tools/call` on `mcp://github/tool/delete_repository` → capability_id
- **MCP Resources**: `resources/read`, `resources/subscribe` on `mcp-resource:{server}/{uri}` → capability_id
- **MCP Prompts**: `prompts/get` on `mcp-prompt:{server}/{prompt}` → capability_id
- **MCP Tasks**: `tasks/get`, `tasks/update`, `tasks/cancel` on `mcp-task:{server}/{task}` → capability_id
- **LLM Model Access**: `chat`, `embed` on `llm-model:openai/gpt-5-mini` → capability_id
- **HTTPRoute Access**: HTTP methods on Kubernetes HTTPRoutes → capability_id
- **Connection Events**: WebSocket connections, session lifecycle → capability_id

**ACC Integration**: AgentGateway loads and caches `acc.yaml` (Authorization Capability Catalog), a Gemara `#CapabilityCatalog` that inventories enterprise capabilities. Each entry contains:
- **capability_id**: SHA-256 hash of `<group-slug>|<action-slug>|<resource-slug>`
- **action**: the verb (e.g., `tools/call`, `chat`, `resources/read`)
- **resource**: the resource type/target (e.g., `mcp-tool:github/delete_repository`, `llm-model:openai/gpt-5`)
- **risk-tier**: `critical`, `high`, `medium`, `low` (likelihood of misuse)
- **business-impact**: organization-defined string (e.g., `revenue-critical`, `customer-trust`)
- **description**, **group**, and other governance metadata

**Capability Lookup Flow**: When AgentGateway makes a decision:
1. **Identify (action, resource)**: AgentGateway knows action and resource at authorization points
2. **ACC Lookup**: Query `acc.yaml` for matching capability entry
3. **If Found**: Attach `capability_id` (SHA-256 hash) to decision event
4. **If Not Found**: Log unmapped capability, still stream decision with action-resource pair

**Unmapped Capability Handling**: Capabilities not yet in ACC are still observable:
- Decision outcome (allow/deny/challenge) is always visible
- Event streams with action-resource but `capability_id: None`
- Unmapped capabilities logged for governance review
- Governance team adds unmapped capabilities to ACC over time

**Platform-Level Event Collection**: The design uses Linux-specific adapters to capture AgentGateway's runtime behavior at the operating system level:
- **Linux**: eBPF, Tetragon, Cilium, auditd for system call tracing, network events, and security audit logs

These adapters observe AgentGateway's own process activity (file access, network calls, process spawns) and translate them into normalized **(action, resource)** pairs, which are then looked up in ACC for capability_id enrichment.

**Platform Support**: Initial implementation targets Linux only. macOS and Windows adapters are planned for future releases.

**Authorization Context Lifecycle**: The system tracks authorization context metadata for AgentGateway's decisions, including **capability_id** (when mapped), policy decisions, token identifiers (jti values only—never full JWTs), expiration times, and runtime binding information. Authorization context lifecycle events (created, updated, revoked, expired, completed) provide governance visibility into AgentGateway's authorization decisions.

**Real-Time Event Streaming**: The kernel interface streams events in real-time to governance systems. Every event includes the **(action, resource)** pair and **capability_id** (when available). There is no persistent storage or historical query API—governance systems subscribe to event streams and process events as they occur. This creates a live observability layer where governance can monitor AgentGateway's behavior continuously.

This approach transforms AgentGateway from an opaque conversation relay into an observable runtime where every decision AgentGateway makes is visible to governance systems through stable capability identifiers, enabling real-time oversight, compliance monitoring, risk-reward prioritization, and anomaly detection.

## Architecture

```mermaid
graph TB
    subgraph "AgentGateway Runtime Process"
        WS[WebSocket Handler<br/>Routing & Connection Decisions]
        REPL[REPL Conversation Manager<br/>Conversation Flow Decisions]
        MCP_CLIENT[MCP Client<br/>tools/call, prompts/get, resources/read, tasks/*]
        LLM[LLM Router<br/>chat, embed on specific models]
        AUTH[Authorization Layer<br/>Policy & Capability Decisions]
        ACC_LOADER[ACC Integration<br/>Load & Cache acc.yaml]
    end
    
    subgraph "Authorization Capability Catalog (ACC)"
        ACC_YAML[acc.yaml<br/>Gemara #CapabilityCatalog<br/>capability_id = SHA-256 hash]
        ACC_LOADER -.loads.-> ACC_YAML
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
        LLM -.observes.-> EBPF
        AUTH -.observes.-> EBPF
        
        EBPF --> LINUX_ADAPTER
        TETRAGON --> LINUX_ADAPTER
        CILIUM --> LINUX_ADAPTER
        AUDITD --> LINUX_ADAPTER
    end
    
    subgraph "Kernel Interface Layer"
        ADAPTER_MGR[Adapter Manager<br/>Linux Adapter Lifecycle & Configuration]
        TRANSLATOR[Event Translation Layer<br/>Linux Events → action, resource pairs]
        ACC_LOOKUP[ACC Capability Lookup<br/>action, resource → capability_id]
        UNMAPPED[Unmapped Capability Tracker<br/>Log unmapped action-resource for governance review]
        AUTH_CTX[Authorization Context Tracker<br/>capability_id + Policy + Tokens]
        STREAM_MGR[Event Stream Manager<br/>Real-Time Event Distribution]
        
        LINUX_ADAPTER --> ADAPTER_MGR
        ADAPTER_MGR --> TRANSLATOR
        TRANSLATOR --> ACC_LOOKUP
        ACC_LOOKUP -->|capability_id found| AUTH_CTX
        ACC_LOOKUP -->|capability_id not found| UNMAPPED
        UNMAPPED --> AUTH_CTX
        AUTH_CTX --> STREAM_MGR
        
        ACC_LOADER --> ACC_LOOKUP
        AUTH --> AUTH_CTX
        MCP_CLIENT --> TRANSLATOR
        LLM --> TRANSLATOR
        WS --> STREAM_MGR
    end
    
    subgraph "GovOps Framework"
        RES[Resource Tree<br/>Hierarchical Resources]
        STREAM_MGR --> RES
    end
    
    subgraph "Governance Systems (Observers)"
        GOV[Governance Oversight<br/>Subscribe to Event Streams<br/>Filter by capability_id, risk-tier, business-impact]
        AUDIT[Audit Systems<br/>Subscribe to Event Streams]
        MONITOR[Monitoring Dashboards<br/>Subscribe to Event Streams<br/>Show unmapped capabilities]
    end
    
    STREAM_MGR ==>|Real-Time Event Stream<br/>with capability_id when mapped| GOV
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
    style ACC_LOOKUP fill:#9cf,stroke:#333,stroke-width:3px
    style ACC_LOADER fill:#9cf,stroke:#333,stroke-width:3px
    style AUTH_CTX fill:#9cf,stroke:#333,stroke-width:3px
    style MCP_REMOTE fill:#ccc,stroke:#999,stroke-width:2px,stroke-dasharray: 5 5
    style MCP_REMOTE2 fill:#ccc,stroke:#999,stroke-width:2px,stroke-dasharray: 5 5
    style ACC_YAML fill:#ff9,stroke:#333,stroke-width:3px
```

### Data Flow Direction

**FROM AgentGateway → TO Platform Adapters:**

AgentGateway executes its normal operations (MCP tool calls, LLM model access, resource operations, task management). Platform adapters passively observe AgentGateway's process behavior:
- System calls (file access, network connections, process spawns)
- Security-relevant events (authentication attempts, authorization checks)
- Authorization context lifecycle (created, updated, revoked, expired, completed)
- Runtime binding information

**FROM Platform Adapters → TO Event Translation Layer:**

Platform adapters translate raw OS events into normalized **(action, resource)** pairs:
- **MCP Tool Call Event**: `tools/call` + `mcp://github/tool/delete_repository`
- **LLM Model Event**: `chat` + `llm-model:openai/gpt-5-mini`
- **MCP Resource Event**: `resources/read` + `mcp-resource:inventory/prod`
- **MCP Task Event**: `tasks/update` + `mcp-task:github/task-123`
- **HTTPRoute Event**: `POST` + `k8s://namespace/HTTPRoute/payments`
- **Connection Event**: `connect` + `gateway://prod/agent-listener`

**FROM Event Translation → TO ACC Capability Lookup:**

The **(action, resource)** pair is looked up in the loaded `acc.yaml` catalog:
- **If Capability Found**: Retrieve `capability_id` (SHA-256 hash), `risk-tier`, `business-impact`, and other governance metadata
- **If Capability Not Found**: Mark as unmapped, log the (action, resource) pair for governance review, continue with decision event creation

**FROM ACC Lookup → TO Authorization Context Tracker:**

Create enriched decision event with:
- **capability_id** (when mapped to ACC entry)
- **action** and **resource** (always present)
- **decision** (allow/deny/challenge - always present)
- **unmapped_capability** flag (true if not in ACC)
- **policy_store_id**, **policy_store_version**
- **token identifiers** (jti values only)

**FROM Authorization Context → TO Governance Systems:**

Kernel interface streams events in real-time to subscribed governance systems:
- **Capability Streams**: Live feed of capability exercises with capability_id, risk-tier, business-impact
- **Decision Streams**: Authorization decisions (allow/deny/challenge) for mapped and unmapped capabilities
- **Unmapped Capability Streams**: New (action, resource) pairs not yet in ACC for governance review
- **Authorization Context Streams**: Lifecycle events for authorization contexts
- **Connection Streams**: WebSocket connections and session events

**Key Principles:**
- The kernel interface is a **one-way observability stream**
- Adapters observe AgentGateway's own process behavior passively
- **All events are mapped to (action, resource) pairs** before ACC lookup
- **capability_id is optional** - unmapped capabilities still stream with decision outcomes
- Governance systems consume event streams in real-time
- Governance systems do not push events or control execution
- **Remote MCP servers are NOT observable**—only AgentGateway's decision to route to them
- No persistent storage of events—streams only
- Authorization context metadata is tracked but authorization enforcement is optional
- Clear separation between event collection (adapters), normalization (translator), ACC lookup, and streaming (governance)

### Architecture Components

The architecture introduces a **Linux-based event collection system** with adapters that observe AgentGateway's own runtime behavior, normalize to **(action, resource)** pairs, perform **ACC capability_id lookups**, and stream enriched events to governance systems in real-time:

1. **WebSocket Handler** - Existing component whose routing and connection decisions become observable as capabilities
2. **REPL Conversation Manager** - Existing component whose conversation flow decisions become observable
3. **MCP Client** - Existing component that performs MCP tool calls, resource operations, prompt fetching, and task management - each becomes an observable capability
4. **LLM Router** - Existing component that routes chat, embed, and other LLM requests to specific models - each becomes an observable capability
5. **Authorization Layer** - Existing component whose policy and authorization decisions become observable
6. **ACC Integration** (NEW) - Loads and caches `acc.yaml` (Authorization Capability Catalog), provides (action, resource) → capability_id lookups
7. **Adapter Manager** (NEW) - Manages lifecycle and configuration of Linux event adapters observing AgentGateway
8. **Event Translation Layer** (NEW) - Translates Linux-specific events (syscalls, eBPF events, network events, auditd logs) into normalized **(action, resource)** pairs
9. **ACC Capability Lookup** (NEW) - Queries ACC for capability_id matching (action, resource), tracks unmapped capabilities
10. **Unmapped Capability Tracker** (NEW) - Logs (action, resource) pairs not found in ACC for governance review
11. **Authorization Context Tracker** (NEW) - Tracks authorization context metadata (capability_id when available, action, resource, policy, decision, tokens)
12. **Event Stream Manager** (NEW) - Streams enriched decision events in real-time to subscribed governance systems
13. **GovOps Resource Tree** - Tracks resources that AgentGateway accesses and exposes resource access patterns to governance systems

**ACC Integration Component** (Loads acc.yaml):
- Loads Authorization Capability Catalog from `acc.yaml` (Gemara `#CapabilityCatalog` with Authorization Capability Profile)
- Caches capability entries: capability_id (SHA-256), action, resource, risk-tier, business-impact, description, group
- Provides fast lookup: (action, resource) → capability_id
- Reloads catalog when file changes
- Reports catalog version to governance systems

**Event Translation Layer** (Creates action-resource pairs):
- Receives Linux-specific events from adapter (filtered to AgentGateway's process)
- Translates syscalls into (action, resource) pairs (e.g., open() → `read` + `/workspace/file.txt`)
- Translates network events into (action, resource) pairs (e.g., connect() → `tools/call` + `mcp://github/tool/create_issue`)
- Translates MCP operations into (action, resource) pairs:
  - `tools/call` + `mcp://github/tool/delete_repository`
  - `prompts/get` + `mcp-prompt:github/deploy-guide`
  - `resources/read` + `mcp-resource:inventory/prod`
  - `resources/subscribe` + `mcp-resource:inventory/prod`
  - `tasks/get`, `tasks/update`, `tasks/cancel` + `mcp-task:github/task-123`
- Translates LLM operations into (action, resource) pairs:
  - `chat` + `llm-model:openai/gpt-5-mini`
  - `embed` + `llm-model:openai/text-embedding-3`
- Translates HTTPRoute operations: HTTP method + Kubernetes HTTPRoute
- Passes (action, resource) to ACC Capability Lookup

**ACC Capability Lookup Component**:
- Receives (action, resource) pair from Event Translation Layer
- Queries loaded ACC cache for matching capability entry
- **If Found**: Returns capability_id, risk-tier, business-impact, and other governance metadata
- **If Not Found**: Returns None, forwards (action, resource) to Unmapped Capability Tracker
- Does NOT block event streaming - decision events flow regardless of ACC mapping

**Unmapped Capability Tracker Component**:
- Logs (action, resource) pairs that have no ACC entry
- Aggregates unmapped capabilities over time windows
- Periodically reports unmapped capability candidates to governance systems
- Provides input for ACC governance review: which new capabilities should be added to `acc.yaml`

**Linux Event Adapter** (Observes AgentGateway's OS-level behavior):
- Integrates with eBPF, Tetragon, Cilium, auditd to capture AgentGateway's system calls, security events, network activity, and audit logs

**Key Adapter Capabilities**:
- **Passive Observation**: Observe AgentGateway's process behavior without interfering
- **Event Collection**: Subscribe to Linux-specific event streams (eBPF programs, Tetragon, Cilium, auditd) filtered to AgentGateway's process
- **Event Filtering**: Filter events by type, resource pattern to reduce noise
- **Event Translation**: Map Linux events to (action, resource) pairs for ACC lookup
- **Authorization Context Extraction**: Extract authorization metadata from AgentGateway's runtime when available
- **Real-Time Streaming**: Forward events immediately to governance systems with minimal buffering
- **Health Monitoring**: Report adapter health status to governance systems

**What Is NOT Observable**:
- Remote MCP server internal behavior (only AgentGateway's decision to route to them)
- LLM provider internal operations (only AgentGateway's API calls to them)
- External service internals (only AgentGateway's interactions with them)

## Sequence Diagrams

### Platform Event Collection with ACC Lookup Flow

```mermaid
sequenceDiagram
    participant AGW as AgentGateway Process<br/>(Makes Decisions)
    participant OS as Operating System<br/>(Platform Events)
    participant Adapter as Linux Event Adapter<br/>(Observes AGW)
    participant Translator as Event Translator
    participant ACC as ACC Capability Lookup<br/>(acc.yaml cache)
    participant Unmapped as Unmapped Tracker
    participant AuthCtx as Authorization Context Tracker
    participant Stream as Event Stream Manager
    participant GovSys as Governance System
    
    Note over AGW: AgentGateway calls MCP tool<br/>(syscall: connect to MCP server)
    AGW->>OS: syscall: connect("mcp-server-github", "tools/call:delete_repository")
    OS->>Adapter: event: SYSCALL_CONNECT(pid=AGW, action=tools/call, resource=github/delete_repository)
    
    Adapter->>Adapter: filter_event(event) → keep (is AgentGateway process)
    Adapter->>Translator: translate_to_action_resource(platform_event)
    
    Note over Translator: Map syscall to (action, resource)
    Translator->>Translator: extract_action_resource()<br/>→ (tools/call, mcp://github/tool/delete_repository)
    
    Translator->>ACC: lookup_capability_id(action="tools/call", resource="mcp://github/tool/delete_repository")
    
    alt Capability found in acc.yaml
        ACC-->>Translator: capability_id=3c6e0df..., risk-tier=critical, business-impact=revenue-critical
        Translator->>AuthCtx: create_decision_event(action, resource, capability_id, metadata)
    else Capability not in acc.yaml
        ACC-->>Translator: capability_id=None, unmapped=true
        Translator->>Unmapped: log_unmapped_capability(action, resource)
        Unmapped-->>GovSys: notify: unmapped capability for governance review
        Translator->>AuthCtx: create_decision_event(action, resource, capability_id=None, unmapped=true)
    end
    
    AuthCtx->>AuthCtx: lookup_auth_context(pid=AGW)<br/>attach policy, decision, tokens
    
    AuthCtx-->>Stream: decision_event(action, resource, capability_id, decision, policy)
    
    Note over Stream: Stream event to governance<br/>with capability_id when available
    Stream->>GovSys: event_stream → DecisionEvent(action=tools/call, resource=mcp://github/tool/delete_repository,<br/>capability_id=3c6e0df..., decision=allow, risk-tier=critical)
    
    Note over GovSys: Governance observes AgentGateway's decision<br/>in real-time, enriched with ACC metadata
```

### MCP Tool Call with ACC Enrichment

```mermaid
sequenceDiagram
    participant Client as CLI Client
    participant AGW as AgentGateway<br/>(MCP Client)
    participant ACC as ACC Lookup
    participant Stream as Event Stream Manager
    participant MCP as Remote MCP Server<br/>(NOT OBSERVABLE)
    participant GovSys as Governance System
    
    Client->>AGW: WebSocket: Execute MCP tool (github/delete_repository)
    
    Note over AGW: AgentGateway decides to call tool
    AGW->>AGW: action = tools/call<br/>resource = mcp://github/tool/delete_repository
    AGW->>ACC: lookup_capability_id(tools/call, mcp://github/tool/delete_repository)
    ACC-->>AGW: capability_id=3c6e0df..., risk-tier=critical
    
    AGW->>Stream: stream_decision_event(action, resource, capability_id, decision=allow, timestamp)
    Stream->>GovSys: event_stream → DecisionEvent(capability_id=3c6e0df..., action=tools/call,<br/>resource=mcp://github/tool/delete_repository, decision=allow, risk-tier=critical)
    
    Note over AGW: AgentGateway invokes MCP server
    AGW->>MCP: MCP request: tools/call delete_repository
    
    Note over MCP: MCP server processes internally<br/>(THIS IS NOT OBSERVABLE)
    
    MCP-->>AGW: MCP response
    
    Note over AGW: Capability execution complete
    AGW->>Stream: stream_completion_event(capability_id, result, duration)
    Stream->>GovSys: event_stream → CapabilityComplete(capability_id=3c6e0df..., result=success, duration=250ms)
    
    AGW-->>Client: Response to client
    
    Note over GovSys: Governance observes AgentGateway's capability exercise<br/>with ACC-enriched metadata (risk-tier, business-impact)
```

### Unmapped Capability Discovery Flow

```mermaid
sequenceDiagram
    participant AGW as AgentGateway<br/>(LLM Router)
    participant Translator as Event Translator
    participant ACC as ACC Lookup
    participant Unmapped as Unmapped Tracker
    participant Stream as Event Stream Manager
    participant GovSys as Governance System
    
    Note over AGW: AgentGateway routes LLM request<br/>to new model not in ACC
    AGW->>AGW: action = chat<br/>resource = llm-model:anthropic/claude-opus-4
    
    AGW->>Translator: observed_event(action=chat, resource=llm-model:anthropic/claude-opus-4)
    Translator->>ACC: lookup_capability_id(chat, llm-model:anthropic/claude-opus-4)
    
    Note over ACC: Capability not found in acc.yaml
    ACC-->>Translator: capability_id=None, unmapped=true
    
    Translator->>Unmapped: log_unmapped_capability(action=chat, resource=llm-model:anthropic/claude-opus-4)
    Unmapped->>Unmapped: aggregate_unmapped_capabilities()<br/>count occurrences, first seen, last seen
    
    Note over Translator: Decision event still created<br/>with action-resource but no capability_id
    Translator->>Stream: decision_event(action=chat, resource=llm-model:anthropic/claude-opus-4,<br/>capability_id=None, unmapped=true, decision=allow)
    
    Stream->>GovSys: event_stream → DecisionEvent(action=chat, resource=llm-model:anthropic/claude-opus-4,<br/>unmapped=true, decision=allow)
    
    Note over Unmapped: Periodic report of unmapped capabilities
    Unmapped->>GovSys: unmapped_capability_report → [(chat, llm-model:anthropic/claude-opus-4, count=47, first_seen=...)]
    
    Note over GovSys: Governance reviews unmapped capabilities<br/>adds new entries to acc.yaml
```

## Components and Interfaces

### Component 1: ACC Integration

**Purpose**: Load and cache the Authorization Capability Catalog (acc.yaml) to enable capability_id lookups

**Interface**:
```pascal
INTERFACE ACCIntegration
  // ACC Loading and Caching
  PROCEDURE load_acc_catalog(path: FilePath): Result
  PROCEDURE reload_acc_catalog(): Result
  PROCEDURE get_catalog_version(): String
  
  // Capability Lookup (PRIMARY)
  PROCEDURE lookup_capability_id(action: String, resource: String): Option<CapabilityEntry>
  PROCEDURE list_all_capabilities(): [CapabilityEntry]
  
  // Cache Management
  PROCEDURE get_cache_stats(): CacheStats
  PROCEDURE clear_cache(): Result
END INTERFACE

STRUCTURE CapabilityEntry
  capability_id: CapabilityID         // SHA-256 hash of group|action|resource
  action: String                      // e.g., "tools/call", "chat", "resources/read"
  resource: String                    // e.g., "mcp://github/tool/delete_repository"
  risk_tier: RiskTier                 // critical, high, medium, low
  business_impact: Option<String>     // revenue-critical, customer-trust, etc.
  data_sensitivity: Option<DataSensitivity>  // restricted, confidential, internal, public
  geography: Option<String>
  org_unit: Option<String>
  description: String
  group: String
END STRUCTURE

ENUM RiskTier
  CRITICAL
  HIGH
  MEDIUM
  LOW
END ENUM

ENUM DataSensitivity
  RESTRICTED
  CONFIDENTIAL
  INTERNAL
  PUBLIC
END ENUM

TYPE CapabilityID = String            // SHA-256 hex digest
```

**Responsibilities**:
- Load acc.yaml (Gemara `#CapabilityCatalog`) at startup
- Cache all capability entries for fast lookup
- Provide (action, resource) → CapabilityEntry lookup
- Reload catalog when file changes
- Report catalog version to governance systems
- Return None for capabilities not in ACC (unmapped)
- Track cache hits and misses for observability

### Component 2: ACC Capability Lookup

**Purpose**: Query loaded ACC for capability_id matching observed (action, resource) pairs

**Interface**:
```pascal
INTERFACE ACCCapabilityLookup
  // Primary Lookup Flow
  PROCEDURE lookup(action: String, resource: String): LookupResult
  PROCEDURE normalize_action_resource(action: String, resource: String): NormalizedPair
  
  // Lookup Statistics
  PROCEDURE get_lookup_stats(): LookupStats
  PROCEDURE get_hit_rate(): Float
END INTERFACE

STRUCTURE LookupResult
  VARIANT Found(entry: CapabilityEntry)
  VARIANT NotFound(action: String, resource: String)
END STRUCTURE

STRUCTURE NormalizedPair
  action: String
  resource: String
END STRUCTURE

STRUCTURE LookupStats
  total_lookups: Integer
  cache_hits: Integer
  cache_misses: Integer
  unmapped_count: Integer
END STRUCTURE
```

**Responsibilities**:
- Receive (action, resource) pairs from Event Translation Layer
- Normalize action and resource strings for consistent matching
- Query ACC cache for matching capability entry
- Return CapabilityEntry with capability_id, risk-tier, business-impact when found
- Return NotFound variant for unmapped capabilities
- Track lookup statistics (hits, misses, unmapped count)
- Do NOT block event streaming - forward to next component regardless of lookup result

### Component 3: Unmapped Capability Tracker

**Purpose**: Log and aggregate (action, resource) pairs not found in ACC for governance review

**Interface**:
```pascal
INTERFACE UnmappedCapabilityTracker
  // Unmapped Capability Logging
  PROCEDURE log_unmapped(action: String, resource: String, timestamp: Timestamp): Result
  PROCEDURE aggregate_unmapped(time_window: TimeWindow): [UnmappedCapability]
  
  // Reporting
  PROCEDURE generate_unmapped_report(time_window: TimeWindow): UnmappedReport
  PROCEDURE stream_unmapped_to_governance(): Result
END INTERFACE

STRUCTURE UnmappedCapability
  action: String
  resource: String
  occurrence_count: Integer
  first_seen: Timestamp
  last_seen: Timestamp
  sample_decisions: [Decision]        // Sample allow/deny/challenge outcomes
END STRUCTURE

STRUCTURE UnmappedReport
  time_window: TimeWindow
  total_unmapped_capabilities: Integer
  capabilities: [UnmappedCapability]
  recommended_acc_additions: [CapabilityCandidate]
END STRUCTURE

STRUCTURE CapabilityCandidate
  action: String
  resource: String
  suggested_capability_id: CapabilityID  // SHA-256 of generated group|action|resource
  suggested_risk_tier: RiskTier          // Inferred from decision patterns
  occurrence_count: Integer
END STRUCTURE
```

**Responsibilities**:
- Receive unmapped (action, resource) pairs from ACC Capability Lookup
- Log each unmapped occurrence with timestamp
- Aggregate unmapped capabilities over time windows
- Track occurrence counts, first seen, last seen
- Periodically report unmapped capabilities to governance systems
- Generate capability candidates with suggested metadata for ACC addition
- Provide input for governance workflow: which capabilities to add to acc.yaml

### Component 4: Event Stream Manager

**Purpose**: Stream AgentGateway's decision events in real-time to subscribed governance systems, with ACC enrichment when available

**Interface**:
```pascal
INTERFACE EventStreamManager
  // Event Streaming (to Governance Systems - PRIMARY)
  PROCEDURE subscribe_to_stream(filters: StreamFilter, callback: EventCallback): SubscriptionID
  PROCEDURE unsubscribe(subscription_id: SubscriptionID): Result
  PROCEDURE list_active_subscriptions(): [SubscriptionInfo]
  
  // Event Publishing (from AgentGateway internal components)
  PROCEDURE publish_capability_event(action: String, resource: String, capability_id: Option<CapabilityID>,
                                      decision: Decision, timestamp: Timestamp): Result
  PROCEDURE publish_unmapped_capability_event(action: String, resource: String, decision: Decision): Result
  PROCEDURE publish_authorization_context_event(event_type: ContextLifecycleEvent, context: AuthorizationContext): Result
  PROCEDURE publish_connection_event(event_type: ConnectionEventType, client_info: ClientInfo, timestamp: Timestamp): Result
  
  // Stream Management
  PROCEDURE get_stream_health(): StreamHealthStatus
  PROCEDURE get_event_throughput_stats(): ThroughputStats
END INTERFACE

STRUCTURE StreamFilter
  capability_ids: Option<[CapabilityID]>     // Filter by specific capabilities
  actions: Option<[String]>                  // Filter by action type
  resource_patterns: Option<[String]>        // Filter by resource pattern
  risk_tiers: Option<[RiskTier]>             // Filter by risk tier (from ACC)
  business_impacts: Option<[String]>         // Filter by business impact
  include_unmapped: Option<Boolean>          // Include unmapped capabilities
  time_window: Option<TimeWindow>
END STRUCTURE

TYPE EventCallback = PROCEDURE(event: DecisionEvent): Unit
```

**Responsibilities**:
- Accept event publications from AgentGateway's internal components
- Stream events in real-time to subscribed governance systems
- Support filtering by capability_id, action, resource, risk-tier, business-impact, unmapped flag
- Handle backpressure from slow governance subscribers
- Track active subscriptions and their health
- Provide stream health monitoring for governance systems
- No persistent storage—events are streamed only
- Include ACC metadata (risk-tier, business-impact) in streamed events when capability_id is mapped

### Component 5: Event Translation Layer

**Purpose**: Translate Linux-specific events (syscalls, eBPF events, network events, auditd logs) into normalized **(action, resource)** pairs

**Interface**:
```pascal
INTERFACE EventTranslator
  // Event Translation (from Linux Event Adapter - PRIMARY)
  PROCEDURE translate_syscall_event(event: SyscallEvent): Option<ActionResourcePair>
  PROCEDURE translate_network_event(event: NetworkEvent): Option<ActionResourcePair>
  PROCEDURE translate_security_event(event: SecurityEvent): Option<ActionResourcePair>
  PROCEDURE translate_ebpf_event(event: EBPFEvent): Option<ActionResourcePair>
  PROCEDURE translate_auditd_event(event: AuditdEvent): Option<ActionResourcePair>
  
  // MCP-Specific Translation
  PROCEDURE translate_mcp_tool_call(server: String, tool: String): ActionResourcePair
  PROCEDURE translate_mcp_resource_access(server: String, uri: String, mcp_action: String): ActionResourcePair
  PROCEDURE translate_mcp_prompt(server: String, prompt: String): ActionResourcePair
  PROCEDURE translate_mcp_task(server: String, task: String, mcp_action: String): ActionResourcePair
  
  // LLM-Specific Translation
  PROCEDURE translate_llm_request(provider: String, model: String, operation: String): ActionResourcePair
  
  // Translation Configuration
  PROCEDURE configure_translation_rules(rules: [TranslationRule]): Result
  PROCEDURE get_translation_stats(): TranslationStats
END INTERFACE

STRUCTURE ActionResourcePair
  action: String              // Normalized action verb
  resource: String            // Normalized resource identifier
  source_event_type: String   // For diagnostics
END STRUCTURE

STRUCTURE SyscallEvent
  pid: ProcessID
  syscall_name: String            // Linux syscall name (e.g., "open", "connect", "execve")
  parameters: JSON
  timestamp: Timestamp
  return_value: Integer
END STRUCTURE

STRUCTURE NetworkEvent
  pid: ProcessID
  event_type: String              // connect, accept, send, recv
  remote_address: String
  protocol: String
  timestamp: Timestamp
END STRUCTURE
```

**Responsibilities**:
- Receive Linux-specific events from adapter (filtered to AgentGateway's process)
- Translate syscalls into (action, resource) pairs
- Translate network events into (action, resource) pairs
- Translate MCP operations into (action, resource) pairs:
  - tools/call + mcp://server/tool/name
  - prompts/get + mcp-prompt:server/prompt-name
  - resources/read, resources/subscribe + mcp-resource:server/uri
  - tasks/get, tasks/update, tasks/cancel + mcp-task:server/task-id
- Translate LLM operations into (action, resource) pairs:
  - chat, embed, generate + llm-model:provider/model-name
- Translate HTTPRoute operations: HTTP method + k8s://namespace/HTTPRoute/name
- Pass (action, resource) pairs to ACC Capability Lookup
- Filter out irrelevant events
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

**Note**: This roadmap describes a minimal viable demo focusing on MCP tool call observability with eBPF on Linux. Full production implementation (multi-adapter support, comprehensive error handling, performance optimization, WebSocket streaming) would require additional 8-12 weeks.

### Demo Scope Limitations

**Included in Demo**:
- eBPF adapter for Linux only
- MCP tool call observability only (tools/call events)
- Mock ACC integration with 5-10 hardcoded capability entries (in-memory)
- Simple JSON output to stdout or file (no WebSocket streaming)
- Basic error logging
- Single-threaded event processing

**Excluded from Demo** (Future Work):
- Tetragon, Cilium, auditd integration
- macOS and Windows adapters
- File operations, network operations, process execution observability
- Full ACC YAML loading and catalog management
- WebSocket-based governance system integration
- Production-grade performance optimization
- Comprehensive error handling and resilience
- Authorization context tracking
- Resource tree tracking
- Event filtering and subscription management
- Backpressure handling for slow consumers

### Phase 1: Core Data Models and Simple Event Stream (Week 1)

**Deliverables**:
- Define Rust structs for `DecisionEvent`, `ActionResourcePair`, `CapabilityEntry`
- Implement simple event stream that outputs JSON to stdout or file
- Create mock ACC with 5-10 hardcoded capability entries for MCP tool calls:
  - `tools/call` + `mcp://github/tool/create_issue` → capability_id, risk-tier
  - `tools/call` + `mcp://github/tool/delete_repository` → capability_id, risk-tier
  - `tools/call` + `mcp://slack/tool/send_message` → capability_id, risk-tier
  - (add 2-7 more examples)
- Implement ACC lookup function: `lookup_capability_id(action, resource) → Option<CapabilityEntry>`
- Basic logging infrastructure

**Testing**: Unit tests for data models and ACC lookup with hardcoded entries

### Phase 2: eBPF Adapter for MCP Tool Calls (Week 2)

**Deliverables**:
- Implement basic eBPF probe to capture AgentGateway's network syscalls (connect, sendto)
- Filter eBPF events to AgentGateway process only (by PID)
- Parse MCP tool call information from syscall parameters (server name, tool name)
- Create event translator: Linux syscall → `(action="tools/call", resource="mcp://server/tool/name")`
- Wire eBPF events to event translator
- Basic adapter health monitoring (adapter running/stopped)

**Testing**: Integration tests with eBPF capturing real MCP tool calls from AgentGateway

**Dependencies**: `libbpf` or `aya` (Rust eBPF library)

### Phase 3: ACC Integration and Enrichment (Week 3)

**Deliverables**:
- Wire event translator output to ACC lookup
- Enrich decision events with capability_id, risk-tier, business-impact from ACC
- Handle unmapped capabilities: log (action, resource) pairs not in mock ACC
- Add unmapped capability counter and logging
- Create enriched JSON output format:
  ```json
  {
    "event_id": "uuid",
    "timestamp": "ISO8601",
    "action": "tools/call",
    "resource": "mcp://github/tool/delete_repository",
    "capability_id": "3c6e0df...",
    "risk_tier": "critical",
    "business_impact": "revenue-critical",
    "decision": "allow"
  }
  ```
- Output enriched events to stdout or file (JSON Lines format)

**Testing**: End-to-end tests with mock ACC lookup, verify enrichment, test unmapped capability handling

### Phase 4: End-to-End Demo and Documentation (Week 4)

**Deliverables**:
- End-to-end demo script:
  1. Start eBPF adapter (attach to AgentGateway PID)
  2. Trigger MCP tool call from AgentGateway (e.g., github/create_issue)
  3. Capture eBPF event
  4. Translate to (action, resource) pair
  5. Lookup capability_id in mock ACC
  6. Output enriched JSON event to stdout/file
- Demo video or walkthrough showing:
  - AgentGateway making MCP tool call
  - Real-time JSON output with capability_id and risk-tier
  - Unmapped capability detection
- Basic documentation:
  - Setup instructions (eBPF requirements, running adapter)
  - Mock ACC capability entries
  - Output format specification
  - Demo walkthrough
- Clean shutdown and error handling for demo stability

**Testing**: Full demo run-through, verify JSON output correctness, test with 3-5 different MCP tool calls

**Demo Success Criteria**:
- eBPF successfully captures MCP tool calls from AgentGateway
- ACC lookup correctly maps known tool calls to capability_id
- JSON output includes action, resource, capability_id, risk-tier
- Unmapped capabilities are logged
- Demo runs reliably for 10+ consecutive tool calls

### Future Production Implementation (Post-Demo, 8-12 weeks)

**Phase 5: Multi-Adapter Support**:
- Integrate Tetragon SDK for security observability
- Integrate Cilium SDK for network event monitoring
- Integrate auditd for security audit logs
- Add macOS Endpoint Security Framework adapter
- Add Windows ETW and Security API adapters

**Phase 6: Comprehensive Event Types**:
- File operations observability (read, write, delete)
- Network operations observability (connect, accept, send, recv)
- Process execution observability (spawn, exec, fork)
- LLM model access observability
- HTTPRoute access observability
- Authorization context lifecycle tracking

**Phase 7: Full ACC Implementation**:
- Load ACC from YAML file (Gemara `#CapabilityCatalog`)
- ACC catalog versioning and reload
- Cache management and optimization
- Comprehensive capability coverage

**Phase 8: Governance Integration**:
- WebSocket-based event streaming to governance systems
- Subscription management (subscribe, filter, unsubscribe)
- Real-time event delivery with filtering
- Backpressure handling for slow subscribers
- Multiple concurrent governance system support

**Phase 9: Performance and Resilience**:
- Event batching for high throughput
- Efficient serialization (Protocol Buffers, MessagePack)
- Adapter failure recovery with exponential backoff
- Comprehensive error handling
- Load testing and optimization
- Production monitoring and alerting

**Phase 10: Production Readiness**:
- Comprehensive documentation
- Security hardening
- Event integrity verification
- Deployment automation
- Chaos testing and failure drills
