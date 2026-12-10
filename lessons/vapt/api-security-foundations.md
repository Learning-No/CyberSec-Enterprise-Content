---
id: api-security-foundations
title: API Security Foundations
domain: vapt
level: foundation
prerequisites:
  - web-security-foundations
estimated_minutes: 70
assessment: all-module-assessments
objectives:
  - Explain API request processing and trust boundaries.
  - Distinguish authentication, function-level authorization, and object-level authorization.
  - Describe data minimization, validation, rate governance, and safe error handling.
  - Review an API contract and document defensive recommendations.
---

# API Security Foundations

## Why APIs need security review

An application programming interface (API) allows software components to exchange data and request actions. Mobile apps, websites, partner systems, and internal services may all use APIs. An API can expose sensitive records or business functions, so it must apply the same security expectations as the user interface—and often more consistently because APIs are called directly by software.

This lesson is about understanding and reviewing controls. Use only approved API documentation, synthetic data, and instructor-provided sandbox services. Never probe public APIs or access data that is not yours.

## Learning objectives

- Describe the lifecycle of an API request.
- Explain identity, role, function, object, and property-level authorization.
- Recognize excessive data exposure and unsafe input handling as design risks.
- Review API documentation and safe sample responses.
- Write an evidence-based API security observation.

## 1. API request lifecycle

A typical API request includes a method, route, headers, and sometimes a structured body. The service should:
1. Identify the caller through a trusted authentication mechanism.
2. Determine whether the caller may use the requested function.
3. Determine whether the caller may act on the specific object.
4. Validate the submitted data and business rules.
5. Perform only the approved operation.
6. Return the minimum necessary response.
7. Record relevant events without logging secrets.

Each step is a separate control. A successful sign-in does not mean a caller can access every record or perform every operation.

## 2. Authentication and authorization layers

**Authentication** establishes the caller's identity. **Function-level authorization** determines whether the caller's role may use an operation. **Object-level authorization** determines whether that caller may access the particular record. **Property-level authorization** determines which fields the caller may read or change.

For example, a fictional training service may allow a learner to view their own course profile while an instructor may review assigned learners. The service must make the decision using trusted server-side identity and policy. A record identifier supplied by a client is not proof of ownership.

A review should inspect the documented role matrix and the approved test cases for:
- Anonymous versus authenticated access.
- Learner, instructor, and administrator capabilities.
- Record ownership and assignment boundaries.
- Fields that may be viewed or updated by each role.
- How permission changes and revoked accounts are handled.

## 3. Data minimization and privacy

An API should return only fields needed for the caller's task. Returning an entire database record “just in case” increases privacy and security risk. Responses should avoid internal implementation details, secrets, unnecessary identifiers, and personal information.

Review:
- Whether response schemas are explicit.
- Whether each field has a business purpose.
- Whether sensitive fields are excluded or masked for the role.
- Whether logs and analytics avoid unnecessary personal data.
- Whether retention and deletion follow the organization's policy.

Use synthetic names and records in all learning examples.

## 4. Input validation and business rules

An API must validate input on the server. Validation includes type, format, size, allowed values, relationships between fields, and business rules. A value can be syntactically valid but still violate the application's policy—for example, a status transition that is not allowed for the current role.

Use established schema validation and parameterized data-access patterns. Treat client-provided values as untrusted, including identifiers, role labels, prices, account states, and timestamps. The server should derive security-sensitive facts from trusted sources rather than accepting them from the client.

## 5. Rate governance and availability

Rate controls help protect services from accidental overload and abusive request patterns. The correct policy depends on the business function, user experience, and service capacity. Consider per-identity and per-operation limits, fair-use behavior, retry guidance, monitoring, and safe degradation.

Do not attempt stress tests or high-volume requests in a live environment. Availability testing requires a separately approved test plan and controlled infrastructure. For ordinary learning, review a documented rate policy and analyze fictional event summaries.

## 6. Errors, tokens, and transport

API errors should help legitimate clients recover without disclosing stack traces, internal hostnames, database details, or secrets. Use consistent status semantics and safe error messages. Diagnostic information belongs in protected logs with access controls.

Tokens and API keys are credentials. They should have limited scope, expiry where appropriate, secure storage, rotation, and revocation. Never paste real tokens into lesson notes, source control, issue trackers, or screenshots. HTTPS protects transport but does not correct weak authorization or unsafe data handling.

## 7. Reviewing an API contract

An API contract describes routes, operations, input schemas, response schemas, authentication requirements, and error behavior. Review it alongside the business requirements and role matrix.

