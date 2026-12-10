---
id: ai-agent-security
title: AI Agent Security
domain: ai-security
level: intermediate
---

# AI Agent Security

## Learning objectives
- Explain agent tools and delegated permissions
- Review approval boundaries and action logging
- Recommend least-privilege agent design

## Lesson overview
AI agents can call tools and take actions. Their security depends on strict permissions, explicit approval for consequential actions, and complete auditability.

## 1. Agent architecture
An agent may combine a model, planner, memory, tools, and external services. Each tool connection creates a trust boundary.

## 2. Permission design
Grant the minimum required permissions, scope credentials, separate read and write capabilities, and require human confirmation for sensitive changes.

## 3. Monitoring and recovery
Log tool calls and approvals, provide revocation controls, set usage limits, and test safe failure and recovery behavior.

## Key takeaways
- Treat tools as privileged integrations.
- Use least privilege and approval gates.
- Log actions and provide revocation.

## Safe learning activity
Use an instructor-provided sandbox, a deliberately designed local training application, or approved documentation. Keep all practice within written authorization and avoid real credentials or personal data. Record observations and remediation recommendations rather than attempting actions against public or third-party systems.

## Completion criteria
Explain the objectives in your own words, identify the relevant defensive controls, and write a concise evidence-based summary with practical recommendations.
