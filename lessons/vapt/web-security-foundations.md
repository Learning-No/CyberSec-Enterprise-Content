---
id: web-security-foundations
title: Web Security Foundations
domain: vapt
level: foundation
---

# Web Security Foundations

## Learning objectives
- Describe HTTP request and response structure
- Explain authentication, authorization, validation, and output encoding
- Recognize common web risk categories and document remediation

## Lesson overview
A web application exchanges HTTP requests and responses. Security depends on server-side identity checks, access-control decisions, safe input handling, careful output encoding, secure session handling, and useful logging.

## 1. HTTP request and response
A request includes a method, path, headers, and sometimes a body. The server returns a status code, headers, and response body. HTTPS protects data in transit but does not make application logic secure.

## 2. Core application controls
Authentication verifies identity. Authorization checks permissions. Validation enforces expected formats and business rules. Output encoding prevents untrusted content from being interpreted as active browser content. Enforce these controls on the server.

## 3. Assessment boundaries
Before any assessment, confirm written authorization, scope, approved test accounts, permitted methods, schedule, and stop conditions. Use only a deliberately designed local training application or an instructor-provided sandbox.

## 4. Professional reporting
Record the affected component, preconditions, expected and observed behavior, non-sensitive evidence, potential impact, recommended remediation, and retest result.

## Key takeaways
- HTTPS protects transport, not application authorization.
- Client-side UI restrictions are not a security boundary.
- Use written scope and non-sensitive evidence.

## Safe learning activity
Use an instructor-provided sandbox, a deliberately designed local training application, or approved documentation. Keep all practice within written authorization and avoid real credentials or personal data. Record observations and remediation recommendations rather than attempting actions against public or third-party systems.

## Completion criteria
Explain the objectives in your own words, identify the relevant defensive controls, and write a concise evidence-based summary with practical recommendations.
