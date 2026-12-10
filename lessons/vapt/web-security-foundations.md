---
id: web-security-foundations
title: Web Security Foundations
domain: vapt
level: foundation
prerequisites: []
estimated_minutes: 75
assessment: vapt-web-foundations-check
objectives:
  - Explain the browser, application, and server roles in a web request.
  - Distinguish authentication, authorization, validation, encoding, and session management.
  - Review common web security control failures using documented evidence.
  - Produce a clear, risk-based finding with practical remediation.
---

# Web Security Foundations

## Why this module matters

Web applications support banking, education, shopping, healthcare, and internal business work. A small design mistake can expose information or allow an action to be performed by the wrong person. A professional VAPT reviewer therefore studies how an application is designed, identifies where trust changes, checks whether security controls are consistently applied, and communicates evidence so the owner can fix the issue.

This module teaches the foundations from a defensive review perspective. Practice only in an instructor-provided sandbox or a deliberately designed local training application. Do not test public websites or systems belonging to another person or organization.

## Learning objectives

By the end, you should be able to:

- Describe the browser, network, web server, application, and data-store roles.
- Read the main parts of an HTTP request and response at a conceptual level.
- Explain the difference between authentication and authorization.
- Describe input validation, output encoding, session protection, and secure error handling.
- Identify useful evidence for a security review without collecting secrets or personal data.
- Write a concise finding with impact, remediation, and retest criteria.

## 1. How a web application works

A web application commonly has a client, an application service, and one or more data services.

- **Browser/client:** displays the interface and sends requests. It is not a trusted enforcement point because users can inspect and change client-side state.
- **Web server or gateway:** receives connections, applies transport and routing rules, and forwards requests to application services.
- **Application:** applies business rules, authenticates users, authorizes actions, validates data, and coordinates work.
- **Data store:** holds application records. Access should be limited to the application identities and operations that need it.
- **Monitoring:** records relevant security events and makes them available for investigation.

A typical interaction includes a request method, a path, headers, and sometimes a body. The server returns a status code, headers, and a response body. HTTPS protects data while it travels between endpoints, but it does not automatically make application logic secure.

## 2. Identity and access control

**Authentication** answers, “Who is making this request?” **Authorization** answers, “Is this identity allowed to perform this action on this resource?”

These checks must be applied on the server for every protected operation. Hiding a button, disabling a menu item, or storing a role name in browser code does not provide real authorization. The server must derive the authenticated identity from a trusted session or token and evaluate the requested action against policy.

A useful review considers:
- Whether sign-in and sign-out behavior is defined.
- Whether sessions expire and can be revoked.
- Whether sensitive actions require an appropriate level of verification.
- Whether role and ownership checks occur on every relevant server route.
- Whether access is removed when a person's role or employment status changes.

Use synthetic accounts and records in a sandbox. Do not use another person's credentials or real customer data.

## 3. Input validation and output handling

Input validation checks that submitted data matches expected types, lengths, formats, and business rules. Validation should happen on the server even if the browser also provides helpful feedback. A browser-side check improves usability; it cannot be trusted as the only control.

Output encoding ensures that untrusted data is displayed as data rather than interpreted as active content by the browser. The correct encoding depends on the output context. Use established framework protections and avoid building security controls from improvised string manipulation.

A reviewer should ask:
- Are accepted values defined for each field?
- Are unexpected or oversized values handled safely?
- Is user-provided content encoded for its display context?
- Are database operations parameterized through the framework or data-access layer?
- Are errors generic to the user while useful diagnostic details remain in protected logs?

## 4. Sessions, secrets, and transport

A session represents an authenticated interaction. Session identifiers must be protected from unnecessary exposure and handled with secure cookie settings where cookies are used. Applications should use secure transport, appropriate expiry, rotation after important identity changes, and server-side revocation.

Secrets such as API keys, signing keys, and database credentials should not be placed in source code, public repositories, screenshots, or client-side bundles. Use a managed secret store and restrict which service identities can retrieve each secret. Rotate exposed credentials through the organization's approved process.

HTTPS is necessary for protecting data in transit, but it does not replace authorization, safe storage, secure application logic, or monitoring.

## 5. Common review themes

Use these categories to organize a review:

| Review area | Defensive question | Evidence to record |
|---|---|---|
| Access control | Is each action checked server-side? | Role matrix, approved test result, relevant route |
| Data protection | Is only necessary data returned? | Redacted response example and data classification |
| Input handling | Are values validated on the server? | Field rules and safe test observations |
| Output handling | Is untrusted content encoded? | Framework configuration and rendered result |
| Session management | Are sessions protected and revocable? | Documented settings and test account behavior |
| Error handling | Are sensitive internals hidden from users? | Redacted error behavior and logging design |
| Logging | Can important events be investigated? | Event names, timestamps, retention, access controls |

