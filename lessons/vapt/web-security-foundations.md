---
id: web-security-foundations
title: Web Security Foundations
domain: vapt
level: foundation
prerequisites: []
estimated_minutes: 75
assessment: written-knowledge-check
---

# Web Security Foundations

## Learning objectives

By the end of this lesson, a learner can:

- Describe how a browser and web server exchange HTTP messages.
- Identify the purpose of authentication, authorization, input validation, and output encoding.
- Explain common web application risk categories without attempting them against real services.
- Produce a clear, evidence-based security observation.

## 1. How a web application works

A browser sends an HTTP request to a server. The server processes the request and returns an HTTP response. A request commonly includes a method, path, headers, and sometimes a body. A response includes a status code, headers, and a response body.

Common methods include GET for retrieving information and POST for submitting information. HTTPS protects data in transit between the browser and server, but it does not automatically make application logic secure.

## 2. Core security controls

- Authentication verifies who a user is.
- Authorization determines what an authenticated user may do.
- Input validation checks that data matches expected formats and business rules.
- Output encoding helps prevent untrusted data from being interpreted as executable browser content.
- Session controls protect the lifecycle of an authenticated session.
- Logging records relevant security events without unnecessarily collecting secrets.

These controls must be enforced server-side. A hidden button or client-side route check is not a security boundary.

## 3. Understanding risk categories

Web security reviews commonly consider access-control mistakes, unsafe handling of user input, insecure configuration, weak session management, and exposure of sensitive information. A professional assessment first confirms written authorization, scope, test accounts, permitted methods, time windows, and stop conditions.

This course describes these categories for recognition, prevention, and reporting. Do not test public websites or systems without explicit written permission.

## 4. Safe learning activity

Use a deliberately designed local training application or instructor-provided sandbox. Review its written requirements and identify:

1. Which pages require authentication.
2. Which actions should be limited by user role.
3. Which fields require server-side validation.
4. Which responses should avoid exposing personal or confidential data.
5. Which events should be recorded for defensive review.

Do not use real credentials or real personal data in a training environment.

## 5. Reporting format

For each observation, record:

- Title and affected component.
- Preconditions and authorized test scope.
- Expected behavior.
- Observed behavior, using non-sensitive evidence.
- Potential impact in plain language.
- Recommended remediation.
- Retest result.

A good report is reproducible by the authorized owner and avoids including secrets or unnecessary personal information.

## Knowledge check

1. What is the difference between authentication and authorization?
2. Why is client-side validation not sufficient by itself?
3. What does HTTPS protect, and what does it not guarantee?
4. Why must an assessment have written scope and stop conditions?
5. Name four useful fields in a security finding.

## Completion criteria

The learner can explain the core controls, identify the authorized testing boundary, and write a concise security observation with a practical remediation.
