---
id: cloud-security
title: Cloud Security
domain: enterprise
level: intermediate
prerequisites: [identity-and-directory-services, internal-network-security]
estimated_minutes: 90
assessment: all-module-assessments
objectives:
  - Explain cloud service models and shared responsibility.
  - Review cloud identity, storage, network, and logging controls.
  - Describe secure configuration and workload governance.
  - Prioritize cloud findings using exposure and business context.
---

# Cloud Security

## Purpose

Cloud platforms provide compute, storage, networking, identity, and managed application services. The provider and customer share security responsibilities, but the division changes by service model. This lesson focuses on architecture, governance, and defensive configuration review using fictional evidence or an approved training tenant.

## 1. Service models and shared responsibility

Infrastructure as a Service gives the customer more responsibility for operating systems and workloads. Platform as a Service shifts more platform maintenance to the provider while the customer still manages application, identity, and data configuration. Software as a Service shifts more infrastructure operation to the provider, but customers remain responsible for users, data, settings, and appropriate use.

Always confirm the provider's current responsibility model and service-specific documentation. Never assume that a cloud provider automatically secures customer identities or data configuration.

## 2. Cloud identity

Cloud control planes can manage high-impact resources. Use individual identities, strong authentication, role-based permissions, least privilege, and periodic access review. Separate routine user activity from administration. Workload identities should have narrow scope and should avoid long-lived embedded credentials.

Review role assignments, trust relationships, privileged access workflow, service identity ownership, and audit records. Do not copy keys, secrets, or tokens into reports.

## 3. Storage and data protection

Storage resources should have a documented owner, classification, retention policy, and access model. Public exposure should be intentional, approved, and limited to data designed for public release. Encryption, key management, backup, and deletion controls should match data sensitivity and regulatory needs.

A reviewer should use policy summaries and synthetic records, not retrieve private customer data.

## 4. Network and workload configuration

Cloud network controls include virtual networks, subnets, security policies, gateways, and private connectivity. Workloads should expose only necessary services. Administrative access should follow approved management paths. Images and dependencies should be supported and maintained.

Use infrastructure-as-code review and change management to make configuration repeatable. Peer review and policy checks can identify drift before deployment.

## 5. Logging and governance

Cloud audit logs help identify control-plane changes, identity events, and resource activity. Protect logs from modification, restrict access, define retention, and ensure important events reach the response team. Track resource owners, tags, environment, criticality, and lifecycle state.

## 6. Review checklist

| Area | Question | Evidence |
|---|---|---|
| Responsibility | Is the service responsibility split understood? | Provider service documentation |
| Identity | Are roles minimal and reviewed? | Access review export |
| Workloads | Are service identities scoped? | Workload identity inventory |
| Storage | Is access aligned to data classification? | Storage policy summary |
| Network | Are exposures documented and required? | Approved architecture |
| Secrets | Are credentials centrally managed? | Secret-management standard |
| Logging | Are control-plane events retained? | Audit coverage report |
| Governance | Are resources owned and tracked? | Asset and tagging inventory |

## 7. Safe learning activity

Review a fictional cloud environment summary containing roles, storage classifications, network diagrams, and audit coverage. Identify two high-priority control gaps and explain the provider/customer responsibility boundary for each. Do not access a real cloud tenant unless an instructor has explicitly provisioned and authorized it.

## Reporting template

- Cloud service and model:
- Customer/provider responsibility:
- Resource owner and classification:
- Expected control:
- Evidence and exposure:
- Business impact:
- Recommended configuration change:
- Change owner and approval:
- Retest and monitoring evidence:

## Key terms

**Shared responsibility:** division of security duties between provider and customer. **Control plane:** interfaces that configure and manage cloud resources. **Workload identity:** identity assigned to an application or service. **Configuration drift:** difference between intended and deployed settings.

## Completion criteria

You can explain shared responsibility, review cloud identity and data controls, assess logging and configuration governance, and write a prioritized cloud security finding.


## 8. Cloud governance and account structure

