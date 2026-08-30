# Android Extraneous Functionality Security Assessment

## Overview

This project evaluates extraneous functionality in Android applications using static and dynamic security analysis techniques.

The assessment compares two Android applications:

* **InsecureBankv2 2.0.1** — intentionally vulnerable Android training application
* **KeePassDX 4.4.5** — open-source password manager used as a comparison application

The objective was to identify development, debugging, diagnostic, authentication, logging, endpoint, and component functionality that could increase the attack surface of a mobile application.

Testing was performed in an isolated laboratory environment using test applications and dummy data.

---

## Objectives

The assessment focused on identifying and evaluating twelve categories of extraneous functionality:

* Debuggable configurations
* Credentials and secrets
* Development URLs and endpoints
* Hidden or exposed components
* Sensitive logging
* Debug and test classes
* Feature flags
* Unused resources
* WebView/StrictMode functionality
* Development or sample files
* Potential bypass code
* Detailed runtime errors

The assessment emphasized manual validation of potential findings rather than treating automated scanner results as confirmed vulnerabilities.

---

## Applications Tested

| Application    | Version | Purpose                                       |
| -------------- | ------: | --------------------------------------------- |
| InsecureBankv2 |   2.0.1 | Intentionally vulnerable training application |
| KeePassDX      |   4.4.5 | Comparison application                        |

### InsecureBankv2

Package identifier:

```text
com.android.insecurebankv2.fm.tst
```

The assessment identified multiple development and diagnostic indicators in the application.

### KeePassDX

Package identifier:

```text
com.kunzisoft.keepass.free
```

The tested application did not demonstrate equivalent unprotected extraneous functionality in the selected tests.

---

## Tools Used

### Static Analysis

* **MobSF** — automated mobile application security analysis
* **JADX** — Android application decompilation and source-code inspection
* **Apktool** — APK decoding and resource/manifest analysis
* **APK Analyzer** — APK metadata and application component inspection
* **grep/ripgrep** — command-line searches for development and security indicators

### Dynamic Analysis

* **Android Debug Bridge (ADB)**
* **Android Emulator**
* **Android Logcat**

### Supporting Technologies

* Docker
* Java/OpenJDK
* Android SDK tools

---

## Methodology

The assessment followed a combination of static and dynamic analysis.

```text
APK Identification
       ↓
Package and Version Verification
       ↓
SHA-256 Hash Calculation
       ↓
MobSF Analysis
       ↓
APK Analyzer Inspection
       ↓
JADX Decompilation
       ↓
Apktool Decoding
       ↓
Candidate Finding Searches
       ↓
ADB Dynamic Testing
       ↓
Activity Testing
       ↓
Logcat Analysis
       ↓
Manual Validation
       ↓
Finding Classification
       ↓
Security Framework Mapping
```

Automated scanner results and keyword-search matches were treated as candidate findings.

Potential findings were manually reviewed and classified as:

* **Confirmed**
* **Not observed**
* **Runtime inconclusive**

This approach helped distinguish actual security findings from false positives and findings that could not be fully validated during runtime testing.

For the complete methodology, see:

[`methodology/testing-methodology.md`](methodology/testing-methodology.md)

---

## Key Findings

The assessment identified substantially more development and diagnostic indicators in InsecureBankv2 than in KeePassDX.

### InsecureBankv2

Key findings included:

* Debuggable application configuration
* Development authentication indicators
* `devadmin` identity
* `/devlogin` development path
* Development endpoint information
* Directly accessible `ChangePassword` activity
* Credential-related logging code
* Detailed runtime exceptions
* Internal emulator endpoint information

The runtime testing identified the development endpoint:

```text
10.0.2.2:8080
```

Logcat also exposed connection-related diagnostic information including:

```text
HttpHostConnectException
ECONNREFUSED
```

### KeePassDX

The selected tests did not identify equivalent unprotected development functionality.

The application:

* Reported a non-debuggable configuration
* Rejected the tested `run-as` operation
* Maintained authentication when the tested exported activity was invoked
* Did not expose the tested dummy credentials

---

## EF-01 to EF-12 Results

| ID    | Test                     | InsecureBankv2                           | KeePassDX                           |
| ----- | ------------------------ | ---------------------------------------- | ----------------------------------- |
| EF-01 | Debuggable               | Present                                  | Not observed                        |
| EF-02 | Credentials/secrets      | Present                                  | Not observed                        |
| EF-03 | Development URLs         | Present                                  | Not observed                        |
| EF-04 | Hidden components        | Present                                  | No equivalent unprotected component |
| EF-05 | Sensitive logging        | Present statically; runtime inconclusive | Not observed                        |
| EF-06 | Debug/test classes       | Not observed                             | Not observed                        |
| EF-07 | Feature flags            | Not observed                             | Not observed                        |
| EF-08 | Unused resources         | Not observed                             | Not observed after review           |
| EF-09 | WebView/StrictMode       | Not observed                             | Not observed                        |
| EF-10 | Development/sample files | Not observed                             | Not observed                        |
| EF-11 | Bypass code              | Present statically; runtime inconclusive | Not observed                        |
| EF-12 | Detailed errors          | Present                                  | Limited diagnostic error            |

