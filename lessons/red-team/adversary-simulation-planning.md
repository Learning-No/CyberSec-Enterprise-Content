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
