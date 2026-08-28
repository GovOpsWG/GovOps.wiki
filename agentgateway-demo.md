# Design Document: GovOps Capability Observability for AgentGateway

## Overview

AgentGateway performs authorization decisions at several request-processing points: it determines whether an action on a resource is allowed given context expressed in CEL. This design instruments those decision points to make the underlying capability observable. External GovOps consumers enrich these observations with Authorization Capability Catalog (ACC) context to provide observable governance data.

**Core Proposition**: When AgentGateway decides whether an operation is allowed, it often already knows the action and resource. GovOps makes that capability explicit and observable by emitting semantic observations that external governance systems can enrich with enterprise context.

## Goals / Non-Goals

### Goals
- Emit semantic capability observations at authorization-aware decision points
- Expose the action and resource AgentGateway evaluates during authorization
- Enable external GovOps enrichment with ACC context
- Provide observation_id for future runtime correlation
- Maintain protocol fidelity (emit actual protocol operations, not CRUD abstractions)

### Non-Goals
- Change CEL evaluation logic or authorization behavior
- Parse CEL policies to infer capabilities
- Load or cache ACC in AgentGateway
- Perform kernel observation or runtime tracing
- AgentGateway does not assign business meaning, risk, ownership, or ACC membership to observed capabilities
- Modify MCP/LLM routing or execution behavior

## Architecture

```
                    AgentGateway
                         │
           authorization-aware operation
                         │
                         ▼
                CapabilityObservation
          action + resource + outcome
                         │
                    OTel emission
                         │
                         ▼
              External GovOps Consumer
                    /           \
                   /             \
                  ▼               ▼
              ACC.yaml       Unmapped
              lookup         candidates
                  │               │
                  └──────┬────────┘
                         ▼
                 Governance Events
                         │
                         ▼
                 Dashboard / Audit
```

**Future Phase 2 - Runtime Correlation:**

```
AgentGateway
     │
     │ observation_id
     ▼
Execution
     │
     ▼
Kernel evidence (FUTURE - Phase 2)
```

**Layer Descriptions:**

- **AgentGateway Authorization Evaluation**: CEL conditions applied at capability-aware decision points
- **Governance Layer (GovOps)**: ACC.yaml (capability inventory + risk context) enrichment (EXTERNAL to AgentGateway)
- **Execution Layer**: outbound MCP / LLM / HTTP calls (FUTURE: correlation via observation_id)
- **Runtime Observability Layer (FUTURE - Phase 2)**: eBPF / Tetragon / ETW / ES runtime evidence correlated to observation_id

## Observed Capability vs ACC Capability

GovOps distinguishes between protocol-level capabilities AgentGateway observes and enterprise capabilities governance defines:

### Observed Capability (from AgentGateway)

Protocol-level capability exercise that AgentGateway evaluated:

```rust
struct ObservedCapability {
    observed_action: String,        // mcp:tools/call
    observed_resource: Resource,    // mcp.tool:payments/transfer
    observed_capability_id: String, // SHA-256 of canonical form
}
```

### ACC Capability (from external GovOps enrichment)

Enterprise capability with governance metadata:

```yaml
capability_id: transfer-funds

action: transfer
resource: funds

risk_tier: critical
owner: payments-team

observed_capabilities:
  - action: mcp:tools/call
    resource:
      type: mcp.tool
      target: payments
      id: transfer

  - action: mcp:tools/call
    resource:
      type: mcp.tool
      target: billing
      id: charge
```

**Key**: Many protocol-level observed capabilities may map to one enterprise ACC capability. This separation enables protocol fidelity (AgentGateway) and enterprise context (GovOps) independently.

## Canonical Representation

To ensure stable capability identity across deployments, we define a canonical form.

### Canonical Form v1

```
govops-observed:v1|<action>|<resource_type>|<resource_target>|<resource_id>

Rules:
- UTF-8 encoding
- Lowercase: action, resource_type
- Preserve case: resource_target, resource_id
- Empty resource_target: ""
- Separator: pipe (|)
- SHA-256 hash of canonical form = observed_capability_id
```

### Examples

```
mcp:tools/call + mcp.tool:github/delete_repository
→ govops-observed:v1|mcp:tools/call|mcp.tool|github|delete_repository
→ SHA-256 → observed_capability_id

llm:chat + llm.model:openai/gpt-5
→ govops-observed:v1|llm:chat|llm.model|openai|gpt-5
→ SHA-256 → observed_capability_id
```

