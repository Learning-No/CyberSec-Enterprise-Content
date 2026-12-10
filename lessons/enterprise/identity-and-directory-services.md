---
id: identity-and-directory-services
title: Identity and Directory Services
domain: enterprise
level: intermediate
prerequisites: [windows-security, linux-security]
estimated_minutes: 90
assessment: all-module-assessments
objectives:
  - Explain centralized identity, authentication, federation, and directory concepts.
  - Review lifecycle, group, and privileged-access governance.
  - Describe conditional access and service identity risks.
  - Recommend measurable identity-control improvements.
---

# Identity and Directory Services

## Purpose

Identity services connect people, applications, and devices to organizational resources. Centralized directories and identity providers make access easier to manage, but errors in account lifecycle, group membership, federation, or privileged roles can affect many systems. This module teaches identity architecture review and governance.

## 1. Core concepts

A directory stores identity and organizational information. An identity provider (IdP) authenticates users and may issue assertions or tokens to applications. Federation allows a trusted identity system to provide authentication to another service. Single sign-on can improve usability, but it does not remove the need for each application to enforce authorization.

Distinguish:
- **Authentication:** verifying identity.
- **Authorization:** deciding what an identity may do.
- **Federation:** a trust relationship between identity systems.
- **Provisioning:** creating, changing, and disabling accounts and access.
- **Privileged identity:** an identity with elevated administrative capability.
- **Service identity:** a non-human identity used by an application or workload.

## 2. Identity lifecycle

Access should change when a person joins, changes role, or leaves. This process is often called joiner, mover, and leaver governance. A reliable process has an owner, approved request, defined role mapping, timely removal, and evidence.

Review:
- Are accounts linked to an accountable person or service owner?
- Are role changes reflected in access?
- Are inactive or orphaned identities identified?
- Is access removed when no longer required?
- Are external and temporary identities time-limited?
- Are emergency access paths monitored and reviewed?

## 3. Groups and role design

Groups and roles simplify permissions, but nested membership and inherited access can make effective permissions difficult to understand. Prefer role definitions tied to job responsibilities and business functions. Separate incompatible duties where needed, and review high-impact access more frequently.

Use a role-to-resource matrix to document who may view, change, approve, and administer each resource. Confirm the matrix with system owners rather than assuming group names describe actual permissions.

## 4. Privileged access

Privileged access should be rare, attributable, time-bounded where possible, and monitored. Use separate administrative identities, strong authentication, approval for sensitive changes, and periodic access recertification. Service accounts should have an owner, limited permissions, secure secret handling, and a rotation or workload-identity strategy.

Never collect real passwords, private keys, recovery codes, or access tokens during a review.

## 5. Federation and application integration

Federated login depends on trust configuration, correct audience and issuer validation, safe redirect handling, token lifetime, signing-key management, and consistent application authorization. A successful login assertion does not automatically grant access to every object or function.

Review architecture documents and approved configuration summaries. Confirm how applications validate identity claims and how they map those claims to local permissions.

## 6. Review checklist

| Control | Review question | Evidence |
|---|---|---|
| Lifecycle | Are joiner/mover/leaver actions timely? | Workflow and sample audit record |
| Ownership | Does every identity have an owner? | Identity inventory |
| Roles | Are roles tied to business duties? | Role matrix |
| Privilege | Is elevated access approved and reviewed? | Privileged access review |
| Federation | Are trust relationships documented? | IdP and application design |
| Service identities | Are secrets and permissions controlled? | Service inventory |
| Monitoring | Are high-impact identity changes visible? | Event catalogue |
| Recovery | Are emergency access procedures governed? | Approved recovery plan |

## 7. Safe learning activity

A fictional organization has five roles and a role-to-resource matrix. Review the matrix for excessive permissions, conflicting duties, and access that remains after a role change. Recommend a review workflow and specify the evidence that would prove the change was completed.

## Reporting template

- Identity system and scope:
- Business owner:
- Role or workflow:
- Expected policy:
- Evidence and gap:
- Potential impact:
- Recommendation:
- Accountable owner and due date:
- Verification evidence:

## Key terms

