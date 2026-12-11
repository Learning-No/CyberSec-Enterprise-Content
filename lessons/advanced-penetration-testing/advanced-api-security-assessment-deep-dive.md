---
id: advanced-api-security-assessment
title: API Security Testing
domain: advanced-penetration-testing
level: advanced
estimated_minutes: 220
---
# API Security Testing — Deep Learning Edition

> Safety: use fictional API contracts, local mock data and synthetic identities only. Never enumerate public APIs, reuse tokens or access another person's records.

## 1. API architecture and inventory

An API is a contract through which software components exchange data and request actions. REST commonly models resources and HTTP operations; GraphQL exposes a typed schema and query interface. Both require identity, authorization, validation, resource governance, monitoring and lifecycle management.

Inventory fields: service owner, purpose, environment, version, data classification, consumers, authentication, network exposure, dependencies and retirement date.

~~~mermaid
flowchart LR
 C[Approved client] --> G[API gateway]
 G --> A[API service]
 A --> P[Authorization policy]
 A --> D[(Data store)]
 A --> O[Observability]
 A --> I[Identity provider]
~~~

A gateway can enforce shared controls, but object ownership and business authorization must also be enforced by the service that understands the data.

## 2. OWASP API Security Top 10

Use the current OWASP API Security Top 10 as a risk framework: object authorization, authentication, property authorization, resource consumption, function authorization, sensitive business flows, SSRF, configuration, inventory management and unsafe API consumption. Confirm the edition and describe the actual control failure.

## 3. BOLA, BFLA and property authorization

- BOLA: the service fails to verify whether the caller may access a specific object.
- BFLA: the caller can invoke a function outside their role.
- Property authorization: the caller can read or change fields outside their permission.

| Identity | Object | Action | Expected |
|---|---|---|---|
| learner-A | record-A | read | allow |
| learner-A | record-B | read | deny |
| reviewer-A | assigned-record | review | allow |
| reviewer-A | user-admin | manage | deny |

Secure design uses deny-by-default server checks, ownership verification and auditable decisions. Never enumerate real identifiers or attempt access to other users' records.

## 4. Mass assignment and field allowlists

Define fields callers may set. Role, account status, approval state, owner ID and billing status should be server-managed.

~~~json
{
  "displayName": "Sample Learner",
  "preferredLocale": "en"
}
~~~

Safe pseudocode:
~~~text
editable_fields = ["displayName", "preferredLocale"]
validated = validate_schema(request_body, editable_fields)
update_profile(current_user.id, validated)
~~~
Illustrative output: VALIDATION_OK; 2 allowed fields; 0 privileged fields accepted. The server determines identity and ownership from trusted context.

## 5. Resource governance and business flows

Review per-identity and per-operation quotas, pagination bounds, request-size limits, concurrency, timeouts, retry behavior, cost ceilings and alert ownership. Sensitive workflows may need transaction limits, anomaly review or human approval. Use synthetic usage summaries; do not generate load against real services.

## 6. REST review

Review resource boundaries, method semantics, status codes, content types, pagination, versioning, idempotency, caching and error disclosure.

~~~http
GET /v1/profile HTTP/1.1
Host: api.example.test
Accept: application/json
Authorization: Bearer [SYNTHETIC-TOKEN]
~~~
Synthetic response:
~~~http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{"id":"user-demo-01","displayName":"Sample Learner"}
~~~
A reviewer must still confirm the authenticated principal is entitled to this profile and that only necessary fields are returned.

## 7. GraphQL review

Review schema exposure, resolver authorization, field sensitivity, query depth/complexity, pagination, batching, error disclosure, timeouts and query-cost governance.

~~~mermaid
flowchart TD
 Q[GraphQL operation] --> V[Schema validation]
 V --> C[Depth and cost policy]
 C --> R[Resolver]
 R --> A[Authorization]
 A --> D[(Data)]
 D --> F[Field filtering]
 F --> O[Response]
~~~

Gateway checks do not replace resolver-level authorization. Use a supplied schema; do not issue broad queries against real services.

## 8. JWT and token lifecycle

JWT claims may include issuer, subject, audience and expiry. Decoding is not validation. The service must verify integrity, allowed algorithms, issuer, audience, expiry, key identity and authorization context. Review key storage/rotation, lifetime, revocation, refresh, storage and log redaction.

Synthetic claim illustration:
~~~json
{
  "iss": "https://identity.example.test",
  "sub": "user-demo-01",
  "aud": "learning-api",
  "exp": "2030-01-01T00:00:00Z"
}
~~~
Expected review: issuer and audience match the intended service; expiry is enforced; signature verification uses a trusted key and permitted algorithm. This is metadata only, not a usable token.

## 9. Postman and Insomnia hygiene

Use instructor-provided collections or a local mock server. Use synthetic values, clearly named environments, sanitized exports and no real secrets. Record collection owner, version, target environment, purpose, data classification and cleanup instructions. A configured host is not authorization to test it.

## 10. Safe syntax and output

Local JSON syntax validation; no network traffic:
~~~bash
python -m json.tool sample-api-response.json
~~~
Illustrative output:
~~~json
{
    "id": "user-demo-01",
    "displayName": "Sample Learner"
}
~~~
This proves JSON syntax only, not authorization or privacy.

OpenAPI contract fragment:
~~~yaml
paths:
  /v1/profile:
    get:
      summary: Read the authenticated user's profile
      responses:
        "200": { description: Profile returned }
        "401": { description: Authentication required }
        "403": { description: Access not permitted }
~~~

## Common mistakes
- Assuming authentication automatically provides object authorization.
- Relying on UI controls rather than server policy.
- Serializing internal model fields directly.
- Treating decoded JWT claims as verified.
- Applying one rate limit to operations with different costs.
- Exporting collections containing secrets.
- Forgetting old API versions.

## Practical assessment

Review a fictional learning-platform OpenAPI excerpt, GraphQL schema, synthetic responses, role/object matrix, token policy and usage summary. Deliver an inventory, BOLA/BFLA/property review, rate-governance assessment, token lifecycle review and remediation report.

## Report template
API/version/owner; approved environment; operation/object/identity; expected decision; sanitized evidence; data classification; impact; category/severity; limitations; remediation owner/date; regression test.

## Knowledge check
1. Differentiate BOLA, BFLA and property authorization.
2. Why must each resolver enforce authorization?
3. What makes an API operation expensive?
4. Why is JWT decoding not validation?
5. Which fields should be server-managed?
6. What must be removed before sharing a collection?

## Learning resources
- OWASP API Security: https://owasp.org/www-project-api-security/
- OWASP API Top 10: https://owasp.org/API-Security/
- OpenAPI Specification: https://spec.openapis.org/oas/latest.html
- GraphQL Learn: https://graphql.org/learn/
- JWT RFC 7519: https://www.rfc-editor.org/rfc/rfc7519
- Postman Learning Center: https://learning.postman.com/
- Insomnia docs: https://docs.insomnia.rest/
- Postman YouTube: https://www.youtube.com/@Postman
- OWASP YouTube: https://www.youtube.com/@OWASPGLOBAL

## Completion criteria
Review API inventory and schemas, explain authorization boundaries, interpret safe examples, evaluate token/rate policies and report with synthetic evidence.
