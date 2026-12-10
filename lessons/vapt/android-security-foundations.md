---
id: android-security-foundations
title: Android Security Foundations
domain: vapt
level: intermediate
prerequisites:
  - web-security-foundations
estimated_minutes: 75
assessment: all-module-assessments
objectives:
  - Explain Android application components and permission boundaries.
  - Describe secure local storage, network communication, and platform updates.
  - Review mobile application design and privacy controls using an authorized test build.
  - Document findings without collecting personal data or secrets.
---

# Android Security Foundations

## Introduction

Android applications run on devices that contain personal information, business data, sensors, and network connections. Mobile security depends on both the application and the platform configuration. A secure review considers how the app handles identity, permissions, local data, communication, updates, and third-party components.

Use only an application build supplied for training or explicitly authorized for review, installed in an isolated test environment. Do not inspect another person's device, account, messages, or private data.

## Learning objectives

- Identify the purpose of common Android application components.
- Explain application sandboxing and permission minimization.
- Describe safe storage and network communication requirements.
- Review privacy, logging, and update practices.
- Prepare a clear report from synthetic or instructor-provided evidence.

## 1. Android application structure

An Android app may include:
- **Activities:** user-facing screens and interaction flows.
- **Services:** work that can continue without a visible screen, subject to platform rules.
- **Broadcast receivers:** components that respond to selected system or app events.
- **Content providers:** structured interfaces for sharing data between components.
- **Manifest:** declares app components, permissions, and other application metadata.

The Android platform uses application identity and sandboxing to isolate app data. Components should be exposed only when required, and any exported interface should have an intentional access policy. A component's presence in a manifest is not itself a vulnerability; the reviewer must understand its purpose and protection.

## 2. Permissions and privacy

Permissions grant access to sensitive capabilities such as location, camera, microphone, contacts, or files. Apps should request only what is necessary for a clearly explained feature. Permission requests should occur at an appropriate point in the user experience, and the app should continue safely when optional access is denied.

Review questions:
- Is each permission linked to a documented feature?
- Is the app requesting access only when needed?
- Does the app explain why sensitive access is required?
- Is sensitive data collected only for a defined purpose?
- Are retention and deletion practices documented?
- Do analytics and crash reports avoid unnecessary personal information?

Use synthetic profiles and never collect real personal records for a training report.

## 3. Local data storage

Mobile apps may store preferences, cached content, databases, downloaded files, and session-related data. Classify data before deciding where and how it should be stored.

Sensitive information should use platform-supported protected storage and appropriate cryptographic facilities. Avoid storing credentials, session secrets, or private records in public locations, debug logs, screenshots, or unprotected backups. Encryption is not a substitute for access control or key management: the app must protect the keys and limit access to the data.

A reviewer should inspect documented storage design and instructor-provided sample configuration. Do not extract private data from a real device.

## 4. Network communication

Mobile apps communicate with APIs and other services. Use modern secure transport, validate service identity through standard platform mechanisms, and avoid custom trust shortcuts. Authentication and authorization remain server responsibilities; a mobile interface cannot enforce access to server-side records by itself.

Review:
- Whether sensitive data is transmitted only when required.
- Whether secure transport is consistently used.
- Whether secrets are embedded in the app package.
- Whether error messages expose internal details.
- Whether the server verifies identity, permissions, and record ownership.
- Whether certificate and trust configuration follows maintained platform guidance.

## 5. Build, dependencies, and updates

A mobile app includes its own code and third-party libraries. Dependencies should be inventoried, kept supported, and reviewed for known security advisories. Build settings should distinguish development from release builds. Debug features, test endpoints, and verbose logging should not be included in a production release unless there is a documented and safe reason.

Release governance should include signing-key protection, version tracking, update delivery, and a process for responding to security issues. A reviewer should verify policy and release evidence rather than attempting to modify a production application.

## 6. Mobile review checklist

| Area | Defensive question | Evidence |
|---|---|---|
| Components | Are exported components intentionally protected? | Manifest summary and design notes |
| Permissions | Are permissions necessary and explained? | Permission-to-feature mapping |
| Storage | Is sensitive data stored with platform protections? | Architecture notes and synthetic test evidence |
| Network | Is communication protected and server-authorized? | API design and safe configuration summary |
| Logging | Are secrets and personal data excluded? | Redacted logging policy |
| Dependencies | Are libraries supported and reviewed? | Dependency inventory and update record |
| Release | Are signing and update processes controlled? | Release governance documentation |

## 7. Safe review workflow

1. Obtain written authorization for the exact app build and test device or emulator.
2. Confirm that the build contains no real customer or employee data.
3. Review the manifest, architecture notes, permission list, and dependency inventory.
4. Use instructor-approved test cases and synthetic accounts.
5. Record only the minimum non-sensitive evidence.
6. Compare observations with current Android developer security guidance.
7. Report risks with clear limitations and remediation.
8. Retest only after the owner approves the updated build.

Stop if real personal data, unrelated apps, or unexpected accounts appear. Do not bypass device protections or access information outside the approved training scope.

## Safe learning activity

Review a fictional app manifest summary and permission-to-feature table supplied by an instructor. Mark permissions that have no documented feature, identify components that need an explicit access policy, and propose a data-storage classification. Submit a short privacy and security review.

## Key terms

- **Manifest:** application metadata describing components and permissions.
- **Sandbox:** platform isolation that limits one app's access to another app's data.
- **Exported component:** a component that may be reachable by other apps, subject to its access policy.
- **Sensitive permission:** a permission granting access to protected device capabilities or data.
- **Signing key:** cryptographic material used to establish the authenticity of an app release.

## Completion criteria

You can explain the Android app structure, evaluate permission necessity, describe secure storage and transport, and report findings using authorized synthetic evidence.


## 8. Mobile application trust boundaries

A mobile application operates across several boundaries: application code, operating-system services, local storage, network services, third-party libraries, and the person using the device. A permission request should be connected to a feature and a clear user benefit. A component exposed to other applications should have a documented purpose and an appropriate access policy.

Review the complete data lifecycle. Identify where information is collected, processed, cached, transmitted, logged, backed up, and deleted. Data that is not needed should not be collected. Data that must be retained should have a classification, owner, retention period, and protection requirement.

## 9. Secure storage and platform integration

Use platform-supported security facilities appropriate to the sensitivity and lifecycle of the information. Avoid storing secrets in source code, ordinary preferences, debug output, or unprotected backups. Consider whether screenshots, clipboard operations, notifications, analytics, and crash reports could unintentionally reveal private information.

Platform integration deserves a separate review. Deep links, intents, exported components, content providers, and inter-process communication should accept only the data and callers required by the feature. Validate incoming data and avoid trusting a caller merely because it is another application on the same device.

## 10. Build and supply-chain assurance

A mobile release should be traceable to a source revision, build process, signing identity, dependency set, and release approval. Teams should know which libraries are included, whether they are maintained, what permissions they request, and how security updates are delivered. A dependency inventory supports vulnerability response and reduces uncertainty during incident investigation.

## 11. Worked mobile review

Use an instructor-provided test build and synthetic user profile. Trace a fictional profile field from entry to display, local storage, network transmission, logs, and deletion. At each step, record the purpose, protection, and evidence. Review a sample permission manifest and explain whether each permission is necessary for the stated feature. Do not install unknown applications or inspect another person's device.

## 12. Mobile finding quality

A mobile finding should identify the application name and version, operating-system context, component or data flow, expected control, observed behavior, privacy or business impact, and a practical remediation. Include only sanitized evidence. If the finding depends on a device configuration or release variant, state that condition explicitly. Retest against the same version context or document why the context changed.
