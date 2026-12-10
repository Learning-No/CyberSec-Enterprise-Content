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


## 8. Governance artifacts and decision rights

A governed exercise should have a single source of truth for its approved plan, risk register, contact list, participant roster, evidence-handling rules, and final report. Version each artifact and record who approved changes. If scope, schedule, participants, or methods change, route the change through the agreed approval process before proceeding.

A responsibility matrix clarifies who is accountable for authorization, technical readiness, participant safety, privacy review, facilitation, evidence custody, and final reporting. The person who facilitates an exercise should not silently approve their own scope or accept business risk on behalf of the system owner.

## 9. Evidence quality and privacy controls

Evidence should be sufficient to support a conclusion but no broader than necessary. Record source, date and time, collector or facilitator, purpose, access restrictions, redaction, and retention requirement. Keep synthetic data labeled as synthetic. Avoid personal data, credentials, customer records, and unrelated content.

Evidence quality includes completeness, integrity, relevance, and context. A screenshot without source or timestamp may be difficult to interpret. A copied event record may lose important metadata. Document how an artifact was prepared and preserve the original approved training package where policy requires it.

## 10. Incident separation and stop decisions

A simulation must not interfere with real incident handling. If participants observe a possible genuine security event, they should stop the simulation, preserve the minimum relevant information, notify the designated contact, and follow the organization's incident process. Do not investigate beyond the approved role or assume that a scenario label makes every event harmless.

## 11. Reporting for different audiences

Executives need the objective, business impact, major strengths, material gaps, decisions required, and accountable owners. Technical teams need the control requirement, sanitized evidence reference, confidence, contributing conditions, and retest criteria. Both audiences should see limitations and items that were not tested.

## 12. Worked closure exercise

Use a fictional tabletop report with three findings, one inconclusive result, and one item not tested. Assign an owner, target date, priority rationale, and verification evidence to each improvement. Draft a short closure note explaining which risks were reduced, which remain open, and who accepted any residual risk.

## 13. Governance maturity indicators

A mature program can show consistent authorization records, current scope, named safety contacts, controlled evidence, repeatable measurement, transparent limitations, tracked remediation, and documented closure. The number of exercises completed is less meaningful than whether each exercise produces accountable and verified improvement.

## 8. Governance artifacts and decision rights

A governed exercise needs a single source of truth for the approved plan, risk register, contact list, participant roster, evidence-handling rules, and final report. Version each artifact and record who approved changes. If scope, schedule, participants, or methods change, route the change through the agreed approval process first.

A responsibility matrix clarifies who is accountable for authorization, technical readiness, participant safety, privacy review, facilitation, evidence custody, and final reporting. A facilitator should not silently approve their own scope or accept business risk on behalf of the system owner.

## 9. Evidence quality and privacy controls

Evidence should support a conclusion but be no broader than necessary. Record source, date and time, collector or facilitator, purpose, access restrictions, redaction, and retention requirement. Keep synthetic data labeled as synthetic. Avoid personal data, credentials, customer records, and unrelated content.

Evidence quality includes completeness, integrity, relevance, and context. A screenshot without source or timestamp may be difficult to interpret. A copied event may lose metadata. Document how an artifact was prepared and preserve the original approved training package where policy requires it.

## 10. Incident separation and stop decisions

A simulation must not interfere with real incident handling. If participants observe a possible genuine event, stop the simulation, preserve minimum relevant information, notify the designated contact, and follow the organization's incident process. Do not investigate beyond the approved role or assume every event is harmless because the exercise is simulated.

## 11. Reporting for different audiences

Executives need the objective, business impact, strengths, material gaps, decisions required, and accountable owners. Technical teams need the control requirement, sanitized evidence reference, confidence, contributing conditions, and retest criteria. Both audiences should see limitations and items not tested.

## 12. Worked closure exercise

Use a fictional tabletop report with three findings, one inconclusive result, and one item not tested. Assign an owner, target date, priority rationale, and verification evidence to each improvement. Draft a closure note explaining which risks were reduced, which remain open, and who accepted residual risk.

## 13. Governance maturity indicators

A mature program demonstrates consistent authorization records, current scope, named safety contacts, controlled evidence, repeatable measurement, transparent limitations, tracked remediation, and documented closure. The number of exercises completed is less meaningful than whether each produces accountable and verified improvement.