**Determinism**: Same logical capability exercise always produces the same `observed_capability_id`, regardless of CEL policy syntax, AgentGateway version, or time.

## Instrumentation Points

Authorization functions require signature changes to derive protocol-level action + resource at capability-aware authorization points.

### Action/Resource Derivation

| Function | Action Derivation | Resource Derivation |
|----------|-------------------|---------------------|
| `authorize_with_ctx` | `CapabilityAction::ToolsCall` | `mcp.tool:{service}/{tool}` |
| `authorize_prompt_request` | `PromptsGet` | `mcp.prompt:{service}/{prompt}` |
| `authorize_resource_request` | `ResourceRead \| Subscribe \| Unsubscribe` | `mcp.resource:{service}/{uri}` |
| `authorize_task_request` | `TasksGet \| Update \| Cancel` | `mcp.task:{service}/{task_id}` |
| `model_authorized` | `Chat \| Embed` | `llm.model:{provider}/{model}` |

### Killer Demo Requirement

Instrumentation MUST distinguish same resource, different actions as different capabilities:

```rust
// Different capabilities for same resource
mcp:resources/read + mcp.resource:inventory/prod
mcp:resources/subscribe + mcp.resource:inventory/prod
```

### Centralized Authorization Signature

```rust
fn authorize_capability(
    action: CapabilityAction,
    resource: CapabilityResource,
    auth_context: &AuthorizationContext
) -> AuthorizationDecision {
    let decision = evaluate_cel_policy(action, resource, auth_context);
    emit_capability_observation(action, resource, decision, auth_context);
    decision
}
```

## Components and Interfaces

### Component 1: CapabilityObservation Emitter

**Purpose**: Emits semantic capability observations at authorization-aware decision points via OpenTelemetry log records.

**Interface**:
```rust
fn emit_capability_observation(
    action: CapabilityAction,
    resource: CapabilityResource,
    decision: AuthorizationDecision,
    context: &AuthorizationContext
) -> Result<(), TelemetryError>
```

**Responsibilities**:
- Generate observation_id (UUID v7)
- Compute observed_capability_id (SHA-256 of canonical form)
- Extract principal and credential information from context
- Emit OTel log record with stable attributes
- Handle telemetry loss gracefully

### Component 2: OTel Log Exporter

**Purpose**: Exports CapabilityObservation events to external observability systems.

**Interface**: Standard OpenTelemetry log exporter (OTLP, file, stdout)

**Responsibilities**:
- Buffer and batch log records
- Export to configured backends (OTel collector, stdout, file)
- Retry on transient failures
- Report telemetry loss metrics

### Component 3: External GovOps Enrichment Consumer

**Purpose**: Enriches CapabilityObservation events with ACC governance metadata.

**Interface**:
```
Input: OTel log records from collector
Output: Enriched capability observations with ACC context
```

**Responsibilities**:
- Ingest CapabilityObservation events from OTel collector
- Load and parse ACC.yaml capability inventory
- Match canonical observed action/resource pairs against the observed-capability mappings declared in ACC (observed_capability_id may be used as an optimized lookup/deduplication key)
- Enrich matched observations with risk_tier, owner, business impact
- Record unmapped capabilities as candidates for governance review
- Maintain unmapped capability registry with first_seen, last_seen, count
- Emit enriched events for dashboards/alerts

## Data Models

### CapabilityObservation Event

