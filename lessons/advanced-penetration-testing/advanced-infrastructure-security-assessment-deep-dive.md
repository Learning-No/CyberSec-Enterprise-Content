---
id: advanced-infrastructure-security-assessment
title: Infrastructure Penetration Testing
domain: advanced-penetration-testing
level: advanced
estimated_minutes: 230
---
# Infrastructure Penetration Testing — Deep Learning Edition

> Safety: use fictional asset inventories, sanitized scanner reports, vendor advisories and access-governance records. No exploitation, unauthorized access or privilege escalation procedures are included.

## 1. Scope and infrastructure inventory

Infrastructure includes compute, operating systems, identity services, databases, network devices, storage, backup, monitoring and cloud-connected services. Confirm written authorization, exact assets, owner, environment, allowed evidence, exclusions, change windows and stop conditions.

Inventory fields: asset ID, owner, business purpose, platform, service, version evidence, zone, data classification, dependencies, support status and review date. Unknown assets are escalated to owners.

## 2. Common enterprise services

Review identity/directory, DNS, DHCP, file, database, remote administration, web, backup, endpoint management and monitoring services. Establish business purpose, owner, supported version, authentication, baseline, exposure, logging, backup and change history. A banner alone does not prove a vulnerability.

## 3. Vulnerability scanning and validation

Nessus and Greenbone/OpenVAS identify candidate vulnerabilities and configuration concerns. Reports may contain false positives, duplicates, stale information or findings inapplicable due to vendor backports or compensating controls.

~~~mermaid
flowchart TD
 A[Approved inventory] --> B[Authorized scan evidence]
 B --> C[Deduplicate and triage]
 C --> D[Match exact asset and build]
 D --> E[Check vendor advisory and configuration]
 E --> F{Evidence supports finding?}
 F -->|Yes| G[Risk and owner assignment]
 F -->|Unclear| H[Record uncertainty]
 G --> I[Approved remediation]
 I --> J[Retest]
~~~

Review scanner version, policy, date, coverage, exclusions and references. Match the exact asset and software build. Confirm with vendor advisories and approved configuration evidence. Record confidence and unresolved questions. A scanner severity is not the final business priority.

## 4. Nessus/Greenbone report interpretation

Useful fields include asset, plugin/check ID, title, severity, evidence, affected software, reference, timestamp and remediation. Ask: is the asset in scope? Is the software version exact? Does the vendor advisory apply? Are there backports or compensating controls? Is the finding duplicated? Is the recommended fix supported?

| Field | Synthetic example |
|---|---|
| Asset | APP-DEMO-01 |
| Finding | Unsupported component version |
| Scanner severity | High (estimate) |
| Evidence | Version record dated 2026-11-30 |
| Confidence | Medium; backport not checked |
| Owner | Application platform |
| Next step | Verify vendor advisory |

Do not call this confirmed until the exact build and patch status are checked.

## 5. Privilege boundaries and administration

Review separate admin identities, role design, just-in-time approval, MFA, service-account ownership, credential vaulting, access reviews, privileged session records, emergency access and deprovisioning.

| Identity | Standing privilege | Business need | Review |
|---|---|---|---|
| ops-user-A | Standard operator | Daily operations | Current |
| svc-backup-demo | Backup service | Backup job only | Owner missing |
| admin-demo-A | Domain administrator | Approved duties | Review due |

Recommend least privilege, separation of duties, time-bounded access, managed service identities, rotation, monitoring and break-glass governance. This is an access-design review, not an attempt to obtain elevated access.

## 6. Patch and configuration governance

Compare systems with approved baselines and vendor lifecycle data. Review patch exceptions, change approvals, maintenance windows, rollback plans, emergency patch process, configuration drift and end-of-life assets. Every exception needs reason, owner, risk acceptance, compensating controls, expiry and review cadence.

## 7. Backup and recovery assurance

Review backup scope, encryption, access separation, immutability where appropriate, retention, monitoring and restore testing. A successful backup job does not prove recoverability. Request evidence from approved restore exercises and confirm recovery access is controlled.

## 8. Safe syntax and sample output

Local file filtering only; no infrastructure contact:
~~~bash
grep -i "unsupported" approved-asset-inventory.csv
~~~
Illustrative output:
~~~text
LEGACY-DEMO-03,owner=unknown,status=unsupported,last_review=2026-10-01
~~~
Interpretation: ownership and lifecycle need escalation. It does not prove reachability or exploitability.

Example remediation record:
~~~yaml
finding_id: INFRA-2026-014
asset: APP-DEMO-01
owner: application-platform
action: verify_vendor_patch_and_update
priority: high
target_date: 2027-01-15
retest_required: true
evidence_classification: sanitized
~~~
Expected tracking record includes owner, action, priority, date and retest.

## 9. Enterprise reporting

Include executive summary, scope, methodology, coverage, exclusions, limitations, prioritized findings, sanitized evidence, owners, target dates, retest criteria and residual risk. Separate confirmed vulnerabilities from observations. Never include passwords, tokens, private keys or unnecessary personal data.

## Common mistakes
- Treating scanner severity as final business risk.
- Not checking exact package/build or vendor backports.
- Reporting without asset owner or business impact.
- Ignoring duplicate and stale results.
- Treating a job title as proof of appropriate access.
- Leaving privilege exceptions without expiry.
- Assuming backup success proves restore capability.

## Practical assessment

Review a fictional asset register, sanitized scanner report, vendor advisory, privileged-role matrix, patch exceptions and backup test summary. Reconcile inventory, classify confirmed/unconfirmed findings, review privilege governance, plan remediation and produce a client-ready report.

## Report template
Authorization/scope; asset ID/owner/purpose; scanner source/version/date/policy; exact software/build; validation/confidence; business impact; severity; remediation/compensating control; owner/date; retest/closure.

## Knowledge check
1. Why can scanners produce false positives?
2. Why match findings to exact assets and builds?
3. What makes a privilege exception accountable?
4. Why is standing admin access risky?
5. What evidence proves backup restore capability?
6. What should a client report exclude?

## Learning resources
- NIST Enterprise Patch Management: https://csrc.nist.gov/pubs/sp/800/40/r4/final
- NIST SP 800-53: https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
- CISA KEV Catalog: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- Tenable docs: https://docs.tenable.com/
- Greenbone docs: https://greenbone.github.io/docs/
- CIS Controls: https://www.cisecurity.org/controls
- Tenable YouTube: https://www.youtube.com/@TenableSecurity
- Greenbone YouTube: https://www.youtube.com/@GreenboneNetworks

## Completion criteria
Interpret sanitized scan evidence, validate findings, review privilege and patch governance, prioritize remediation and prepare an enterprise report.
