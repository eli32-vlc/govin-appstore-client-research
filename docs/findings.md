# Reverse-engineering findings

## Input and limits

The reviewed input was the user-supplied `GOV_IN_Appstore_7317.apk` (SHA-256 `5aaad1dbf48ac2e6faf072aaaeff32afc23c51247f27b3d887ee52a0629e1d6d`). JADX and APKTool outputs were reviewed locally; the APK itself is not redistributed in this repository. JADX reported class-level reconstruction errors, so use smali/bytecode or runtime behavior to resolve ambiguous Java-like output.

## App identity

- Label: GOV.IN AppStore
- Android package: `in.cdac.mobile_seva_appstore`
- Version: `73.1.7`, version code 87
- Min Android API: 29; target API: 35
- Firebase project: `govinappstore`
- Firebase Android app ID: `1:9409931673:android:0ac0212a9f7526e1e68b08`
- APK signer SHA-1 used by the Firebase Android client: `1FFBA453BB7F8BB43E7AD1BF9175EE84311F9AA5`
- APK certificate SHA-256: `53:FE:BD:7C:9C:B4:80:C6:6B:D5:AD:21:6F:39:2E:46:DE:01:76:48:AB:50:ED:4B:22:D8:B7:A8:0B:D0:9C:01`

These identifiers identify a client configuration/certificate; they are not proof that an APK came from the official site or that it is safe.

## Configuration and network controls

The Android app obtains `base_url`, `trusted_domains`, `ssl_pin`, `ssl_backup_pin`, and `aes_key` from Firebase Remote Config. It validates configured hosts against built-in/configured domains and stores TLS pins for `apps.gov.in` and related appstore hosts. The runtime pin values are remotely configured, so static review alone cannot confirm which values were active in a given session.

The active production base URL observed from Firebase Remote Config on 2026-12-23 was:

```text
https://apps.gov.in/CitizenApp-Backend/
```

Do not hard-code this URL in a client as a permanent truth; fetch and validate the current configuration.

## Search API

The APK declares `GET app/find-app-by-name` with `searchTerm`. A read-only request returned JSON with an `apps.content` array containing fields such as `appid`, `appname`, `image`, `rating`, `applicationsize`, and `category`.

Example response fields (abbreviated):

```json
{
  "response": "SUCCESS",
  "apps": { "content": [{ "appid": 2451, "appname": "DigiLocker" }] },
  "responseCode": 200
}
```

Search results observed in the live catalogue are in [catalogue-examples.md](catalogue-examples.md).

## Download request and a decompilation mismatch

The supplied APK's Retrofit declarations expose `apkId` and `emailId` query parameters on `POST app/download-apk`. The current backend also requires a `text/plain` request body encrypted in this format:

```text
base64(12-byte nonce):base64(ciphertext || 16-byte GCM tag)
```

The AES-256 key is supplied to the client as the Firebase Remote Config `aes_key` value (Base64). The encrypted plaintext is a JSON object with `appid`, `email`, `digilockerUser`, and `isinstalled`. A deliberately invalid app ID/email probe confirmed the body format and field names without retrieving an APK. A request without a body failed; an encrypted body using the wrong `emailId` property was rejected by the backend DTO.

The email is not required in the URL by the observed live endpoint. This repository's accompanying native client implementation was changed to send it only in the encrypted body. This is a useful privacy improvement, but it does not prove how the official backend handles request logging.

## Account flow

The APK contains registration and login/DigiLocker SSO API declarations. A user report of `User not found` after entering an email is consistent with an unrecognized store account, but that exact response was not independently reproduced with a real account. The catalogue can be searched without supplying an email; the native client currently does not implement account registration or DigiLocker sign-in.
