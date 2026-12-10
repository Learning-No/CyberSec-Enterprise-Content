---
id: windows-security
title: Windows Security
domain: enterprise
level: foundation
prerequisites: [network-security-foundations]
estimated_minutes: 80
assessment: all-module-assessments
objectives:
  - Explain Windows identity, privilege, and host protection concepts.
  - Review security baselines and audit policy evidence.
  - Interpret fictional Windows security events.
  - Recommend safe hardening and verification steps.
---

# Windows Security

## Purpose

Windows endpoints and servers support business applications, identity services, and user workflows. Enterprise security work requires understanding how identities receive access, how host controls reduce risk, and how events are collected for investigation. This lesson uses a defensive configuration-review approach. Work only with instructor-provided virtual machines, sample event records, or a separately authorized training tenant.

## Learning objectives

By the end, you can explain Windows identity and access controls, review a baseline, interpret sample security events, and document a practical improvement.

## 1. Identity and privilege

Windows uses local and domain identities, groups, security principals, and access-control entries. A user account should represent one person or service identity, while groups simplify permission management. Group membership can grant access to files, applications, and administrative functions.

Apply least privilege:
- Use standard accounts for routine work.
- Separate privileged administration from ordinary activity.
- Assign administrative roles only when required.
- Review membership regularly and remove access through an approved process.
- Protect service identities and avoid interactive use where possible.
- Use controlled elevation and record privileged changes.

A group name alone does not prove its effective access. Review the documented membership, resource permissions, inheritance, and business purpose together.

## 2. Host security baseline

A baseline describes the expected state for a device role. Typical areas include supported operating-system versions, patch status, endpoint protection, firewall policy, disk protection, secure boot configuration, remote administration policy, audit settings, and local administrator governance.

A review should compare approved configuration evidence with the organization's baseline. Record the baseline version and any approved exception. Do not change a production device during a learning exercise.

## 3. Security auditing and event context

Windows security events can describe sign-in activity, account changes, privilege use, policy changes, and other important actions. Event interpretation requires context:
- Which host produced the event?
- Is the timestamp synchronized?
- Which identity and logon context are involved?
- Does the event match an approved change or user workflow?
- Are related endpoint, identity, and network records available?
- What is known, and what remains uncertain?

An event is an observation, not a complete incident conclusion. Correlate records and preserve only the minimum evidence needed. Never copy passwords, tokens, or private user data into notes.

## 4. Remote access and services

Remote administration should be limited to approved management paths, protected by strong authentication, monitored, and assigned to named owners. Services that are not required should be disabled through change control after impact assessment. Keep management interfaces away from untrusted networks and maintain supported software.

## 5. Review checklist

| Area | Question | Evidence |
|---|---|---|
| Identity | Are privileged accounts individually assigned? | Approved account inventory |
| Groups | Is membership justified and reviewed? | Group review record |
| Baseline | Is the host aligned to its role? | Baseline comparison |
| Patching | Is the platform supported and current? | Patch compliance report |
| Protection | Are endpoint and host controls healthy? | Management console summary |
| Auditing | Are relevant events collected? | Audit policy and sample events |
| Remote access | Is administration restricted? | Access policy and owner approval |
| Exceptions | Are deviations approved and expiring? | Exception register |

## 6. Safe review workflow

1. Confirm the exact training host or evidence package and written authorization.
2. Review the host role, owner, sensitivity, and approved baseline.
3. Examine supplied configuration summaries and synthetic event records.
4. Separate confirmed facts from hypotheses.
5. Prioritize findings by exposure, asset importance, and evidence confidence.
6. Recommend a controlled change with owner and rollback plan.
7. Define a retest that demonstrates the expected state.

Stop if real personal data or an unapproved system appears. Report the issue to the instructor or system owner.

## Safe learning activity

Review a fictional Windows server baseline and a small set of sanitized event summaries. Identify one justified configuration, one deviation requiring owner confirmation, and one monitoring improvement. Write a short finding without attempting changes.

## Finding template

- Host role and synthetic asset ID:
- Baseline and version:
- Control requirement:
- Observation and evidence:
- Business impact and likelihood:
- Recommendation and owner:
- Retest evidence:
- Limitations or accepted exception:

## Key terms

**Security principal:** an identity to which permissions can be assigned. **Access-control entry:** a rule describing an allowed or denied permission. **Audit policy:** configuration defining which events are recorded. **Least privilege:** granting only the access needed for a defined task.

## Completion criteria

You can explain Windows identity and privilege concepts, review host configuration evidence, interpret event context, and propose a safe, verifiable hardening improvement.