A single observation is not automatically a vulnerability. Confirm the expected behavior, relevant preconditions, and business context before writing a finding.

## 6. Safe review workflow

1. **Confirm authorization:** obtain written permission, exact scope, approved accounts, permitted review methods, timing, and stop conditions.
2. **Understand the design:** review diagrams, user roles, data classifications, and documented business flows.
3. **Build a control checklist:** map each important flow to authentication, authorization, validation, data protection, and logging requirements.
4. **Use a sandbox:** work with synthetic records and instructor-approved test cases only.
5. **Record evidence carefully:** capture the minimum information needed; redact tokens, identifiers, personal data, and secrets.
6. **Assess impact:** explain the affected asset, realistic consequence, required conditions, and uncertainty.
7. **Recommend a fix:** name the control that should change and who should own it.
8. **Retest through approval:** verify the fix in the approved environment and record the result.

Stop if the environment differs from the approved scope, data appears real or sensitive, availability is affected, or an unexpected system is reached. Notify the designated instructor or owner.

## 7. Writing a useful finding

A useful finding contains:
- **Title:** short and specific.
- **Affected component:** application area or documented route.
- **Observation:** what was seen, using non-sensitive evidence.
- **Expected behavior:** the control that should apply.
- **Impact:** the plausible business and technical consequence.
- **Severity rationale:** likelihood, impact, exposure, and compensating controls.
- **Recommendation:** a practical change, not just “make it secure.”
- **Retest criteria:** what evidence would demonstrate that the issue is resolved.

Avoid unsupported claims. If evidence is incomplete, state the limitation.

## Key terms

- **HTTP:** the request/response protocol used by web applications.
- **Authentication:** verification of identity.
- **Authorization:** permission evaluation for an action or resource.
- **Validation:** checking that input follows defined rules.
- **Output encoding:** representing data safely in its output context.
- **Session:** server-recognized state associated with an interaction.
- **Trust boundary:** a point where data or control crosses between components with different trust assumptions.

## Safe learning activity

In a local training application, review a fictional role matrix and a set of synthetic request/response examples supplied by an instructor. For each example, identify which control is responsible, what evidence supports your conclusion, and what remediation would be appropriate. Do not connect the exercise to public services or real accounts.

**Deliverable:** a one-page review note containing scope, three control observations, one prioritized improvement, and retest criteria.

## Completion criteria

You can explain the request lifecycle, distinguish identity from permissions, describe server-side enforcement, identify safe evidence, and write a finding that another engineer can reproduce and remediate within the approved lab.

## Further reading

Use current OWASP documentation and the official security guidance for the web framework used in your training environment. Confirm version-specific advice against the framework's maintained documentation.


## 8. Deeper application security model

A useful way to reason about a web application is to follow one request through every trust boundary. The browser collects input, but the server remains responsible for identity, authorization, validation, business rules, and data access. A page that hides a button from an ordinary user has improved usability, not enforced permission. The same action must be checked again by the server against the authenticated identity and the specific resource.

Separate the following questions during a review:

- **Identity:** who is making the request, and how was that identity established?
- **Permission:** may this identity perform this action on this object in this context?
- **Input meaning:** does the value match the expected type, range, and business rule?
- **Output context:** will returned data be interpreted as text, markup, a URL, or another format?
- **State:** is the operation valid in the current workflow state?
- **Accountability:** can an approved reviewer understand which event occurred without exposing secrets?

These controls are related but not interchangeable. Encryption does not correct a permission error; validation does not establish ownership; and logging does not prevent an unsafe action.

## 9. Review evidence and reasoning

A review should connect each observation to a control requirement. For example, a fictional training application may define that a learner can view only their own submission. The evidence package might contain the role matrix, a synthetic user record, the expected permission statement, and a sanitized result from an instructor-provided test case. The reviewer records whether the result matches the rule and whether the evidence is sufficient.

Avoid turning a single observation into a broad conclusion. State the exact component and condition observed, identify what was not tested, and distinguish a confirmed control gap from a design question that needs an owner response. A severity rating should explain likelihood, impact, exposure, and compensating controls rather than relying on a label alone.

## 10. Common misconceptions

- HTTPS protects data in transit; it does not guarantee safe application authorization.
- A hidden interface element is not a server-side access control.
- A successful login does not mean every requested object belongs to that user.
- A validation message in the browser does not replace server-side validation.
- A scanner result is a lead for review, not proof of business impact.
- A clean test result applies only to the scope, version, conditions, and evidence actually reviewed.

## 11. Extended practice deliverable

Use a fictional web application specification with three roles and a synthetic set of records. Produce a control map with one row each for identity, object authorization, input handling, output handling, session management, and audit logging. For every row, state the requirement, evidence available, observed result, confidence, and recommended owner action. Finish with a short executive summary that separates confirmed facts from assumptions.
