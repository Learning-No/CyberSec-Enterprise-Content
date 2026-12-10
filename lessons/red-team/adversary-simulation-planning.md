---
id: adversary-simulation-planning
title: Adversary Simulation Planning
domain: red-team
level: intermediate
prerequisites: [internal-network-security, identity-and-directory-services]
estimated_minutes: 90
assessment: all-module-assessments
objectives:
  - Define written authorization, scope, and exercise boundaries.
  - Translate business questions into safe defensive objectives.
  - Design tabletop and benign telemetry simulations.
  - Establish safety stops, communications, and evidence handling.
---

# Adversary Simulation Planning

## Purpose

A red-team exercise is a governed assessment that helps an organization understand whether its people, processes, and controls can recognize and respond to agreed scenarios. It is not permission to attack arbitrary systems. Planning, authorization, safety, and learning outcomes are as important as technical knowledge.

This module uses tabletop scenarios and benign event simulations. It does not provide operational intrusion instructions.

## 1. Define the objective

Start with a business question, such as:
- Can the security team identify an unusual privileged-access event?
- Are important identity changes visible to monitoring?
- Can responders coordinate when a critical service reports suspicious activity?
- Are escalation and containment responsibilities clear?

Objectives should be measurable and tied to a defensive capability. Avoid objectives framed around obtaining real credentials, accessing customer data, disrupting services, or bypassing monitoring.

## 2. Authorization and scope

Before any exercise, document:
- Executive sponsor and accountable owner.
- Systems, teams, and environments included.
- Explicit exclusions.
- Approved simulation methods and test data.
- Schedule, duration, and change windows.
- Contacts for operations, security, legal, and incident response.
- Data handling and retention requirements.
- Stop conditions and emergency communication.
- Rules for recording and reporting results.

The scope must be approved by the owners of affected environments. A training lab is not authorization to interact with other systems.

## 3. Scenario design

A safe scenario describes a fictional event and the expected defensive observations. For example, an instructor may provide a synthetic alert showing a new privileged group membership, a service configuration change, or an unusual sign-in context. Learners determine which telemetry should exist, which team should investigate, and how the event should be escalated.

Keep simulation artifacts clearly labeled and isolated from production. Do not deploy malware, collect credentials, evade security tools, or create persistence.

## 4. Safety and stop conditions

Stop or pause if:
- Activity leaves the approved environment.
- Real personal or customer data is exposed.
- Availability or business operations are affected.
- An actual incident is suspected.
- A participant requests a stop.
- Evidence cannot be handled securely.
- A safety contact cannot be reached.

Every participant should know the stop procedure and have a safe way to report concerns.

## 5. Exercise measurement

Useful measures include time to acknowledge a simulated alert, accuracy of triage, quality of evidence notes, correct escalation, communication clarity, and whether a documented control worked as intended. Metrics should measure process quality rather than reward risky activity.

## 6. Planning worksheet

| Item | Required detail |
|---|---|
| Business question | What defensive capability is being evaluated? |
| Scenario | What fictional or benign event is presented? |
| Scope | Which lab, team, and data are included? |
| Exclusions | What is explicitly not allowed? |
| Stakeholders | Who approves, observes, and responds? |
| Safety | What conditions stop the exercise? |
| Evidence | What minimum sanitized records are retained? |
| Success criteria | What observable outcome demonstrates readiness? |

## 7. Safe learning activity

Create a tabletop exercise for a fictional company that receives a synthetic alert about an unexpected privileged-role change. Define the objective, stakeholders, scope, excluded systems, expected telemetry, escalation path, stop conditions, and success measures. No real account or system changes are performed.

## Reporting template

- Exercise title and sponsor:
- Approved scope and exclusions:
- Defensive objective:
- Scenario and simulation artifacts:
- Safety controls and stop events:
- Observations and evidence:
- Detection and response outcomes:
- Limitations:
- Improvements, owners, and target dates:

## Key terms

**Rules of engagement:** written boundaries and conditions for an exercise. **Tabletop:** discussion-based simulation. **Stop condition:** predefined reason to pause or end activity. **Objective:** measurable defensive question the exercise is designed to answer.

## Completion criteria

You can create a governed exercise plan with clear defensive objectives, written boundaries, safety controls, evidence rules, and measurable outcomes.


## 8. Scenario design without operational intrusion

