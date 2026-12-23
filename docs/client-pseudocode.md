# Client-agnostic pseudocode

This is a portable outline, not drop-in code. Adapt HTTP, JSON, cryptography, and secure-memory APIs to the target platform. Keep TLS validation enabled. Never embed an account token, Firebase Admin credential, or the Remote Config AES key in source control.

## 1. Resolve configuration

```text
function loadStoreConfig(androidClientIdentity): StoreConfig:
    installation = POST FirebaseInstallations.create
        URL = installations endpoint for project "govinappstore"
        headers = {
            "X-Goog-Api-Key": client_api_key,
            "X-Android-Package": androidClientIdentity.packageName,
            "X-Android-Cert": androidClientIdentity.signingCertificateSHA1
        }
        body = {
            "fid": newValidFirebaseInstallationId(),
            "appId": androidClientIdentity.firebaseAppId,
            "authVersion": "FIS_v2",
            "sdkVersion": androidFirebaseSdkVersion
        }

    config = POST FirebaseRemoteConfig.fetch
        URL = Remote Config fetch endpoint for installation.projectNumber
        headers = installation headers plus installation auth token
        body = {
            appInstanceId: installation.fid,
            appInstanceIdToken: installation.authToken,
            appId: androidClientIdentity.firebaseAppId,
            packageName: androidClientIdentity.packageName,
            appVersion: androidClientIdentity.appVersion,
            appBuild: androidClientIdentity.appBuild,
            platformVersion: targetPlatformVersion,
            countryCode: locale.countryCode,
            languageCode: locale.languageCode,
            timeZone: localTimeZone,
            sdkVersion: androidFirebaseSdkVersion,
            analyticsUserProperties: {}
        }

    baseURL = parse(config.entries["base_url"])
    require(baseURL.scheme == "https")
    require(baseURL.host exactly matches a built-in trusted host
            or a carefully validated configured trusted host)

    key = base64Decode(config.entries["aes_key"])
    require(length(key) == 32)
    return StoreConfig(baseURL, key)
```

Treat client Firebase identifiers and API keys as public app configuration. Remote Config values are untrusted input: validate URL, key length, and every value before use. If config fetch fails, allow an explicit, separately validated endpoint only if your product design supports it.

## 2. Search

```text
function search(config, term): List<App>:
    require(term is not blank)
    response = GET config.baseURL + "/app/find-app-by-name"
        query = { "searchTerm": term }
        accept = "application/json"
    require(response is successful HTTP)
    json = parseJSON(response.body)
    return parseApps(json.apps.content)  // tolerate missing optional fields
```

## 3. Download

```text
function download(config, app, accountEmail, destination): File:
    require(accountEmail is valid for the store's account policy)

    plaintext = UTF8(JSON.stringify({
        "appid": app.id,
        "email": accountEmail,
        "digilockerUser": false,
        "isinstalled": false
    }))

    nonce = secureRandomBytes(12)
    encryptedAndTagged = AES_256_GCM_Encrypt(
        key = config.aesKey,
        nonce = nonce,
        plaintext = plaintext,
        associatedData = none
    )
    body = Base64(nonce) + ":" + Base64(encryptedAndTagged)

    response = POST config.baseURL + "/app/download-apk"
        query = { "apkId": app.id }
        headers = {
            "Content-Type": "text/plain",
            "Accept": "application/octet-stream"
        }
        body = body

    require(response is successful HTTP)
    stream response bytes to destination
    verify file is non-empty and, if feasible, validate APK signature/hash
    return destination
```

## 4. Error and privacy handling

```text
if server reports user not found:
    explain that the store may require registration or its official sign-in flow
    do not substitute a shared or hard-coded account email

never put accountEmail in URL, analytics, crash logs, or debug output
do not persist Firebase auth tokens or the AES key unless the platform needs it
bound response sizes and timeouts; stream large APK files to disk
```

The encrypted body is a client protocol format, not a substitute for server-side authentication or authorization. A key delivered to a client can be recovered by that client.
