<div align="center">

# Avoenix

Official Android application · Offline-first automation platform.

[![Android](https://img.shields.io/badge/Android-8.0%2B-18181B?style=flat-square&labelColor=3F3F46&logo=android&logoColor=3DDC84)](#application-information)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.0.20-18181B?style=flat-square&labelColor=3F3F46&logo=kotlin&logoColor=7F52FF)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-Material_3-18181B?style=flat-square&labelColor=3F3F46&logo=jetpackcompose&logoColor=4285F4)](https://developer.android.com/compose)
[![Gradle](https://img.shields.io/badge/Gradle-8.14.3-18181B?style=flat-square&labelColor=3F3F46&logo=gradle&logoColor=02303A)](https://gradle.org/)

[![Latest version](https://img.shields.io/badge/latest-v0.0.5-18181B?style=flat-square&labelColor=3F3F46)](https://github.com/bonifacenjuguna/Avoenix-Releases/releases/tag/current)
[![Download APK](https://img.shields.io/badge/Download-APK-18181B?style=flat-square&labelColor=3F3F46&logo=android&logoColor=3DDC84)](https://github.com/bonifacenjuguna/Avoenix-Releases/releases/download/current/Avoenix_v0.0.5.apk)
[![Release notes](https://img.shields.io/badge/Release-notes-18181B?style=flat-square&labelColor=3F3F46)](https://github.com/bonifacenjuguna/Avoenix-Releases/releases/tag/current)
[![Source](https://img.shields.io/badge/Source-GitHub-18181B?style=flat-square&labelColor=3F3F46&logo=github&logoColor=white)](https://github.com/bonifacenjuguna/Avoenix)
[![Manifest](https://img.shields.io/badge/Update-manifest-18181B?style=flat-square&labelColor=3F3F46)](https://raw.githubusercontent.com/bonifacenjuguna/Avoenix-Releases/main/version.json)

</div>

---

## Latest stable release

| | Release details |
|---|---|
| **Version** | **v0.0.5** |
| Version code | 7 |
| APK file | [Avoenix_v0.0.5.apk](https://github.com/bonifacenjuguna/Avoenix-Releases/releases/download/current/Avoenix_v0.0.5.apk) |
| File size | 56.0 MB |
| Published | 2026-12-14 18:46 UTC |
| **Download** | **[Download latest APK](https://github.com/bonifacenjuguna/Avoenix-Releases/releases/download/current/Avoenix_v0.0.5.apk)** |

> Two big things: the Advanced Logic Builder (combine checks, reuse them, and work values out; guide in [`docs/LOGIC.md`](docs/LOGIC.md)) and the **Scripting environment** (every flow can now be written as JavaScript; guide in [`docs/SCRIPTING.md`](docs/SCRIPTING.md)).

## SHA-256 checksum

Copy the complete checksum directly from the code block.

```text
52c705607305ba284566412ed044e994eb2ea6fc62f9fcaa53fdadf6f5dd1d2f
```

### Verify the downloaded APK

**Windows · PowerShell**

```powershell
(Get-FileHash .\Avoenix_v0.0.5.apk -Algorithm SHA256).Hash.ToLower()
```

**Linux**

```bash
sha256sum Avoenix_v0.0.5.apk
```

**macOS**

```bash
shasum -a 256 Avoenix_v0.0.5.apk
```

Compare the result with the checksum above before installing.

## App information

| Property | Value |
|---|---|
| Application | Avoenix |
| Package | `com.avoenix.app` |
| Minimum Android | 8.0 |
| Minimum SDK | 26 |
| Target SDK | 34 |
| Supported ABIs | `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64` |

## Signing certificate

```text
SHA-1    BC:78:6E:77:CB:AB:7C:36:0C:37:07:1D:AF:08:D0:33:84:1B:E4:44
SHA-256  23:F7:7B:5B:13:C6:04:6C:1E:C8:63:FB:D8:9E:A3:CF:27:C6:4D:AA:F5:B7:CD:0D:9F:BF:BD:F3:FB:DF:48:CA
```

## Declared permissions

<details>
<summary><strong>25 permissions · grouped by capability</strong></summary>

**Location (3)**

- `android.permission.ACCESS_BACKGROUND_LOCATION`
- `android.permission.ACCESS_COARSE_LOCATION`
- `android.permission.ACCESS_FINE_LOCATION`

**Connectivity (3)**

- `android.permission.ACCESS_NETWORK_STATE`
- `android.permission.BLUETOOTH_CONNECT`
- `android.permission.INTERNET`

**Foreground services (4)**

- `android.permission.FOREGROUND_SERVICE`
- `android.permission.FOREGROUND_SERVICE_MEDIA_PROJECTION`
- `android.permission.FOREGROUND_SERVICE_MICROPHONE`
- `android.permission.FOREGROUND_SERVICE_SPECIAL_USE`

**Media and storage (4)**

- `android.permission.READ_EXTERNAL_STORAGE`
- `android.permission.READ_MEDIA_IMAGES`
- `android.permission.READ_MEDIA_VIDEO`
- `android.permission.WRITE_EXTERNAL_STORAGE`

**Notifications and scheduling (3)**

- `android.permission.POST_NOTIFICATIONS`
- `android.permission.RECEIVE_BOOT_COMPLETED`
- `android.permission.SCHEDULE_EXACT_ALARM`

**Device and system access (7)**

- `android.permission.RECORD_AUDIO`
- `android.permission.REQUEST_INSTALL_PACKAGES`
- `android.permission.SYSTEM_ALERT_WINDOW`
- `android.permission.USE_BIOMETRIC`
- `android.permission.USE_FINGERPRINT`
- `android.permission.VIBRATE`
- `android.permission.WAKE_LOCK`

**App-specific (1)**

- `com.avoenix.app.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`

</details>

## Release notes · v0.0.5

[Read the v0.0.5 release notes and changelog](https://github.com/bonifacenjuguna/Avoenix-Releases/releases/tag/current)

## Need an older version?

> [!TIP]
> Only the newest APK is kept here. Looking for a previous release of Avoenix? Older versions may be available on request.
> [Contact the developer](mailto:njugunaboniface211@gmail.com) and include the version you need.

---

<div align="center">

[Source repository](https://github.com/bonifacenjuguna/Avoenix) · [Latest release](https://github.com/bonifacenjuguna/Avoenix-Releases/releases/tag/current) · [Update manifest](https://raw.githubusercontent.com/bonifacenjuguna/Avoenix-Releases/main/version.json)

© 2026 Boniface Njuguna. All rights reserved.

</div>