Cloud environments often use organizations, accounts or subscriptions, projects, folders, and resource groups to separate ownership and policy. A governance model should define who can create environments, which baseline controls apply, how exceptions are approved, and how ownership is transferred or removed. Unowned cloud resources create both security and cost risk.

Shared responsibility varies by service model. A provider may operate physical infrastructure while the customer remains responsible for identity, data classification, configuration, application logic, and access policy. The exact division should be documented for each service rather than assumed from the product name.

## 9. Cloud identity and workload permissions

Human identities and workloads have different needs. Human access should follow role and business responsibilities, while workload identities should receive only the permissions needed for their function. Prefer short-lived, managed identity mechanisms where supported and avoid long-lived credentials embedded in source code or deployment artifacts.

Review trust relationships, role inheritance, privileged assignments, emergency access, and access review evidence. A permission that is valid for one environment may be excessive in another. Production, development, and training environments should have deliberate separation and data handling rules.

## 10. Storage, encryption, and data lifecycle

For each storage service, identify the data owner, classification, access model, encryption responsibility, retention period, backup requirements, and deletion process. Public access should be an explicit business decision with an owner and review date, not an accidental default. Encryption is valuable but does not replace access control or data minimization.

## 11. Logging, posture, and cost controls

Centralized cloud audit records should capture important identity, policy, resource, and administrative changes. Review collection coverage, retention, access restrictions, alert routing, and time context. Cost and availability governance also matter: budgets, quotas, capacity planning, and graceful failure reduce the chance that an unexpected workload disrupts service.

## 12. Worked cloud review

Use a fictional cloud tenant diagram, role inventory, storage classification table, and sanitized policy summaries. Identify one excessive human permission, one workload identity with an unclear owner, one storage configuration requiring owner confirmation, and one missing audit source. Recommend remediation with a change owner and verification evidence.

## 13. Cloud review deliverable

Report the tenant or account scope, service model, shared-responsibility assumptions, identity design, network boundaries, data classification, logging, backup and recovery, cost governance, and exceptions. State the provider documentation version or date used and list controls that were outside the review.

## 8. Cloud governance and account structure

Cloud environments often use organizations, accounts or subscriptions, projects, folders, and resource groups to separate ownership and policy. A governance model defines who can create environments, which baseline controls apply, how exceptions are approved, and how ownership is transferred or removed. Unowned resources create security and cost risk.

Shared responsibility varies by service model. A provider may operate physical infrastructure while the customer remains responsible for identity, data classification, configuration, application logic, and access policy. Document the division for each service rather than assuming it from the product name.

## 9. Cloud identity and workload permissions

Human identities and workloads have different needs. Human access follows role and business responsibilities; workload identities receive only permissions needed for their function. Prefer managed, short-lived identity mechanisms where supported and avoid long-lived credentials in source code or deployment artifacts.

Review trust relationships, role inheritance, privileged assignments, emergency access, and access-review evidence. Production, development, and training environments need deliberate separation and data-handling rules.

## 10. Storage, encryption, and data lifecycle

For each storage service, identify data owner, classification, access model, encryption responsibility, retention period, backup requirements, and deletion process. Public access should be an explicit business decision with an owner and review date. Encryption does not replace access control or data minimization.

## 11. Logging, posture, and cost controls

Centralized audit records should capture important identity, policy, resource, and administrative changes. Review collection coverage, retention, access restrictions, alert routing, and time context. Budgets, quotas, capacity planning, and graceful failure reduce unexpected service disruption.

## 12. Worked cloud review

Use a fictional cloud tenant diagram, role inventory, storage classification table, and sanitized policy summaries. Identify one excessive human permission, one workload identity with an unclear owner, one storage configuration needing confirmation, and one missing audit source. Recommend remediation with owner and verification evidence.

## 13. Cloud review deliverable

Report tenant scope, service model, shared-responsibility assumptions, identity design, network boundaries, data classification, logging, backup and recovery, cost governance, and exceptions. State the documentation version or date used and list controls outside the review.
