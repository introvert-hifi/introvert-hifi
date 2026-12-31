# Security & APK Verification

INTROVERT is a closed-source Android application (`com.introvert.hifi`). This repository distributes only official release APKs, documentation, third-party open-source notices, and the landing page.

## How to verify `INTROVERT-4.5.1.apk`

Every official release APK is signed with the same certificate and listed in [`SHA256SUMS.txt`](SHA256SUMS.txt).

### 1. Check SHA-256 checksum

macOS / Linux:
```bash
shasum -a 256 INTROVERT-4.5.1.apk
```

Windows (PowerShell):
```powershell
Get-FileHash .\INTROVERT-4.5.1.apk -Algorithm SHA256
```

Expected hash for **v4.5.1**:
```text
224625ba29241f0b2f913c849fcc53e951dc27f34726f7b14fd81c5d4bd67d6a
```

### 2. Verify APK signature certificate

Using Android SDK `apksigner`:
```bash
apksigner verify --print-certs INTROVERT-4.5.1.apk
```

The signer DN **must** contain:
```text
CN=INTROVERT HiFi
```

If `apksigner` prints `CN=Android Debug` or a different certificate, **do not install** the file and report it.

### 3. VirusTotal scan

- **Detection ratio (`INTROVERT-4.5.1.apk`):** `0/67` (clean)
- **Report:** [`https://www.virustotal.com/gui/file/224625ba29241f0b2f913c849fcc53e951dc27f34726f7b14fd81c5d4bd67d6a`](https://www.virustotal.com/gui/file/224625ba29241f0b2f913c849fcc53e951dc27f34726f7b14fd81c5d4bd67d6a)

## Privacy & Network Behavior

- No accounts, ads, analytics, crash auto-uploads, or background telemetry.
- Server credentials (WebDAV, SMB/CIFS, SFTP, Subsonic/OpenSubsonic) are encrypted via AES-GCM with keys stored in Android Keystore.
- Public internet requests occur only if you explicitly tap to download the optional Fuse model (~64 MB, verified by SHA-256) inside the experimental Fuse mode.
- Full details: [Privacy Policy (EN)](en/privacy.html) | [Политика конфиденциальности (RU)](privacy.html).
- Open-source components: [`THIRD_PARTY_LICENSES.txt`](THIRD_PARTY_LICENSES.txt).

## Reporting a security issue

Please email **ruslanziga777@gmail.com** with steps to reproduce and (if relevant) your Android version, phone model, and APK version. Please avoid posting credentials, server addresses, or personal library paths publicly in Discussions or Issues.
