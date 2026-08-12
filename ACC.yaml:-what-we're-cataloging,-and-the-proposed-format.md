*Draft v0.1 for review. Dinesh Rajasekharan, editor, ACC.yaml workstream.*
*Status: DRAFT. Requesting steering committee and community review.*

## Purpose

ACC.yaml is the Authorization Capability Catalog: a vendor-neutral, machine-readable inventory of the meaningful actions an organization's systems can perform. Each entry describes one capability, which is an (action, resource) pair such as refund on a customer order. A capability is defined independently of who or what requests it.

The catalog exists to answer a question no organization can answer today: what are all the risky actions our systems and our AI agents can perform, who owns them, and how are they governed?

Everything downstream depends on this list. The architecture workstream connects catalog entries to operational systems through the capability id. The metrics workstream can only compute trends if decision records carry a capability id and the catalog supplies risk tiers. This draft is written to satisfy both of those dependencies as already published.

## Design principles

1. **Identity is minimal and stable.** A capability's identity is only its group, action, and resource. The id is the lowercase hex SHA-256 of `<group-slug>|<action-slug>|<resource-slug>`. Everything else is metadata and may change without changing the id. This means runtime correlation never breaks when a risk tier is reclassified or an owner changes.
2. **Governance metadata describes, it does not enforce.** Fields like risk-tier and review document intent for governors, reviewers, and drift tooling. Enforcement always lives in policy. The catalog states what should be true, and `govops drift` checks whether published policy agrees.
3. **AI agents are requesters, not a separate catalog.** The same capability can be exercised by a human, a service, or an agent. What differs per requester class is the governance expectation, most importantly the autonomy boundary where an agent must stop and obtain human approval (the challenge outcome in the architecture doc).
4. **Extensible by convention.** The announced scope includes "other business-specific information". Organization-specific fields use an `x-` prefix. Tooling preserves them and the spec never interprets them.

## Proposed syntax

```yaml
# ACC.yaml - Authorization Capability Catalog (draft v0.1)
acc-version: "0.1"
metadata:
  organization: acme-bank
  catalogue-version: "2026.08.1"
  lexicon: ./lexicon.yaml          # canonical action/resource/intent terms

groups:
  - id: g.payments
    title: Payments
  - id: g.release-engineering
    title: Release Engineering

capabilities:

  # ------------------------------------------------------------------
  # Example 1: API capability (classic)
  # id = sha256("billing|read|invoice")
  # ------------------------------------------------------------------
  - id: 5532b0293198fd4ff0a93c358f4f6304280daf0187e69580a7de137c85a12682
    title: Read an invoice
    group: g.billing
    action: read
    resource: invoice
    risk-tier: medium
    business-impact: low
    business-unit: finance
    business-function: billing
    geography: [eu, us]
    data-sensitivity: pii
    third-party-exposure: none
    accountable-owner: role:billing-platform-lead
    lifecycle-stage: govern

  # ------------------------------------------------------------------
  # Example 2: infrastructure capability
  # id = sha256("release-engineering|delete|production-namespace")
  # ------------------------------------------------------------------
  - id: c38b36c29364dbc490e295e817947ada36ec6fe7ff64922baad32daf79a3019a
    title: Delete a production Kubernetes namespace
    group: g.release-engineering
    action: delete
    resource: production-namespace
    risk-tier: critical
    business-impact: critical
    business-unit: platform
    business-function: release-engineering
    data-sensitivity: internal
    third-party-exposure: none
    accountable-owner: role:head-of-platform
    lifecycle-stage: govern
    documented-requester-classes: [interactive-subject, software-agent]
    documented-context-expectations:
      - id: c.mfa
        text: "Policy MUST require fresh strong authentication evidence."
    review:                          # human-in-the-loop expectation
      software-agent:
        autonomous: never            # agents always challenged
        reviewer: accountable-owner

  # ------------------------------------------------------------------
  # Example 3: AI-agent capability with an autonomy band
  # id = sha256("payments|refund|customer-order")
  # ------------------------------------------------------------------
  - id: 873909ffdd404a6d25a69bd5b8d35ad6c80dee5180cc9c1df7577440c5c52bb1
    title: Issue a refund on a customer order
    group: g.payments
    action: refund
    resource: customer-order
    risk-tier: high
    business-impact: high
    business-unit: customer-operations
    business-function: customer-service
    geography: [us]
    data-sensitivity: financial
    third-party-exposure: payment-processor
    accountable-owner: role:head-of-customer-ops
    lifecycle-stage: govern
    documented-requester-classes: [interactive-subject, software-agent]
    documented-intent-expectations:      # why the requester acts (AI environments)
      - id: i.resolve-complaint
        text: "Expected intents: resolve-complaint, order-error-correction.
               Context SHOULD carry the asserted intent for reviewer display."
    review:
      software-agent:
        autonomous: {max-amount: 500, currency: USD}   # the review band
        above: challenge                                # not deny; pause and route
        reviewer: accountable-owner
    x-acme-cost-center: "CC-4471"      # extension field, preserved not interpreted
```