```rust
struct CapabilityObservation {
    observation_id: String,           // UUID v7
    
    observed_action: String,          // mcp:tools/call, llm:chat
    observed_resource: Resource,
    observed_capability_id: String,   // SHA-256 of canonical form
    
    outcome: Outcome,                 // Allow | Deny
    
    authorization: AuthorizationInfo,
    
    principal: Option<Principal>,
    credentials: Vec<Credential>,
    
    observer: String,                 // "AgentGateway"
    timestamp: DateTime<Utc>,
}

struct Resource {
    resource_type: String,   // mcp.tool, llm.model
    resource_target: String, // github, openai
    resource_id: String,     // delete_repository, gpt-5
}

struct AuthorizationInfo {
    basis: AuthorizationBasis,        // CelPolicy | ApiKey | Default | None
    policy_refs: Vec<PolicyRef>,
}

struct PolicyRef {
    policy_id: String,
    policy_version: Option<String>,
    attachment_scope: Option<String>,
    effect: Option<String>,  // allow | deny
}

struct Principal {
    type_: String,  // user | agent | workload | system
    id: String,
}

struct Credential {
    type_: String,  // jwt | api_key | spiffe | mtls
    issuer: Option<String>,
    id: String,     // jti, key_id, SPIFFE ID, cert fingerprint
}

enum AuthorizationBasis {
    CelPolicy,  // CEL policy evaluated
    Default,    // No policy, default allow
    ApiKey,     // API key authorization
    None,       // No authorization configured
}

enum Outcome {
    Allow,
    Deny,
}
```

### Authorization Semantics

```rust
// CEL policy evaluated and allowed
outcome: Allow, basis: CelPolicy
policy_refs: ["mcp-admin"]

// No policy configured
outcome: Allow, basis: Default
policy_refs: []

// CEL policy evaluated and denied
outcome: Deny, basis: CelPolicy
policy_refs: ["github-delete-restriction"]

// API key restriction
outcome: Deny, basis: ApiKey
policy_refs: []
```

## OpenTelemetry Contract

### Event Name & Type

```
Event: govops.capability.observation
Type: OTel log record (preserves high-cardinality fields)
```

### Stable Attributes

```
govops.observation.id: String
govops.observed.action: String
govops.observed.resource.type: String
govops.observed.resource.target: String
govops.observed.resource.id: String
govops.observed.capability.id: String (SHA-256)
govops.observation.outcome: String (allow | deny)
govops.observation.authorization_basis: String
govops.observer: String
govops.policy.refs: JSON array
govops.principal.type: String
govops.principal.id: String
govops.credentials: JSON array
govops.timestamp: String (ISO8601)
```

### Metrics (Bounded Cardinality)

```
govops_observations_total{outcome, action, resource_type, resource_target}
```

**Critical**: Do NOT use high-cardinality fields (resource_id, principal_id, observation_id) as metric labels.

### Example

```json
{
  "timestamp": "2025-01-15T10:23:45.123Z",
  "body": "Authorization observation for mcp:tools/call",
  "attributes": {
    "govops.observation.id": "01963a7c-4b2e-7890-a123-456789abcdef",
    "govops.observed.action": "mcp:tools/call",
    "govops.observed.resource.type": "mcp.tool",
    "govops.observed.resource.target": "github",
    "govops.observed.resource.id": "delete_repository",
    "govops.observed.capability.id": "a3f8b9c...",
    "govops.observation.outcome": "deny",
    "govops.observation.authorization_basis": "cel",
    "govops.observer": "AgentGateway",
    "govops.principal.type": "user",
    "govops.principal.id": "alice"
  }
}
```

### Telemetry Loss

```rust
match emit_capability_observation(observation) {
    Err(e) => {
        error!("Telemetry loss: {}", e);
        metrics::increment_counter!("govops_telemetry_loss_total");
    }
    Ok(_) => {}
}
```

## AgentGateway Event vs GovOps Enriched Event

AgentGateway emits observed capabilities. External GovOps consumer enriches with ACC context.

### AgentGateway Event

```json
{
  "observed_action": "mcp:tools/call",
  "observed_resource": {"type": "mcp.tool", "target": "payments", "id": "transfer"},
  "observed_capability_id": "7d2e4a1...",
  "outcome": "allow",
  "authorization_basis": "cel"
}
```

### GovOps Enriched Event

```json
{
  // AgentGateway fields
  "observed_capability_id": "7d2e4a1...",
  
  // ADDED by GovOps
  "capability_id": "transfer-funds",
  "mapped": true,
  "action": "transfer",
  "resource": "funds",
  "risk_tier": "critical",
  "owner": "payments-team"
}
```

### Unmapped Capability

The consumer maintains unmapped capability candidates:

```json
{
  "action": "mcp:tools/call",
  "resource": {
    "type": "mcp.tool",
    "target": "github",
    "id": "archive_repository"
  },
  "observed_capability_id": "8e3f5b2...",
  "mapped": false,
  "first_seen": "2025-01-15T08:12:34Z",
  "last_seen": "2025-01-15T10:45:22Z",
  "count": 37,
  "status": "candidate_for_governance_review"
}
```

