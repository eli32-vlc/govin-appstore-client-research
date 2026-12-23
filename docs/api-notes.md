# API notes

The routes below describe observed behavior and may change. Use HTTPS, validate the fetched base URL against an explicit host allowlist, and never disable certificate validation.

## Firebase Remote Config

The APK is an Android Firebase client. The native macOS sample used the Android Firebase Installations and Remote Config REST flow because an Android Firebase app ID is not an iOS/macOS Firebase app ID.

1. Create a Firebase Installation under project `govinappstore`, passing the app ID, Android package name, APK signing SHA-1, and a fresh FID.
2. Use the installation auth token and FID to call the Remote Config fetch endpoint for project number `9409931673` and namespace `firebase`.
3. Read `base_url`, optional `trusted_domains`, and `aes_key` from the returned entries.
4. Validate the base URL as HTTPS and ensure its hostname matches a trusted host. Decode `aes_key` from Base64 and require 32 bytes for AES-256-GCM.

Use the official Firebase SDK documentation/source as the protocol reference. Do not print or commit the returned key or installation token.

## Catalogue search

```http
GET {base_url}/app/find-app-by-name?searchTerm={url-encoded-term}
Accept: application/json
```

Example base URL observed at review time:

```text
https://apps.gov.in/CitizenApp-Backend/
```

The response's `apps.content` array contains catalogue entries. Parse fields defensively; fields may be absent or change type.

## APK download

```http
POST {base_url}/app/download-apk?apkId={catalogue-app-id}
Content-Type: text/plain
Accept: application/octet-stream

base64(nonce):base64(ciphertext || tag)
```

The encrypted JSON payload observed by probing with a deliberately invalid app ID and email has these properties:

```json
{
  "appid": 0,
  "email": "invalid-test-value",
  "digilockerUser": false,
  "isinstalled": false
}
```

The invalid values above are examples only. Use the selected app's ID and the user's own recognized store-account email. Do not include email in the URL. The service may require a registered identity; an `email` string alone does not create an account.

## Observed validation behavior

- Missing encrypted body: backend rejected the request.
- Malformed encrypted body: backend reported that it expects `IV:encryptedData`.
- Encrypted DTO with `emailId` instead of `email`: rejected as an unrecognized field.
- Invalid email plus an invalid app ID: backend returned `Invalid Email Address.`

These checks only established request parsing. They did not access a real user's account or download an APK.
