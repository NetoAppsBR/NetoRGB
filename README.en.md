<div align="center">

# NetoRGB

**Lightweight, simple, unified RGB LED control for your Windows PC.**

🇺🇸 **English** | 🇧🇷 [Português](README.md)

[![Version](https://img.shields.io/github/v/release/NetoAppsBR/NetoRGB?style=for-the-badge&label=version&color=7c3aed)](../../releases/latest)
[![Platform](https://img.shields.io/badge/Windows-64--bit-0078D6?style=for-the-badge&logo=windows&logoColor=white)](../../releases/latest)
[![License](https://img.shields.io/badge/license-free_for_personal_use-16a34a?style=for-the-badge)](LICENSE)

[Download](#-download) • [What's new](#-whats-new-in-v1020) • [Features](#-features) • [Why I made it](#-why-i-made-netorgb) • [How to use](#-how-to-use) • [FAQ](#-faq) • [Website](https://netoappsbr.github.io/NetoRGB/)

<br><br>
<img src="preview.png?v=3" alt="NetoRGB Screenshot" width="850">

</div>

---

## 🆕 What's new in v10.2.0

- **2nd color across compatible effects:** **Primary** and **2nd color** tabs with **Auto** or **Custom** mode, smooth OkLab transitions, and a **⇄ Swap** button. Existing profiles remain fully compatible.
- **8 new effects (now 23 total):** **Split**, **Dual wave**, **Center ripple**, **Matrix**, **Fire**, **Alternating**, **Confetti**, and **Double scanner**. All of them also work smoothly on single-LED devices.
- **Cleaner picker & larger grid:** both tabs share the color palette and `#HEX` field, and the extra effects grid (**•••**) is now 4×5 showing live dual-color dots.
- **Synced across devices:** all effects stay visually consistent across keyboard, RAM, SSD, and fans.

---

## ✨ Features

- **Ready out of the box:** defaults to **Unified (OpenRGB + Native)** mode with bundled **OpenRGB 1.1** starting automatically in the background — your devices appear in a few seconds with no extra setup.
- **23 lighting effects (with 2nd color support):** Solid color, Breathing, Starry night, Off, Smooth cycle, Rainbow wave, Aurora, Comet, Visor, Storm, Rain, Ember, Heartbeat, Fixed gradient, Cinema mode, Split, Dual wave, Center ripple, Matrix, Fire, Alternating, Confetti, and Double scanner.
- **Profiles:** save your favorite lighting setups — your last used profile is automatically restored whenever NetoRGB opens.
- **Automations:** pick a profile for each game or app, and set a time to turn the LEDs off or switch profiles.
- **Alexa voice control (optional):** integration via **Sinric Pro** (disabled by default) to turn LEDs on/off and change colors or brightness by voice. Your credentials stay encrypted locally on your PC using Windows DPAPI.
- **Built-in updater:** checks for a new version once a day (you can turn this off in **Settings**). Every update is verified with an **RSA-3072** digital signature and **SHA-256** checksum, and nothing is ever downloaded or installed without your confirmation.
- **Synced or per-device:** apply the same look across all devices at once or customize each device individually in the sidebar.
- **Automatic conflict detection:** alerts you on startup if other RGB apps are running (iCUE, Armoury Crate, SignalRGB, MSI Center, RGB Fusion, Razer Synapse, G HUB, NGENUITY, etc.).
- **English & Portuguese:** automatically follows your Windows language, with manual language switching in **Settings**.
- **Quick system tray controls:** turn off or restore lighting in one click from the Windows tray.
- **Runs as a standard user:** NetoRGB runs as a standard user to control USB devices; only the installer and the optional RGB RAM memory control activation (which installs the PawnIO driver and creates the Windows scheduled task) request administrator authorization (UAC).
- **Privacy-friendly feedback:** generate test and diagnostic reports directly from the app — your username, PC name, personal paths, and IP are automatically redacted.

---

## 💬 Why I made NetoRGB

Hi, I'm Neto. I started this project because I wanted to control my PC's lighting without relying on several different apps. I make the product decisions and test everything on my own PC, building the code with help from AI tools. If something doesn't work, [let me know](../../issues) and I'll do my best to improve it.

---

## 📥 Download

Download the latest version from **[Releases](../../releases/latest)**:

| Edition | File | Best for |
| :--- | :--- | :--- |
| **Installer (Windows 64-bit)** | `NetoRGB-Setup-10.2.0-x64.exe` | Standard installation with shortcuts and optional RGB RAM support |
| **Portable (ZIP)** | `NetoRGB-10.2.0-Portatil-x64.zip` | Extract and run directly without installing |

### Verifying file integrity (SHA-256)
Every Release includes `SHA256SUMS.txt`. To verify your download in PowerShell:

```powershell
Get-FileHash .\NetoRGB-Setup-10.2.0-x64.exe -Algorithm SHA256
```

Compare the output hash with the value listed in `SHA256SUMS.txt`. The v10.2.0 hashes are:

| File | SHA-256 |
| :--- | :--- |
| `NetoRGB-Setup-10.2.0-x64.exe` | `82a22e1f80c12a2f3fc8d11d44e5fee374b702b416d9a4f588c14e20881eb2a6` |
| `NetoRGB-10.2.0-Portatil-x64.zip` | `bc6bd1e3711b469adaa13f020fa564af2aeb5594f32fd5f0a8b0e85287f9be27` |

> **Windows SmartScreen & Smart App Control notice:** download NetoRGB only from the official **[Releases](../../releases/latest)** page and verify the **SHA-256** hash before running. Because NetoRGB is a free independent app without a paid code-signing certificate, Windows may show *"Windows protected your PC"* — once you've confirmed the file came from the official Releases page and the SHA-256 matches, you can click **More info** → **Run anyway**. On Windows 11 PCs with **Smart App Control** enabled in Enforcement mode, Windows may block apps without a paid certificate completely.

---

## 🚀 How to use

> **Close other RGB apps before opening NetoRGB.** Two apps sending colors at the same time make the LEDs flicker or go back to another color. Close iCUE, Armoury Crate, SignalRGB, MSI Center, RGB Fusion, Razer Synapse, G HUB, NGENUITY and similar apps. NetoRGB warns you if it finds one running.
>
> **Using RGB RAM?** HWiNFO, AIDA64, FanControl and CPU-Z also get in the way. NetoRGB pauses only the RAM and resumes when you close them.

### Option 1: Installer (`.exe`)
1. Download `NetoRGB-Setup-10.2.0-x64.exe` from **[Releases](../../releases/latest)**.
2. Run the installer and follow the on-screen steps.
3. Open **NetoRGB** from the Start Menu or Desktop shortcut and wait a few seconds — bundled OpenRGB starts automatically and detects your devices.

### Option 2: Portable (`.zip`)
1. Download `NetoRGB-10.2.0-Portatil-x64.zip` from the official **[Releases](../../releases/latest)** page.
2. Verify the **SHA-256** hash of the downloaded file (against the table above or `SHA256SUMS.txt`).
3. If Windows blocks the downloaded ZIP, right-click it → **Properties** → check **Unblock** → **OK**.
4. Extract all files to a regular folder (e.g. `Documents` or `Desktop`) and open `NetoRGB9.exe` *(do not run it from inside the ZIP without extracting first)*.

---

## ❓ FAQ

<details>
<summary><b>Does NetoRGB connect to the internet?</b></summary>

RGB lighting control works 100% offline. NetoRGB only accesses the internet in three cases:
1. **Built-in updater (on by default):** checks for a new version once a day. To turn it off: **Settings › Advanced options & diagnostics › Check for updates once a day**. It only queries `netoappsbr.github.io/NetoRGB`, verifies an RSA-3072 signature, and only downloads from GitHub after your confirmation.
2. **Alexa voice control (optional, off by default):** if you enable Alexa in **Settings**, the app connects to **Sinric Pro** (subject to Sinric Pro's terms). Your credentials stay encrypted locally on your PC via Windows DPAPI.
3. **RGB RAM activation (optional):** if you choose to enable RGB RAM support, the installer downloads the official **PawnIO** driver with SHA-256 verification.

</details>

<details>
<summary><b>My USB peripherals showed up, but my RGB RAM did not (What is PawnIO?)</b></summary>

NetoRGB runs as a standard user to control USB peripherals and USB ARGB motherboards. The installer and the optional RGB RAM memory control activation (which installs the PawnIO driver and creates the Windows scheduled task) request administrator authorization (UAC).

Controlling **RGB RAM** requires access to the motherboard's internal `SMBus/I2C` bus. **PawnIO** is an open-source, signed kernel driver used by OpenRGB to safely communicate with RGB RAM modules. **It is 100% optional**:
- **Via the installer:** check **"RAM and legacy motherboards (advanced) — installs PawnIO driver"** during installation. It is unchecked by default. The installer downloads official PawnIO (verifying SHA-256) and creates a Windows scheduled task automatically.
- **After installation:** you can also enable or pause RGB RAM support anytime from inside the app.
- **When updating:** if you already used RGB RAM and leave that option unchecked, RAM control is paused. Click **Enable RGB RAM** on the main window to turn it back on.
- **Portable version (`.zip`):** does not install drivers or enable RGB RAM on its own. If you use RGB RAM, prefer the `.exe` installer.

</details>

<details>
<summary><b>What changes with DDR5 memory?</b></summary>

With RGB RAM enabled on DDR5, OpenRGB stays in the background after you close NetoRGB. This is intentional: it avoids freezes during a new detection. If it is closed, RAM control only comes back after a full shutdown (hold Shift while clicking Shut down) and turning the PC on again. Your other devices keep working.

I have not been able to test on a DDR5 PC yet. If you use DDR5, tell me how it went in **[Report a problem or suggestion](../../issues/new/choose)**, even if everything worked.

</details>

<details>
<summary><b>How do I set up Alexa voice control?</b></summary>

It is optional and free. NetoRGB uses the **Sinric Pro** service as a bridge between Alexa and your PC:

1. Create a free account at [sinric.pro](https://sinric.pro).
2. In the Sinric Pro dashboard, under **Devices**, add a **Smart Light Bulb** device named **NetoRGB**. Copy its **DeviceId**.
3. Under **Credentials**, copy your **AppKey** and **AppSecret**.
4. In NetoRGB, open **Settings**, turn on **"Voice control (Alexa)"**, click **"Configure…"**, paste the three keys, click **Test connection** and then **Save**.
5. In the Alexa app, enable the **Sinric Pro** skill, sign in with the same account and discover devices. Done: *"Alexa, turn on NetoRGB"*, *"Alexa, set NetoRGB to blue"*, *"Alexa, set NetoRGB to 50 percent"*.

Your keys are encrypted by Windows (DPAPI) on your PC only and are never shown again. **Never share your AppKey, AppSecret or DeviceId**, not even in GitHub Issues.

</details>

<details>
<summary><b>Why not just use OpenRGB?</b></summary>

OpenRGB is great, and it does most of the hardware talking under NetoRGB. The difference is how you use it: NetoRGB bundles OpenRGB 1.1 and starts it on its own in the background, with a simpler screen, 23 ready-made effects with 2nd color support, profiles, optional Alexa voice control, a tray shortcut to turn LEDs off or restore them, and a warning when another RGB app is running.

If you like to fine-tune everything, OpenRGB alone may suit you better. If you just want to open it and go, that is what NetoRGB is for.

</details>

<details>
<summary><b>LEDs are flickering or not following the selected colors</b></summary>

Other RGB control software (such as **iCUE**, **Armoury Crate**, **SignalRGB**, **MSI Center**, **RGB Fusion**, **Razer Synapse**, **G HUB**, **NGENUITY**, etc.) can conflict with lighting control. NetoRGB automatically warns you on startup when it detects any of them running — close them before using NetoRGB.

</details>

<details>
<summary><b>How do I report a bug or security issue?</b></summary>

1. Right-click the **NetoRGB** icon in the Windows system tray (near the clock).
2. Click **Test report & feedback…**
3. Save the report and attach it using **[Report a problem or suggestion](../../issues/new/choose)**. The form shows where to paste the report.
4. For security vulnerabilities, please see [`SECURITY.md`](SECURITY.md).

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

## 📄 License, Disclaimer & Credits

- **Disclaimer:** NetoRGB interacts with PC hardware and is provided **"as is", without warranty of any kind, at your own risk**.
- **Non-affiliation:** NetoRGB is an independent project and is **not affiliated with, sponsored by, or endorsed by** HyperX, XPG, Galax, Delux, Amazon/Alexa, Sinric Pro, PawnIO, or OpenRGB.
- **NetoRGB License:** see [`LICENSE`](LICENSE).
- **OpenRGB 1.1:** this package bundles unmodified official portable **OpenRGB 1.1** in the `openrgb\` subfolder, launched as a separate process and accessed solely over local TCP (`127.0.0.1:6742`). Licensed under **GPL-2.0** (see `openrgb\LICENSE` and `openrgb\LEIA-ME-OPENRGB.txt` inside the package).
- **OpenRGB 1.1 Source Code:** available for direct download in our **[Releases](../../releases/latest)** assets alongside the app files, as well as in the [official OpenRGB repository](https://gitlab.com/CalcProgrammer1/OpenRGB).