**Governance decides:**
1. Is this already an implementation of an existing ACC capability?
2. Is it a new enterprise capability?
3. Is it infrastructure noise that should not enter ACC?
4. What business action/resource should represent it?
5. What risk, impact, owner, geography, etc. apply?

**The consumer discovers candidates. Humans govern the catalog.**

## Implementation

### Week 1: Instrument Authorization Decision Points

1. Add `CapabilityObservation` struct to AgentGateway
2. At each `authorize_*` function, emit CapabilityObservation via OTel log records
3. Include: observation_id, action, resource, outcome, authorization_basis, policy_refs, principal, timestamp
4. Compute observed_capability_id as SHA-256(canonical action + resource)
5. Handle telemetry loss gracefully

### Week 2: Demo Governance Loop with Unmapped Capability

Test the GovOps feedback loop: Observe → inventory → classify → govern.

**Step 1: AgentGateway observes capabilities**

| Capability | Action | Resource | Expected Outcome |
|------------|--------|----------|------------------|
| Delete GitHub repo | mcp:tools/call | mcp.tool:github/delete_repository | DENY |
| Subscribe to inventory | mcp:resources/subscribe | mcp.resource:inventory/prod | ALLOW |
| Read inventory | mcp:resources/read | mcp.resource:inventory/prod | ALLOW |
| Archive GitHub repo | mcp:tools/call | mcp.tool:github/archive_repository | ALLOW |
| Chat with GPT-5-mini | llm:chat | llm.model:openai/gpt-5-mini | ALLOW |

**Step 2: GovOps consumer searches ACC for archive_repository**

```
NO MATCH
```

**Step 3: Dashboard shows unmapped capability**

```
UNMAPPED CAPABILITY
Action:   mcp:tools/call
Resource: mcp.tool:github/archive_repository
Seen:     37 times
Status:   Candidate for governance review
```

**Step 4: Governance reviews and updates ACC**

```yaml
capability_id: archive-repository

action: archive
resource: repository

risk_tier: high
owner: github-team

observed_capabilities:
  - action: mcp:tools/call
    resource:
      type: mcp.tool
      target: github
      id: archive_repository
```

**Step 5: Next observation is enriched**

```
Observed:
    tools/call : github/archive_repository

Governed:
    archive : repository

Risk: high
Owner: github-team
```

**Key insights demonstrated:**
1. Same resource (`inventory/prod`), different actions (`subscribe` vs `read`) = different capabilities
2. Unmapped capability detected: `archive_repository` not in ACC
3. Hot-reload: Add ACC mapping WITHOUT restarting AgentGateway, consumer immediately enriches future observations

### Week 3: External GovOps Consumer

Build simple consumer (Go/Python) that:
1. Reads CapabilityObservation events from OTel collector
2. Loads ACC.yaml (capability inventory with risk-tier, business-impact)
3. Enriches observations with ACC metadata (set mapped=true if found, mapped=false if not)
4. Maintains unmapped capability registry
5. Outputs dashboard showing capability observations with governance context

**Demo Output:**

```
| Capability                              | Outcome | Risk     | ACC Status | Count |
|-----------------------------------------|---------|----------|------------|-------|
| tools/call:github/delete_repository     | DENY    | Critical | MAPPED     |     3 |
| tools/call:github/create_issue          | ALLOW   | Medium   | MAPPED     |    12 |
| tools/call:github/archive_repository    | ALLOW   | High     | MAPPED     |    39 |
| resources/subscribe:inventory/prod      | ALLOW   | High     | MAPPED     |     2 |
| resources/read:inventory/prod           | ALLOW   | Medium   | MAPPED     |     5 |
| chat:openai/gpt-5-mini                  | ALLOW   | Medium   | MAPPED     |    37 |
```

**Key Demo Moment**: Add ACC mapping for `archive_repository` in ACC.yaml WITHOUT restarting AgentGateway. Show consumer immediately enriches future observations with new mapping.

**This proves**: AgentGateway observes what is authorized. Governance decides what it means.

## Correctness Properties

### Property 1: Action Fidelity
Emitted `observed_action` equals protocol operation evaluated by AgentGateway (never CRUD abstraction).

