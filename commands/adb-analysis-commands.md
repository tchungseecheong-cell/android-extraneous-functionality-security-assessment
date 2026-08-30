# Android Security Analysis Commands

This document contains the primary commands and command-line techniques
used during the Android Extraneous Functionality Security Assessment.

The commands were used to support static analysis, dynamic analysis,
application identification, configuration inspection, activity testing,
and runtime log analysis.

Testing was performed in an isolated lab environment using
test applications and dummy data.

---

## 1. Verify Android Device Connection

### Command

```bash
adb devices
```

### Purpose

Checks whether the Android emulator or connected Android device is
recognized by Android Debug Bridge (ADB).

A connected device should appear in the output with a status such as
`device`.

---

## 2. Identify Installed Applications

### Command

```bash
adb shell pm list packages
```

### Purpose

Lists the application packages installed on the Android device or
emulator.

This can be used to identify the package identifier of the application
being assessed.

### Example

```bash
adb shell pm list packages | grep insecure
```

This filters the results for packages containing the word `insecure`.

---

## 3. Inspect Application Package Information

### Command

```bash
adb shell dumpsys package <package-name>
```

### Purpose

Displays detailed information about an Android application package.

The output can contain information about:

* Package name
* Activities
* Permissions
* Services
* Receivers
* Application configuration
* Debug-related properties

### InsecureBankv2 Example

```bash
adb shell dumpsys package com.android.insecurebankv2.fm.tst
```

The project identified the InsecureBankv2 package as:

```text
com.android.insecurebankv2.fm.tst
```

---

## 4. Check Debug Configuration

### Command

```bash
adb shell dumpsys package <package-name> | grep -i debug
```

### Purpose

Searches the package information for debug-related configuration.

This supported the EF-01 assessment of whether an application was
configured as debuggable.

In the assessment, InsecureBankv2 was identified as debuggable while
KeePassDX was not.

---

## 5. Test Authorized `run-as` Access

### Command

```bash
adb shell run-as <package-name> id
```

### Purpose

Tests whether Android permits the `run-as` command for the application
under the tested configuration.

This can provide supporting evidence when evaluating application
debugging configuration.

### InsecureBankv2 Example

```bash
adb shell run-as com.android.insecurebankv2.fm.tst id
```

The command was used as supporting evidence for the EF-01 assessment.

---

## 6. Enumerate Application Files

### Command

```bash
adb shell run-as <package-name> ls
```

### Purpose

Lists files accessible through the authorized `run-as` context.

Where permitted, application directories can also be inspected.

### Shared Preferences

```bash
adb shell run-as <package-name> ls shared_prefs
```

### Databases

```bash
adb shell run-as <package-name> ls databases
```

### Purpose

These commands can help identify application data files and determine
whether debugging access exposes private application resources.

---

## 7. Clear Android Logcat

### Command

```bash
adb logcat -c
```

### Purpose

Clears existing Logcat messages.

This is useful before beginning a specific test so that the resulting
log output primarily represents events generated during that test.

---

## 8. Monitor Logcat

### Command

```bash
adb logcat
```

### Purpose

Displays Android system and application log messages in real time.

Logcat was used during dynamic testing to identify:

* Runtime errors
* Exceptions
* Diagnostic information
* Network errors
* Development endpoint information
* Application logging

---

## 9. Search Logcat for Exceptions

### Command

```bash
adb logcat | grep -i "exception"
```

### Purpose

Filters Logcat output for exception-related messages.

This helped identify detailed runtime errors generated during
application testing.

---

## 10. Search Logcat for Errors

### Command

```bash
adb logcat | grep -i "error"
```

### Purpose

Filters runtime logs for messages containing the term `error`.

This can help identify application failures and diagnostic information.

---

## 11. Search Logcat for Connection Information

### Command

```bash
adb logcat | grep -i "connect"
```

### Purpose

Filters Logcat for connection-related messages.

During the assessment, runtime errors from InsecureBankv2 included
connection-related diagnostic information.

The assessment identified information associated with the development
endpoint:

```text
10.0.2.2:8080
```

---

## 12. Launch an Android Activity Directly

### Command

```bash
adb shell am start -n <package-name>/<activity-name>
```

### Purpose

Launches a specific Android activity directly rather than navigating
through the normal application interface.

This technique was used to test whether application functionality
could be accessed outside the expected workflow.

The InsecureBankv2 `ChangePassword` activity was tested using this
approach.

---

## 13. Calculate the APK SHA-256 Hash

### Command

```bash
sha256sum <application.apk>
```

### Purpose

Calculates the SHA-256 cryptographic hash of an APK.

The hash provides an identifier for the exact APK file analyzed during
the assessment.

This helps establish evidence integrity and makes it possible to
document exactly which application artifact was tested.

---

## 14. Search Decompiled Source Code

After an APK has been decompiled using JADX or another analysis tool,
command-line searches can be used to identify potential development
indicators.

### Search for Development References

```bash
grep -Rni "dev" .
```

### Search for Debug References

```bash
grep -Rni "debug" .
```

### Search for Test References

```bash
grep -Rni "test" .
```

### Search for Administrative References

```bash
grep -Rni "admin" .
```