**IdP:** identity provider. **Federation:** a defined trust relationship between identity systems. **Provisioning:** account and permission lifecycle management. **Access recertification:** periodic confirmation that access is still needed. **JML:** joiner, mover, leaver lifecycle.

## Completion criteria

You can explain centralized identity and federation, review account lifecycle and privilege governance, and recommend identity controls with measurable evidence.


## 8. Identity lifecycle and access governance

Identity governance begins when a person or service is onboarded and continues through role changes, leave, and offboarding. A joiner-mover-leaver process should define who requests access, who approves it, how it is provisioned, how changes are reviewed, and how access is removed. Delayed deprovisioning can leave access active after a business need has ended.

Access reviews should be based on a clear inventory and accountable manager. Reviewers need enough context to make a decision: identity owner, department or service, assigned roles, last use where appropriate, resource sensitivity, and business justification. Avoid approving access solely because it existed previously.

## 9. Authentication, federation, and session trust

Authentication methods may include passwords, multi-factor authentication, certificates, or federated identity. Each method has lifecycle and recovery risks. Federation allows one identity provider to establish identity for connected services, but relying applications still need to validate issuer, audience, signature, expiry, and the intended account mapping.

Session management should define issuance, renewal, expiry, revocation, device context, and response to suspected compromise. Strong authentication does not eliminate the need for application authorization. A valid identity assertion should not grant more access than the relying service's policy allows.

## 10. Privileged identity governance

Privileged access should be separate from ordinary daily activity where practical. Define eligible administrators, approval requirements, time limits, emergency access, credential custody, monitoring, and periodic review. Emergency accounts require especially clear ownership, alerting, and post-use review.

Service identities should have a documented purpose, owner, dependencies, permitted resources, and credential rotation or certificate renewal process. Avoid embedding credentials in scripts or shared documents. Reports should reference the secret-management control without reproducing the secret itself.

## 11. Worked access review

Use a fictional organization with learner, instructor, finance, and platform-administrator roles. The supplied matrix contains several role assignments and synthetic access-review comments. Identify excessive combinations, stale access, missing owners, and a service identity without a documented purpose. Recommend a review sequence that protects business continuity while removing unjustified permissions through approval.

## 12. Identity review deliverable

Create an identity control report covering lifecycle, authentication, federation, role design, privileged access, service identities, access review cadence, and audit evidence. Include a RACI-style responsibility table so requesters, approvers, operators, and reviewers are distinguishable. Define what evidence demonstrates successful offboarding and revocation.

## 8. Identity lifecycle and access governance

Identity governance begins when a person or service is onboarded and continues through role changes, leave, and offboarding. A joiner-mover-leaver process defines who requests access, who approves it, how it is provisioned, how changes are reviewed, and how access is removed. Delayed deprovisioning can leave access active after a business need ends.

Access reviews need a clear inventory and accountable manager. Reviewers need identity owner, department or service, assigned roles, resource sensitivity, and business justification. Avoid approving access solely because it existed previously.

## 9. Authentication, federation, and session trust

Authentication may use passwords, multi-factor authentication, certificates, or federated identity. Federation allows an identity provider to establish identity for connected services, but relying applications still need to validate issuer, audience, signature, expiry, and account mapping.

Session management should define issuance, renewal, expiry, revocation, device context, and response to suspected compromise. Strong authentication does not eliminate application authorization. A valid identity assertion must not grant more access than the relying service's policy allows.

## 10. Privileged identity governance

Privileged access should be separate from ordinary daily activity where practical. Define eligible administrators, approval requirements, time limits, emergency access, credential custody, monitoring, and periodic review. Emergency accounts need clear ownership, alerting, and post-use review.

Service identities need a documented purpose, owner, dependencies, permitted resources, and credential rotation or certificate renewal process. Avoid embedding credentials in scripts or shared documents.

## 11. Worked access review

Use a fictional organization with learner, instructor, finance, and platform-administrator roles. Identify excessive combinations, stale access, missing owners, and a service identity without a documented purpose. Recommend a review sequence that protects continuity while removing unjustified permissions through approval.

## 12. Identity review deliverable

Create a report covering lifecycle, authentication, federation, role design, privileged access, service identities, review cadence, and audit evidence. Include responsibilities for requesters, approvers, operators, and reviewers. Define evidence for successful offboarding and revocation.