A safe simulation scenario is a structured story about a business risk and the defensive decisions that should follow. It can be delivered as a tabletop inject, a synthetic alert bundle, a mock ticket, or a facilitator-led discussion. The scenario should test a defined capability rather than reproduce a real intrusion sequence.

A scenario brief should identify the business context, learning objective, participant roles, starting information, staged discussion prompts, expected defensive decisions, and evaluation rubric. Synthetic events should be clearly labeled and must not be mixed with production telemetry in a way that could trigger real response actions.

## 9. Scope, assumptions, and boundaries

Scope should identify the organization or training tenant, assets represented, data types, participants, permitted simulation format, time window, communication channel, and exclusions. The plan should specify that no real accounts, public targets, customer data, or production systems are involved unless a separate approved program explicitly covers them. In this learning program, use instructor-provided materials and isolated environments only.

Document assumptions that could affect interpretation. For example, a tabletop may assume that a monitoring alert is available, but it does not prove the underlying collection system is configured correctly. Record such assumptions as limitations rather than claiming they were tested.

## 10. Facilitator and safety responsibilities

The facilitator maintains the scenario, controls the pace, records decisions, and prevents participants from expanding the activity beyond its approved form. A safety contact can pause or stop the exercise. Participants should know how to distinguish simulated artifacts from real incidents and where to escalate an unexpected event.

## 11. Measurement and evaluation design

Define success criteria before the exercise. Measures may include whether participants identify the correct owner, follow escalation policy, preserve relevant evidence, communicate clearly, recognize privacy concerns, and assign remediation. Use a rubric with observable outcomes such as complete, partial, not demonstrated, or not tested. Avoid scoring participants on speed alone when the exercise is designed to evaluate judgment.

## 12. Worked tabletop plan

Create a fictional scenario involving an unexpected account-change alert in a training environment. Prepare three facilitator injects: an initial alert summary, a conflicting maintenance note, and a request from a business owner for status. Participants should identify what they know, what needs validation, who must be contacted, what evidence should be retained, and whether the event remains a simulation. Do not perform account changes or access systems.

## 13. Planning quality review

Before approval, have a second reviewer check scope completeness, scenario realism, privacy, safety, role clarity, stop conditions, evidence handling, and the evaluation rubric. The final plan should be understandable to both technical and non-technical stakeholders.

## 8. Scenario design without operational intrusion

A safe simulation scenario is a structured story about a business risk and the defensive decisions that should follow. It can be delivered as a tabletop inject, synthetic alert bundle, mock ticket, or facilitator-led discussion. The scenario should test a defined capability rather than reproduce an intrusion sequence.

A scenario brief identifies business context, learning objective, participant roles, starting information, staged discussion prompts, expected defensive decisions, and evaluation rubric. Synthetic events must be clearly labeled and must not be mixed with production telemetry in a way that triggers real response actions.

## 9. Scope, assumptions, and boundaries

Scope identifies the training tenant, represented assets, data types, participants, permitted simulation format, time window, communication channel, and exclusions. Use instructor-provided materials and isolated environments. Do not use real accounts, public targets, customer data, or production systems in this learning exercise.

Document assumptions that affect interpretation. A tabletop may assume a monitoring alert is available, but it does not prove the underlying collection system works. Record such assumptions as limitations rather than claiming they were tested.

## 10. Facilitator and safety responsibilities

The facilitator maintains the scenario, controls pace, records decisions, and prevents expansion beyond the approved form. A safety contact can pause or stop the exercise. Participants should know how to distinguish simulated artifacts from real incidents and where to escalate an unexpected event.

## 11. Measurement and evaluation design

Define success criteria before the exercise. Measures may include identifying the correct owner, following escalation policy, preserving relevant evidence, communicating clearly, recognizing privacy concerns, and assigning remediation. Use observable outcomes such as complete, partial, not demonstrated, or not tested. Avoid scoring participants on speed alone when judgment is the objective.

## 12. Worked tabletop plan

Create a fictional scenario involving an unexpected account-change alert in a training environment. Prepare three facilitator injects: an initial alert summary, a conflicting maintenance note, and a request from a business owner for status. Participants identify what is known, what needs validation, who must be contacted, what evidence should be retained, and whether the event remains a simulation. Do not perform account changes or access systems.

## 13. Planning quality review

Before approval, a second reviewer checks scope completeness, scenario realism, privacy, safety, role clarity, stop conditions, evidence handling, and evaluation rubric. The final plan should be understandable to technical and non-technical stakeholders.
