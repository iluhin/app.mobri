[Русский](README.md) · **English** · [Español](README.es.md) · [简体中文](README.zh-CN.md)

<div align="center">

<img src="cover.jpg" alt="MoBri · Android + Windows · Wi-Fi / USB" width="100%">

# MoBri

**Use your phone’s mobile data on a Windows PC.** MoBri connects Android and Windows directly over Wi‑Fi or USB. No router is required.

[**Releases**](https://github.com/iluhin/app.mobri/releases) · [**Connection guide (Russian)**](docs/connection.md) · [**Issues**](https://github.com/iluhin/app.mobri/issues)

</div>

---

## Getting started

Install the APK on Android 8 or later. On Windows x64, extract the entire ZIP into a new folder and run `Mobri.exe`. Check the release notes for compatible versions.

1. Enable mobile data on the phone and Wi‑Fi on both devices.
2. Select **Wi‑Fi** on the PC. Let the laptop create the local network.
3. Scan the QR code in MoBri on Android and approve the connection. Wireless debugging is unnecessary.
4. Test with **Браузер** (built-in browser). For other apps, turn on **Весь ПК** (whole PC) and allow `MobriNet.exe` to run.

## Other ways to connect

- **Phone-hosted Wi‑Fi.** If the laptop cannot host a network, switch to the phone network in MoBri on the PC. Scan the new QR and select the network shown on the phone in Windows. If prompted for a PIN, choose **Connect using a security key instead**.
- **USB.** Select USB on both devices, enable USB debugging, connect a data cable and authorize only your own PC. Leave Android USB tethering off.

The phone supplies mobile data in both Wi‑Fi modes. With both Windows switches off, only the MoBri browser and downloader use this connection. The Windows proxy works only for apps that follow system proxy settings. Use **Остановить** to end the session.

> **Known issue.** In whole-PC Wi‑Fi mode, speed has dropped to 128 kbit/s in tests even when the built-in browser was faster. This remains unresolved.

To diagnose a problem, enable **Подробный отчёт** before connecting. After closing MoBri, check `%LOCALAPPDATA%\Mobri\logs`. Remove personal data before sharing excerpts.

---

© 2026 MoBri • [@iluhin](https://iluh.in/)
