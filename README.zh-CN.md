[Русский](README.md) · [English](README.en.md) · [Español](README.es.md) · **简体中文**

<div align="center">

<img src="cover.jpg" alt="MoBri · Android + Windows · Wi-Fi / USB" width="100%">

# MoBri

**让 Windows 电脑使用手机的移动数据。** MoBri 通过 Wi‑Fi 或 USB 直连 Android 手机和电脑，无需路由器。

[**版本发布**](https://github.com/iluhin/app.mobri/releases) · [**连接指南（俄语）**](docs/connection.md) · [**反馈问题**](https://github.com/iluhin/app.mobri/issues)

</div>

---

## 快速开始

在 Android 8 或更高版本的手机上安装 APK。在 Windows x64 电脑上将 ZIP 完整解压到新文件夹，然后运行 `Mobri.exe`。请查看发布说明，确认两个客户端的版本兼容。

1. 打开手机的移动数据，并在两台设备上开启 Wi‑Fi。
2. 在电脑端选择 **Wi‑Fi**，等待电脑创建本地网络。
3. 用手机上的 MoBri 扫描二维码并确认连接。无需开启无线调试。
4. 点击 **Браузер**（内置浏览器）测试连接。如需让其他应用联网，请开启 **Весь ПК**（整台电脑）并允许运行 `MobriNet.exe`。

## 其他连接方式

- **手机创建网络。** 如果电脑无法创建网络，请在电脑端切换至手机建网模式。重新扫码，在 Windows 中选择手机显示的网络。如果系统要求输入 PIN，请改用网络安全密钥。
- **USB。** 在两端选择 USB，在手机上开启 USB 调试，使用数据线连接。只授权自己的电脑。请保持 Android 系统的 USB 网络共享功能关闭。

两种 Wi‑Fi 模式都由手机提供移动数据。两个开关均关闭时，只有 MoBri 内置浏览器和下载功能使用该连接。Windows 代理仅适用于遵循系统代理设置的应用。点击 **Остановить** 结束连接。

> **已知问题。** 测试中，开启 Wi‑Fi 整机模式后，网速有时会降至 128 kbit/s，而内置浏览器速度更快。此问题尚未解决。

如需诊断，请在连接前开启 **Подробный отчёт**。退出 MoBri 后，在 `%LOCALAPPDATA%\Mobri\logs` 中查看报告。分享日志片段前请删除个人信息。

---

© 2026 MoBri • [@iluhin](https://iluh.in/)