## What I am proposing, and why

**1. Fixed identity, open metadata.** Only group, action, and resource are normative, and the id is their hash. The reason is simple: runtime decision records, kernel events, and metrics all join on this id, so it has to survive reorganizations, reclassifications, and ownership changes. This matches section 6.2 of the TAC design doc and keeps `govops lint` trivially checkable, since anyone can recompute the hash.

**2. The announced business fields as first-class metadata.** These are risk-tier, business-impact, business-unit, business-function, geography, data-sensitivity, third-party-exposure, accountable-owner, and lifecycle-stage. Each one is pulled directly from the two published workstreams. The metrics deliverable mandates risk-tier segmentation on every metric and lists third-party and autonomous-actor exposure among its charter questions. The architecture doc requires accountable ownership and lifecycle. These fields are the join targets that make the dashboards possible.

**3. A per-requester-class review block for human-in-the-loop.** A capability can declare, for each requester class, where autonomy ends. Below the boundary agents act alone. Above it, the expected outcome is challenge: pause the request, route it to the named reviewer, and re-evaluate after approval. I am proposing this because agentic operations are not binary. Every organization deploying agents today is hand-rolling invisible, unmeasured approval flows. Declaring the review band in the catalog makes human-in-the-loop part of governed infrastructure: policy enforces it, the challenge outcome already defined in the architecture doc executes it, and metrics can finally measure it through challenge rates, approval rates, and the warning sign of zero challenges on a critical agent capability, which usually means the guardrail is decoration.

**4. Documented intent expectations for AI environments.** These are optional, non-normative statements of why a requester is expected to exercise a capability, anchored in the lexicon, with the asserted intent carried in request context. A reviewer approving an agent's paused action needs to see "refund $700, intent: resolve complaint #4521", not a bare API call. Intent stays out of the id preimage so identity remains stable, and drift tooling can later compare documented intents against policy.

**5. Extension fields with an `x-` prefix.** The announcement scope includes "other business-specific information", and a fixed schema would either bloat or fork. The convention is that tooling preserves these fields and the spec never interprets them.

## What this draft does not do

There is no policy language, no evaluation API, and no enforcement semantics here. Enforcement is policy's job; the catalog documents governance intent, consistent with the initiative's out-of-scope list. The draft does not model principals or entitlements, and it never claims a capability is secure. It claims only that the capability is named, classified, owned, and observable.

## Open questions for review

1. Encoding: standalone ACC.yaml as drafted here, or strict Gemara `#Capability` embedding (the front-matter option A or schema-extension option B from the TAC design doc). This draft is written to be losslessly projectable into either.
2. Should review bands support dimensions beyond amount, such as count per window, blast radius, or data classification?
3. Intent attestation: agent-asserted, derived from task context, or carried in delegation tokens. What should the catalog assume?
4. Slug normalization rules for the hash preimage (case, whitespace, unicode) need to be exact for `govops lint`.
5. Minimum required fields for a valid entry, versus what the conformance criteria deliverable should demand.

## Request for review

Requesting review from the steering committee: Mike Schwartz, Rohit Khare, Vidyaa Ganesh (on the metrics dependencies: does the instrumentation contract here give the 16-field template everything it needs?), and Debayan Basu (on the architecture dependencies: is the review and challenge linkage consistent with the runtime authorization context?). Comments via issues or PR please. I will iterate weekly until v0.2.