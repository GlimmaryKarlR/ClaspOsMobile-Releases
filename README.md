# ClaspOS Mobile Official Releases

> **Source Code Notice**: ClaspOS Mobile source code is proprietary and private. This repository contains official release documentation, SHA-256 verification hashes, and direct download links to GitHub Release assets.

---

## Latest Release: v0.2.2

> **https://glimmarykarlr.github.io/clasp_mobile/**

### Installation

#### Android
1. Download `ClaspMobile-0.2.2-android.apk` from the GitHub Release.
2. On your Android device: Settings → Security → enable "Install from unknown sources" (or "Allow from this source" for your browser).
3. Open the downloaded APK file → tap "Install".
4. The app installs to your app drawer and runs like a native app.

#### iOS (PWA)
1. Open **https://glimmarykarlr.github.io/clasp_mobile/** in SAFARI.
2. Tap the Share button (square with arrow) → "Add to Home Screen".
3. The app runs full-screen like a native app. No download or signing needed.

---

### Verified SHA-256 Checksums (v0.2.2)

| Platform / Binary | Size | SHA-256 Checksum |
| :--- | :--- | :--- |
| `ClaspMobile-0.1.3-android.apk` | 4.43 MB | `18dd81994ba7e5a80b295bc7447a4a29cdc43406677894f3bbc1460bf5ec73d6` |
| `ClaspMobile-0.1.4-android.apk` | 4.43 MB | `18dd81994ba7e5a80b295bc7447a4a29cdc43406677894f3bbc1460bf5ec73d6` |
| `ClaspMobile-0.1.5-android.apk` | 4.43 MB | `18dd81994ba7e5a80b295bc7447a4a29cdc43406677894f3bbc1460bf5ec73d6` |
| `ClaspMobile-0.1.6-android.apk` | 4.43 MB | `dab922c6564c5a706e5b53643c05756f9297d1beb2703e32cd729f28c03cea33` |
| `ClaspMobile-0.1.7-android.apk` | 4.43 MB | `080ae91a15dd30cb7c6112dff8b8bd17645cd9344171ec084153a6e0d4c6f543` |
| `ClaspMobile-0.1.8-android.apk` | 4.43 MB | `487563a96705f31b7a5bb33efc7da49b7656dfb5390c53c11cc5a433071a460c` |
| `ClaspMobile-0.1.9-android.apk` | 4.43 MB | `bc4d02049b053c603409e7b12ff06508c272b0fde1fb109e0e63e959e5dbd6b6` |
| `ClaspMobile-0.2.0-android.apk` | 4.43 MB | `1d275225d8f9f7c6411921ea22f9674085334f30509db2ed4ebb6d5ff689f3d5` |
| `ClaspMobile-0.2.1-android.apk` | 4.43 MB | `aaa9389cbad2b44fa55fd421b90c81ae01d18d2921fbaaa6413b992475141582` |
| `ClaspMobile-0.2.2-android.apk` | 4.43 MB | `8a66f6c592a4076390bc16d29fc4741a91bbbd12dad9f876b589aff7557ed737` |

#### How to Verify Locally:
* **macOS / Linux**: `shasum -a 256 <filename>` (or `sha256sum -c SHA256SUMS.txt`)
* **Windows (PowerShell)**: `Get-FileHash <filename> -Algorithm SHA256`

---

## Integrity Verification Guide

### macOS / Linux
```bash
shasum -a 256 ClaspMobile-0.2.2-android.apk
sha256sum -c SHA256SUMS.txt
```

### Android (after extracting zip)
```bash
sha256sum -c SHA256SUMS.txt
```
