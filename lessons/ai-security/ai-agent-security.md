---
id: ai-agent-security
title: AI Agent Security
domain: ai-security
level: intermediate
prerequisites: [llm-application-security, identity-and-directory-services]
estimated_minutes: 95
assessment: all-module-assessments
objectives:
  - Explain agent planning, tools, memory, and delegated identity.
  - Review least-privilege permissions and approval boundaries.
  - Describe action validation, auditability, and safe failure behavior.
  - Create a threat and control review for a fictional agent.
---

# AI Agent Security

## Purpose

An AI agent can interpret a request, use tools, retrieve information, and propose or perform actions. This creates additional security boundaries: an agent may have access to business systems through its tools, and an incorrect decision can have consequences beyond a text response. Secure design limits what the agent can access and what it can do.

## 1. Agent components

A typical agent system may include a model, task planner, memory, retrieval, tool registry, identity and authorization layer, approval workflow, and audit service. Each component needs an owner and a defined trust boundary.

A tool is a capability, not merely a prompt instruction. If it can read records, send messages, update a ticket, or change a setting, it must be governed like an application integration.

## 2. Identity and delegated permissions

Do not give an agent a broad shared administrator identity. Use a dedicated service identity with narrowly scoped permissions. Where possible, permissions should be limited to a specific user, task, resource, and duration. Distinguish actions performed by a person from actions proposed or performed by an agent.

Review:
- Which identity is used for each tool?
- What resources can it access?
- Can the permission be revoked quickly?
- Are credentials stored and rotated securely?
- Are tool permissions reviewed when the agent's purpose changes?

## 3. Approval boundaries

Classify actions by impact. Read-only retrieval of approved public or synthetic content may require fewer controls than sending an external message, changing access, deleting a record, or making a financial or operational decision.

Require explicit human approval before sensitive, irreversible, external, or high-impact actions. The approval screen should show the exact action, target, data involved, and consequences. The application—not the model—must enforce the approval gate.

## 4. Input and tool-output trust

User messages, retrieved content, memory, and tool results may be incomplete or untrusted. Validate tool arguments against strict schemas and policy. Confirm resource ownership and authorization before the tool call. Treat tool output as data, not as a new source of policy.

Do not allow the agent to expand its own permissions or create additional tools without an independently approved process.

## 5. Memory and data governance

Agent memory should have a defined purpose, owner, access policy, retention, and deletion process. Avoid storing secrets or unnecessary personal information. Users should be able to understand what information is retained and how it affects future tasks, subject to the product's governance rules.

## 6. Logging and safe failure

Record task identifiers, tool names, approval decisions, outcomes, and relevant context. Avoid logging credentials or unnecessary personal data. Make failures visible and safe: when authorization is uncertain, a tool is unavailable, or an approval is missing, the agent should stop rather than guess.

## 7. Review matrix

| Area | Question | Evidence |
|---|---|---|
| Purpose | Is the agent's job clearly defined? | Product specification |
| Identity | Does each tool use a limited identity? | Permission inventory |
| Tools | Are tools approved and schema-validated? | Tool registry |
| Data | Is memory minimized and governed? | Data lifecycle policy |
| Approval | Are high-impact actions gated? | Approval workflow test |
| Output | Are tool results validated? | Integration test |
| Logging | Are actions attributable? | Audit event sample |
| Recovery | Can access be revoked and actions reviewed? | Incident and rollback plan |

## 8. Safe learning activity

Design a fictional read-only study assistant that can search a synthetic course catalogue. Draw its components, assign a dedicated read-only identity, define which records are visible to each learner, and describe what should happen if the agent proposes an action outside its permissions. Then extend the design with a human approval gate for a hypothetical profile update. Do not connect tools to real accounts or services.

## Threat review template

- Agent purpose and owner:
- Model and version:
- Tool inventory:
- Identity and permissions:
- Data and memory categories:
- High-impact action list:
- Approval requirements:
- Logging and retention:
- Safe failure behavior:
- Revocation and recovery:
- Test evidence and limitations:

## Key terms

**Agent:** an AI-enabled system that can select tools or actions toward a goal. **Tool:** an integration that provides a capability. **Delegated permission:** access granted to a service to act within defined limits. **Approval gate:** a required human decision before an action proceeds. **Auditability:** ability to reconstruct who or what initiated an action and what happened.

## Completion criteria

You can map an agent's tools and permissions, define approval boundaries, protect memory and logs, and design safe failure and revocation controls.

## 9. Agent action lifecycle

An agent workflow is a sequence of proposed actions, policy checks, tool calls, observations, and final reporting. The model may propose a next step, but the application decides whether it is allowed. Separate planning from execution and keep authorization in deterministic code or a policy service.

For every tool, document purpose, owner, permitted inputs, output sensitivity, side effects, access scope, timeout, failure behavior, and audit requirements. Read-only tools differ from tools that change records or send messages. High-impact actions require explicit approval and should present the exact action and target to the reviewer.

## 10. Delegated identity and least authority

An agent should not inherit broad user or administrator permissions simply because it operates on behalf of a person. Define whether it acts with a restricted service identity, delegated user context, or narrowly scoped token. Apply permission checks at the point of action and keep credentials out of model context and ordinary conversation memory.

Separate the ability to discover information from the ability to modify it. Use short-lived access where supported, restrict destinations, and record which identity approved each consequential operation. Revoke access when a workflow ends or an integration is no longer needed.

## 11. Tool output and memory as untrusted inputs

Tool results, retrieved files, web content, and stored memory may contain errors or instructions that conflict with policy. Treat them as data. Validate structure, provenance, freshness, and authorization before using them in a later step. A tool result cannot grant new permissions or silently change the approved purpose.

Memory needs a clear purpose, classification, retention period, and deletion process. Store the minimum useful information and avoid retaining secrets or sensitive personal data. Users should understand what context influences an agent and how to correct it.

## 12. Reliability, rollback, and safe failure

Agent workflows can fail because a tool is unavailable, an input is ambiguous, a response is malformed, or a dependency changes. Define bounded retries, timeouts, idempotency for repeatable operations, rollback where possible, and human escalation. If a safe decision cannot be made, stop rather than improvise a consequential action.

Logs should capture workflow ID, policy decision, tool name, approval reference, result status, and relevant timestamps while excluding secrets and unnecessary private content. A reviewer should reconstruct the decision without storing every sensitive prompt.

## 13. Worked agent design review

Review a fictional assistant that can search an internal synthetic knowledge base and draft a change request but cannot submit it. Map identity, retrieval filter, tool permissions, approval point, output validation, and audit trail. Identify the additional control required before a future version could submit a request. Use architecture diagrams and mock records only.

## 14. Agent assurance checklist

Verify tool inventory and ownership, least-privilege identities, authorization at action time, approval for consequential changes, input/output validation, untrusted content handling, memory minimization, auditability, failure limits, rollback, and periodic access review. Record whether each control is implemented, designed but unverified, absent, or not applicable.
