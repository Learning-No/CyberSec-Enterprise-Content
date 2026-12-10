---
id: network-security-foundations
title: Network Security Foundations
domain: vapt
level: foundation
prerequisites: []
estimated_minutes: 80
assessment: all-module-assessments
objectives:
  - Explain basic network components, addressing, services, and trust boundaries.
  - Interpret approved asset inventories and network-flow documentation.
  - Describe segmentation, secure configuration, and monitoring controls.
  - Prioritize network findings using evidence and business context.
---

# Network Security Foundations

## Introduction

Networks connect users, devices, applications, and services. A security reviewer needs to understand how systems are expected to communicate, who owns each asset, and which controls limit unnecessary access. The goal of a responsible review is not to explore unrelated networks; it is to compare approved design and configuration evidence with the organization's security requirements.

All practical work in this module must use instructor-provided diagrams, simulated records, or an isolated training network. Do not scan or test networks without explicit written authorization.

## Learning objectives

You will learn to:
- Describe common network components and traffic flow.
- Explain IP addressing, DNS, ports, protocols, and segmentation at a foundational level.
- Read an approved network inventory and communication matrix.
- Recognize configuration and monitoring weaknesses.
- Write a risk-based finding with remediation guidance.

## 1. Network building blocks

A network is a set of connected systems that exchange data under defined rules.

- **Endpoint:** a workstation, server, phone, or other connected device.
- **Switch:** connects devices within a local network.
- **Router:** forwards traffic between networks.
- **Firewall:** enforces permitted or denied traffic rules.
- **DNS:** translates names into network addresses.
- **DHCP:** provides network configuration to clients.
- **Proxy or gateway:** mediates selected traffic between clients and services.
- **Monitoring platform:** collects network and security events for analysis.

An IP address identifies a network interface in a given addressing context. A port identifies an application endpoint on a host. A protocol defines how communication is structured. Knowing these concepts helps a reviewer understand an architecture diagram without treating an inventory as permission to interact with the listed systems.

## 2. Network zones and trust boundaries

Organizations separate networks according to purpose and sensitivity. Examples include user workstations, application services, databases, guest access, management systems, and externally accessible services.

A **trust boundary** is a point where data or control crosses between areas with different assumptions. Each boundary should have a documented business purpose and appropriate controls. Segmentation limits unnecessary communication and can reduce the impact of a compromised or misconfigured system.

A communication matrix should identify:
- Source zone and destination zone.
- Business purpose.
- Required service or protocol category.
- Owner and approval reference.
- Whether the flow is temporary or permanent.
- Monitoring and review expectations.

Rules that allow broad communication without a clear business need should be reviewed by the network owner. Do not change production rules as part of a learning exercise.

## 3. Asset inventory and ownership

An asset inventory is useful only when it is accurate and maintained. Useful fields include asset identifier, owner, business purpose, environment, sensitivity, network zone, support status, and lifecycle state.

Unowned assets, unsupported systems, undocumented connections, and unclear business purpose can make risk management difficult. A reviewer should validate inventory quality against approved records and raise discrepancies through the designated process. Do not assume that an unknown asset is safe to investigate.

## 4. Secure configuration themes

Network security reviews commonly consider:
- Default-deny principles where appropriate.
- Least-privilege communication between zones.
- Administrative access restricted to approved management paths.
- Strong authentication for network administration.
- Supported firmware and software with a patch process.
- Secure management protocols and protected configuration backups.
- Change approval, peer review, and rollback planning.
- Periodic rule review and removal of obsolete exceptions.

The correct control depends on architecture and operational needs. A reviewer should record the standard or baseline used rather than declaring a configuration insecure based on personal preference.

## 5. Monitoring and evidence

Network telemetry can include connection summaries, firewall decisions, DNS events, proxy records, and infrastructure health data. Logs are more useful when timestamps are synchronized, asset identities are consistent, and event ownership is clear.

Evidence should be proportionate and privacy-aware. Capture the minimum records needed, redact user identifiers and sensitive values, and preserve the source and time range. A traffic record may show that communication occurred; it does not always prove intent or compromise. Correlate evidence with approved architecture, change records, and endpoint context before drawing conclusions.

## 6. Risk-based prioritization

