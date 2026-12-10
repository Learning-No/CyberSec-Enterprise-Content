---
id: llm-application-security
title: LLM Application Security
domain: ai-security
level: intermediate
---

# LLM Application Security

## Learning objectives
- Explain prompt and context handling risks
- Review data access and output validation controls
- Design safe evaluation cases

## Lesson overview
LLM applications need security controls around instructions, retrieved context, user data, tool access, and generated output.

## 1. Trust boundaries
Treat user input, retrieved documents, model output, and tool responses as separate trust zones. Do not assume model text is a reliable authorization decision.

## 2. Data and output controls
Apply access checks before retrieval, minimize sensitive context, validate structured outputs, and constrain downstream actions.

## 3. Evaluation
Use safe test cases to check policy adherence, data isolation, output quality, and correct handling of untrusted content.

## Key takeaways
- Never use model output as the sole permission check.
- Enforce data access before retrieval.
- Validate outputs before downstream use.

## Safe learning activity
Use an instructor-provided sandbox, a deliberately designed local training application, or approved documentation. Keep all practice within written authorization and avoid real credentials or personal data. Record observations and remediation recommendations rather than attempting actions against public or third-party systems.

## Completion criteria
Explain the objectives in your own words, identify the relevant defensive controls, and write a concise evidence-based summary with practical recommendations.
