## Background

When issues arise with the Webex SDK — such as call quality problems, authentication failures, or unexpected behavior — the primary debugging tool is the SDK's internal diagnostic logs. Today, collecting these logs is a manual and often difficult process:

- **If the host app has integrated `getlogFileUri()` / `getLogFileUrl()`:** The developer or end user must extract and share the resulting zip file after programmatically using this API (e.g., via email, a file-sharing service, or a support ticket). The Cisco SDK support team then receives the file, downloads it, and begins analysis. This multi-step process introduces friction and delays.
- **If the host app has NOT integrated the log sharing API:** The only option is to manually pull the log files from the device using ADB , which requires USB debugging to be enabled, a connected computer, and familiarity with developer tools. This is impractical for production end users and often impossible to coordinate when the issue is intermittent or reported after the fact.
- **For crash scenarios:** Collecting logs after a crash is particularly challenging because the app is no longer running, and subsequent app launches may overwrite the relevant logs before anyone has a chance to retrieve them.

The new diagnostics log upload APIs solve these problems by allowing the host app to:
- **Upload logs directly to the Webex backend** with a single API call, eliminating the manual sharing steps.
- **Automatically detect and upload SDK-related crash logs** on the next app launch, ensuring crash diagnostics are captured before they expire — without requiring any user action.

The logs uploaded through these APIs are the same SDK diagnostic logs that are already available through the existing local log sharing APIs (`getlogFileUri()` / `getLogFileUrl()`).

---

## Upload Diagnostic Logs

This API allows the host application to upload the current SDK diagnostic logs to the Webex backend on demand. The completion handler returns an `UploadDiagnosticLogsResponse` containing the upload result enum and an optional feedback identifier (non-null on success) that can be used to retrieve the logs in Webex Control Hub.

```kotlin
webex.uploadDiagnosticLogs(CompletionHandler { result ->
    if (result.isSuccessful) {
        val response = result.data!!
        // response.result is UploadDiagnosticLogsResponse.UploadDiagnosticLogsResult.NoError
        // response.feedbackId can be used to look up the uploaded logs in Webex Control Hub.
    } else {
        // The specific failure reason is available via the response:
        val uploadResult = result.data?.result  // e.g. UploadDiagnosticLogsResult.UrlFailed
        val error = result.error                // WebexError with the failure detail
    }
})
```

**Requirements:**
- The SDK must be initialized and the user must be authenticated.
- Available on all supported Android versions (API 28+).

### What Gets Uploaded

The uploaded zip bundle contains SDK diagnostic log files, media engine (WME) logs, and any pending crash reports or audio diagnostic dumps if present. The contents are identical to what is available through the existing `getlogFileUri()` / `getLogFileUrl()` APIs.

The upload size is generally under 10 MB. The maximum upload size supported is 50 MB.

### UploadDiagnosticLogsResponse

The `UploadDiagnosticLogsResponse` class contains:
- `result: UploadDiagnosticLogsResult` — the outcome of the upload
- `feedbackId: String?` — the backend tracking identifier (non-null only when `result` is `NoError`)

The nested `UploadDiagnosticLogsResult` enum describes the outcome:

| Result | Description |
|--------|-------------|
| `NoError` | Upload completed successfully. The feedback ID is available in `response.feedbackId`. |
| `ServiceUnavailable` | The upload service is not available. Ensure the SDK is properly initialized. |
| `UrlFailed` | Failed to obtain an upload URL from the backend. |
| `UploadFailed` | The file upload to the backend storage failed. |
| `MetadataFailed` | Failed while posting upload metadata to the backend. |
| `SSLError` | A TLS/SSL error occurred during the upload. |
| `ClientError` | A client-side request error occurred. |
| `Aborted` | The upload was aborted before completion. |
| `ZippingFailed` | Failed to create the zip archive of log files. |
| `RateLimited` | The upload was throttled. Try again later. |
| `InternalError` | An unexpected internal error occurred. |

---

## Enable Crash Reporting

This API enables automatic detection of SDK-related native crashes and uploads the diagnostic logs on the next app launch. The feature is **disabled by default** and must be explicitly enabled by the host application.

