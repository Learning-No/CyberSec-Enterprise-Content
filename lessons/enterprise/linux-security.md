---
id: linux-security
title: Linux Security
domain: enterprise
level: foundation
prerequisites: [network-security-foundations]
estimated_minutes: 80
assessment: all-module-assessments
objectives:
  - Explain Linux users, groups, ownership, and permission concepts.
  - Review service, package, and configuration governance.
  - Describe protected logging and administrative access.
  - Produce a baseline-based hardening recommendation.
---

# Linux Security

## Purpose

Linux systems commonly host applications, databases, network services, and cloud workloads. Secure administration depends on clear ownership, controlled privilege, supported software, reliable logging, and configuration that matches the system's role. This lesson focuses on defensive review using a supplied virtual machine or fictional evidence package.

## 1. Users, groups, and permissions

Linux identities include user accounts and groups. File permissions describe read, write, and execute access for an owner, a group, and other users. Additional access-control mechanisms may provide more granular policy.

A reviewer should understand:
- Which account owns a file or service?
- Which group receives access and why?
- Are shared or service accounts accountable to an owner?
- Is administrative elevation controlled and logged?
- Are permissions aligned with the asset's business purpose?

Avoid changing permissions based on guesswork. A change can break a service or expose data. Confirm ownership and application requirements first.

## 2. Administrative access

Routine work should use a standard identity. Privileged actions should follow the organization's approved elevation process, with individual accountability and appropriate logging. Remote administration should use approved management channels, strong authentication, and restricted access paths.

Do not share administrator credentials or embed secrets in scripts, shell history, repositories, or tickets. Service identities should have only the permissions needed for their defined function.

## 3. Services and packages

Every installed package and running service should have a business or operational purpose. Unsupported packages and unowned services create maintenance and security risk. Asset owners should maintain an inventory, patch plan, and exception process.

Review package inventory, support lifecycle, service ownership, startup policy, and change records. Do not stop or modify a production service during a training review.

## 4. Configuration and logging

A Linux baseline may define supported releases, update policy, access rules, time synchronization, host firewall, secure remote administration, mandatory access controls where applicable, audit configuration, and log retention.

Logs should be protected from unauthorized modification and access. Reliable timestamps and host identity help correlate events. Do not place secrets or unnecessary personal data in logs. An unfamiliar event should be investigated with context rather than treated as proof of compromise.

## 5. Defensive review matrix

| Area | Review question | Evidence |
|---|---|---|
| Accounts | Are accounts owned and necessary? | Approved account inventory |
| Groups | Is group membership justified? | Access review |
| Permissions | Does access match the data classification? | Baseline and file ownership summary |
| Privilege | Is elevation controlled and accountable? | Privileged access policy |
| Services | Are services supported and owned? | Service inventory |
| Packages | Are updates managed? | Package compliance report |
| Logging | Are records protected and retained? | Logging standard |
| Recovery | Are backups and restoration tests documented? | Recovery evidence |

## 6. Safe workflow

1. Confirm written authorization for the lab host or evidence package.
2. Identify host role, owner, and baseline.
3. Review supplied account, package, service, and logging summaries.
4. Compare evidence with the approved standard.
5. Ask the owner to validate uncertain business dependencies.
6. Recommend a minimal, reversible change through change control.
7. Define evidence for retesting and closure.

## Safe learning activity

Use a fictional Linux host inventory with sample users, groups, service descriptions, and patch status. Identify two access-review questions and one lifecycle concern. Explain what additional evidence an administrator should provide before any change is approved.

## Reporting template

- Asset and owner:
- Host role and baseline:
- Area reviewed:
- Expected control:
- Sanitized observation:
- Risk and confidence:
- Recommended change:
- Change approval and rollback:
- Retest criteria:

## Key terms

**Ownership:** the account associated with a file or resource. **Group:** a collection of identities used for access management. **Service:** a background process providing a system function. **Configuration baseline:** an approved expected state. **Privilege elevation:** temporary use of additional permissions under policy.

