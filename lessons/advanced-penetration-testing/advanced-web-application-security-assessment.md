---
id: advanced-web-application-security-assessment
title: Web Application Penetration Testing
domain: advanced-penetration-testing
level: advanced
prerequisites:
  - web-security-foundations
  - vapt-fundamentals-and-methodology
estimated_minutes: 150
assessment: all-module-assessments
objectives:
  - Evaluate web applications against current OWASP guidance and secure-design principles.
  - Recognize common input, access-control, file-handling, server-side request, and serialization risk categories.
  - Review authentication, session, and business-logic controls using approved test cases.
  - Produce evidence-based findings and remediation recommendations.
---

# Web Application Penetration Testing

## Purpose and boundaries

This module extends Web Security Foundations into a structured, professional review of application controls. It teaches vulnerability recognition, safe validation planning, evidence quality, and remediation. It does not provide exploit payloads, bypass recipes, or instructions for attacking live applications. Exercises use synthetic request records, code-review excerpts, and isolated instructor-provided applications only.

## Learning objectives

- Relate application findings to OWASP Top 10 risk categories.
- Assess input handling, authorization, sessions, file workflows, and server-side integrations.
- Explain the security impact of injection, cross-site scripting, request forgery, and unsafe deserialization.
- Document limitations and remediation in a client-ready report.

## 1. OWASP risk-based review

Use the current OWASP Top 10 as a risk-awareness framework, not as a checklist that guarantees security. Review access control, cryptographic practices, injection, insecure design, security configuration, vulnerable components, authentication failures, integrity failures, logging/monitoring, and server-side request risks. Map each observation to the application's architecture and business purpose.

A finding should identify the affected trust boundary, expected control, observed evidence, impact, and fix. Confirm the relevant OWASP edition and application context before citing a category.

## 2. Cross-site scripting and output handling

Stored, reflected, and DOM-based cross-site scripting describe different data flows in which untrusted content may reach an executable browser context. Review where user-controlled data enters, how it is stored or reflected, how client-side code processes it, and whether context-appropriate output encoding and safe DOM APIs are used.

For a safe exercise, inspect fictional source snippets and a table of input-to-output flows. Identify the missing defensive control and propose context-aware encoding, safe templating, content security policy as defense in depth, and regression tests. Do not create or deploy executable payloads.

## 3. Business logic and authorization

Business logic flaws occur when an application permits a workflow that conflicts with its intended rules. Examples include inconsistent approval states, missing ownership checks, invalid transaction transitions, and assumptions that a UI control enforces a policy.

Review role and object authorization separately. Create a permission matrix for fictional roles and resources, then compare expected decisions with supplied test results. Recommend server-side policy checks, explicit state machines, transaction integrity, and audit records.

## 4. XML and parser safety

XML External Entity (XXE) risk is associated with unsafe XML parser configuration and untrusted document processing. Review whether external entity resolution and unnecessary document features are disabled, whether parsers are maintained, and whether document-processing services run with restricted permissions.

Use a supplied parser configuration summary and benign sample metadata. Do not construct external entity payloads or direct a parser toward external resources. Recommend secure parser defaults, input format constraints, dependency updates, and isolation.

## 5. File upload and path handling

File workflows should enforce server-side authorization, size limits, content validation, safe storage names, storage isolation, and controlled download behavior. A filename or declared MIME type is not proof of file content. Path handling should use canonical application-controlled storage references rather than trusting user-supplied paths.

Review a fictional upload design and identify missing checks. Recommend storage outside executable web roots, generated identifiers, content inspection, malware scanning through approved services, access checks, and safe retention/deletion policies. Do not test traversal strings or upload executable files.

## 6. Injection and database access

SQL injection is a class of weakness in which untrusted input changes the meaning of a database query. Blind and out-of-band variants describe cases where results are not directly displayed or where an external interaction is involved. This module focuses on prevention and review: parameterized queries, safe query builders, least-privilege database identities, error handling, and monitoring.

Inspect supplied pseudocode and identify unsafe string construction. Rewrite it conceptually using bound parameters. Do not perform injection attempts, extract records, or use external callbacks. Verify fixes with unit tests and approved static analysis.

