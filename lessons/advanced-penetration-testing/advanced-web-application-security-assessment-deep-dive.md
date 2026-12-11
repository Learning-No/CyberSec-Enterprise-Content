---
id: advanced-web-application-security-assessment
title: Web Application Penetration Testing
domain: advanced-penetration-testing
level: advanced
estimated_minutes: 240
---
# Web Application Penetration Testing — Deep Learning Edition

> Safety: study with synthetic requests, source snippets and instructor-provided isolated labs only. No live-target exploitation, bypass recipes, credential collection or destructive testing.

## 1. HTTP architecture and assessment workflow

An HTTP transaction contains a method, path, headers and optional body. The response contains a status, headers and optional body. Review cookies, authorization context, cache directives, content type, redirects and error behavior. A successful status code does not establish that the caller was authorized.

~~~http
GET /v1/profile HTTP/1.1
Host: app.example.test
Accept: application/json
Cookie: session=[REDACTED]
~~~

~~~http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{"displayName":"Sample Learner"}
~~~

Synthetic interpretation: the application returned a profile. A reviewer must still compare the authenticated identity, record owner and permitted fields.

~~~mermaid
flowchart LR
 B[Browser] --> G[Gateway]
 G --> A[Application]
 A --> I[Identity service]
 A --> D[(Database)]
 A --> X[Approved integrations]
 A --> L[Security logs]
~~~

At every trust boundary ask who controls the data, which identity is asserted, what validation occurs, what is logged and how failures are handled.

## 2. OWASP Top 10 risk review

Use the current OWASP Top 10 as a risk taxonomy, not a complete test plan. Review access control, cryptography, injection, insecure design, configuration, vulnerable components, authentication, integrity, logging and server-side request risks. Record the edition used. A useful finding names the affected component, expected control, evidence, impact, confidence and remediation.

## 3. Cross-Site Scripting: stored, reflected and DOM-based

XSS is a browser trust-boundary failure where untrusted content is interpreted in an active browser context.
- Stored: data is persisted and later rendered.
- Reflected: request data is incorporated into an immediate response.
- DOM-based: client-side code moves data into a sensitive DOM sink.

~~~mermaid
flowchart TD
 U[Untrusted input] --> S{Data flow}
 S -->|Stored| DB[(Record)]
 S -->|Reflected| R[Response]
 S -->|Client-side| J[DOM logic]
 DB --> O[Output context]
 R --> O
 J --> O
 O --> C{Safe encoding / API?}
 C -->|Yes| T[Rendered as data]
 C -->|No| F[Potential active interpretation]
~~~

Safe JavaScript pattern for plain text:
~~~javascript
const message = "Sample <tag> text";
document.querySelector("#notice").textContent = message;
~~~
Expected display is literal text, not a new HTML element. Use context-aware output encoding and safe templating. Rich HTML requires a maintained sanitizer with a narrow allowlist. Content Security Policy is defense-in-depth, not a replacement.

Review: input source, storage, rendering context, safe API, output encoding and regression tests.

## 4. Business logic and authorization

Separate authentication (who), function authorization (which action), object authorization (which record), property authorization (which fields) and workflow policy (which state transition). UI visibility is not enforcement.

| Role | View own record | Approve request | Manage users |
|---|---|---|---|
| Learner | Yes | No | No |
| Reviewer | Assigned only | Assigned only | No |
| Administrator | Policy-defined | Policy-defined | Yes |

Use server-side deny-by-default checks, ownership validation, explicit state machines, transaction integrity and audit records. Synthetic case: a reviewer may approve only assigned requests and only while their state is Pending.

## 5. XML External Entity and parser safety

XXE risk is associated with unsafe XML parser features that permit external entity resolution. Review parser defaults, DTD and external entity settings, library lifecycle, schema validation, document size/depth and process permissions. Disable unnecessary external resolution and isolate document processing. Do not create external entity payloads or cause a parser to contact another system.

## 6. File upload and path handling

Treat filename, extension and declared MIME type as untrusted metadata. Secure workflows enforce authorization, size limits, content inspection, server-generated identifiers, storage isolation, download authorization, retention and deletion.