### Property 2: Resource Fidelity
Emitted `observed_resource` equals resolved resource sent upstream (not client alias).

### Property 3: Outcome Fidelity
Emitted outcome equals authorization result that controlled execution.

### Property 4: Observation Uniqueness
One authorization evaluation produces one `observation_id`.

### Property 5: Capability Stability
Same canonical action/resource always produces same `observed_capability_id`.

### Property 6: Policy Independence
CEL syntax changes without changing action/resource do not change observed capability identity.

### Property 7: Governance Independence
GovOps consumer failure cannot alter AgentGateway authorization outcome.

### Property 8: Telemetry Loss is Observable
CapabilityObservation emission failure raises ERROR log + increments `govops_telemetry_loss_total`.

### Property 9: Observability Completeness
All authorization outcomes are observable: ALLOW + CEL policy, DENY + CEL policy, ALLOW + no policy configured, DENY + API-key restriction.

## Error Handling

### Telemetry Emission Failure

**Condition**: OTel log exporter fails to emit CapabilityObservation event (network error, buffer full, misconfiguration).

**Response**: 
- Log ERROR with context: `error!("Telemetry loss: {}", e)`
- Increment metric: `govops_telemetry_loss_total`
- Continue authorization flow (do NOT block on telemetry failure)

**Recovery**: 
- OTel SDK retries transient failures automatically
- Persistent failures visible via telemetry loss metric
- Operators alerted to investigate OTel exporter configuration

### ACC Enrichment Consumer Failure

**Condition**: External GovOps consumer crashes or cannot reach OTel collector.

**Response**: 
- AgentGateway authorization continues unaffected
- CapabilityObservation events accumulate in OTel collector buffer
- Consumer restarts and processes buffered events

**Recovery**: 
- OTel collector provides durable buffering
- Consumer implements idempotent event processing (using observation_id)
- No data loss if consumer downtime < buffer retention period

### Canonical Form Computation Error

**Condition**: Invalid action or resource values prevent canonical form generation.

**Response**: 
- Log ERROR with invalid input: `error!("Cannot compute capability_id: invalid resource {:?}", resource)`
- Emit CapabilityObservation with `observed_capability_id = "INVALID"`
- Continue authorization flow

**Recovery**: 
- Validation logic prevents malformed action/resource from reaching authorization evaluation
- If reached, telemetry captures error for debugging
- Authorization outcome unaffected by telemetry computation failure

## Testing Strategy

### Unit Testing

**Canonical Form Generation**:
- Test deterministic SHA-256 for same action/resource pairs
- Test case sensitivity rules (lowercase action, preserve resource case)
- Test empty resource_target handling
- Test special characters in resource IDs

**CapabilityObservation Construction**:
- Test observation_id uniqueness (UUID v7)
- Test timestamp generation (ISO8601 format)
- Test principal/credential extraction from AuthorizationContext
- Test policy_refs population

**Example Tests**:
```rust
#[test]
fn test_canonical_form_stability() {
    let action = CapabilityAction::ToolsCall;
    let resource = Resource {
        resource_type: "mcp.tool".into(),
        resource_target: "github".into(),
        resource_id: "delete_repository".into(),
    };
    
    let id1 = compute_capability_id(&action, &resource);
    let id2 = compute_capability_id(&action, &resource);
    
    assert_eq!(id1, id2);
}

#[test]
fn test_different_actions_different_ids() {
    let resource = Resource {
        resource_type: "mcp.resource".into(),
        resource_target: "inventory".into(),
        resource_id: "prod".into(),
    };
    
    let id_read = compute_capability_id(&CapabilityAction::ResourceRead, &resource);
    let id_subscribe = compute_capability_id(&CapabilityAction::ResourceSubscribe, &resource);
    
    assert_ne!(id_read, id_subscribe);
}
```

### Integration Testing

**Authorization Instrumentation**:
- Test CapabilityObservation emission at each authorization function
- Test observation_id correlation across authorization chain
- Test telemetry loss handling (mock OTel exporter failure)
- Test authorization continues when telemetry fails

**OTel Log Export**:
- Test event emission to stdout exporter
- Test stable attribute presence in log records
- Test metric emission (`govops_observations_total`)
- Test telemetry loss metric (`govops_telemetry_loss_total`)

