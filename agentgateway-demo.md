# Design Document: GovOps Capability Observability for AgentGateway

## Overview

This design instruments AgentGateway's existing Policy Decision Point (PDP) to emit semantic capability decisions via OpenTelemetry. External GovOps consumers enrich these decisions with Agent Capability Catalog (ACC) context to provide observable governance data.

**Core Proposition**: A PDP already knows which capability it is deciding. GovOps makes that capability observable by emitting semantic decisions that external governance systems can enrich with enterprise context.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│ Governance Layer (GovOps)                                   │
│   ACC.yaml (capability inventory + risk context)            │
│      ↓ enrichment (EXTERNAL to AgentGateway)                │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ Authorization Layer (PDP)                                   │
│   AgentGateway                                              │
│      ↓ CapabilityDecision via OTel                          │
│      action + resource + decision + decision_id + policy    │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ Execution Layer                                             │
│   outbound MCP / LLM / HTTP calls                           │
│      ↓ (FUTURE: correlation via decision_id)                │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ Runtime Observability Layer (FUTURE - Phase 2)              │
│   eBPF / Tetragon / ETW / ES                                │
│      ↓ runtime evidence correlated to decision_id           │
└─────────────────────────────────────────────────────────────┘
```

## Instrumentation Points

AgentGateway already has authorization points in these functions:

```rust
// MCP authorization
authorize_with_ctx()              // mcp:tools/call
authorize_prompt_request()        // mcp:prompts/get
authorize_resource_request()      // mcp:resources/read, mcp:resources/subscribe, mcp:resources/unsubscribe
authorize_task_request()          // mcp:tasks/get, mcp:tasks/update, mcp:tasks/cancel

// LLM authorization
model_authorized()                // llm:chat, llm:embed
```

Each function emits a CapabilityDecision event via existing OTel/tracing infrastructure.

## Data Model

### CapabilityDecision Event

```rust
struct CapabilityDecision {
    // Unique identifier for this decision (for future correlation)
    decision_id: String,
    
    // Protocol-native action (e.g., "mcp:tools/call", "llm:chat")
    action: String,
    
    // Structured resource representation
    resource: Resource,
    
    // Authorization decision
    decision: Decision,  // Allow | Deny
    
    // Policy that produced this decision
    policy_id: String,
    policy_version: String,
    
    // PDP making the decision
    observer: String,  // "AgentGateway"
    
    // Actor requesting the capability
    principal: String,      // "alice", "agent://release-bot", "workload://foo"
    principal_id: String,   // subject from JWT
    issuer: Option<String>,
    audience: Option<String>,
    credential_jti: Option<String>,
    
    // Timestamp
    timestamp: DateTime<Utc>,
    
    // Optional capability identifier (deterministic: SHA-256 of canonical action+resource)
    capability_id: Option<String>,
    
    // Was this capability found in ACC?
    mapped: bool,
}
```

### Resource Structure

```rust
struct Resource {
    // Resource type (e.g., "mcp.tool", "mcp.resource", "llm.model")
    resource_type: String,
    
    // Resource target (e.g., "github", "inventory", "openai")
    resource_target: String,
    
    // Resource identifier (e.g., "delete_repository", "prod/customer/123", "gpt-5")
    resource_id: String,
}
```

**Examples:**
- `mcp.tool:github/delete_repository`
- `mcp.resource:inventory://prod/customer/123`
- `llm.model:openai/gpt-5`
- `mcp.resource:postgres://orders/table/customers`

### Protocol-Native Actions

AgentGateway uses protocol-native actions, NOT generic CRUD:

```
mcp:tools/call
mcp:prompts/get
mcp:resources/read
mcp:resources/subscribe
mcp:resources/unsubscribe
mcp:tasks/get
mcp:tasks/update
mcp:tasks/cancel
llm:chat
llm:embed
http:GET
http:POST
```

## Implementation

### Week 1: Instrument PDP Decision Points

1. Add `CapabilityDecision` struct to AgentGateway
2. At each `authorize_*` function, emit CapabilityDecision via OTel span attributes
3. Include: decision_id, action, resource, decision, policy_id, principal, timestamp
4. Optionally compute capability_id as SHA-256(canonical action + resource)
5. Set mapped=false (ACC enrichment happens externally)

### Week 2: Demo with 3 Capabilities

Test with these scenarios:

| Capability | Action | Resource | Expected Decision |
|------------|--------|----------|-------------------|
| Delete GitHub repo | mcp:tools/call | mcp.tool:github/delete_repository | DENY |
| Subscribe to inventory | mcp:resources/subscribe | mcp.resource:inventory/prod | ALLOW |
| Read inventory | mcp:resources/read | mcp.resource:inventory/prod | ALLOW |
| Chat with GPT-5-mini | llm:chat | llm.model:openai/gpt-5-mini | ALLOW |

**Key insight**: Same resource (`inventory/prod`), different capabilities (`subscribe` vs `read`)

### Week 3: External GovOps Consumer

Build simple consumer (Go/Python) that:
1. Reads CapabilityDecision events from OTel collector
2. Loads ACC.yaml (capability inventory with risk-tier, business-impact)
3. Enriches decisions with ACC metadata (set mapped=true if found)
4. Outputs dashboard showing capability decisions with governance context

**Demo Output:**

```
| Capability                              | Decision | Risk     | Count |
|-----------------------------------------|----------|----------|-------|
| tools/call:github/delete_repository     | DENY     | Critical |     3 |
| tools/call:github/create_issue          | ALLOW    | Medium   |    12 |
| resources/subscribe:inventory/prod      | ALLOW    | High     |     2 |
| resources/read:inventory/prod           | ALLOW    | Medium   |     5 |
| chat:openai/gpt-5-mini                  | ALLOW    | Medium   |    37 |
```

## Correctness Properties

1. **Every PDP decision produces exactly one CapabilityDecision event** OR observable telemetry loss
2. **Every CapabilityDecision contains canonical action + resource**
3. **Every mapped capability_id resolves to same canonical action/resource** (deterministic SHA-256)
4. **capability_id is deterministic and optional** (AgentGateway computes it, but does NOT load ACC)
5. **Unmapped capabilities are explicitly marked** (mapped=false when emitted by AgentGateway)

## Security Considerations

- **PDP emits decisions, NOT full JWT tokens**: Include principal_id, issuer, audience, credential_jti only
- **decision_id is correlation key**: Enables future runtime observability correlation without coupling
- **ACC enrichment is external**: AgentGateway does NOT load or cache ACC.yaml

## Dependencies

- Existing OpenTelemetry/tracing infrastructure in AgentGateway
- External OTel collector for event aggregation
- External GovOps consumer for ACC enrichment

## Future Work: Runtime Observability (Phase 2)

AFTER capability observability works, add kernel correlation using decision_id:

```
Authorization Decision:
  decision_id: d-123
  action: mcp:tools/call
  resource: mcp.tool:github/delete_repository
  decision: allow
  capability_id: c-456

Runtime Evidence (from eBPF):
  decision_id: d-123
  connect: 10.0.4.32:443
  
Runtime Evidence:
  decision_id: d-123
  read: /etc/ssl/cert.pem
```

This proves: "After capability X was authorized, what did the runtime actually do?"

## Timeline

- **Week 1**: Instrument PDP decision points with CapabilityDecision emission
- **Week 2**: Demo 3-4 capability decisions with different actions/resources
- **Week 3**: Build external GovOps consumer with ACC enrichment and dashboard
