<div align="center">

# NetoRGB

**Lightweight, simple, unified RGB LED control for your Windows PC.**

🇺🇸 **English** | 🇧🇷 [Português](README.md)

[![Version](https://img.shields.io/badge/version-9.2.1-7c3aed?style=for-the-badge)](../../releases/latest)
[![Platform](https://img.shields.io/badge/Windows-64--bit-0078D6?style=for-the-badge&logo=windows&logoColor=white)](../../releases/latest)
[![Downloads](https://img.shields.io/github/downloads/NetoAppsBR/NetoRGB/total?style=for-the-badge&label=downloads&color=16a34a&v=2)](../../releases)

[Download](#-download) • [Features](#-features) • [Why I made it](#-why-i-made-netorgb) • [How to use](#-how-to-use) • [FAQ](#-faq) • [Website](https://netoappsbr.github.io/NetoRGB/)

<br><br>
<img src="preview.png?v=2" alt="NetoRGB Screenshot" width="850">

</div>

---

## ✨ Features

- **Ready out of the box:** defaults to **Unified (OpenRGB + Native)** mode with bundled **OpenRGB 1.1** starting automatically in the background — your devices appear in a few seconds with no extra setup.
- **15 lighting effects:** Solid color, Breathing, Starry night, Off, Smooth cycle, Rainbow wave, Aurora, Comet, Visor, Storm, Rain, Ember, Heartbeat, Fixed gradient, and Cinema mode.
- **Profiles:** save your favorite lighting setups and enable **"Restore last profile on startup"**.
- **Synced or per-device:** apply the same look across all devices at once or customize each device individually in the sidebar.
- **Automatic conflict detection:** alerts you on startup if other RGB apps are running (iCUE, Armoury Crate, SignalRGB, MSI Center, RGB Fusion, NGENUITY, etc.).
- **English & Portuguese:** automatically follows your Windows language, with manual language switching in **Settings**.
- **Quick system tray controls:** turn off or restore lighting in one click from the Windows tray.
- **No Administrator required:** runs as a standard user for USB peripherals and USB ARGB motherboards.
- **Privacy-friendly feedback:** generate test and diagnostic reports directly from the app — your username, PC name, personal paths, and IP are automatically redacted.

---

## 💬 Why I made NetoRGB

Hi, I'm Neto. I'm not a company or a programmer: I'm an amateur enthusiast of AI and technology. I got tired of having several apps just to set up my PC's LEDs, so I decided to make my own. The idea, the decisions and the testing on my PC are mine; the code was written with the help of AIs. That's how NetoRGB was born: one simple app, in Portuguese and English. If something doesn't work, [let me know](../../issues) and I'll try to improve it.

---

## 📥 Download

Download the latest version from **[Releases](../../releases/latest)**:

| Edition | File | Best for |
| :--- | :--- | :--- |
| **Installer (Windows 64-bit)** | `NetoRGB-Setup-9.2.1-x64.exe` | Standard installation with shortcuts and optional RGB RAM support |
| **Portable (ZIP)** | `NetoRGB-9.2.1-Portatil-x64.zip` | Extract and run directly without installing |

> **Windows SmartScreen notice:** because this is an independent free app without a paid code-signing certificate, Windows may show *"Windows protected your PC"*. Click **More info** → **Run anyway**.

---

## 🚀 How to use

### Option 1: Installer (`.exe`)
1. Download `NetoRGB-Setup-9.2.1-x64.exe` from **[Releases](../../releases/latest)**.
2. Run the installer and follow the on-screen steps.
3. Open **NetoRGB** from the Start Menu or Desktop shortcut and wait a few seconds — bundled OpenRGB starts automatically and detects your devices.

### Option 2: Portable (`.zip`)
1. Download `NetoRGB-9.2.1-Portatil-x64.zip` from **[Releases](../../releases/latest)**.
2. **Before extracting:** right-click the `.zip` file → **Properties** → check **Unblock** → **OK** *(prevents Windows from blocking bundled files)*.
3. Right-click the `.zip` and choose **Extract All…** to a regular folder (e.g. `Documents` or `Desktop`).
   > ⚠️ Do not run the app from inside the ZIP without extracting first.
4. Open the extracted folder, launch `NetoRGB9.exe`, and wait a few seconds for your devices to appear automatically.

---

## ❓ FAQ

<details>
<summary><b>My USB peripherals showed up, but my RGB RAM did not</b></summary>

NetoRGB never asks you to run the app as Administrator — USB peripherals and USB ARGB motherboards work right away.

To control **RGB RAM** (which uses Windows' internal `SMBus/I2C` bus):
- **Via the installer:** check **"Enable RGB RAM memory control"** during installation. The installer downloads and installs the **PawnIO** driver (with SHA-256 verification) and creates a Windows scheduled task automatically.
- **After installation:** you can also enable RGB RAM support later directly from inside the app.
- **Portable version (`.zip`):** does not enable RGB RAM on its own. If you have RGB RAM, use the `.exe` installer.

</details>

<details>
<summary><b>Why not just use OpenRGB?</b></summary>

OpenRGB is great, and it does most of the hardware talking under NetoRGB. The difference is how you use it: NetoRGB bundles OpenRGB 1.1 and starts it on its own in the background, with a simpler screen, 15 ready-made effects, profiles, a tray shortcut to turn the LEDs off or restore them, and a warning when another RGB app is running. It also controls a few devices OpenRGB does not, through its own drivers.

If you like to fine-tune everything, OpenRGB alone may suit you better. If you just want to open it and go, that is what NetoRGB is for.

</details>

<details>
<summary><b>LEDs are flickering or not following the selected colors</b></summary>

Other RGB control software (such as **iCUE**, **Armoury Crate**, **SignalRGB**, **MSI Center**, **RGB Fusion**, **NGENUITY**, etc.) can conflict with lighting control. NetoRGB automatically warns you on startup when it detects any of them running — close them before using NetoRGB.

</details>

<details>
<summary><b>How do I report a bug or send feedback?</b></summary>

1. Right-click the **NetoRGB** icon in the Windows system tray (near the clock).
2. Click **Test report & feedback…**
3. Save the report and attach it in a new issue on the **[Issues](../../issues)** tab.

</details>

<details>
<summary><b>How do I uninstall?</b></summary>

- **Installed version:** uninstall normally via Windows *Installed Apps*.
- **Portable version:** close NetoRGB (right-click tray icon → **Exit**) and delete the extracted folder.
- To also remove saved settings and profiles, delete `%APPDATA%\NetoRGB9`.

</details>

---

## ❤️ Support the project

**NetoRGB** is free for personal use and independently developed. If it helped you, leaving a **Star ⭐** at the top of this page helps a lot!

If you're in Brazil and want to support via **Pix**, click the copy icon on the right:
```text
969c9844-a6cc-426d-a8fd-e718f8aabb32
```

---

## 📄 License, Credits & OpenRGB

- **NetoRGB License:** see [`LICENSE`](LICENSE).
- **NetoRGB** is an independent project and is not affiliated with or endorsed by OpenRGB.
- This package bundles unmodified official portable **OpenRGB 1.1** in the `openrgb\` subfolder, launched as a separate process and accessed solely over local TCP (`127.0.0.1:6742`).
- **OpenRGB License:** GPL-2.0 (see `openrgb\LICENSE` and `openrgb\LEIA-ME-OPENRGB.txt` inside the package).
- **OpenRGB 1.1 Source Code:** available for direct download in our **[Releases](../../releases/latest)** section alongside the app files, as well as in the [official OpenRGB repository](https://gitlab.com/CalcProgrammer1/OpenRGB).