~~~mermaid
flowchart TD
 A[Upload] --> B[Authenticate and authorize]
 B --> C[Size and format checks]
 C --> D[Content inspection]
 D --> E[Generate storage ID]
 E --> F[Non-executable isolated storage]
 F --> G[Authorize download]
 G --> H[Audit and retention]
~~~

Safe pseudocode:
~~~text
if not user_can_upload(user, destination): reject
if file_size > configured_limit: reject
if detected_format not in approved_formats: reject
storage_id = generate_random_identifier()
store_in_quarantine(storage_id, file_bytes)
record_audit_event(user, storage_id)
~~~

Illustrative output: UPLOAD_REVIEW accepted_for_quarantine; storage_id sample-7f2a. This is a teaching example, not a real tool result. Never concatenate an untrusted path into a filesystem path.

## 7. SQL injection and database safety

Injection occurs when untrusted input changes query structure. Parameterized queries keep values separate from SQL syntax.

Safe Python DB-API pattern:
~~~python
cursor.execute(
    "SELECT display_name FROM learners WHERE learner_id = %s",
    (learner_id,)
)
~~~
Placeholder syntax depends on the driver. Add least-privilege database accounts, generic client errors, protected logs, query timeouts and regression tests. Blind and out-of-band injection are risk concepts; no extraction, timing or callback procedure is taught.

## 8. Authentication and session management

Review identity proofing, password storage policy, MFA, account recovery, session creation, renewal, expiry, logout and revocation. Sensitive actions require server-side authorization. Cookies should use suitable Secure, HttpOnly and SameSite attributes.

~~~http
Set-Cookie: session=[REDACTED]; Secure; HttpOnly; SameSite=Lax; Path=/
~~~

Expected review: HTTPS-only transport, script inaccessibility and a defined cross-site policy. Never include real tokens in evidence.

## 9. SSRF and insecure deserialization

SSRF is a server-side trust-boundary risk when destinations are insufficiently constrained. Defenses include strict destination allowlists, egress restrictions, redirect validation, DNS-aware policy, metadata-service protections and least privilege. Review diagrams and policies; do not make requests to internal addresses.

Insecure deserialization occurs when untrusted serialized data is reconstructed without adequate integrity and schema constraints. Prefer simple data formats, strict schemas, maintained parsers and authenticated integrity where needed. Review code and dependencies; do not create malicious serialized objects.

## 10. Proxy workflow and safe syntax

An intercepting proxy helps an authorized team understand request/response flows. Governance requires written scope, lab target allowlist, synthetic accounts, secret redaction, low-impact settings, evidence retention and stop conditions.

Local-only syntax example; reads a sample file and sends no network traffic:
~~~bash
grep -n "Cache-Control" sample-response.txt
~~~
Illustrative output:
~~~text
4:Cache-Control: no-store
~~~
Interpretation: the sample includes a no-store directive. Verify sensitive responses and intermediary cache policy separately.

## Common mistakes
- Treating a status code or scanner alert as proof.
- Testing only the UI and ignoring server authorization.
- Trusting filenames or client-calculated values.
- Confusing token decoding with validation.
- Saving secrets or personal data in screenshots.
- Assuming one security header compensates for unsafe design.

## Practical assessment

For a fictional learning portal, review a permission matrix, sanitized response, file workflow, parser configuration and database pseudocode. Produce a trust-boundary diagram, four findings, control recommendations, severity rationale and regression tests. No live target or exploit payload is needed.

## Report template
Application/version; approved scope; component/trust boundary; expected control; sanitized evidence; validation limits; impact; severity/confidence; remediation owner/date; regression and retest result.

## Knowledge check
1. Differentiate stored, reflected and DOM-based XSS.
2. Why is HTTP 200 not proof of object authorization?
3. Why should storage IDs be server-generated?
4. How do bound parameters separate values from SQL syntax?
5. Which SSRF defenses operate at the network layer?
6. What evidence is needed to confirm a finding?

## Learning resources
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org/
- PortSwigger Web Security Academy: https://portswigger.net/web-security
- MDN HTTP: https://developer.mozilla.org/en-US/docs/Web/HTTP
- OWASP YouTube: https://www.youtube.com/@OWASPGLOBAL
- PortSwigger YouTube: https://www.youtube.com/@PortSwigger

## Completion criteria
Explain every listed risk, trace trust boundaries, interpret safe syntax and synthetic outputs, recommend controls and write a sanitized report.