**Example Test**:
```rust
#[tokio::test]
async fn test_authorize_emits_capability_observation() {
    let (gateway, otel_receiver) = setup_test_gateway_with_telemetry();
    
    let result = gateway.authorize_tool_call(
        "github",
        "delete_repository",
        &test_auth_context()
    ).await;
    
    assert_eq!(result.outcome, Outcome::Deny);
    
    let events = otel_receiver.received_events();
    assert_eq!(events.len(), 1);
    
    let event = &events[0];
    assert_eq!(event.attributes["govops.observed.action"], "mcp:tools/call");
    assert_eq!(event.attributes["govops.observed.resource.id"], "delete_repository");
    assert_eq!(event.attributes["govops.observation.outcome"], "deny");
}
```

### End-to-End Testing

**Full Pipeline**:
- AgentGateway authorizes MCP tool call
- CapabilityObservation emitted to OTel collector
- External GovOps consumer enriches with ACC metadata
- Enriched event written to dashboard storage

**Killer Demo Verification**:
- Same resource, different actions produce different capability IDs
- Unmapped capability detected and flagged in enriched output
- Hot-reload ACC.yaml and verify immediate enrichment change

**Test Scenarios**:
1. MAPPED capability: `tools/call:github/delete_repository` → enriched with ACC risk_tier
2. UNMAPPED capability: `tools/call:github/archive_repository` → flagged as unmapped
3. Different actions: `resources/read` vs `resources/subscribe` → different IDs
4. Policy change: Update CEL policy, verify same capability ID emitted
5. Consumer restart: Stop consumer, emit events, restart, verify enrichment resumes
6. No policy configured: Verify observation emitted with `authorization_basis: Default`

## Security Considerations

- **AgentGateway emits observations, NOT full JWT tokens**: Include principal type/id, credential type/issuer/id only. Never emit raw JWT token strings, passwords, or API keys in telemetry.
- **observation_id is correlation key**: Enables future runtime observability correlation without coupling authorization evaluation to execution layer.
- **ACC enrichment is external**: AgentGateway does NOT load or cache ACC.yaml, preventing governance data from affecting authorization logic.
- **High-cardinality data in logs, not metrics**: Resource IDs, principal IDs, and observation IDs are emitted in OTel log records, never as metric labels (prevents cardinality explosion).
- **Telemetry failure does not block authorization**: If OTel emission fails, authorization outcome proceeds, and telemetry loss is observable via metrics.

## Dependencies

- Existing OpenTelemetry/tracing infrastructure in AgentGateway
- OTel log exporter configured (e.g., OTLP, file, stdout)
- External OTel collector for event aggregation (optional for MVP)
- External GovOps consumer for ACC enrichment (built in Week 3)

## Future Work: Runtime Observability (Phase 2)

AFTER capability observability works, add kernel correlation using observation_id:

```
Authorization Observation:
  observation_id: obs-123
  action: mcp:tools/call
  resource: mcp.tool:github/delete_repository
  outcome: allow
  capability_id: c-456

Runtime Evidence (from eBPF):
  observation_id: obs-123
  connect: 10.0.4.32:443
  
Runtime Evidence:
  observation_id: obs-123
  read: /etc/ssl/cert.pem
```

This proves: "After capability X was authorized, what did the runtime actually do?"

## Timeline

- **Week 1**: Instrument authorization decision points with CapabilityObservation emission
  - Add `CapabilityAction` and `CapabilityResource` types
  - Refactor authorization functions to accept action/resource parameters
  - Implement canonical form generation and SHA-256 hashing
  - Emit OTel log records with stable attributes
  - Add telemetry loss handling
  
- **Week 2**: Demo governance loop with unmapped capability detection
  - Test same resource, different actions (`subscribe` vs `read`)
  - Test unmapped capability (`archive_repository` not in ACC)
  - Verify observed_capability_id stability across multiple authorizations
  - Hot-reload: Add ACC mapping for unmapped capability, verify immediate enrichment
  
- **Week 3**: Build external GovOps consumer with ACC enrichment
  - Implement OTel log record ingestion
  - Load ACC.yaml and perform capability mapping
  - Maintain unmapped capability registry
  - Emit enriched observations with governance metadata
  - Generate dashboard showing mapped/unmapped capabilities
  - Demo governance feedback loop: observe → inventory → classify → govern
