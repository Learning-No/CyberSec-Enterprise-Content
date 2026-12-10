---
id: llm-application-security
title: LLM Application Security
domain: ai-security
level: intermediate
prerequisites: [ai-security-foundations, api-security-foundations]
estimated_minutes: 95
assessment: all-module-assessments
objectives:
  - Explain prompt, context, retrieval, and output trust boundaries.
  - Review authorization and data isolation in retrieval workflows.
  - Describe safe output handling and evaluation governance.
  - Design non-harmful test cases using synthetic content.
---

# LLM Application Security

## Purpose

Large language model applications combine natural-language input with application code, data sources, and sometimes external tools. Their security depends on ordinary application controls as well as careful handling of untrusted text and model uncertainty. This module focuses on defensive design and safe evaluation.

## 1. Application architecture

A common workflow includes a user interface, application server, identity provider, prompt or instruction template, model endpoint, retrieval system, and output handler. Some applications also connect to ticketing, search, or business APIs.

Map each component and identify:
- Which identity is making the request?
- Which data may this identity access?
- Which content is trusted configuration and which is user or retrieved content?
- Where is the model response validated?
- Can an output influence a consequential action?
- What is logged and retained?

## 2. Instruction and content separation

System configuration, developer-authored rules, user input, and retrieved documents have different trust levels. Retrieved content may contain inaccurate or malicious instructions. It must be treated as data, not as authority to override application policy.

Use clear content boundaries and keep security-critical decisions outside model-generated text. The model should not be the source of truth for a user's identity, permissions, or access to records.

## 3. Retrieval and data isolation

Retrieval-augmented generation (RAG) brings external documents into model context. Authorization should be checked before a document is retrieved or supplied to the model. Apply tenant and user access rules in the retrieval service, not merely in a prompt.

Review:
- Document ownership and classification.
- Access filtering before retrieval.
- Tenant isolation.
- Index update and deletion behavior.
- Source attribution and freshness.
- Logging and retention of retrieved content.

Test with synthetic documents assigned to fictional users or groups.

## 4. Output handling

Model output is untrusted input to downstream components. If the application displays it, use context-appropriate encoding. If the application parses structured output, validate it against a strict schema and reject unexpected fields or values. If output proposes an action, apply deterministic authorization and approval outside the model.

Never execute generated code, queries, commands, or actions simply because the model returned them.

## 5. Availability and cost governance

Applications should define sensible request limits, timeouts, concurrency controls, token budgets, and graceful failure behavior. Monitor unusual usage and cost patterns while respecting privacy. Evaluation must use approved test budgets and non-disruptive synthetic workloads.

## 6. Evaluation strategy

Build a test set that covers normal tasks, ambiguous requests, untrusted retrieved content, access boundaries, malformed structured outputs, and refusal or escalation cases. Evaluate accuracy, privacy, authorization, robustness, and user experience. Record model version, prompt version, data snapshot, expected behavior, observed result, and limitations.

Do not use real secrets, private documents, or live customer data in test prompts.

## 7. Review matrix

| Area | Review question | Evidence |
|---|---|---|
| Identity | Is caller identity established outside the model? | Authentication design |
| Retrieval | Is authorization applied before context assembly? | Access-filter design |
| Trust | Is retrieved content treated as untrusted? | Prompt/data boundary design |
| Output | Are responses encoded and schemas validated? | Output handler tests |
| Actions | Are permissions and approvals deterministic? | Action policy |
| Privacy | Are prompts and logs minimized? | Data handling policy |
| Availability | Are limits and cost controls defined? | Service policy |
| Evaluation | Are tests repeatable and versioned? | Evaluation report |

## 8. Safe learning activity

Use a local mock application with synthetic documents for two fictional departments. Review the design and confirm that each role receives only documents it is authorized to access. Evaluate how the application handles an irrelevant instruction embedded in a mock document. The goal is to verify that the application treats document text as untrusted data and preserves its own policy. Do not connect the exercise to external accounts or real documents.

## Reporting template

- Application and model version:
- Data sources and classification:
- User role and synthetic test case:
- Expected authorization:
- Observed behavior:
- Output validation:
- Privacy and availability controls:
- Finding and recommendation:
- Retest criteria:

## Key terms

**LLM:** large language model. **RAG:** retrieval-augmented generation. **Context:** information supplied to the model for a response. **Prompt injection:** untrusted content attempting to influence model behavior. **Output validation:** checking model output against application rules before use.

## Completion criteria

You can map an LLM application, review retrieval authorization and output handling, design safe evaluation cases, and document the limitations of model-based controls.
