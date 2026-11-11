# The Open-Source Plumbing Between Capabilities and Compliance

*How Gemara, complyctl, Ampel, and OSCAL Compass can connect organizational policy to technical evidence.*

How does a Gemara capability record connect to compliance policies? And what tools are available to maintain the cryptographic chain of custody behind these systems? To connect these dots, we need to first understand the relationships between the documents, the software evaluators, and the evidence they produce.

## What is a "Capability"? 

In the GovOps Authorization Capability Catalog (ACC), a capability represents an **action** on a **resource type**. For example, action `POST` on resource_type `https://example.com/api`.

[Gemara's capability model](https://gemara.openssf.org/schema/capabilitycatalog.html) provides a YAML syntax to map capabilities back to policies. The GovOps ACC profile adds some extra claims to a Gemara Capablity entityto record the action, resource_type, risk, business impact, region and other metadata that's helpful for governance. 

## The policy to capability chain in compliance lingo

<img alt="Policy, controls, threats, and capabilities" src="https://github.com/user-attachments/assets/a402324d-0a8f-4f6e-9fc1-964422ce6cbc" />

A [Gemara policy](https://gemara.openssf.org/schema/policy.html) can import control catalogs. Individual [controls](https://gemara.openssf.org/schema/controlcatalog.html) can reference threats, and [threats](https://gemara.openssf.org/schema/threatcatalog.html) reference capabilities. 

First let's look at a sample Gemara Policy (not to be confused with an authorization policy, e.g. Cedar policy)!

```
title: Payment Approval Policy

metadata:
  id: payment-approval
  version: "1.0.0"

contacts:
  responsible:
    - name: Treasury Team
  accountable:
    - name: CFO

scope:
  in:
    technologies:
      - Payment Service

imports:
  catalogs:
    - reference-id: treasury-controls

adherence:
  assessment-plans:
    - id: assess-payment-approval
      requirement-id: authorized-approvers-only
      frequency: on-demand
      evaluation-methods:
        - type: Behavioral
          executor:
            id: treasury-checker
            type: Software
```

Now let's look at a sample Gemara Threat, which illustrates a threat-to-capability reference:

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

## “Policy” at different layers

From Gemara's perspective, policy is “a clearly-scoped set of rules based on an organization's Risk Appetite.” Its policy document captures organizational concerns such as responsibility, accountability, applicability, imported controls, and assessment plans.

For example, a payment policy could name Treasury as responsible, the CFO as accountable, the Payment Service as in scope, and an on-demand assessment for the authorized-approvers requirement.

The Gemara architecture connects these layers deliberately. Someone must establish that the executable authorization rules implement the intended control, that the evaluator tests the relevant requirement, and that the resulting evidence covers the system and period under assessment.

## Where the open-source projects fit

So how do we get from Gemara Capabilities to compliance reports? Good news--there is open source tooling for compliance. The bad news is, although the projects have complementary responsibilities, it's a little confusing how these tools fit together. 

| Project | Role in the architecture | Practical use |
| --- | --- | --- |
| [Gemara](https://gemara.openssf.org/) | Logical model, schemas, and SDKs for GRC artifacts | Describe policies, controls, threats, capabilities, and their relationships |
| [complyctl](https://github.com/complytime/complyctl) | Compliance workflow runtime | Retrieve Gemara policy content, dispatch evaluations through providers, and produce reports |
| [Ampel](https://github.com/policylabs/ampel) | Evidence-oriented policy evaluation | Evaluate checks over attestations and produce results that can themselves be attested |
| [Compass](https://oscal-compass.dev/) | Umbrella for OSCAL ecosystem tools including Trestle, Agile Authoring, and Compliance to Policy (C2P) | Support authoring, engine integration, and normalization of compliance results |
| [Trestle](https://github.com/oscal-compass/compliance-trestle) | OSCAL authoring and management CLI and SDK | Maintain structured compliance documents through reviewable Git workflows |

`complyctl` coordinates compliance assessments: it retrieves Gemara policy documents, delegates technical checks to provider plugins, and collects their results into reports. Each provider evaluates a particular kind of input. `complyctl` can invoke OPA through a plugin that uses Conftest to evaluate configuration files against Rego rules. For example, a rule could flag Kubernetes workloads configured to run privileged containers, and the plugin would return that finding to `complyctl` for inclusion in the compliance report.

Ampel evaluates policy checks over evidence such as attestations. Its policy frame is JSON or HJSON, with CEL evaluation supported today. YAML alone is not an interoperability contract: Gemara YAML, an Ampel policy, and an OSCAL document each have their own semantics and schema.

Within OSCAL Compass, Trestle helps teams author, validate, and maintain OSCAL artifacts. C2P addresses integrations with policy validation or enforcement engines and normalization of their results. Its documented integrations should be distinguished from any additional adapters we propose to build.

## OSCAL provides an interchange boundary

[OSCAL](https://pages.nist.gov/OSCAL/) is a NIST-led family of machine-readable formats for control-related information. Its models cover catalogs, profiles, implementation descriptions, assessment plans, assessment results, and remediation tracking.

This makes OSCAL useful at the boundary between technical assessment workflows and compliance systems. A receiving GRC platform can ingest supported OSCAL artifacts and use established mappings to relate results to framework obligations.

The mappings still require engineering and review. A Gemara capability catalog does not automatically become an OSCAL assessment result. A passing technical check does not automatically establish compliance with SOC 2 or the EU AI Act. Teams must define the applicable obligations, map requirements, preserve evidence references, and identify the limits of each assessment.

## The GovOps integration work

For the proposed GovOps TRACE integration, runtime records would correlate authorization decisions, attempted invocations, and observed effects with the ACC through `capability_id`. An adapter would need to turn those records into a report. 

Finally, export the assessment into the receiving compliance workflow while preserving requirement identifiers, catalog versions, evaluator versions, target scope, timestamps, and evidence provenance. Missing or stale evidence should remain visible as an assessment limitation.

Governors—boards and executives accountable for organizational risk need to know where controls are supported by current evidence and where investment or an explicit risk decision is required. This architecture can make those questions traceable to the capabilities of the systems they govern.

No time like the present! Start with one capability, one threat, one control, one assessment, and one traceable result that a compliance team can inspect.