A network finding should consider:
- **Asset criticality:** what business service depends on the asset?
- **Exposure:** which zones or users can reach it under the approved design?
- **Control weakness:** what requirement is not met?
- **Likelihood:** how plausible is the issue in the documented environment?
- **Impact:** what could happen if the weakness were misused or failed?
- **Compensating controls:** what reduces the risk?
- **Evidence confidence:** what is confirmed and what remains uncertain?

Avoid severity labels without explanation. A clear rationale helps owners decide what to fix first.

## 7. Safe review process

1. Confirm written authorization, network scope, approved evidence sources, and stop conditions.
2. Review diagrams, inventories, segmentation policy, and change records.
3. Identify critical assets and documented communication requirements.
4. Compare approved configuration evidence with the organization's baseline.
5. Use only supplied, non-disruptive test results from an isolated lab.
6. Record the source, time, and limitations of each observation.
7. Discuss discrepancies with the asset owner before concluding.
8. Recommend a controlled change and define how it will be retested.

If the evidence suggests a live outage, unexpected access, or exposure of sensitive data, stop and notify the designated owner.

## 8. Finding format

**Title:** concise description of the control gap.

**Affected zone or asset:** use the approved inventory identifier; do not publish private addresses in public learning notes.

**Requirement:** cite the relevant internal baseline or approved architecture.

**Evidence:** include a redacted configuration excerpt or instructor-provided record.

**Impact:** describe the business consequence in context.

**Recommendation:** specify the least disruptive control improvement.

**Retest:** define the expected configuration and evidence after an approved change.

## Safe learning activity

Use a fictional network diagram and communication matrix provided by an instructor. Identify one flow with a documented business purpose, one flow requiring owner clarification, and one obsolete exception marked for review. Explain which evidence is needed before recommending a change. Do not connect to or probe any real network.

## Key terms

- **Segmentation:** dividing a network into zones with controlled communication.
- **Firewall policy:** rules governing permitted network traffic.
- **Asset inventory:** maintained record of systems and ownership.
- **Telemetry:** data describing system or network activity.
- **Change control:** approved process for modifying production systems.
- **Compensating control:** an alternative measure that reduces risk.

## Completion criteria

You can explain common network components, read a communication matrix, describe segmentation and monitoring, and produce a finding that is evidence-based and safe to act upon.


## 9. Reading a network architecture

A network diagram should communicate business zones, trust boundaries, major services, management paths, and the controls that regulate communication. It should also identify the diagram's owner, version, and date. A diagram that shows only device icons and addresses is often insufficient because it does not explain why a connection exists or who approved it.

Use a communication matrix to describe expected flows. Typical fields include source zone, destination zone, service purpose, protocol family, business owner, data sensitivity, approval reference, and monitoring expectation. Review the matrix with service owners; do not infer that an undocumented flow is malicious or unnecessary without context.

## 10. Segmentation and control validation

Segmentation reduces unnecessary communication between systems with different roles or sensitivity. Controls may exist at network boundaries, host firewalls, cloud security groups, service meshes, or identity-aware gateways. A review should consider whether the policy is understandable, owned, reviewed, and supported by evidence.

A useful control statement is specific: “Only the approved application tier may communicate with the database service for the documented application purpose.” A vague statement such as “internal traffic is trusted” does not describe a defensible boundary. Review exceptions for business justification, accountable approval, expiry, and compensating monitoring.

## 11. Network evidence and uncertainty

Inventory, configuration exports, flow summaries, change records, and monitoring alerts answer different questions. Inventory explains what should exist; configuration evidence explains intended policy; flow records show observed communication; change records explain approved modifications; alerts show what a detection system considered noteworthy. Correlate these sources carefully and record their time ranges and known gaps.

Do not treat a missing log as proof that an event did not happen. Logging coverage, time synchronization, retention, and collection health affect confidence. Use a confidence statement such as high, moderate, or limited, and explain the reason.

## 12. Worked architecture exercise

Review a fictional three-zone design containing a public presentation tier, an internal application tier, and a restricted data tier. The exercise package includes a communication matrix, asset owners, and sanitized flow summaries. Identify flows with a clear business purpose, flows that need owner confirmation, and flows that lack an approval reference. Recommend one segmentation improvement and one monitoring improvement. Do not attempt to connect to any real network.

## 13. Prioritization worksheet

Score a network observation using asset criticality, exposure, data sensitivity, control strength, evidence confidence, and operational impact. Explain which factor most influenced the priority. If a compensating control exists, describe its coverage and limitations. Assign an owner, target date, and verification evidence rather than recommending an unbounded “network lockdown.”
