---
id: advanced-api-security-assessment
title: API Security Testing
domain: advanced-penetration-testing
level: advanced
prerequisites:
  - api-security-foundations
  - vapt-fundamentals-and-methodology
estimated_minutes: 135
assessment: all-module-assessments
objectives:
  - Review REST and GraphQL API design, identity, authorization, and data exposure.
  - Explain OWASP API Security Top 10 risk categories including object and function authorization.
  - Evaluate rate governance, mass assignment protections, and token lifecycle controls.
  - Create an evidence-based API assessment report using synthetic requests and responses.
---

# API Security Testing

## Purpose

APIs connect applications, services, and data. This module develops a systematic approach to reviewing REST and GraphQL security controls. It emphasizes authorization, data minimization, safe schema design, token handling, and evidence quality. Exercises use fictional API specifications and synthetic request/response records only.

## 1. API inventory and trust boundaries

An API inventory should record service owner, business purpose, environment, version, data classification, authentication method, consumer, and lifecycle status. Identify public, partner, internal, and administrative interfaces. Review whether documentation matches deployed design using approved records supplied by the owner.

## 2. OWASP API Security Top 10

Use the current OWASP API Security Top 10 as a framework for reviewing object-level authorization, authentication, property-level authorization, resource consumption, function-level authorization, sensitive business flows, server-side request risks, security misconfiguration, inventory management, and unsafe consumption of APIs.

The list is versioned. Confirm the edition used in a report and explain the actual control failure rather than assigning a category by name alone.

## 3. Object and function authorization

Broken Object Level Authorization (BOLA) occurs when an API fails to verify whether a caller may access a particular object. Broken Function Level Authorization (BFLA) occurs when a caller can invoke a function outside their role or permission.

Build a fictional matrix with users, roles, object ownership, and allowed actions. Review supplied authorization decisions and identify inconsistent results. Recommend centralized server-side policy checks, deny-by-default behavior, ownership verification, and audit logging. Do not enumerate real identifiers or attempt access to other users' records.

## 4. Property authorization and mass assignment

Property-level authorization determines which fields a caller may read or change. Mass assignment risk arises when an API binds untrusted input to internal object properties without an explicit allowlist.

Review a fictional schema and separate public, user-editable, server-managed, and sensitive properties. Recommend explicit request/response schemas, field-level authorization, immutable server-managed fields, and tests for unauthorized property changes.

## 5. Resource consumption and business flows

Rate governance should reflect the cost and sensitivity of an operation. Review quotas, request budgets, pagination limits, concurrency controls, abuse monitoring, and graceful error handling. Sensitive business flows may need additional policy controls, fraud review, or human approval.

Use synthetic traffic summaries and service-level objectives. Do not generate load against real services or attempt to exhaust resources.

## 6. REST and GraphQL design review

For REST, review resource boundaries, methods, status codes, pagination, versioning, error formats, and authorization at each operation. For GraphQL, review schema exposure, resolver authorization, depth and complexity controls, batching limits, error disclosure, and query cost governance.

Use an instructor-provided schema and endpoint catalogue. Identify which controls should be applied at the gateway and which must remain in the application or resolver. API gateways do not replace object-level authorization.

## 7. JWT and token lifecycle

JSON Web Tokens (JWTs) are structured tokens that carry claims. Review issuer, audience, expiry, signing algorithm policy, key rotation, claim validation, transport, storage, and revocation strategy. Do not treat a decoded token as proof that it is trusted; the server must validate its integrity and intended context.

Use synthetic token metadata with no usable secrets. Recommend short and appropriate lifetimes, secure key management, audience restrictions, and monitoring. Never collect, forge, or reuse live tokens.

## 8. API client and documentation tools

Tools such as Postman and Insomnia can organize approved API collections, environment variables, and documentation. Use only instructor-provided endpoints, synthetic accounts, and non-sensitive sample data. Keep secrets out of exported collections and version control. Record collection version, environment, test case, and observed result.

## 9. Safe assessment checklist

| Area | Review question | Evidence |
|---|---|---|
| Inventory | Are all API versions and owners known? | Approved API catalogue |
| Authentication | Is identity verified consistently? | Design and test records |
| BOLA | Is object ownership checked server-side? | Synthetic role/object matrix |
| BFLA | Are functions limited to permitted roles? | Function authorization matrix |
| Properties | Are sensitive fields restricted? | Schema and response review |
| Rate governance | Are costly operations bounded? | Policy and synthetic metrics |
| REST/GraphQL | Are resolvers and operations authorized? | Schema and architecture |
| JWT | Are claims, keys, and expiry validated? | Token policy summary |
| Clients | Are collections sanitized and scoped? | Redacted test collection |

## Safe learning activity

Review a fictional learning-platform API specification with learner, instructor, and administrator roles. Examine synthetic response records and a property schema. Identify an object-authorization inconsistency, an overexposed field, and a missing resource limit. Write remediation and regression tests without sending requests to a live API.

## Reporting template

- API name, version, and owner:
- Approved environment and scope:
- Operation, object, and role:
- Expected authorization decision:
- Observed synthetic evidence:
- Data sensitivity and impact:
- Risk category and severity rationale:
- Remediation and regression test:
- Retest result and residual risk:

## Key takeaways

- API security requires object, function, and property-level authorization.
- REST and GraphQL need controls at both shared infrastructure and application layers.
- Rate governance should protect service availability and sensitive workflows.
- JWT validation is about trust and context, not merely decoding.
- API collections must not contain real secrets or uncontrolled targets.

## Completion criteria

You can assess an API inventory, interpret authorization matrices, review REST and GraphQL control designs, evaluate token policies, and report API risks using synthetic evidence.


## Official curriculum outline

1. REST & GraphQL API Enumeration
2. OWASP API Security Top 10
3. Broken Object / Function Level Authorization (BOLA / BFLA)
4. API Rate Limiting & Mass Assignment Attacks
5. JWT Exploitation
6. Postman / Insomnia for API Testing

**Outcome:** Run end-to-end offensive assessments on enterprise REST & GraphQL APIs.

All practical learning uses explicitly authorized, isolated environments and synthetic evidence. Topics involving exploitation, bypass, evasion, or privilege boundaries are handled as safe conceptual review, control validation, defensive analysis, and reporting—not operational instructions against real systems.