---
id: security-telemetry-and-detection
title: Security Telemetry and Detection
domain: red-team
level: intermediate
prerequisites: [windows-security, linux-security, internal-network-security]
estimated_minutes: 90
assessment: all-module-assessments
objectives:
  - Explain endpoint, identity, application, and network telemetry.
  - Map fictional behaviors to detection hypotheses and data sources.
  - Evaluate alert quality using benign test events.
  - Document coverage gaps and response ownership.
---

# Security Telemetry and Detection

## Purpose

A security team needs reliable evidence to understand what happened across endpoints, identities, applications, and networks. Red-team readiness includes checking whether important behaviors are visible and whether alerts lead to useful investigation. This module focuses on defensive telemetry design and benign validation.

## 1. Telemetry sources

Common sources include:
- Endpoint protection and operating-system audit events.
- Identity-provider sign-in and privilege-change records.
- Application authentication and authorization logs.
- DNS, proxy, firewall, and network flow summaries.
- Cloud control-plane audit records.
- Email security and data-protection events.

Each source has different coverage, detail, retention, and privacy implications. Inventory the source owner, event types, collection status, time synchronization, and response team.

## 2. Detection hypothesis

A detection should start with a clearly described behavior and a reason it matters. Define the expected data source, required fields, context, threshold or decision logic at a high level, severity rationale, false-positive considerations, and response owner.

Avoid rules based only on a single unfamiliar event. Normal administrative work, software deployment, and scheduled tasks may produce similar records. Correlate identity, asset, change, and business context before escalation.

## 3. Detection quality

Evaluate:
- **Coverage:** are the required sources available?
- **Completeness:** are essential fields present?
- **Timeliness:** how long before the event is searchable?
- **Accuracy:** does the alert represent the intended condition?
- **Actionability:** does the alert include enough context to investigate?
- **Ownership:** is a team responsible for triage?
- **Resilience:** are collection failures themselves visible?

Track false positives and missed test events. A high alert count is not proof of strong detection.

## 4. Safe validation

Use instructor-provided synthetic events or benign test records. Confirm that the expected event reaches the monitoring platform, has correct timestamps and asset identity, triggers the intended analytic, and routes to the correct queue. Do not disable endpoint protection, introduce harmful software, hide activity, or generate disruptive traffic.

## 5. Evidence and privacy

Collect only the fields needed to validate the control. Redact usernames, email addresses, IP details, tokens, and other identifiers when not required for the learning objective. Restrict access to raw logs and follow retention policy. Record time range, source, query purpose, and known collection gaps.

## 6. Detection review matrix

| Detection area | Question | Evidence |
|---|---|---|
| Identity | Are sign-in and privilege events collected? | Synthetic event record |
| Endpoint | Are relevant host events visible? | Coverage summary |
| Network | Are boundary events available? | Sanitized flow sample |
| Application | Are denied and sensitive actions logged? | Event catalogue |
| Cloud | Are control-plane changes monitored? | Audit coverage |
| Analytics | Is the detection hypothesis documented? | Rule specification |
| Response | Is ownership and escalation clear? | Runbook |
| Quality | Are test outcomes measured? | Validation record |

## 7. Safe learning activity

An instructor provides a set of synthetic identity, endpoint, and application events. Build a timeline, identify which source supports each observation, and draft a detection hypothesis for a fictional privileged-access change. State what additional evidence would be needed before calling it an incident.

## Reporting template

- Detection name and objective:
- Data sources and owners:
- Required fields:
- Expected behavior:
- Benign validation event:
- Observed collection and alert result:
- False-positive considerations:
- Coverage limitations:
- Response owner and improvement:

## Key terms

**Telemetry:** records describing system or network activity. **Detection hypothesis:** a documented expectation linking behavior to observable evidence. **False positive:** an alert that does not represent the suspected condition. **Coverage gap:** missing or incomplete visibility needed for a detection.

## Completion criteria

You can identify relevant telemetry, formulate a defensive detection hypothesis, validate it with benign events, and explain coverage and response limitations.