| Area | Review question | Good evidence |
|---|---|---|
| Identity | How is the caller authenticated? | Documented scheme and safe configuration summary |
| Function access | Which roles may call this operation? | Approved role matrix |
| Object access | How is ownership or assignment verified? | Server-side policy description and sandbox result |
| Properties | Which fields can each role read or update? | Request/response schema |
| Validation | What constraints apply? | Schema and business-rule documentation |
| Availability | What limits and retry behavior apply? | Rate policy and monitoring requirements |
| Errors | Could responses expose internal data? | Redacted sample responses |
| Audit | Which actions are recorded? | Event catalogue and retention policy |

## 8. Safe review workflow

1. Obtain written authorization and a precise API scope.
2. Read the API contract and identify data classifications.
3. Map roles to operations, objects, and fields.
4. Review approved sandbox examples using synthetic data.
5. Compare observed behavior with documented requirements.
6. Record minimal, redacted evidence.
7. Recommend a server-side control and define retest criteria.

Stop if a test reaches an unapproved service, exposes real personal information, or behaves outside the documented plan. Report the event to the instructor or system owner.

## Reporting template

- API/service and version:
- Approved environment and scope:
- Operation under review:
- Caller role and synthetic test identity:
- Expected authorization decision:
- Observed result:
- Evidence reference (redacted):
- Risk and business impact:
- Recommended control:
- Retest condition:

## Safe learning activity

Use an instructor-provided API contract for a fictional course platform. Review three sample operations: viewing a profile, updating a profile field, and viewing an assignment. For each operation, identify the required role, object ownership rule, permitted fields, and expected audit event. Write a short control review; do not send requests to an external API.

## Key takeaways

- Authentication is not authorization.
- Function, object, and property checks solve different problems.
- Client-supplied identifiers do not establish ownership.
- Minimize response data and validate on the server.
- Keep credentials out of logs and learning artifacts.

## Completion criteria

You can explain the API request lifecycle, map permissions to operations and records, assess data minimization, and write a clear review note using only authorized synthetic evidence.


## 9. API authorization decision model

An API permission decision should consider more than whether a token is present. A useful review model asks: who is the caller, what action is requested, which object is involved, what relationship does the caller have to that object, and what business state applies? The service should evaluate these facts for every protected request. A role such as “support” may allow a limited set of support actions, but it should not automatically grant access to every customer's records.

Review both function-level and object-level authorization. Function-level authorization asks whether the identity may use a capability. Object-level authorization asks whether the identity may use that capability on the specific record. Field-level controls add another layer: a caller may be allowed to view a record but not every internal field. These decisions should be documented in a permission matrix.

## 10. API contract quality

A strong API contract describes:
- Endpoint purpose, method, and expected caller role.
- Required and optional fields, data types, limits, and accepted formats.
- Authentication requirements and object ownership rules.
- Success and error response schemas.
- Pagination, sorting, and filtering behavior.
- Rate and resource-use expectations.
- Versioning, deprecation, and compatibility policy.
- Data classification and retention expectations.

A contract is a communication tool, not proof that runtime behavior matches the design. Compare the documented contract with sanitized, approved evidence from the training environment. Record differences and request owner confirmation when a behavior is ambiguous.

## 11. Error handling and operational observability

Errors should help legitimate clients recover without disclosing implementation details, secrets, internal identifiers, or private records. Consistent status codes and structured error identifiers make support easier. Logs should record security-relevant context such as request correlation ID, actor reference, operation, outcome, and timestamp while avoiding authorization headers, passwords, session tokens, and unnecessary personal data.

Rate governance should be tied to business needs. Consider separate limits for expensive operations, authentication workflows, bulk exports, and ordinary reads. A safe review uses approved sample workloads and documented thresholds; it does not attempt to exhaust a live service.

## 12. Worked design review

For a fictional training API that manages course submissions, write a permission table for learner, instructor, and administrator roles. Include list, read, create, update, review, and export actions. For each action, specify whether ownership or module assignment changes the decision. Then review a synthetic response schema and identify fields that are unnecessary for the caller. Recommend a minimal response and an audit event for each sensitive state change.

## 13. API review quality checklist

Before closing a review, confirm that the evidence identifies the API version, environment, role, object relationship, expected result, observed result, and limitations. Confirm that sensitive values have been removed from notes. Every recommendation should name a control owner and a retest condition. A finding is not complete merely because an endpoint returned an error; the reviewer must explain whether the response demonstrates the intended policy.
