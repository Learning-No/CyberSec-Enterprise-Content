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
