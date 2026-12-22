# PaloyanVPN for Android and Windows

[Русский](../README.md) · [Website](https://paloyanvpn.com/) · [All releases](https://github.com/PaloyanVPN/Apps/releases)

| Platform | Download from GitHub | Size |
| --- | --- | --- |
| Android 10 or later | [Android 0.3.8 · APK](https://github.com/PaloyanVPN/Apps/releases/download/android-0.3.8/PaloyanVPN-0.3.8.apk) | 107 MB |
| Windows 10 or 11, x64 | [Windows 0.75 · EXE](https://github.com/PaloyanVPN/Apps/releases/download/windows-0.75/PaloyanVPN-Setup-0.75.0.exe) | 75 MB |

Choose the APK or EXE asset. The automatically generated source archives contain this documentation.

## Install and connect

**Android.** Open the APK from Downloads. If prompted, allow installs for the browser or file manager that opened it. You can revoke this permission after installation. Android checks the APK signature when updating. If it reports a signing conflict, contact support before uninstalling.

**Windows.** This installer does not have an Authenticode signature. Before running it, compare its SHA-256 checksum with [SHA256SUMS.txt](../SHA256SUMS.txt). Open PowerShell in your download folder and run

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\PaloyanVPN-Setup-0.75.0.exe'
```

If the checksum differs, do not run the file. Installing the VPN service requires administrator privileges.

1. Sign in with your PaloyanVPN account. You need an active VPN key to connect.
2. Choose AWG (AmneziaWG) or VLESS and select a server.
3. Press the power button. On Android, approve the system VPN request.
4. Wait for the connected status. Press the button again to disconnect.

## Updates and support

The two platforms have independent releases. On Android, install the new official APK over your existing version. On Windows, use the built-in updater or the new official installer.

If no servers appear, check the account and key expiration date on the website. If the connection fails, check your internet connection with the VPN off, disconnect any other active VPN and try another network.

Contact [support@paloyanvpn.com](mailto:support@paloyanvpn.com) with the OS, app version and error message. Keep VPN keys, QR codes, configuration files and sign-in codes private.

[Privacy policy](https://paloyanvpn.com/privacy) · [Terms](https://paloyanvpn.com/terms) · [Third-party components](components.md)