```kotlin
val webex = Webex(application, authenticator)

try {
    webex.enableCrashReporting(true)
} catch (e: UnsupportedOperationException) {
    // Device does not meet the requirements for crash reporting.
    // The app can continue normally — crash reporting simply won't be active.
}

webex.initialize(CompletionHandler { result ->
    if (result.isSuccessful) {
        // Normal SDK usage continues here.
    }
})
```

**Requirements and constraints:**
- Requires **Android 12 (API 31) or higher**. Calling this on lower API levels throws `UnsupportedOperationException`.
- **Not supported on debuggable builds.** Calling this on a debug build throws `UnsupportedOperationException`. Only release builds support automatic crash reporting.
- This is not a persisted setting. The host app should call `enableCrashReporting(true)` on each launch if it wants the feature to remain active.
- No additional Android runtime permissions are required.

**How it works:**
1. When the app restarts after a crash, the SDK uses Android's `ApplicationExitInfo` API to detect if the previous process exit was due to a native crash.
2. The native tombstone trace is parsed to determine if any SDK-owned library was present in the crashing thread's backtrace.
3. Only crashes attributed to SDK-owned libraries are persisted. Crashes in host app code, UI layer crashes, third-party library crashes, and ANR events are all ignored.
4. On the next successful SDK authentication, the pending crash diagnostics are automatically uploaded to the Webex backend.

**What is NOT captured:**
- Java/Kotlin exceptions (the SDK does not install an `UncaughtExceptionHandler`)
- Crashes in non-SDK native libraries (e.g., third-party libraries)
- ANR events
- Process exits for reasons other than crashes (e.g., low memory, user force-stop)

---

## Crash Report Storage and Retention

Crash reports are stored locally on the device under the SDK's log directory until they are successfully uploaded. The SDK automatically clears the crash-reports once they are successfully uploaded, to prevent unbounded disk usage.

---

## Supported Android Versions

| Capability | API 28-30 | API 31+ (Android 12+) |
|---|---|---|
| `uploadDiagnosticLogs()` | Supported | Supported |
| `enableCrashReporting()` | Throws `UnsupportedOperationException` | Supported (release builds only) |
| Automatic native crash detection | Not available | Available |

On Android 12+ (API 31+), the `ApplicationExitInfo` API provides native tombstone traces that the SDK uses for crash attribution. On lower versions, `enableCrashReporting()` is not available but `uploadDiagnosticLogs()` works normally.

---

## Rate Limiting

The SDK and the underlying framework implement multiple layers of rate limiting:

| Layer | Constraint | Detail |
|-------|-----------|--------|
| SDK | Crash upload trigger frequency | Once per SDK initialization, if enabled (after auth success) |
| Framework | Concurrent upload guard | Only one upload at a time; all done on a separate thread |
| Network | Upload failure | Next attempt on next app launch |
| Network | Upload timing | On app start (crash auto-upload) or on-demand (manual) |

Manual uploads via `uploadDiagnosticLogs()` are user/app-initiated and follow the same pattern as the existing "Send Feedback" flow used by the native Webex apps, which applies a rate limit of one call for every 5 minutes.

---

## Important Limitations

1. Automatic crash reporting is available only on **Android 12+ (API 31+)** and only for **release (non-debuggable) builds**.
2. Only native crashes attributed to SDK-owned libraries are automatically captured and uploaded. Java/Kotlin crashes, ANRs, and crashes in non-SDK code are ignored.
3. Crash detection is **best-effort** and could vary based on device manufacturer's implementation — as the OS may not always provide tombstone traces, or the trace may be truncated for very large tombstones (over 512 KB).
4. Auto-upload only occurs after the SDK reaches an authenticated session on the next app launch. If the app never authenticates again, the crash report remains local (until the host app's cache is cleared).
5. If the host app does not call `enableCrashReporting(true)` on the next launch, no post-mortem crash processing occurs for that session.
6. `enableCrashReporting` is not a persisted setting — it must be called on each app launch.

---

## Related APIs

| API | Description |
|-----|-------------|
| `Webex.getlogFileUri()` | Returns a `Uri` to a local zip file containing SDK logs. The app can share this file through its own channels. |
| `Webex.uploadDiagnosticLogs()` | Uploads the same SDK logs directly to the Webex backend. Returns `UploadDiagnosticLogsResponse`. |
| `Webex.enableCrashReporting()` | Enables automatic SDK crash detection and log upload. |