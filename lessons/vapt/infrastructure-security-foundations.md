---
id: infrastructure-security-foundations
title: Infrastructure Security Foundations
domain: vapt
level: intermediate
prerequisites:
  - network-security-foundations
estimated_minutes: 80
assessment: all-module-assessments
objectives:
  - Explain infrastructure asset ownership, configuration baselines, and lifecycle.
  - Describe vulnerability management from identification through verified remediation.
  - Review patch, identity, backup, and monitoring evidence.
  - Prioritize infrastructure risks using business context and confidence.
---

# Infrastructure Security Foundations

## Introduction

Infrastructure includes the systems and services that support applications: servers, operating systems, virtual machines, storage, network services, cloud resources, and management platforms. A weakness in infrastructure can affect many applications at once. Good vulnerability management is therefore a continuous process of understanding assets, evaluating evidence, assigning ownership, and verifying remediation.

This module focuses on defensive review and governance. Use supplied inventories, fictional configuration records, and isolated lab environments only. Do not assess public infrastructure or systems outside a written scope.

## Learning objectives

- Explain the purpose of an asset inventory and secure baseline.
- Describe vulnerability management as a lifecycle.
- Review patch, identity, backup, and logging controls.
- Prioritize findings using exposure, criticality, and evidence.
- Write a remediation recommendation with a clear retest condition.

## 1. Asset management and ownership

A vulnerability cannot be managed reliably if the organization does not know which assets exist or who is responsible for them. An inventory should record:
- Unique asset identifier and business owner.
- Business purpose and supported service.
- Environment and sensitivity classification.
- Operating system or service version.
- Network zone and exposure category.
- Support lifecycle and patch responsibility.
- Critical dependencies and maintenance window.

Inventory records should be reviewed for stale entries, missing owners, duplicate assets, and unsupported components. A reviewer should use approved records and ask the owner to resolve discrepancies rather than independently interacting with unknown systems.

## 2. Configuration baselines

A secure baseline defines the expected configuration for a system type. It may cover supported software, access controls, encryption, logging, time synchronization, network exposure, backup, and endpoint protection.

A baseline should be:
- Approved by the relevant technical and business owners.
- Versioned and tied to a system role.
- Practical to verify using approved evidence.
- Updated when architecture or risk changes.
- Supported by a documented exception process.

A deviation is not automatically a vulnerability. Assess whether the difference is justified, approved, time-limited, and protected by compensating controls.

## 3. Vulnerability management lifecycle

A mature process typically includes:

1. **Discover:** maintain asset visibility and receive vulnerability information from approved sources.
2. **Normalize:** confirm product, version, configuration, and affected asset details.
3. **Validate:** determine whether the advisory applies to the asset using vendor guidance and approved evidence.
4. **Prioritize:** consider severity, exposure, exploitability information, asset criticality, business impact, and compensating controls.
5. **Assign:** name an accountable owner and target date based on policy.
6. **Remediate:** apply an approved patch, configuration change, mitigation, or replacement.
7. **Verify:** confirm the change and check that the original risk is addressed.
8. **Report:** retain evidence, exceptions, residual risk, and closure approval.

A scanner result is an input, not a final conclusion. False positives, version backports, compensating controls, and asset context all matter. Never claim a vulnerability is confirmed solely because a tool produced an alert.

## 4. Patch and change governance

Patching must balance security urgency with service stability. The owner should consider vendor guidance, dependencies, test results, maintenance windows, rollback plans, and change approvals. Emergency changes still require the organization's defined accountability and documentation.

Useful evidence includes:
- Approved change record.
- Asset and software version before and after.
- Test or validation outcome.
- Deployment status.
- Exception or rollback details.
- Retest evidence and closure decision.

Do not change production systems as part of a learning exercise.

## 5. Identity and administrative access

Infrastructure access should follow least privilege. Separate ordinary work from privileged administration, use strong authentication, restrict administrative paths, and review access periodically. Service identities should have only the permissions required for their purpose and should be owned, monitored, and rotated through an approved process.

Review evidence such as role definitions, access review records, privileged account inventory, and joiner/mover/leaver procedures. Do not collect passwords, keys, or tokens.

## 6. Backups, recovery, and monitoring

Backups support availability and recovery, but only if they are protected and tested. Consider access restrictions, encryption, separation from routine administrative accounts, retention, restoration testing, and documented recovery objectives.

