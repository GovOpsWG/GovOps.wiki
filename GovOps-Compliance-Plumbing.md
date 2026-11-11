# The Open-Source Plumbing Between Capabilities and Compliance

*How Gemara, complyctl, Ampel, and OSCAL Compass can connect organizational policy to technical evidence.*

I recently had a useful conversation with Hannah Braswell from the Gemara Project about a practical GovOps question: how do we connect the capabilities of our systems to the compliance frameworks our organizations must address?

Consider a payment service. It exposes a capability to approve a payment. The organization needs to understand the risks associated with that capability, specify controls, evaluate whether those controls work, and make the results available to people responsible for governance.

Free and open-source software is emerging for each part of that work. Understanding the architecture starts with the relationships between the documents, the evaluators, and the evidence they produce.

## Start with a concrete capability

In the GovOps Authorization Capability Catalog (ACC), a capability represents an action on a resource type. For example, `approve` on `Payment` might have the stable identifier `payment-approve`.

That definition is a GovOps specialization. [Gemara's capability model](https://gemara.openssf.org/schema/capabilitycatalog.html) is broader: it can describe system features, components, or objects. An ACC profile therefore needs to specify how its action and resource type are represented and how their identifiers remain stable.

This gives governance a concrete starting point. We can ask who owns payment approval, what business impact misuse could have, which controls address that risk, and what evidence would demonstrate that the controls operate effectively.

## The relationship chain

The accompanying diagram shows the relationship we discussed:

**Policy → Control catalog → Threat → Capability**

*Insert the supplied relationship diagram here. Arrow labels: `imports`, `control.threats`, and `threat.capabilities`.*

A [Gemara policy](https://gemara.openssf.org/schema/policy.html) can import control catalogs. Individual [controls](https://gemara.openssf.org/schema/controlcatalog.html) can reference threats, and [threats](https://gemara.openssf.org/schema/threatcatalog.html) reference capabilities. Read in the other direction, the same relationships help us trace a system capability back to the organizational policies concerned with its risks.

These are references between artifacts. The arrows do not describe the order in which software runs, and a reference does not establish that a control is implemented or effective.

For payment approval, the threat might be an unauthorized actor approving a payment. A control could require approval by an authorized treasury operator. An assessment requirement would state a verifiable condition for that control.

The following fragment illustrates the threat-to-capability reference:

```yaml
# Illustrative excerpt from a threat catalog, not a complete document.
threats:
  - id: unauthorized-payment
    title: Unauthorized payment approval
    description: An unauthorized actor approves a payment.
    group: payment-threats
    capabilities:
      - reference-id: treasury-capabilities
        entries:
          - reference-id: payment-approve
```

The catalog identifier and entry identifier together identify the referenced capability. A complete implementation also needs the referenced catalogs, group definitions, metadata, and versioned schemas.

One detail from our discussion remains worth clarifying with the project: individual Gemara capability entries currently require a singular `group` reference; catalog-level `groups` provides the group definitions. Hannah offered to ask the team about the rationale. We should keep that question separate from the broader architecture.

## “Policy” at different layers

In our conversation, Gemara policy was described as “a clearly-scoped set of rules based on an organization's Risk Appetite.” Its policy document captures organizational concerns such as responsibility, accountability, applicability, imported controls, and assessment plans.

For example, our payment policy could name Treasury as responsible, the CFO as accountable, the Payment Service as in scope, and an on-demand assessment for the authorized-approvers requirement.

An executable authorization policy serves another purpose. A Cedar policy can decide whether a particular request to approve a particular payment is allowed, given the request's principal, action, resource, and context.

The architecture must connect these layers deliberately. Someone must establish that the executable authorization rules implement the intended control, that the evaluator tests the relevant requirement, and that the resulting evidence covers the system and period under assessment.

## Where the open-source projects fit

The projects have complementary responsibilities, with an important naming distinction: Trestle is part of the OSCAL Compass ecosystem.

| Project | Role in the architecture | Practical use |
| --- | --- | --- |
| [Gemara](https://gemara.openssf.org/) | Logical model, schemas, and SDKs for GRC artifacts | Describe policies, controls, threats, capabilities, and their relationships |
| [complyctl](https://github.com/complytime/complyctl) | Compliance workflow runtime | Retrieve Gemara policy content, dispatch evaluations through providers, and produce reports |
| [Ampel](https://github.com/policylabs/ampel) | Evidence-oriented policy evaluation | Evaluate checks over attestations and produce results that can themselves be attested |
| [Compliance Trestle](https://github.com/oscal-compass/compliance-trestle) | OSCAL authoring and management CLI and SDK | Maintain structured compliance documents through reviewable Git workflows |
| [OSCAL Compass](https://oscal-compass.dev/) | Umbrella ecosystem including Trestle, Agile Authoring, and Compliance to Policy (C2P) | Support authoring, engine integration, and normalization of compliance results |

`complyctl` documents providers for engines including Ampel, OpenSCAP, and OPA. Its current workflow retrieves Gemara policies from OCI registries and supports outputs including Gemara EvaluationLog, OSCAL, SARIF, and Markdown. This provides a concrete connection between policy content, evaluators, and reports.

Ampel evaluates policy checks over evidence such as attestations. Its policy frame is JSON or HJSON, with CEL evaluation supported today. YAML alone is not an interoperability contract: Gemara YAML, an Ampel policy, and an OSCAL document each have their own semantics and schema.

Within OSCAL Compass, Trestle helps teams author, validate, and maintain OSCAL artifacts. C2P addresses integrations with policy validation or enforcement engines and normalization of their results. Its documented integrations should be distinguished from any additional adapters we propose to build.

## OSCAL provides an interchange boundary

[OSCAL](https://pages.nist.gov/OSCAL/) is a NIST-led family of machine-readable formats for control-related information. Its models cover catalogs, profiles, implementation descriptions, assessment plans, assessment results, and remediation tracking.

This makes OSCAL useful at the boundary between technical assessment workflows and compliance systems. A receiving GRC platform can ingest supported OSCAL artifacts and use established mappings to relate results to framework obligations.

The mappings still require engineering and review. A Gemara capability catalog does not automatically become an OSCAL assessment result. A passing technical check does not automatically establish compliance with SOC 2 or the EU AI Act. Teams must define the applicable obligations, map requirements, preserve evidence references, and identify the limits of each assessment.

## The GovOps integration work

For GovOps, I would build a small payment-approval example before attempting a broad framework integration.

First, assign a stable capability identifier. Then connect the capability to a threat, the threat to a control, and the control to the applicable organizational policy. Give the control a precise assessment requirement and an accountable owner.

Next, choose an evaluator and define its evidence contract. Does it inspect configuration, exercise a behavioral test, evaluate a signed attestation, or analyze runtime records? What target, policy version, time window, and evidence sources does a passing result cover?

For the proposed GovOps TRACE integration, runtime records would correlate authorization decisions, attempted invocations, and observed effects with the ACC through `capability_id`. An adapter would need to turn those records into the evidence expected by an evaluator. That adapter and its mappings are integration work; the projects described here do not by themselves establish this end-to-end TRACE path.

Finally, export the assessment into the receiving compliance workflow while preserving requirement identifiers, catalog versions, evaluator versions, target scope, timestamps, and evidence provenance. Missing or stale evidence should remain visible as an assessment limitation.

Governors—boards and executives accountable for organizational risk—need to know where controls are supported by current evidence and where investment or an explicit risk decision is required. This architecture can make those questions traceable to the capabilities of the systems they govern.

The next useful deliverable is a working example: one capability, one threat, one control, one assessment, and one traceable result that a compliance team can inspect.

---

*Technical references checked November 11, 2026. The payment examples are illustrative. Gemara's policy schema is currently marked experimental; implementations should pin and validate against specific schema versions.*
