# Sagewell

Official distribution repository for the Sagewell desktop and Android clients.
It publishes ready-to-install packages; the application source code is not hosted here.

## Downloads

Latest release: https://github.com/sagewellyes/Sagewell/releases/latest

| Platform | File | Version | Size | SHA256 |
|---|---|---|---|---|
| Windows (x64, NSIS installer) | `Sagewell-Setup-1.18.6.exe` | 1.18.6 | 121.9 MB | `b2e72cee22d06d1b1254cd2c3a8dc21b244dead6b68b648fe11a2c6efb35a9b1` |
| Android (fdroid debug build) | `Sagewell-1.34.0-fdroid-debug.apk` | 1.34.0 | 210.7 MB | `24a0040b12a88777dfc7a73d5812ba5adfb4f13c7b8e658054f1a7ccce1b8101` |

Direct links:

- Windows: https://github.com/sagewellyes/Sagewell/releases/download/v1.0.1/Sagewell-Setup-1.18.6.exe
- Android: https://github.com/sagewellyes/Sagewell/releases/download/v1.0.1/Sagewell-1.34.0-fdroid-debug.apk

## Highlights

- Consistent Sagewell branding across both clients: app name, window and desktop
  icons, installer artwork and Android launcher icons.
- A dedicated Donate page in Settings on Windows and Android.
- Redundant Session help links in Settings are hidden.
- Interface language follows the existing in-app language setting.

## Notes

- **Windows**: `Sagewell-Setup-1.18.6.exe` is an NSIS installer for x64. Windows
  SmartScreen may show an unrecognized publisher warning on first run. Verify the
  SHA256 against the table above before continuing.
- **Android**: `Sagewell-1.34.0-fdroid-debug.apk` is the `fdroid debug` variant,
  signed with the Android debug certificate and intended for testing only. A
  release-signed build is required for public distribution. Enable "Install
  unknown apps" in system settings before installing.
- Calls and messaging require a working VPN connection.

## Verify downloads

Compare the checksum of the downloaded file with the SHA256 value above:

```sh
sha256sum Sagewell-Setup-1.18.6.exe
certutil -hashfile Sagewell-Setup-1.18.6.exe SHA256
```

Or on Windows PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 .\Sagewell-Setup-1.18.6.exe
```

Built from the open-source Session desktop and Android clients.
