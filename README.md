# Biofects Butler Releases

Biofects Butler is an Android dashboard and voice companion for Home Assistant. Download the signed APK from the latest release. Each release lists its minimum Home Assistant integration version. [Android downloads](https://github.com/biofects/Biofects-Butler-Releases/releases/latest) · [Home Assistant integration](https://github.com/biofects/Biofects-Butler)

## What’s new in 2.0.0

- Home Assistant’s Butler Layout Center controls pages, panels, views, cards, forms, and per-display layouts.
- Butler Design AI can edit drafts, discover Home Assistant entities and actions, and convert an existing Home Assistant dashboard into a Butler draft.
- Security visits pair a recording with its LLM Vision caption. Cookbook, Calendar, weather, and the talking avatar use the published Butler layout.

Android 2.0.0 is signed build 88. Update the Home Assistant integration to 2.0.0 first, then install the APK over the existing app. [Android release and verification files](https://github.com/biofects/Biofects-Butler-Releases/releases/tag/v2.0.0)

## What’s new in 1.2.0

Home Assistant integration 1.2.0 adds a **Recent visits** panel to the Butler Security screen. Select a doorbell visit to play a Frigate clip inline next to its LLM Vision caption. Set up the camera mappings and timeline in Home Assistant. [Integration setup](https://github.com/biofects/Biofects-Butler#doorbell-visits-in-butler-dashboards)

Android 1.2.0 uses production build 84, with the same package and signing certificate as build 83. [Android release and verification files](https://github.com/biofects/Biofects-Butler-Releases/releases/tag/v1.2.0)

## What’s new in 1.1.0

- Santa Claus appears in a glass snow globe with falling snow while Butler listens and speaks. Flying reindeer cross the North Pole backdrop.
- Optional **Conversation Mode** listens for follow-up questions after a spoken Assist reply. End the conversation by saying “stop,” tapping the assistant, or letting the follow-up window expire.

## Install or update

1. Install the Biofects Butler integration through HACS or its release ZIP. Integration 2.0.0 is the recommended pairing for Android 2.0.0.
2. Download the signed APK and verify it using the instructions below. Enable installation from the source you use to open the APK on your device.
3. Install the APK, open Butler, and connect to Home Assistant. Remote addresses require HTTPS. To use local HTTP, enter the full HTTP address and approve the warning.

Android phones, tablets, Echo Show, and compatible UniFi Connect displays use the same APK if their firmware supports Android 8.0 or later and allows sideloading. Ad availability depends on device firmware and Google services.

On devices with the existing public `com.biofects.butler` app, install the newer signed APK over the current app to retain Home Assistant authorization. If you are moving from Companion Preview, sign in to Home Assistant once from the unified app. Older downloads retain their original filenames and release notes.

## Settings

After connecting, open **Settings** for the optional PayPal donation link. A labeled ad can appear at the top of Settings. **Assist Profile** lets each display choose a Home Assistant pipeline with its own conversation agent, prompt, and voice. **Home Assistant default** follows the preferred pipeline and offers a Piper override when available.

## Wake-word previews

The [Hey Santa preview](https://github.com/biofects/Biofects-Butler-Releases/releases/tag/hey-santa-wakeword-preview.1) includes experimental openWakeWord and microWakeWord models for noncommercial testing.

The [Wake Word Roster preview](https://github.com/biofects/Biofects-Butler-Releases/releases/tag/butler-wakeword-roster-preview.1) adds Pickle Rick, Hey Bender, Hey Homer, Hey Butler, and Hey HAL.

## Verify before installing

Public releases include `SHA256SUMS`, the certificate report `APK-SIGNATURE.txt`, the permissions report `APK-PERMISSIONS.txt`, and `SECURITY-REPORT.md` with build, test, lint, and scanner status.

The expected direct-release certificate SHA-256 is:

```text
6e96ab6b06627371fda1429f90e0792cd88a28311036f3bc8a3aa67a5554d37f
```

Run from the directory containing the downloaded APK and checksum file:

```bash
sha256sum --check SHA256SUMS
apksigner verify --verbose --print-certs Biofects-Butler-*.apk
```

Compare the certificate SHA-256 in the output with the fingerprint above. The security report lists the checks run for the published APK. The optional VirusTotal workflow requires an API key. [Scan workflow](https://github.com/biofects/Biofects-Butler-Releases/actions/workflows/scan-release.yml)

## Support

[Biofects Support](https://biofects.com/support/) · [Privacy policy](https://biofects.com/privacy/)