### Search for Login References

```bash
grep -Rni "login" .
```

### Search for Password References

```bash
grep -Rni "password" .
```

### Purpose

These searches identify candidate locations for:

* Development functionality
* Debugging functionality
* Test functionality
* Administrative functionality
* Authentication functionality
* Credential-related code

Search results were manually reviewed before being classified as
security findings.

---

## 15. Search for Development and Staging URLs

### Command

```bash
grep -RniE "http://|https://|staging|dev" .
```

### Purpose

Searches decompiled application files for URLs and common development
environment indicators.

This can help identify:

* Development endpoints
* Staging servers
* Internal services
* Hard-coded URLs

In the assessment, InsecureBankv2 contained development endpoint
information associated with `10.0.2.2:8080`.

---

## 16. Search for Android Logging

### Debug Logging

```bash
grep -Rni "Log.d" .
```

### Error Logging

```bash
grep -Rni "Log.e" .
```

### General Logging

```bash
grep -Rni "Log." .
```

### Purpose

Searches the decompiled source code for Android logging statements.

This was used to identify potential sensitive or diagnostic information
that could remain in production application code.

---

## 17. Search for Common Development Indicators

### Command

```bash
grep -RniE "dev|debug|test|admin|staging" .
```

### Purpose

Performs a broader search for common development and testing
indicators.

The results represent candidate findings and require manual validation.

A keyword match by itself does not prove that extraneous functionality
exists.

---

## 18. Inspect APK Metadata with APK Analyzer

APK Analyzer was used to inspect APK metadata and application
structure.

Information reviewed included:

* Application ID
* Minimum SDK
* Target SDK
* Debuggable configuration
* Application components
* Activities
* Resources

### Purpose

APK Analyzer provided a structured way to inspect application metadata
and supported comparison between the two tested applications.

---

## 19. Decode APK Contents with Apktool

### Command

```bash
apktool d <application.apk> -o <output-directory>
```

### Purpose

Decodes an APK into a directory containing resources, the Android
manifest, and other application files suitable for analysis.

The decoded files can then be searched for development indicators,
configuration settings, components, URLs, and other relevant evidence.

---

## 20. Decompile APK with JADX

### Command

```bash
jadx -d <output-directory> <application.apk>
```

### Purpose

Decompiles Android application bytecode into a more readable form.

JADX was used to support inspection of:

* Application logic
* Authentication functionality
* Logging
* URLs
* Development functionality
* Potential bypass logic

---

## 21. Review Application Manifest

When analyzing decoded APK contents, the Android manifest can be
reviewed for application components and configuration.

### Command

```bash
grep -n "activity" AndroidManifest.xml
```

### Search for Exported Components

```bash
grep -ni "exported" AndroidManifest.xml
```

### Search for Debug Configuration

```bash
grep -ni "debuggable" AndroidManifest.xml
```

### Purpose

Manifest analysis helps identify potentially exposed application
components and security-relevant configuration.

---

## 22. Search for Credential-Related Code

### Command

```bash
grep -RniE "username|password|passwd|credential|secret" .
```

### Purpose

Searches the decompiled application for common credential-related
strings.

Any matches must be manually reviewed to determine whether they
represent:

* Real credentials
* Test credentials
* UI labels
* Documentation
* Framework code
* False positives

---

## 23. Search for Potential Bypass Logic

### Command

```bash
grep -RniE "bypass|skip|override|debug|isDebug" .
```

### Purpose

Searches for code patterns that may indicate authentication bypasses,
debug overrides, or development-only logic.

Static matches require manual validation before being classified as
security findings.

---

## 24. General Evidence Collection

The assessment used a combination of static and dynamic evidence.

Evidence included:

* APK metadata
* SHA-256 hashes
* Decompiled source code
* Android manifest information
* ADB output
* Activity launch results
* Logcat output
* Screenshots

Evidence was reviewed and correlated before findings were classified.

---

## 25. Finding Classification

Automated scanner results and keyword searches were treated as
candidate findings.

A finding was not considered confirmed solely because a scanner or
search returned a match.

Results were classified as:

### Confirmed

Evidence supported the presence of the extraneous functionality.

### Not Observed

The tested functionality was not identified during the assessment.

### Runtime Inconclusive

Static evidence suggested the functionality might exist, but runtime
testing could not fully validate it.

This distinction was particularly important where the InsecureBankv2
backend service was unavailable.

---

## 26. Security Testing Workflow

The overall workflow was:

```text
1. Identify APK
        ↓
2. Record package and version information
        ↓
3. Calculate SHA-256 hash
        ↓
4. Perform MobSF analysis
        ↓
5. Inspect APK with APK Analyzer
        ↓
6. Decompile with JADX
        ↓
7. Decode with Apktool
        ↓
8. Search for candidate extraneous functionality
        ↓
9. Perform dynamic testing with ADB
        ↓
10. Launch selected activities
        ↓
11. Monitor Logcat
        ↓
12. Validate findings
        ↓
13. Classify findings
        ↓
14. Map findings to security frameworks
```

---

## Important Note

These commands were used in an authorized lab environment for
security testing and educational analysis.


No production systems, real banking accounts, or real user credentials
were used as part of this assessment.
