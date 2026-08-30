# Android Security Testing Methodology

## Overview

The assessment used a combination of static analysis and dynamic
analysis techniques to identify extraneous functionality in the
tested Android applications.

The assessment compared:

- InsecureBankv2 2.0.1
- KeePassDX 4.4.5

Testing was performed in an isolated Android testing environment.

---

## 1. Application Identification

The APKs were identified and documented before testing.

For each application, the following information was collected:

- Application name
- Application version
- Package identifier
- APK SHA-256 hash
- Minimum SDK
- Target SDK
- Debuggable configuration

This information established a baseline for the assessment and
helped ensure that the tested APKs could be identified and
reproduced.

---

## 2. Static Analysis

Static analysis was performed without executing the application.

The following tools were used:

- MobSF
- JADX
- Apktool
- APK Analyzer
- ripgrep

### MobSF

MobSF was used to perform an initial automated security analysis
and identify potential security issues and development indicators.

The automated results were treated as candidate findings rather
than automatically confirmed vulnerabilities.

### JADX

JADX was used to inspect the decompiled application code and
identify:

- Development authentication logic
- Credentials
- URLs and endpoints
- Logging statements
- Debug-related functionality
- Potential bypass logic

### Apktool

Apktool was used to decode the APK resources and manifest information
for further inspection.

### APK Analyzer

APK Analyzer was used to inspect application metadata and manifest
properties, including package and SDK information.

### ripgrep

Command-line searches were used to identify potentially relevant
strings and code patterns associated with extraneous functionality.

Examples included searches for:

- `dev`
- `debug`
- `test`
- `admin`
- `login`
- `password`
- `http://`
- `Log.d`

---

## 3. Dynamic Analysis

Dynamic analysis was used to validate selected findings while the
applications were running in an Android emulator.

The primary tools were:

- Android Debug Bridge (ADB)
- Android Emulator
- Logcat

### ADB

ADB was used to interact with the applications and Android system.

Testing included:

- Checking package configuration
- Attempting authorized `run-as` access
- Enumerating application information
- Launching selected activities directly
- Testing application behavior

### Activity Testing

Selected activities were tested to determine whether functionality
could be accessed outside the normal application workflow.

The `ChangePassword` activity in InsecureBankv2 was tested by
attempting to launch it directly through ADB.

### Logcat

Android Logcat was monitored during testing to identify diagnostic
messages and runtime errors.

Particular attention was given to:

- Exception messages
- Network errors
- Internal endpoint information
- Credential-related logging
- Debugging information

---

## 4. Extraneous Functionality Tests

The assessment evaluated twelve categories of extraneous
functionality:

- EF-01 — Debuggable configuration
- EF-02 — Credentials and secrets
- EF-03 — Development URLs
- EF-04 — Hidden components
- EF-05 — Sensitive logging
- EF-06 — Debug/test classes
- EF-07 — Feature flags
- EF-08 — Unused resources
- EF-09 — WebView/StrictMode
- EF-10 — Development/sample files
- EF-11 — Bypass code
- EF-12 — Detailed errors

Each test was evaluated using static evidence, dynamic evidence,
or both where applicable.

---

## 5. Evidence Validation

Automated scanner results were manually reviewed before being
classified as findings.

Findings were categorized as:

- Confirmed
- Not observed
- Runtime inconclusive

This distinction was used to avoid treating scanner matches as
confirmed vulnerabilities without supporting evidence.

---

## 6. Comparative Analysis

The same general testing methodology was applied to both
applications.

InsecureBankv2 was used as the intentionally vulnerable training
application, while KeePassDX provided a comparison against a
production-oriented application.

The results were compared across the twelve EF categories to
identify differences in development, debugging, diagnostic, and
unused functionality.

---

## 7. Security Framework Mapping

Confirmed findings were considered in relation to relevant
application-security frameworks, including:

- OWASP Mobile Top 10
- OWASP MASVS
- OWASP MASTG
- NIST Secure Software Development Framework (SSDF)
- MITRE ATT&CK Mobile

Framework mapping was used to provide security context for the
identified findings.

---

## 8. Testing Limitations

Some runtime validation was limited because the InsecureBankv2
backend service was unavailable during portions of testing.

As a result, findings that were identified statically but could
not be fully validated at runtime were classified as inconclusive
rather than confirmed.

The assessment represents the specific APK versions and tests
performed in the laboratory environment and should not be considered
a complete security assessment of either application.
