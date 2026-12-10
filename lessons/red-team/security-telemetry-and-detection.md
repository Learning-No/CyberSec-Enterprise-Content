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


## 8. Telemetry architecture and data quality

Detection quality depends on the full telemetry lifecycle: event generation, collection, transport, parsing, normalization, enrichment, storage, access, and retention. A gap at any stage can reduce visibility. A dashboard that displays no alerts does not prove that no relevant activity occurred; it may indicate missing sources, parsing errors, delayed ingestion, or an overly narrow detection rule.

For each source, record the owner, system role, event categories, collection method, expected volume range, time synchronization, retention, access permissions, and health monitoring. Use a source coverage matrix to show which defensive questions can and cannot be answered.

## 9. Detection logic and analytic quality

A detection hypothesis should state the behavior of interest, the expected data source, the conditions that make an event noteworthy, known benign explanations, and the response owner. Evaluate precision and recall conceptually: a rule that alerts on too many normal events creates fatigue, while a rule that misses relevant behavior provides weak coverage. In a training exercise, use a small synthetic dataset and a documented expected outcome.

A detection should be explainable. Analysts need to know which fields and conditions contributed to the alert, what context was added, and what uncertainty remains. Avoid rules that depend on one brittle field when a more stable combination of identity, asset, event type, and context is available.

## 10. Alert triage and evidence handling

Triage should establish the asset and identity involved, event time, source reliability, related records, expected business activity, and required escalation. Record facts separately from hypotheses. Keep a concise timeline and reference the original evidence location rather than copying large volumes of sensitive data into a ticket.

## 11. Worked detection review

Use a fictional set of labeled event summaries: routine maintenance, an approved role change, a failed service health check, and a synthetic policy deviation. For each, record the expected classification, supporting context, confidence, and next action. Identify one telemetry source that would improve confidence and one privacy consideration. Do not create real alerts or change monitoring rules.

## 12. Detection validation report

A validation report should include the hypothesis, scope, data sources, sample period, expected behavior, observed result, false-positive considerations, data-quality limitations, and recommended tuning. Use clear result labels: effective, partially effective, ineffective, inconclusive, or not tested. Explain why the result was assigned.

## 8. Telemetry architecture and data quality

Detection quality depends on the full telemetry lifecycle: event generation, collection, transport, parsing, normalization, enrichment, storage, access, and retention. A gap at any stage reduces visibility. A dashboard with no alerts does not prove no relevant activity occurred; it may indicate missing sources, parsing errors, delayed ingestion, or a narrow rule.

For each source, record owner, system role, event categories, collection method, expected volume range, time synchronization, retention, access permissions, and health monitoring. Use a source coverage matrix to show which defensive questions can and cannot be answered.

## 9. Detection logic and analytic quality

A detection hypothesis states the behavior of interest, expected data source, conditions that make an event noteworthy, known benign explanations, and response owner. Evaluate precision and recall conceptually: too many normal alerts create fatigue, while missed relevant events indicate weak coverage. In training, use a small synthetic dataset and documented expected outcomes.

A detection should be explainable. Analysts need to know which fields and conditions contributed to an alert, what context was added, and what uncertainty remains. Avoid brittle conclusions based on one field when identity, asset, event type, and context can be considered together.

## 10. Alert triage and evidence handling

Triage establishes the asset and identity involved, event time, source reliability, related records, expected business activity, and escalation requirements. Record facts separately from hypotheses. Keep a concise timeline and reference original evidence rather than copying sensitive data into a ticket.

## 11. Worked detection review

Use fictional labeled event summaries: routine maintenance, an approved role change, a failed service health check, and a synthetic policy deviation. For each, record expected classification, supporting context, confidence, and next action. Identify one telemetry source that would improve confidence and one privacy consideration. Do not create real alerts or change monitoring rules.

## 12. Detection validation report

Include hypothesis, scope, data sources, sample period, expected behavior, observed result, false-positive considerations, data-quality limitations, and tuning recommendations. Use result labels such as effective, partially effective, ineffective, inconclusive, or not tested, and explain the selected result.
