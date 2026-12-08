# Sagewell

Official distribution repository for the Sagewell desktop and Android clients.
It publishes ready-to-install packages; the application source code is not hosted here.

## Downloads

Latest release: https://github.com/ahua191413/Sagewell/releases/latest

| Platform | File | Version | Size | SHA256 |
|---|---|---|---|---|
| Windows (x64, NSIS installer) | `Sagewell-Setup-1.18.5.exe` | 1.18.5 | 121.9 MB | `17653e090115866e94ad104f5cec1afff4c72d6e47c0226be5e3f6b74b8c9d15` |
| Android (fdroid debug build) | `Sagewell-1.33.9-fdroid-debug.apk` | 1.33.9 | 210.5 MB | `5f816d2bf63949e8d79b6014b4dd8c497a3ce6bed64525c5823d97e4e7baea81` |

Direct links:

- Windows: https://github.com/ahua191413/Sagewell/releases/download/v1.0.0/Sagewell-Setup-1.18.5.exe
- Android: https://github.com/ahua191413/Sagewell/releases/download/v1.0.0/Sagewell-1.33.9-fdroid-debug.apk

## Highlights

- Consistent Sagewell branding across both clients: app name, window and desktop
  icons, installer artwork and Android launcher icons.
- A dedicated Donate page in Settings on Windows and Android.
- Redundant Session help links in Settings are hidden.
- Interface language follows the existing in-app language setting.

## Notes

- **Windows**: `Sagewell-Setup-1.18.5.exe` is an NSIS installer for x64. Windows
  SmartScreen may show an unrecognized publisher warning on first run. Verify the
  SHA256 against the table above before continuing.
- **Android**: `Sagewell-1.33.9-fdroid-debug.apk` is the `fdroid debug` variant,
  signed with the Android debug certificate and intended for testing only. A
  release-signed build is required for public distribution. Enable "Install
  unknown apps" in system settings before installing.
- Calls and messaging require a working VPN connection.

## Verify downloads

Compare the checksum of the downloaded file with the SHA256 value above:

```sh
sha256sum Sagewell-Setup-1.18.5.exe
certutil -hashfile Sagewell-Setup-1.18.5.exe SHA256
```

Or on Windows PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 .\Sagewell-Setup-1.18.5.exe
```

Built from the open-source Session desktop and Android clients.
