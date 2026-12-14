<div align="center">

# Neto RGB

**Lightweight, simple, unified RGB LED control for your Windows PC.**

🇺🇸 **English** | 🇧🇷 [Português](README.md)

[![Version](https://img.shields.io/badge/version-9.2.0-7c3aed?style=for-the-badge)](../../releases/latest)
[![Platform](https://img.shields.io/badge/Windows-64--bit-0078D6?style=for-the-badge&logo=windows&logoColor=white)](../../releases/latest)
[![Downloads](https://img.shields.io/github/downloads/NetoAppsBR/NetoRGB/total?style=for-the-badge&label=downloads&color=16a34a&v=2)](../../releases)

[Download](#-download) • [Features](#-features) • [How to use](#-how-to-use) • [FAQ](#-faq) • [Support the project](#-support-the-project)

<br><br>
<img src="preview.png?v=2" alt="Neto RGB Screenshot" width="850">

</div>

---

## ✨ Features

- **English & Portuguese:** automatically follows your Windows language, with manual language switching in **Settings**.
- **Ready out of the box:** bundles **OpenRGB 1.1** running silently in the background (no extra windows).
- **15 lighting effects:** control colors, brightness, and animated effects effortlessly.
- **Synced or per-device:** apply the same look across all devices at once or customize each device individually in the sidebar.
- **Quick system tray controls:** turn off or restore lighting in one click from the Windows tray.
- **Safe for USB peripherals:** runs without Administrator privileges for keyboards, mice, headsets, and USB ARGB controllers.
- **Privacy-friendly feedback:** generate test and diagnostic reports directly from the app — your username, PC name, personal paths, and IP are automatically redacted.

---

## 📥 Download

Download the latest version from **[Releases](../../releases/latest)**:

| Edition | File | Best for |
| :--- | :--- | :--- |
| **Installer (Windows 64-bit)** | `NetoRGB9-Setup-9.2.0-x64.exe` | Standard installation with shortcuts and optional RAM RGB support |
| **Portable (ZIP)** | `NetoRGB9-Tester.zip` | Extract and run directly without installing |

> **Windows SmartScreen notice:** because this is an independent free app without a paid code-signing certificate, Windows may show *"Windows protected your PC"*. Click **More info** → **Run anyway**.

---

## 🚀 How to use

### Option 1: Installer (`.exe`)
1. Download `NetoRGB9-Setup-9.2.0-x64.exe` from **[Releases](../../releases/latest)**.
2. Run the installer and follow the on-screen steps.
3. Open **Neto RGB** from the Start Menu or Desktop shortcut.

### Option 2: Portable (`.zip`)
1. Download `NetoRGB9-Tester.zip` from **[Releases](../../releases/latest)**.
2. **Before extracting:** right-click the `.zip` file → **Properties** → check **Unblock** → **OK** *(prevents Windows from blocking bundled DLLs)*.
3. Right-click the `.zip` and choose **Extract All…** to a regular folder (e.g. `Documents` or `Desktop`).
   > ⚠️ Do not run the app from inside the ZIP without extracting first.
4. Open the extracted folder and launch `NetoRGB9.Dev.exe`.

### Recommended setup (OpenRGB Mode)
1. In Neto RGB, click **Settings**.
2. Under **Control mode**, select **Unified (OpenRGB + Native)** or **OpenRGB only**.
3. Keep **Automatically start bundled OpenRGB** checked.
4. Click **Save** and wait **4–6 seconds** — your RGB devices will be detected automatically.

---

## ❓ FAQ

<details>
<summary><b>My USB peripherals showed up, but my RGB RAM or motherboard did not</b></summary>

For security, Neto RGB runs without Administrator rights — which works for keyboards, mice, headsets, USB controllers, and USB ARGB motherboards.

RGB RAM modules and older motherboards use the internal `SMBus/I2C` bus, which requires Administrator privileges and the **PawnIO** driver on Windows:
1. Use the `.exe` installer with the **RGB RAM support** option enabled, or install [PawnIO](https://pawnio.eu).
2. Alternatively, run OpenRGB as **Administrator** with the **SDK Server** enabled (port `6742`), and Neto RGB will connect automatically.

</details>

<details>
<summary><b>LEDs are flickering or not following the selected colors</b></summary>

Close other RGB control software before using Neto RGB (such as **iCUE**, **Armoury Crate**, **RGB Fusion**, **NGENUITY**, **SignalRGB**, etc.) to avoid lighting conflicts.

</details>

<details>
<summary><b>How do I report a bug or send feedback?</b></summary>

1. Right-click the **Neto RGB** icon in the Windows system tray (near the clock).
2. Click **Test report & feedback…**
3. Save the report and attach it in a new issue on the **[Issues](../../issues)** tab.

</details>

<details>
<summary><b>How do I uninstall?</b></summary>

- **Portable version:** close Neto RGB (right-click tray icon → **Exit**) and delete the extracted folder.
- **Installed version:** uninstall normally via Windows *Installed Apps*.
- To also remove saved settings, delete `%APPDATA%\NetoRGB9`.

</details>

---

## ❤️ Support the project

**Neto RGB** is free and independently developed. If it helped you, leaving a **Star ⭐** at the top of this page helps a lot!

If you're in Brazil and want to support via **Pix**, click the copy icon on the right:
```text
969c9844-a6cc-426d-a8fd-e718f8aabb32
```

---

## 📄 Credits & OpenRGB

**Neto RGB** is an independent project and is not affiliated with or endorsed by OpenRGB.

This package bundles unmodified official portable **OpenRGB 1.1** in the `openrgb\` subfolder, launched as a separate process and accessed solely over local TCP (`127.0.0.1:6742`).

- **OpenRGB License:** GPL-2.0 (see `openrgb\LICENSE` and `openrgb\LEIA-ME-OPENRGB.txt` inside the package).
- **OpenRGB 1.1 Source Code:** available for direct download in our **[Releases](../../releases/latest)** section alongside the app files, as well as in the [official OpenRGB repository](https://gitlab.com/CalcProgrammer1/OpenRGB).
