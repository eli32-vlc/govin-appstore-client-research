# Gov.in AppStore client research

Independent notes from a static review of one supplied Android APK and limited, read-only checks of the public catalogue API. These notes are not an official security assessment and do not establish that every listed app is safe.

The original notes, documentation, and pseudocode in this repository are source-available under the **Zenith Source-Available No-Claude License (MITNC-derived, v1.0)**, where Zenith Rifle has the right to license that material. This is not an open-source license. It prohibits Claude/Anthropic processing and indirect transfer of covered material to Anthropic systems. See [LICENSE](LICENSE), [CLAUDE.md](CLAUDE.md), and [NOTICE](NOTICE.md). Third-party material and prior grants keep their own terms.

## What is here

- [Reverse-engineering findings](docs/findings.md): APK metadata, configuration, and observed client behavior.
- [API notes](docs/api-notes.md): Remote Config, search, and APK download request shapes.
- [Client-agnostic pseudocode](docs/client-pseudocode.md): a portable outline for implementing a catalogue client.
- [Security review](docs/security-review.md): evidence, risks, and limitations.
- [Catalogue examples](docs/catalogue-examples.md): sample live search results observed on 2026-12-23.

## Quick browse

The official catalogue is at [apps.gov.in](https://apps.gov.in/). Searches observed during this review included DigiLocker, UMANG, Sandes, Passport Seva App, National Scholarship Portal, and agriculture apps. The catalogue search is public; APK downloads may require a recognized store user account.

## Safety and scope

No APK, access token, Firebase API key, AES key, or user email is included here. The Firebase API key and app identifiers are client configuration in the supplied APK; do not treat them as server credentials. The only download endpoint probes used a deliberately invalid app ID and invalid email, and did not retrieve an APK.

The current endpoint and response behavior may change. Re-check the active Remote Config and validate hostnames before using this flow. Use only with the official service and comply with its terms.

## Sources

- [NeGD Gov.in AppStore project page](https://negd.gov.in/our_projects/gov-inappstore/)
- [Gov.in App Hosting & Security Guidelines](https://apps.gov.in/assets/SOP/App-Hosting-%26-Security-Guidelines.pdf)
- [Firebase Android SDK: Remote Config fetch client](https://raw.githubusercontent.com/firebase/firebase-android-sdk/main/firebase-config/src/main/java/com/google/firebase/remoteconfig/internal/ConfigFetchHttpClient.java)
- [Firebase Android SDK: Installations service client](https://raw.githubusercontent.com/firebase/firebase-android-sdk/main/firebase-installations/src/main/java/com/google/firebase/installations/remote/FirebaseInstallationServiceClient.java)
