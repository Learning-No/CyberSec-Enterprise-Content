---
id: ai-security-foundations
title: AI Security Foundations
domain: ai-security
level: foundation
prerequisites: [web-security-foundations, api-security-foundations]
estimated_minutes: 85
assessment: all-module-assessments
objectives:
  - Describe AI system components and trust boundaries.
  - Identify data, model, supply-chain, and operational risk categories.
  - Explain governance, privacy, and human oversight.
  - Build a system-level AI security review checklist.
---

# AI Security Foundations

## Purpose

AI security is not limited to the model. A deployed system may include training data, retrieval sources, application code, APIs, model hosting, tools, user interfaces, and monitoring. A weakness in any component can affect confidentiality, integrity, availability, or trust. This lesson provides a system-level defensive foundation.

## 1. AI system components

A typical AI-enabled service may contain:
- Data collection and preparation.
- Model training, evaluation, or a hosted model provider.
- Application orchestration and prompt templates.
- Retrieval or search sources.
- Tool integrations and external APIs.
- User identity and authorization.
- Output validation, human review, and audit logging.

Draw the data flow and identify which party controls each component. Mark where sensitive data enters, where it is stored, which components can access it, and where outputs may trigger decisions.

## 2. Risk categories

Consider:
- **Data risk:** sensitive data exposure, poor provenance, excessive retention, or unauthorized use.
- **Model risk:** unreliable outputs, unsafe behavior, or model/version changes.
- **Application risk:** weak authorization, unsafe output handling, or insecure integration.
- **Supply-chain risk:** untrusted dependencies, datasets, model artifacts, or providers.
- **Operational risk:** inadequate monitoring, incident response, availability, or change control.
- **Human risk:** over-reliance, unclear accountability, or insufficient review of consequential outputs.

A model response is not a trusted policy decision. Deterministic application controls must enforce access and business rules.

## 3. Data governance

Classify inputs, training data, retrieval sources, prompts, outputs, logs, and feedback. Establish purpose, lawful basis where applicable, ownership, access, retention, deletion, and permitted reuse. Use synthetic or approved data for testing. Avoid placing secrets or personal information into public AI services unless an organization's policy explicitly permits it.

## 4. Trust boundaries

Map trust boundaries between users, applications, model providers, retrieval systems, tools, and data stores. Treat user input and retrieved content as untrusted. Validate data before it enters sensitive workflows and validate model output before downstream use.

## 5. Model and provider governance

Maintain an inventory of models, versions, providers, deployment locations, owners, and approved use cases. Review provider security documentation, data handling terms, retention settings, change notices, and incident commitments. Evaluate updates before production adoption and keep a rollback path.

## 6. Human oversight

Human review is important when outputs affect safety, rights, finances, access, employment, or other consequential decisions. Define when a person must approve, what evidence they need, how uncertainty is shown, and how decisions can be challenged or corrected.

## 7. Review checklist

| Area | Question | Evidence |
|---|---|---|
| Inventory | Are models and providers recorded? | AI system register |
| Data | Is input and output data classified? | Data-flow and retention map |
| Access | Are users and services authorized? | Role matrix |
| Integration | Are APIs and tools constrained? | Integration inventory |
| Output | Is output validated before use? | Validation design |
| Human review | Are consequential decisions supervised? | Approval workflow |
| Monitoring | Are errors and misuse indicators tracked? | Monitoring plan |
| Change | Are model updates evaluated? | Release and rollback record |

## 8. Safe learning activity

Review a fictional AI assistant architecture with a model provider, a document retrieval service, and a support-ticket application. Mark data flows and trust boundaries, identify three risk categories, and propose controls. Use only synthetic documents and sample records.

## Reporting template

- AI system and intended purpose:
- Model/provider and version:
- Data categories and flows:
- Trust boundaries:
- Identity and authorization:
- Output validation and human review:
- Monitoring and change controls:
- Findings, owners, and retest criteria:

## Key terms

**Model:** a learned computational component. **Inference:** generating an output from an input. **Retrieval:** selecting relevant external information for a model or application. **Provenance:** information about the origin and handling of data. **Human oversight:** accountable review of outputs or actions.

## Completion criteria

You can map an AI system, identify major risk categories, describe data and model governance, and recommend controls across the full application lifecycle.

## 9. AI system lifecycle and assurance

AI assurance covers the full lifecycle: problem definition, data sourcing, model selection or development, evaluation, deployment, monitoring, change management, and retirement. Each stage introduces different risks. Data may be incomplete or improperly classified; evaluation may not represent real use; deployment may expose a model to new users or tools; updates may change behavior and require renewed review.

Maintain an inventory of AI systems with business owner, technical owner, intended purpose, user groups, data categories, model or provider, connected services, decision impact, human oversight, and retirement plan. An undocumented model endpoint or unowned automation is a governance gap.

## 10. Data quality, provenance, and privacy

Data governance describes collection authority, source provenance, quality, representativeness, classification, retention, deletion, and permitted use. Training and evaluation data should be minimized and protected. Sensitive records should not be placed into a model prompt merely because a tool accepts them.

Data quality problems can create unreliable outputs even when a model behaves as designed. Review whether a dataset represents intended users and conditions, whether labels are reliable, and whether known gaps are documented. Do not infer fairness or safety from a small demonstration.

## 11. Model evaluation and change management

Evaluation uses documented tasks, representative synthetic examples, expected outcomes, acceptance criteria, and repeatable records. Consider accuracy, robustness, privacy, safety, access control, explainability appropriate to the use case, and user experience. Record model version, configuration, dataset version, date, reviewer, results, and limitations.

A model or prompt update can change behavior. Define what changes require re-evaluation, who approves release, how rollback works, and how users report unexpected behavior. Monitoring should respect privacy and avoid retaining unnecessary prompt content.

## 12. Human oversight and decision impact

Human review should match the consequence of the AI-supported decision. Low-impact assistance may need ordinary user review; decisions affecting access, finances, employment, education, health, or legal rights require stronger controls and accountable human decision-making. Users should understand when AI is involved and how to request correction or escalation.

## 13. Worked AI governance review

Use a fictional internal knowledge assistant with synthetic documents and a defined purpose. Complete an inventory entry, classify data sources, identify user groups, define what it must not decide, and propose evaluation measures. Include a change approval rule and incident escalation contact.

## 14. AI system review report

Cover purpose, ownership, data provenance, model/provider dependency, access controls, evaluation design, human oversight, monitoring, change management, privacy, and retirement. Distinguish model limitations from application control failures and state which risks remain outside the review.