For the detailed analysis:

[`findings/EF-01-to-EF-12.md`](findings/EF-01-to-EF-12.md)

---

## Evidence

Selected evidence from the assessment is available in the `evidence/` directory.

### Debuggable Configuration

![MobSF Analysis](evidence/01-mobsf-analysis.png)

### Debuggable Comparison

![Debuggable Comparison](evidence/02-debuggable-comparison.png)

### Development Indicators

![Development Indicators](evidence/03-development-indicators.png)

### Development Authentication

![Development Authentication](evidence/04-devadmin-devlogin.png)

### Exported Activity Testing

![ChangePassword Activity](evidence/05-exported-change-password.png)

### Logcat Error Disclosure

![Logcat Error](evidence/06-logcat-error.png)

### APK Analysis

![APK Analysis](evidence/07-apk-analysis.png)

### EF Comparison Matrix

![EF Comparison Matrix](evidence/08-ef-comparison-matrix.png)

---

## Security Impact

Extraneous functionality can increase the attack surface of a mobile application when development, testing, debugging, or diagnostic functionality remains accessible in a production build.

Potential security impacts include:

* Exposure of internal endpoints
* Exposure of development credentials
* Unauthorized access to application components
* Disclosure of diagnostic information
* Increased attack surface
* Assistance to further attack activity

The assessment demonstrated how apparently minor development artifacts can provide useful information or functionality to an attacker.

---

## Recommendations

Based on the assessment, recommended security controls include:

1. Disable debugging in release builds.
2. Remove development authentication mechanisms.
3. Remove test and development credentials.
4. Separate development and production configurations.
5. Restrict exported Android components.
6. Sanitize production logging.
7. Remove development and staging endpoints from production builds.
8. Apply secure release signing.
9. Perform security testing against the final signed APK.
10. Integrate security checks into the software development lifecycle and CI/CD pipeline.

---

## Security Frameworks

The assessment considered the following security frameworks and standards:

* OWASP Mobile Top 10
* OWASP Mobile Application Security Verification Standard (MASVS)
* OWASP Mobile Application Security Testing Guide (MASTG)
* NIST Secure Software Development Framework (SSDF)
* MITRE ATT&CK Mobile

The framework mapping is documented in the project report.

---

## Repository Contents

```text
android-extraneous-functionality-security-assessment/
│
├── README.md
│
├── commands/
│   └── adb-analysis-commands.md
│
├── evidence/
│   ├── 01-mobsf-analysis.png
│   ├── 02-debuggable-comparison.png
│   ├── 03-development-indicators.png
│   ├── 04-devadmin-devlogin.png
│   ├── 05-exported-change-password.png
│   ├── 06-logcat-error.png
│   ├── 07-apk-analysis.png
│   └── 08-ef-comparison-matrix.png
│
├── findings/
│   └── EF-01-to-EF-12.md
│
├── methodology/
│   └── testing-methodology.md
│
├── presentation/
│   └── Extraneous_Functionality_Android_Applications.pdf
│
└── report/
    └── CYT230_Extraneous_Functionality_Security_Assessment.pdf
```

---

## Technical Skills Demonstrated

This project demonstrates practical experience with:

* Android application security
* Mobile application penetration testing
* Static application security testing (SAST)
* Dynamic application security testing (DAST)
* Android reverse engineering
* APK analysis
* Source-code analysis
* Manifest analysis
* ADB
* Logcat
* MobSF
* JADX
* Apktool
* Security evidence collection
* Vulnerability validation
* OWASP security frameworks
* Security documentation and reporting

---

## Limitations

The findings represent the specific APK versions and tests performed in the laboratory environment.

Some runtime validation of InsecureBankv2 findings was limited because the backend service was unavailable during portions of testing.

Consequently, findings that were identified statically but could not be fully validated at runtime were classified as inconclusive rather than confirmed.

This project should not be interpreted as a complete security assessment of either application.

---

## Disclaimer

This project was conducted in an authorized and isolated lab environment for educational and portfolio purposes.

The assessment used intentionally vulnerable and open-source applications, test accounts, and dummy data.

No production systems, real banking accounts, or real user credentials were accessed as part of this assessment.

The techniques demonstrated in this repository should only be used against applications and systems for which authorization has been obtained.