## Completion criteria

You can explain Linux access concepts, review service and package governance, assess logging controls, and write a safe hardening recommendation.


## 7. Linux security model and configuration reasoning

Linux access decisions combine user and group identity, file ownership, permission bits, access-control lists, process identity, capabilities, service configuration, and mandatory access-control frameworks where enabled. A permission review should consider the process that accesses a resource, not only the person who owns the file. A service may run under a dedicated identity with a restricted set of resources and capabilities.

Use role-based expectations. A database service, web service, build runner, and administrator workstation should not share the same access profile. Document why each service runs, which identity it uses, what files it needs, and who owns the configuration. Unnecessary services and packages increase maintenance burden and should be reviewed through approved change control.

## 8. Secure update and package governance

Package management provides a controlled way to track installed software and vendor updates. Teams should define supported repositories, signature verification expectations, update windows, emergency patch procedures, and rollback considerations. A package inventory should identify version, source, business owner, and support status.

A version difference is not automatically a vulnerability finding. Confirm the affected component, vendor advisory, backport policy, exposure, and installed package context. Some distributions backport security fixes without changing the upstream version in the way a reviewer expects. Record the evidence source and ask the platform owner to confirm ambiguous cases.

## 9. Logging, time, and service accountability

System logs, authentication records, service logs, and audit events should support investigation without collecting unnecessary private content. Review retention, access restrictions, time synchronization, forwarding health, and alert ownership. A log source that is configured but not reliably collected does not provide effective monitoring coverage.

## 10. Worked Linux configuration review

Use a fictional server inventory and sanitized configuration summaries. Review the service identity, ownership of application directories, update status, logging coverage, remote administration policy, and backup status. Identify one least-privilege improvement and one evidence gap. Do not execute commands on a public host or change a real system as part of this activity.

## 11. Linux review deliverable

Document the host role, distribution and support state, approved baseline, identity model, service inventory, package governance, logging coverage, exceptions, and remediation plan. For each finding, separate observed configuration from assumptions about impact. Include an owner-approved retest criterion.

## 7. Linux security model and configuration reasoning

Linux access decisions combine user and group identity, file ownership, permission bits, access-control lists, process identity, capabilities, service configuration, and mandatory access-control frameworks where enabled. A permission review should consider the process accessing a resource, not only the person who owns the file. A service should use a dedicated identity with access limited to its purpose.

Use role-based expectations. A database service, web service, build runner, and administrator workstation should not share the same access profile. Document why each service runs, which identity it uses, what files it needs, and who owns the configuration. Unnecessary services and packages increase maintenance burden and should be reviewed through approved change control.

## 8. Secure update and package governance

Package management supports controlled inventory and vendor updates. Define supported repositories, package authenticity expectations, update windows, emergency patch procedures, and rollback considerations. A package inventory should identify version, source, business owner, and support status.

A version difference is not automatically a vulnerability. Confirm the affected component, vendor advisory, distribution backport policy, exposure, and installed package context. Record the evidence source and ask the platform owner to confirm ambiguous cases.

## 9. Logging, time, and service accountability

System, authentication, service, and audit logs should support investigation without collecting unnecessary private content. Review retention, access restrictions, time synchronization, forwarding health, and alert ownership. A configured source that is not reliably collected does not provide effective monitoring.

## 10. Worked Linux configuration review

Use a fictional server inventory and sanitized configuration summaries. Review service identity, application-directory ownership, update status, logging coverage, remote administration policy, and backup status. Identify one least-privilege improvement and one evidence gap. Do not execute commands on a public host or change a real system.

## 11. Linux review deliverable

Document host role, distribution support state, approved baseline, identity model, service inventory, package governance, logging coverage, exceptions, and remediation plan. Separate observed configuration from assumptions and include an owner-approved retest criterion.