Monitoring should capture security-relevant events from important systems. Logs need reliable timestamps, controlled access, appropriate retention, and a defined response owner. Avoid logging secrets or unnecessary personal information.

## 7. Risk-based prioritization

Prioritization should not rely on a single severity score. Consider:
- Vendor severity and the quality of the advisory.
- Whether the affected version or configuration is present.
- Network exposure and reachable business functions.
- Asset criticality and data sensitivity.
- Available mitigations and compensating controls.
- Evidence confidence and operational constraints.
- Time required for a safe, approved fix.

Explain why the selected priority is appropriate. If the evidence is incomplete, record what is unknown and who must confirm it.

## 8. Safe review checklist

| Area | Review question | Evidence |
|---|---|---|
| Inventory | Is the asset known and owned? | Approved inventory record |
| Baseline | Is the expected configuration defined? | Versioned baseline |
| Vulnerability | Does the advisory apply to this asset? | Vendor notice and version evidence |
| Patch | Is remediation approved and tracked? | Change record and deployment status |
| Identity | Is privileged access limited and reviewed? | Access policy and review record |
| Backup | Can recovery be demonstrated? | Protected backup and restore-test summary |
| Monitoring | Are relevant events collected and owned? | Event catalogue and monitoring coverage |
| Exceptions | Is residual risk accepted and time-limited? | Exception approval and expiry |

## 9. Safe learning activity

Use a fictional asset inventory containing a mix of supported and unsupported systems, plus three sample vendor advisories. Match each advisory to the relevant inventory entry using only the supplied version information. Prepare a prioritization table explaining confidence, business impact, owner, and recommended next step. Do not scan real systems or download unapproved software.

## Reporting template

- Asset identifier and owner:
- Business service and criticality:
- Baseline or advisory reference:
- Evidence and confidence:
- Exposure and relevant context:
- Potential impact:
- Recommended mitigation or change:
- Change owner and target date:
- Retest evidence:
- Residual risk or exception:

## Key takeaways

- Asset ownership is essential to vulnerability management.
- Scanner findings require validation and business context.
- Patching must follow change governance.
- Privileged access, backups, and monitoring are core infrastructure controls.
- Closure requires evidence that remediation worked.

## Completion criteria

You can describe the vulnerability management lifecycle, interpret approved asset and advisory records, prioritize risks with a clear rationale, and define evidence-based remediation and retesting.


## 10. Vulnerability management data model

A vulnerability record is useful only when it is connected to an asset and an accountable owner. A mature record normally contains the affected product and version, asset identifier, environment, business service, exposure, vendor reference, detection source, validation state, severity rationale, remediation owner, target date, exception status, and retest evidence.

Keep separate fields for technical severity and business priority. A technically severe issue on an isolated test asset may have a different urgency from a moderately rated issue affecting a critical exposed service. Explain the factors used rather than silently changing a score.

## 11. Remediation lifecycle and exceptions

The lifecycle normally includes intake, validation, deduplication, risk assessment, assignment, remediation planning, change approval, implementation, verification, and closure. Each transition should have an owner and an evidence requirement. If remediation cannot be completed by the target date, record the reason, residual risk, compensating controls, accountable risk owner, and review or expiry date.

An exception is not a permanent removal from governance. It should be time-bounded and revisited when the asset, exposure, threat context, or control environment changes. Risk acceptance belongs to an authorized business owner, not to the person who discovered the issue.

## 12. Asset criticality and exposure

Prioritization should consider the role of the asset, data classification, external exposure, dependency relationships, service availability requirements, and recovery capability. Asset inventories should identify authoritative owners and lifecycle state. Unknown ownership is itself a governance gap because no one can reliably approve or verify a change.

## 13. Worked remediation exercise

Use a fictional asset register containing a public web service, an internal file service, and a non-production workstation. The exercise includes sanitized vendor advisory summaries and patch status records. Create a prioritized remediation queue, explain the order, identify one duplicate record, and draft an exception request for a fictional maintenance constraint. Include the exact evidence needed to close each item after an approved change.

## 14. Infrastructure review report

A concise report should summarize the environment reviewed, inventory coverage, baseline used, vulnerability data source, validation limits, prioritized findings, accepted exceptions, and unresolved ownership questions. Provide a remediation tracker with unique IDs and dates. Do not claim that a system is secure because one scan or one configuration snapshot was clean.
