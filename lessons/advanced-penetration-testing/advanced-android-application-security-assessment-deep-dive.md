---
id: advanced-android-application-security-assessment
title: Android Application Penetration Testing
domain: advanced-penetration-testing
level: advanced
estimated_minutes: 220
---
# Android Application Penetration Testing — Deep Learning Edition

> Safety: use only an instructor-provided APK, emulator snapshot, synthetic profile and sanitized reports. Do not inspect another person's device, access private data or bypass protections.

## 1. Android architecture and APK structure

Android apps run in an application sandbox and interact with platform services through defined components and APIs. An APK contains compiled code, resources, manifest metadata, assets, native libraries and signing information. Establish package version, source/build provenance and signing identity before interpreting findings.

~~~mermaid
flowchart TD
 UI[Activities and UI] --> APP[Application logic]
 APP --> SVC[Android platform services]
 APP --> NET[Network client]
 APP --> DB[(App-private storage)]
 MAN[Manifest and permissions] --> OS[Android OS policy]
 OS --> UI
 OS --> DB
 NET --> API[Approved backend]
~~~

## 2. Manifest and component review

The manifest declares components, permissions, intent filters and SDK compatibility. Review whether each declaration is necessary. Check exported components, backup settings, cleartext traffic policy, debug flags and deep-link configuration.

~~~xml
<manifest>
  <uses-permission android:name="android.permission.INTERNET" />
  <application android:allowBackup="false"
               android:usesCleartextTraffic="false">
    <activity android:name=".ProfileActivity"
              android:exported="false" />
  </application>
</manifest>
~~~
Expected interpretation: network permission is declared, backup is disabled in this example, cleartext traffic is disallowed and the activity is not exported. Actual requirements depend on app behavior and OS version.

Review activities, services, receivers and content providers. For each, document purpose, external reachability, permission, caller assumptions, input validation and audit behavior. Deep links must validate expected schemes, hosts, paths and parameters.

## 3. Permissions and privacy

Request only permissions needed for a feature. Prefer platform pickers or narrow APIs where possible. Trace personal data from collection through processing, storage, backup, logs, analytics, sharing, retention and deletion. Sensitive values should not appear in logs, clipboard, notifications, screenshots or crash reports.

A privacy review records data element, purpose, collection point, storage, recipients, retention, deletion, support access and test evidence. Use synthetic values only.

## 4. Local storage and network communication

Review storage protections, backup policy, token handling, HTTPS, certificate validation, hostname verification, API authentication and error handling. A mobile client is not a trusted authorization boundary; the backend must authorize every sensitive action.

Certificate pinning is defense-in-depth with operational trade-offs such as certificate rotation and recovery. Review threat model, update strategy, monitoring and support process. Do not bypass pinning or device protections.

## 5. Authentication, biometrics and device integrity

Review sign-in, recovery, MFA, biometric prompts, session expiry, logout and device changes. Use supported platform biometric interfaces; the app must not access reusable biometric data. A local biometric prompt does not replace server authorization.

Root/device-integrity signals can inform risk decisions but are not absolute proof. Review false positives, privacy, appeal paths and server policy. No bypass procedure is provided.

## 6. Static and dynamic analysis

Static analysis reviews package/source without running the app. Dynamic analysis observes behavior in a controlled emulator/device. Static review may miss runtime behavior; dynamic review covers only exercised workflows and that environment.

- JADX: assists inspection of decompiled code and resources.
- MobSF: supports mobile app analysis and report generation.
- Frida: dynamic instrumentation framework; this course covers its role, governance and report interpretation only, not hooks or scripts.

Tool output is a lead, not proof. Record version, artifact hash, configuration and limitations.

## 7. Build integrity and dependencies

Review source-to-build traceability, pipeline permissions, signing identity, release channel, dependency versions, software bill of materials, debug configuration and update delivery. Protect signing keys and build credentials. Ensure test endpoints and verbose logging are not shipped.

## 8. Safe syntax and sample output

Local XML well-formedness check on a supplied manifest copy:
~~~bash
xmllint --noout sample-manifest.xml
~~~
Illustrative output: no output; exit status 0. This proves XML syntax only, not secure permissions or component policy.

Synthetic report:
~~~text
Artifact: training-app-demo.apk
Manifest review: complete
Permissions: 3 declared / 1 requires justification
Exported components: 1 reviewed / policy evidence pending
Secrets: none confirmed in supplied sample
Dependencies: 2 require lifecycle review
~~~
This is teaching data, not a real scan result. Request supporting evidence for each line.

## Common mistakes
- Treating successful installation as proof of security.
- Assuming hidden UI elements are protected.
- Trusting client-side roles instead of backend authorization.
- Logging tokens or personal data.
- Treating root detection or pinning as complete security.
- Treating static/dynamic reports as confirmed without review.
- Forgetting signing-key and dependency governance.

## Practical assessment

Review a supplied manifest, component inventory, data-flow diagram, dependency report and sanitized MobSF summary. Identify unnecessary permissions, an exported component needing policy, sensitive debug logging and an outdated dependency. Recommend privacy-preserving fixes and regression checks.

## Report template
App/version/package/build; authorized artifact; component/data flow; expected control; sanitized evidence; tool limitations; impact; severity; owner/date; retest.

## Knowledge check
1. What does the manifest describe?
2. Why does an exported component need a policy?
3. Why is client-side authorization insufficient?
4. What are static and dynamic analysis limitations?
5. Why is pinning defense-in-depth?
6. Which data must never appear in logs?

## Learning resources
- Android Security: https://developer.android.com/privacy-and-security
- App manifest: https://developer.android.com/guide/topics/manifest/manifest-intro
- OWASP MAS: https://mas.owasp.org/
- OWASP MASVS: https://mas.owasp.org/MASVS/
- JADX: https://github.com/skylot/jadx
- MobSF docs: https://mobsf.github.io/docs/
- Android Developers YouTube: https://www.youtube.com/@AndroidDevelopers
- OWASP YouTube: https://www.youtube.com/@OWASPGLOBAL

## Completion criteria
Explain APK structure, review manifest/components, trace sensitive data, interpret sanitized reports and write a privacy-conscious assessment.