## 7. Authentication and session management

Review identity proofing, password storage policy, multi-factor authentication, account recovery, session creation, renewal, expiry, logout, and revocation. Check that session identifiers are protected, authorization is evaluated on every sensitive server-side action, and security events are logged without recording secrets.

Use synthetic user roles and sample session lifecycle diagrams. Recommend secure cookie attributes, appropriate rotation and expiry, rate controls, recovery safeguards, and monitoring. Do not collect or reuse real credentials or tokens.

## 8. Server-side request and deserialization risks

Server-Side Request Forgery (SSRF) can arise when an application makes network requests based on insufficiently constrained user input. Review destination allowlists, DNS and redirect handling, egress restrictions, metadata-service protections, and separation of application privileges. Use architecture diagrams and policy examples, not live request attempts.

Insecure deserialization occurs when untrusted serialized data is processed without adequate integrity and type constraints. Review format choice, schema validation, trusted data boundaries, library support, and safer data-transfer formats. Use a supplied code-review excerpt; do not create malicious serialized objects.

## 9. Professional proxy and scanner workflow

Proxy and scanner products can support authorized review by organizing requests, recording evidence, and identifying candidate issues. A professional workflow includes confirming scope, using test accounts and synthetic data, minimizing request volume, redacting secrets, manually reviewing candidate findings, and recording tool limitations.

Commercial product features and licensing vary. Tool familiarity is not a substitute for understanding HTTP, authorization, and application design. All hands-on use must follow the lab owner's written rules.

## 10. Safe review checklist

| Area | Review question | Evidence |
|---|---|---|
| OWASP coverage | Are relevant risks mapped to the application's architecture? | Review matrix |
| Output handling | Is untrusted content rendered in the correct context safely? | Source review and test notes |
| Business logic | Are workflow rules enforced server-side? | Role/state matrix |
| XML parsing | Are unsafe parser features disabled? | Configuration review |
| File handling | Are uploads validated, isolated, and access-controlled? | Design and configuration |
| Database access | Are queries parameterized and database rights minimized? | Code review |
| Sessions | Are lifecycle, expiry, revocation, and cookie controls appropriate? | Session design |
| SSRF | Are destinations constrained and egress controlled? | Architecture and policy |
| Serialization | Are formats and schemas safely constrained? | Dependency and code review |

## Safe learning activity

Given a fictional shopping application design, review sanitized snippets and a role matrix. Identify one issue in output handling, one authorization weakness, one unsafe file workflow, and one session-design gap. For each, write the expected control, non-sensitive evidence, impact, remediation, and regression test. The exercise requires no exploit execution.

## Reporting template

- Application and version:
- Approved test environment and scope:
- Component and trust boundary:
- Risk category and expected control:
- Evidence source and validation limits:
- Impact and affected roles/data:
- Severity rationale:
- Remediation and regression test:
- Retest outcome:

## Key takeaways

- OWASP categories guide risk review but do not replace application-specific reasoning.
- Authorization and business rules must be enforced server-side.
- Safe parsing, file handling, parameterized queries, and session controls reduce common risks.
- SSRF and deserialization require careful trust-boundary design.
- Evidence must be sanitized and validation must remain within written scope.

## Completion criteria

You can review a web application's major security control areas, map observations to recognized risk categories, explain safe validation limits, and produce actionable findings using synthetic evidence.


## Official curriculum outline

1. OWASP Top 10 — Deep Exploitation
2. Cross-Site Scripting (Stored, Reflected, DOM-based)
3. Business Logic Vulnerabilities
4. XML External Entity (XXE) Attacks
5. File Upload & Path Traversal Exploitation
6. SQL Injection (Advanced, Blind, Out-of-Band)
7. Authentication & Session Management Attacks
8. Server-Side Request Forgery (SSRF)
9. Insecure Deserialization
10. Burp Suite Professional — Advanced Workflows

**Outcome:** Identify, exploit and report critical web vulnerabilities using professional methodology.

All practical learning uses explicitly authorized, isolated environments and synthetic evidence. Topics involving exploitation, bypass, evasion, or privilege boundaries are handled as safe conceptual review, control validation, defensive analysis, and reporting—not operational instructions against real systems.