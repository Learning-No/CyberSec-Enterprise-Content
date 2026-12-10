---
id: exercise-governance
title: Exercise Governance and Reporting
domain: red-team
level: intermediate
prerequisites: [adversary-simulation-planning, security-telemetry-and-detection]
estimated_minutes: 75
assessment: all-module-assessments
objectives:
  - Maintain approvals, scope, risk, and stakeholder records.
  - Apply privacy-aware evidence handling and escalation.
  - Evaluate exercise outcomes against agreed measures.
  - Produce an executive report and remediation tracker.
---

# Exercise Governance and Reporting

## Purpose

An exercise is successful when it produces trustworthy learning and leads to improvements without creating unacceptable risk. Governance ensures the activity is approved, accountable, proportionate, and clearly reported. This lesson covers the lifecycle from preparation to closure.

## 1. Governance roles

Typical roles include an executive sponsor, exercise lead, system owner, safety contact, security operations representative, legal/privacy contact, observers, and report reviewer. One person may hold more than one role in a small lab, but responsibilities must remain clear.

The exercise lead maintains the approved plan. System owners confirm scope and operational constraints. The safety contact can pause the exercise. The report owner verifies evidence and communicates outcomes.

## 2. Risk register and approvals

Before an exercise, record risks such as accidental scope expansion, service impact, data exposure, confusion with a real incident, unavailable contacts, and evidence mishandling. Each risk should have a mitigation, owner, and escalation path.

Approval should cover scope, methods, schedule, participants, test data, communications, evidence retention, and stop conditions. A verbal assumption is not a substitute for documented authorization.

## 3. Evidence management

Evidence should be relevant, minimal, sanitized, access-controlled, and retained only as long as policy requires. Maintain a record of source, timestamp, collector, purpose, and any transformation or redaction. Do not store credentials, personal records, or unrelated customer content.

Separate simulated events from real incidents and label training artifacts clearly. If a real incident is suspected, stop the exercise and follow the organization's incident process.

## 4. Evaluate outcomes

Compare results with the success criteria defined before the exercise. Examples include alert acknowledgement, correct triage category, quality of timeline, escalation accuracy, stakeholder communication, and completeness of remediation ownership.

Record both successful controls and limitations. Do not claim a control failed if the required telemetry was unavailable or the exercise did not test it. Distinguish not tested, inconclusive, partially effective, and effective.

## 5. Reporting

An executive summary should answer:
- What was the purpose and approved scope?
- What defensive capabilities were evaluated?
- What worked as expected?
- What gaps were observed and how confident is the evidence?
- What are the business implications?
- Which improvements are prioritized, who owns them, and when are they due?
- What was not tested?

Technical appendices can contain sanitized evidence references and methodology details appropriate to the audience. Do not publish sensitive infrastructure details in public reports.

## 6. Remediation tracking

A finding should have a unique reference, clear description, evidence, risk rationale, owner, target date, proposed action, status, and retest evidence. Exceptions require an accountable risk owner, rationale, compensating controls, and expiry or review date.

## 7. Safe learning activity

Use a completed fictional tabletop exercise and its sanitized observation notes. Write a one-page executive summary and create a remediation tracker with three improvements. Clearly identify one area that was not tested and one result that remains inconclusive.

## Report outline

1. Executive summary.
2. Sponsor, date, scope, and exclusions.
3. Objectives and success criteria.
4. Scenario and safe simulation method.
5. Results and evidence confidence.
6. Strengths and control gaps.
7. Limitations and untested areas.
8. Prioritized recommendations, owners, and due dates.
9. Retest and closure plan.

## Key terms

**Risk register:** record of identified risks and treatments. **Evidence chain:** documentation of how evidence was collected and handled. **Retest:** approved verification that a remediation works. **Residual risk:** risk remaining after controls or mitigation.

## Completion criteria

You can govern an exercise from approval through closure, handle evidence responsibly, evaluate outcomes fairly, and produce a decision-ready report.
