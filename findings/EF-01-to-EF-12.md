# EF-01 to EF-12 Findings

## Overview

The assessment evaluated 12 categories of extraneous functionality
in InsecureBankv2 2.0.1 and KeePassDX 4.4.5.

The same testing methodology and evidence classification criteria
were applied to both applications.

## Results

| ID | Test | InsecureBankv2 | KeePassDX |
|---|---|---|---|
| EF-01 | Debuggable | Present | Not observed |
| EF-02 | Credentials/secrets | Present | Not observed |
| EF-03 | Development URLs | Present | Not observed |
| EF-04 | Hidden components | Present | No equivalent unprotected component |
| EF-05 | Sensitive logging | Present statically; runtime inconclusive | Not observed |
| EF-06 | Debug/test classes | Not observed | Not observed |
| EF-07 | Feature flags | Not observed | Not observed |
| EF-08 | Unused resources | Not observed | Not observed after review |
| EF-09 | WebView/StrictMode | Not observed | Not observed |
| EF-10 | Dev/sample files | Not observed | Not observed |
| EF-11 | Bypass code | Present statically; runtime inconclusive | Not observed |
| EF-12 | Detailed errors | Present | Limited diagnostic error |

## Key Findings

### EF-01 — Debuggable Configuration

InsecureBankv2 returned `true` for the debuggable package test.

The application also allowed the authorized `run-as` operation,
which permitted enumeration of private preference and database
filenames.

KeePassDX returned `false` and rejected the `run-as` operation.

### EF-02 — Credentials and Secrets

Development authentication indicators were identified in
InsecureBankv2, including the `devadmin` identity.

No equivalent selected credential finding was observed in KeePassDX.

### EF-03 — Development URLs

InsecureBankv2 contained a development authentication path and
an internal emulator endpoint.

The runtime evidence identified:

`http://10.0.2.2:8080`

No equivalent selected development endpoint was observed in KeePassDX.

### EF-04 — Hidden Components

The InsecureBankv2 `ChangePassword` activity could be launched
directly using ADB without following the normal login navigation.

KeePassDX contained exported components, but the tested component
retained authentication or Android permission protections.

### EF-05 — Sensitive Logging

Static analysis identified a credential-related `Log.d` statement
in InsecureBankv2.

Runtime validation was inconclusive because the InsecureBankv2
backend was unavailable during testing.

No equivalent selected sensitive logging finding was observed in
KeePassDX.

### EF-06 — Debug/Test Classes

No confirmed application-specific debug or test classes were
identified in either APK after manual review.

### EF-07 — Feature Flags

No confirmed application-controlled feature flag associated with
extraneous functionality was identified in either APK.

### EF-08 — Unused Resources

No confirmed security-relevant unused resources were identified
after review.

Potential keyword matches in KeePassDX were reviewed and classified
as legitimate framework or application resources.

### EF-09 — WebView/StrictMode

No confirmed application-controlled WebView debugging or
StrictMode-related extraneous functionality was identified.

### EF-10 — Development/Sample Files

No confirmed development or sample files containing security-relevant
extraneous functionality were identified.

### EF-11 — Bypass Code

Potential bypass-related code was identified statically in
InsecureBankv2.

Runtime confirmation was inconclusive because the required backend
service was unavailable.

No equivalent finding was observed in KeePassDX.

### EF-12 — Detailed Errors

InsecureBankv2 exposed detailed runtime information including:

- `HttpHostConnectException`
- `ECONNREFUSED`
- `10.0.2.2:8080`

This revealed information about the development backend and
connection failure.

KeePassDX generated diagnostic exception names during invalid
credential testing, but the selected evidence did not expose
passwords, tokens, vault data, or other secrets.

## Overall Assessment

The assessment identified substantially more development and
diagnostic indicators in InsecureBankv2 than in KeePassDX.

The strongest confirmed differences were:

1. Debuggable configuration
2. Development authentication indicators
3. Development endpoint information
4. Directly reachable password-change activity
5. Credential-related logging code
6. Detailed runtime error information

The findings do not constitute a complete security assessment of
either application. Runtime validation of some InsecureBankv2
findings was limited because the backend service was unavailable.
