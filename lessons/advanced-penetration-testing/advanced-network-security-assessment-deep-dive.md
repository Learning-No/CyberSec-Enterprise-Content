---
id: advanced-network-security-assessment
title: Network Penetration Testing
domain: advanced-penetration-testing
level: advanced
estimated_minutes: 210
---
# Network Penetration Testing — Deep Learning Edition

> Safety: use fictional diagrams, owner-provided inventories and simulated telemetry. This lesson does not provide scan recipes, service exploitation or perimeter evasion instructions.

## 1. Scope and authorization

Confirm written permission, exact assets/ranges, allowed evidence, methods, time windows, rate limits, exclusions, emergency contacts and stop conditions. Reachability is not authorization. Each asset needs an owner and business purpose.

## 2. Network architecture and trust boundaries

Review user, server, management, guest, production, development and cloud zones. Document required flows, allowed identities/devices and exception owners.

~~~mermaid
flowchart TB
 U[User zone] --> F1[Policy boundary]
 F1 --> A[Application zone]
 A --> F2[Policy boundary]
 F2 --> D[Data zone]
 ADM[Admin workstation] --> M[Management zone]
 M --> A
 M --> D
 MON[Monitoring] -. telemetry .-> A
 MON -. telemetry .-> D
~~~

A diagram is a hypothesis until reconciled with the owner's approved routing and policy records.

## 3. Reconnaissance as inventory work

Use approved asset inventories, diagrams, DNS/DHCP summaries and sanitized service reports. Record source, timestamp, confidence and limitations. A service banner alone does not prove a vulnerability; vendor backports and configuration context matter.

Inventory fields: asset ID, owner, purpose, zone, service, version evidence, exposure, support status and review date. Unknown assets go to the owner for reconciliation.

## 4. Service and version assurance

Review necessity, owner, supported version, baseline, patch status and monitoring. Compare findings with authoritative vendor advisories. Separate confirmed configuration weakness from uncertain version evidence.

| Asset | Service | Owner | Lifecycle | Review |
|---|---|---|---|---|
| APP-DEMO-01 | HTTPS app | Digital team | Supported | Baseline |
| FILE-DEMO-02 | File service | IT ops | Review due | Confirm need |
| LEGACY-DEMO-03 | Legacy service | Unknown | Unsupported | Escalate |

These are fictional records, not discovered hosts.

## 5. VLAN, segmentation and firewall policy

VLANs provide logical Layer-2 separation; routing and firewall rules determine permitted communication. Review zone purpose, approved source/destination/service flows, rule owner, justification, expiry, duplicates, unused exceptions and logs.

| Source | Destination | Required flow | Decision |
|---|---|---|---|
| User | Application | HTTPS | Allow |
| User | Database | Direct DB access | Deny |
| Application | Database | Approved DB service | Allow |
| Guest | Management | Any | Deny |

Do not attempt to cross a boundary. Review policy exports supplied by the owner.

## 6. VPN and remote access

A VPN protects a remote connection but does not mean the user should reach every internal service. Review MFA, device posture, endpoint health, access scope, session duration, third-party access, logs and deprovisioning. Require an owner, periodic review and emergency revocation path.

## 7. Firewall and IDS/IPS effectiveness

Review rule ownership, sensor coverage, alert routing, time synchronization, retention, false-positive handling and incident ownership. Validate monitoring with benign approved test events or simulated logs. Record expected event, timestamp, sensor, alert outcome and owner. Evasion is out of scope; focus on coverage and defensive improvements.

## 8. Nmap and Metasploit tool literacy

Nmap is used for network discovery and service inventory. Output depends on approved scope, timing, network path and configuration; this course teaches interpretation of sanitized reports, not scan commands. Metasploit is a powerful testing framework; enterprise governance should define approved users, isolated lab ranges, change windows, logging, version control and stop conditions. No modules, payloads or exploit workflows are included.

## 9. Safe syntax and sample output

Local file filtering only; no network traffic:
~~~bash
grep -E "APP-DEMO|FILE-DEMO|LEGACY-DEMO" approved-inventory.txt
~~~
Illustrative output:
~~~text
APP-DEMO-01,application,owner=digital,support=supported
FILE-DEMO-02,file-service,owner=it-ops,review=due
LEGACY-DEMO-03,legacy,owner=unknown,support=unsupported
~~~
Interpretation: follow up on review and ownership/support. This does not prove reachability or vulnerability.

Example policy record:
~~~yaml
rule_id: FLOW-APP-DB-01
source_zone: application
destination_zone: data
service: approved-database-service
decision: allow
owner: platform-team
review_date: 2026-12-01
expires: 2027-03-01
~~~
Check business need, owner, expiry and match with approved policy.

## Common mistakes
- Treating reachability as permission.
- Treating a banner as confirmed vulnerability.
- Believing VLANs alone provide segmentation.
- Assuming VPN means unrestricted access.
- Ignoring firewall rule expiry and ownership.
- Confusing alert volume with detection effectiveness.

## Practical assessment

Use a fictional diagram, service inventory, zone flow matrix, VPN policy, firewall records and simulated IDS/IPS events. Identify ownerless assets, unsupported services, unjustified flows and monitoring gaps. Prepare remediation and retest criteria.

## Report template
Network owner/scope; asset/zone/purpose; expected control; evidence source; impact/confidence; severity; remediation owner/date; retest evidence.

## Knowledge check
1. Why is reachability not authorization?
2. How do VLANs differ from firewall rules?
3. Why does VPN not imply universal access?
4. What limits service-version evidence?
5. What makes a benign monitoring test useful?
6. Which fields make a firewall exception accountable?

## Learning resources
- NIST SP 800-115: https://csrc.nist.gov/pubs/sp/800/115/final
- NIST Firewall Guidelines: https://csrc.nist.gov/pubs/sp/800/41/r1/final
- CISA Cybersecurity Performance Goals: https://www.cisa.gov/cross-sector-cybersecurity-performance-goals
- Nmap reference (concepts/output): https://nmap.org/book/man.html
- Cisco Networking Academy: https://www.netacad.com/
- Greenbone docs: https://greenbone.github.io/docs/
- NIST YouTube: https://www.youtube.com/@NIST
- Cisco YouTube: https://www.youtube.com/@Cisco

## Completion criteria
Interpret approved network records, explain service/segmentation controls, review VPN/firewall/monitoring governance and report without accessing live systems.
