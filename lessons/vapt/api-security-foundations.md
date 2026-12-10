---
id: api-security-foundations
title: API Security Foundations
domain: vapt
level: foundation
---

# API Security Foundations

## Learning objectives
- Explain API authentication and authorization
- Recognize excessive data exposure and unsafe input handling
- Document API security controls

## Lesson overview
APIs expose application functions and data through defined interfaces. Secure APIs require consistent identity verification, object-level authorization, input validation, output minimization, and careful error handling.

## 1. API request lifecycle
An API request typically includes a method, endpoint, headers, and optional payload. The server authenticates the caller, authorizes the requested action, validates data, applies business rules, and returns a response.

## 2. Authorization and data minimization
Every protected object and action needs a server-side permission check. Return only fields required by the caller's task. Do not rely on hidden client controls.

## 3. Safe review
Review documented API contracts and approved test cases in a sandbox. Check whether roles, object ownership, input constraints, and error responses are described and enforced.

## Key takeaways
- Authentication and authorization solve different problems.
- Minimize response data.
- Validate on the server and log security-relevant events.

## Safe learning activity
Use an instructor-provided sandbox, a deliberately designed local training application, or approved documentation. Keep all practice within written authorization and avoid real credentials or personal data. Record observations and remediation recommendations rather than attempting actions against public or third-party systems.

## Completion criteria
Explain the objectives in your own words, identify the relevant defensive controls, and write a concise evidence-based summary with practical recommendations.
