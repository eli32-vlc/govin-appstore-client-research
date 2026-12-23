# Security review

## Scope

Static review of one supplied APK and its decompiled manifest/source, plus limited read-only requests to the public catalogue API on 2026-12-23. Download-route probes used only invalid app ID/email values; no valid-user request or APK transfer was made. This is not a full penetration test, an audit of the backend, or a review of each third-party APK listed in the store.

## Findings

### No confirmed critical/high vulnerability

No public CVE/advisory specifically naming Gov.in AppStore surfaced in the searches made for this review. Absence of a published report is not evidence that the platform is vulnerability-free.

### Low: email is declared as a URL query parameter in the supplied APK

The APK's Retrofit API interfaces declare `emailId` as a query parameter for the APK download route. Query strings can be captured in application, proxy, and telemetry logs unless redacted. I could not inspect the service's log-retention/redaction policy, so this is a privacy exposure risk rather than a proven leak. The native client documented here omits the email from the URL and sends it only inside the encrypted request body.

### Informational: client-delivered AES key is not an authentication boundary

The Android client receives the AES-256 key through Firebase Remote Config, and the backend accepts a client-generated AES-GCM request. A key available to a client can be extracted by that client. AES-GCM provides payload confidentiality/integrity in transit at the application layer, but it does not prove the user's identity or authorize an app download. The backend must enforce account, app, and rate-limit policies independently. No auth bypass was attempted or confirmed.

### Positive static indicators (not a guarantee)

- The supplied APK disables cleartext HTTP and backup in its manifest.
- Static code shows HTTPS host validation and dynamic certificate pins for `apps.gov.in` and related hosts.
- The download protocol uses AES-GCM with a 12-byte nonce and 128-bit authentication tag.
- The official published guidelines describe OWASP-aligned app testing, signature checks, and resolution of high-priority issues before publication. This is a statement of process, not an independent validation of every currently listed APK.

## User/account implication

The APK includes registration and DigiLocker login/SSO routes. A reported `User not found` response likely means the supplied email is not recognized by the store's account system; the exact response was not reproduced with a real account. Search works without an account. The native client does not implement registration or sign-in, so use the official store account flow if available. Non-Indian account eligibility was not established.

## Recommendations

1. Avoid placing email addresses in URLs; redact query strings from access logs if compatibility requires them.
2. Enforce account authorization, app-ID ownership/availability, quotas, and abuse controls server-side; do not rely on the downloadable AES key for identity.
3. Publish a clear account requirement and a user-facing registration/login path for downloads.
4. Continue to verify APK publisher/signature and hash before installation; store admission review cannot guarantee that an app has no defects.
5. Report suspected issues through the official store's security/support channel rather than testing destructive or high-volume cases against production.
