<p align="center">
  <img src="img/portada/arranque.gif" width="720" alt="Home boot animation">
</p>

<p align="center">
  <b>Android 15 for the Askey RG3205W</b><br>
  A second life for your home screen: clean, encrypted and ready in a few minutes.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-15-E0A85A?style=flat-square&labelColor=1B1A18&logo=android&logoColor=E0A85A" alt="Android 15">
  <img src="https://img.shields.io/badge/LineageOS-22.2-E0A85A?style=flat-square&labelColor=1B1A18&logo=lineageos&logoColor=E0A85A" alt="LineageOS 22.2">
  <img src="https://img.shields.io/badge/kernel-4.9-E0A85A?style=flat-square&labelColor=1B1A18&logo=linux&logoColor=E0A85A" alt="Kernel 4.9">
  <img src="https://img.shields.io/badge/license-Apache--2.0-E0A85A?style=flat-square&labelColor=1B1A18" alt="License Apache-2.0">
  <a href="https://github.com/daniel1286/home-rom-rg3205w/releases/latest"><img src="https://img.shields.io/github/v/release/daniel1286/home-rom-rg3205w?label=version&cacheSeconds=3600&style=flat-square&labelColor=1B1A18&color=E0A85A" alt="Version"></a>
</p>

<p align="center">
  <a href="https://github.com/daniel1286/home-rom-rg3205w/releases/latest"><b>Download</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/daniel1286/home-instalador-rg3205w/releases/latest/download/Instalar-Home.exe"><b>Windows installer</b></a>
  &nbsp;·&nbsp;
  <a href="https://daniel1286.github.io/home-rom-rg3205w/"><b>Try the demo</b></a>
  &nbsp;·&nbsp;
  <a href="#whats-inside"><b>What's inside</b></a>
  &nbsp;·&nbsp;
  <a href="guias/INSTALL.md"><b>Installation guide</b></a>
  &nbsp;·&nbsp;
  <a href="#technical-details"><b>Technical details</b></a>
  &nbsp;·&nbsp;
  <a href="README.md"><b>Español</b></a>
</p>

<br>

> [!NOTE]
> **2.1.1 is out.** If you're on 2.1, it arrives from the Updates app without wiping anything. To install from scratch, download it from **[Releases](https://github.com/daniel1286/home-rom-rg3205w/releases/latest)** and follow the [install guide](guias/INSTALL.md), or get **[Instalar-Home.exe](https://github.com/daniel1286/home-instalador-rg3205w/releases/latest/download/Instalar-Home.exe)**, which downloads and installs it with a window, no console. To hear about new versions, click **Watch → Custom → Releases** at the top right.

## What's new in Home 2.1.1

A polish release on top of 2.1, so everything runs smoother. If you're on 2.1, it arrives from the Updates app without wiping anything, and only about 39 MB is downloaded.

- **Smoother.** The screen speeds up the processor right when it's needed: when you touch it, scroll and open an app. In our tests, Settings opens 14% faster and stutter while scrolling drops from 3% to under 1%.
- **The voice assistant, as a banner.** When you say the wake word, a window no longer covers everything: a banner appears at the bottom and your dashboard stays in view.
- **A seamless screensaver ticker.** The weather, headlines and notices scroll one after another, like a news ticker, with the full width for the text.
- **Steadier Wi-Fi.** Cast no longer scans the Wi-Fi every second to be found, and antenna settings that weren't being applied now are.
- **Safer Cast.** What arrives from the iPhone, iPad and Mac is handled in a separate app with no special permissions.
- **After updating, «All done» and what's new.** After installing a version you see «All done» and, from there, the what's-new screen to set up what it brings.
- **And also:** predictive back in every Home app, the licences of third-party apps in Settings > Legal information, and many small fixes.

## What's new in Home 2.1

If you're on 2.0, it arrives from the Updates app without wiping anything, and only what changed is downloaded.

- **Screensaver, a new Home app.** When you're not using the screen, it shows what matters at a glance: the time and weather over backgrounds that change on their own with the date, time of day and weather, and a ticker with headlines and alerts, at the size you choose. When it matters, a full-screen alert appears: the alarm clock, rain on its way, a plane flying nearby or the hourly news bulletin. No accounts or keys: weather comes from Open-Meteo, flights from open ADS-B data and news from the RSS feeds you pick.
- **Cast.** Send the picture and sound from an iPhone, a Mac, Windows (Win + K) or Android to the screen, plus photos, videos and music. You choose who can send.
- **Offline voice** (optional). Dictate with the keyboard mic and ask for alarms, timers, the weather or to open an app. Your language's model is downloaded once and then everything happens on the screen.
- **Web panel** (optional, off by default). Control the screen from your phone's or computer's browser, only inside your home, over HTTPS and pairing each browser with a code.
- **Help app.** The Home manual on the screen, in six languages, and from there you can report a problem and see the reply. If you don't want it, uninstall it like any other app.
- **Monitor app** (optional). CPU, memory, temperatures and network, live.
- **Home apps update themselves**, without restarting and without waiting for another Home version.
- **Text size** for every Home app, and **gestures or the classic three buttons**, your choice.
- **Bluetooth fixed.** Speakers and headphones stay connected and play, keyboards and controllers work, and you can turn it off and on without restarting.
- **Much smaller updates.** Instead of the whole system (over 1 GB), only what changed since your version is downloaded. And if something breaks, Updates can reinstall the full system without wiping your data.
- **Help improve Home** (optional and off by default). If you turn it on, it reports once a day how the screen is doing and whether updates go well, with nothing that says who you are. [Exactly what is sent](docs/estadisticas.md) (in Spanish).

Screensaver, in design images:

<table>
  <tr>
    <td width="50%"><img src="img/salvapantallas/01_reposo.jpg" alt="The screensaver: time, weather, next alarm and headlines"></td>
    <td width="50%"><img src="img/salvapantallas/02_lluvia.jpg" alt="Rain alert: the radar on the map, with rain heading for home"></td>
  </tr>
  <tr>
    <td align="center"><sub>The screensaver: time, weather, next alarm and headlines</sub></td>
    <td align="center"><sub>Rain alert: the radar on the map, with rain heading for home</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="img/salvapantallas/03_vuelo.jpg" alt="Alert for a plane flying nearby: its route on the map and its details"></td>
    <td width="50%"><img src="img/salvapantallas/04_noticias.jpg" alt="Hourly news bulletin, one headline at a time"></td>
  </tr>
  <tr>
    <td align="center"><sub>Alert for a plane flying nearby: its route on the map and its details</sub></td>
    <td align="center"><sub>Hourly news bulletin, one headline at a time</sub></td>
  </tr>
</table>

And its settings, with a section for each thing:

<table>
  <tr>
    <td width="50%"><img src="img/salvapantallas/05_inicio.png" alt="Home: what it shows, your city and what happens when you stop using the screen"></td>
    <td width="50%"><img src="img/salvapantallas/06_pantalla.png" alt="Display: the ticker, the clock and eleven designs to choose from"></td>
  </tr>
  <tr>
    <td align="center"><sub>Home: what it shows, your city and what happens when you stop using the screen</sub></td>
    <td align="center"><sub>Display: the ticker, the clock and eleven designs to choose from</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="img/salvapantallas/07_fondo.png" alt="Background: automatic by holiday, weather and time of day, or the one you pick, and the fireplace"></td>
    <td width="50%"><img src="img/salvapantallas/08_despertador.png" alt="Alarm: the time, the days, a volume that rises gradually and how long snooze lasts"></td>
  </tr>
  <tr>
    <td align="center"><sub>Background: automatic by holiday, weather and time of day, or the one you pick, and the fireplace</sub></td>
    <td align="center"><sub>Alarm: the time, the days, a volume that rises gradually and how long snooze lasts</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="img/salvapantallas/09_lluvia_vuelos.png" alt="Rain and flights: how close they alert you and how long they stay on screen"></td>
    <td width="50%"><img src="img/salvapantallas/10_noticias.png" alt="News and alerts: the hourly bulletin, where it's from, what it covers and which outlets"></td>
  </tr>
  <tr>
    <td align="center"><sub>Rain and flights: how close they alert you and how long they stay on screen</sub></td>
    <td align="center"><sub>News and alerts: the hourly bulletin, where it's from, what it covers and which outlets</sub></td>
  </tr>
</table>

## What is Home

The Askey RG3205W has more hardware than its software lets on: an eight-core Snapdragon 625, an 8-inch screen, two speakers and four microphones. The stock software stopped at Android 8.1, with a 32-bit kernel, the October 2021 security patch and the carrier's apps.

Home is Android 15 built from LineageOS source for this device only. It isn't a ROM from another phone squeezed onto this one: the kernel, drivers and device tree are written or adapted for the RG3205W, and nothing is installed that you didn't choose.

The first time you turn it on, a setup wizard asks what you want it for and gets it ready in a few minutes:

- **Home Assistant panel**, on the wall or the kitchen counter, always on and full screen.
- **Home speaker**, playing in sync with the rest of your speakers through Snapcast.
- **8-inch tablet**, with the apps you install from Aurora Store or F-Droid.

| | Stock software | Home 2.1 |
|---|---|---|
| Android | 8.1 | 15 (LineageOS 22.2) |
| Kernel | 3.18, 32-bit | 4.9, 64-bit |
| Security patch | October 2021 | October 2026 |
| Preinstalled apps | The carrier's | Only the ones you pick |

The setup wizard speaks Spanish, English, Catalan, Galician, Basque and Portuguese. The screenshots below are in Spanish.

## What's inside

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Real Android 15</h3>
      Built for this device and in landscape, like an 8-inch tablet. Wi-Fi, Bluetooth, speakers, microphones and camera all work.
    </td>
    <td width="50%" valign="top">
      <h3>Ready in minutes</h3>
      A setup wizard on first boot that only asks what it needs. In Spanish, English, Catalan, Galician, Basque and Portuguese.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>Home Assistant panel</h3>
      If you pick it, it installs Fully Kiosk from its official website and opens your dashboard full screen every time it starts.
    </td>
    <td valign="top">
      <h3>A speaker for your home</h3>
      With Snapcast it plays in sync with the rest of your speakers. And with droidVNC-NG you can control it from your PC. Both are optional.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>Your apps, no Google account</h3>
      Aurora Store for Google Play apps and F-Droid for free software. The apps it comes with update from there like any other.
    </td>
    <td valign="top">
      <h3>Updates itself</h3>
      When I publish a new version here, the Updates app lets you know and you choose when to install it. It only downloads what changed, and the Home apps update themselves. It keeps your data and apps, picks up where it left off if Wi-Fi drops, and only accepts updates signed by me.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>Your data, encrypted</h3>
      If someone takes the device, they can't read what's stored on it. SELinux is enforcing and it has the October 2026 security patch.
    </td>
    <td valign="top">
      <h3>Nothing watching you</h3>
      No carrier apps and no telemetry. On its own it only asks the Home server whether there are updates, and that only counts how many screens are on each version, with no identifier or IP. "Help improve Home" is optional and off (<a href="docs/estadisticas.md">what is sent</a>, in Spanish). And Magisk root for whoever wants it.
    </td>
  </tr>
</table>

## Screenshots

### Boot

First the splash screen, and then, while Android loads, the boot animation you see at the top.

<p align="center">
  <img src="img/arranque/splash.png" width="640" alt="Home splash screen">
</p>

### Setup wizard

Language, time zone, Wi-Fi, device name, which apps you want, display and privacy. The Home Assistant and speaker steps only show up if you choose them.

<p align="center">
  <a href="https://daniel1286.github.io/home-rom-rg3205w/">
    <img src="img/portada/asistente.gif" width="720" alt="Walkthrough of the setup wizard">
  </a>
  <br><br>
  <a href="https://daniel1286.github.io/home-rom-rg3205w/"><img src="https://img.shields.io/badge/%E2%96%B6%20%20Try%20the%20demo%20in%20your%20browser-E0A85A?style=for-the-badge&labelColor=1B1A18" alt="Try the demo in your browser"></a>
  <br>
  <sub>It opens the full boot and setup wizard: tap the screen as if it were the device.</sub>
</p>

<table>
  <tr>
    <td width="33%"><img src="img/asistente/01_bienvenida.png" alt="Welcome"></td>
    <td width="33%"><img src="img/asistente/02_region.png" alt="Region and time"></td>
    <td width="33%"><img src="img/asistente/05_apps.png" alt="Apps"></td>
  </tr>
  <tr>
    <td align="center"><sub>Welcome and language</sub></td>
    <td align="center"><sub>Region and time</sub></td>
    <td align="center"><sub>Choosing apps</sub></td>
  </tr>
  <tr>
    <td><img src="img/asistente/06_home_assistant.png" alt="Home Assistant"></td>
    <td><img src="img/asistente/07_altavoz.png" alt="Speaker"></td>
    <td><img src="img/asistente/11_resumen.png" alt="Summary"></td>
  </tr>
  <tr>
    <td align="center"><sub>Home Assistant panel</sub></td>
    <td align="center"><sub>Home speaker</sub></td>
    <td align="center"><sub>Summary before applying</sub></td>
  </tr>
</table>

### Updates

The Updates app checks this repository's releases for a new version, shows you what's in it and downloads it whenever you want. Before downloading all of it, it checks the signature, that it is newer and the size, and turns down anything that doesn't match. To install it, the device restarts into TWRP, which shows the progress, and comes back to Home on its own.

<table>
  <tr>
    <td width="50%"><img src="img/actualizaciones/01_al_dia.png" alt="Up to date"></td>
    <td width="50%"><img src="img/actualizaciones/02_novedades.png" alt="A new version, with what's new"></td>
  </tr>
  <tr>
    <td align="center"><sub>Up to date</sub></td>
    <td align="center"><sub>A new version, with what's new</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="img/actualizaciones/03_descargando.png" alt="Downloading, with time left"></td>
    <td width="50%"><img src="img/actualizaciones/04_twrp.png" alt="TWRP installing it"></td>
  </tr>
  <tr>
    <td align="center"><sub>Downloading, with time left</sub></td>
    <td align="center"><sub>TWRP installing it</sub></td>
  </tr>
</table>

### Wallpapers

<table>
  <tr>
    <td width="25%"><img src="img/fondos/plataforma.png" alt="Plataforma"></td>
    <td width="25%"><img src="img/fondos/rejilla.png" alt="Rejilla"></td>
    <td width="25%"><img src="img/fondos/polvo.png" alt="Polvo de luz"></td>
    <td width="25%"><img src="img/fondos/claro.png" alt="Claro"></td>
  </tr>
  <tr>
    <td align="center"><sub>Plataforma (default)</sub></td>
    <td align="center"><sub>Rejilla</sub></td>
    <td align="center"><sub>Polvo de luz</sub></td>
    <td align="center"><sub>Claro</sub></td>
  </tr>
</table>

### Getting around

Home uses gestures, like today's phones: there are no Back, Home and Recents buttons on screen. If you prefer them, you can turn them on in Settings in a moment; the [guide](guias/INSTALL.md#getting-around-gestures) explains how.

<p align="center">
  <img src="img/guia/en/gestos.svg" width="720" alt="Android gestures: Back, Home and Recents">
</p>

## What you'll need

- An Askey RG3205W, Rev4 or Rev5.
- A PC running 64-bit Windows 10 or 11.
- A USB cable to connect it to the PC. The Rev5 also needs an adapter for the internal J4902 connector ([how to tell which one you have](guias/INSTALL.md#2-rev4-or-rev5-and-connecting-it-to-the-pc)).

## Installation

The **[installation guide](guias/INSTALL.md)** walks through everything step by step, with drawings, for people who have never installed a ROM.

On Windows, the easiest way is **[Instalar-Home.exe](https://github.com/daniel1286/home-instalador-rg3205w/releases/latest/download/Instalar-Home.exe)** (in Spanish for now): it downloads Home, fastboot and the USB driver, unlocks the bootloader and installs, all with a window and the guide inside. There's nothing to install, and its source code is in [home-instalador-rg3205w](https://github.com/daniel1286/home-instalador-rg3205w). If Windows says "Windows protected your PC", click **More info** and **Run anyway**.

In short:

1. Open the device to see whether it's a Rev4 or a Rev5, and connect it to the PC.
2. Install Google's USB drivers on Windows.
3. Get into fastboot mode with the buttons and unlock the bootloader if needed.
4. Run the installer that comes in the zip, or [Instalar-Home.exe](https://github.com/daniel1286/home-instalador-rg3205w/releases/latest/download/Instalar-Home.exe), which downloads Home by itself.
5. Reboot and follow the setup wizard.

> [!WARNING]
> Installing it wipes all data on the device. Modifying the software may void your warranty, so do it at your own risk.

## FAQ

**Do I need a Google account?**
No. Aurora Store downloads apps from Google Play without an account, and F-Droid has the free ones.

**Do updates wipe my data?**
No. Only the install from the PC wipes the device. Updates from the Updates app keep your apps, settings and data.

**How do I turn on ADB or root?**
In the setup wizard, under “Advanced options”. If you've already set it up, the [guide](guias/INSTALL.md#9-updates-adb-and-root) explains how to turn on ADB afterwards.

**Why don't the Back, Home and Recents buttons show up?**
Because Home uses Android's gesture navigation. If you prefer the buttons, go to **Settings → System → Gestures → System navigation** and choose **3-button navigation**. The gestures and how to switch are explained in the [guide](guias/INSTALL.md#getting-around-gestures).

**Can I go back to the stock software?**
Before installing, make the full EDL backup described in the [guide](guias/INSTALL.md#11-backup-and-rescue-over-edl). It's the only way to keep the stock software and your device's own data.

**Will it work on mine?**
Home is for the Askey RG3205W, Rev4 and Rev5. If something doesn't work, tell me in a test report.

## Already installed it?

Tell me how it went in a **[test report](https://github.com/daniel1286/home-rom-rg3205w/issues/new?template=informe_prueba.yml)**. It takes two minutes: your revision (Rev4 or Rev5), the Home version you installed, and what works and what doesn't. Every report tells me which devices Home runs well on and what I need to improve.

For questions, bugs or ideas, open an issue in **[Issues](https://github.com/daniel1286/home-rom-rg3205w/issues)**.

## Technical details

For anyone who wants to know what's under the hood.

<details>
<summary><b>Hardware and how Home uses it</b></summary>
<br>

| Component | Hardware | In Home |
|---|---|---|
| System | — | LineageOS 22.2 (Android 15) built from source, with its own device tree. Fully 64-bit; only the camera keeps 32-bit libraries |
| CPU | Snapdragon 625 (APQ8053), 8 × Cortex-A53 | Kernel 4.9 based on Qualcomm's source (CodeLinaro), up to date with Linux 4.9 stable |
| GPU | Adreno 506 | Qualcomm drivers and the CAF graphics HAL built from source. OpenGL ES 3.2 and Vulkan 1.1 |
| Display | 8", 1280 × 800, HX8394-D panel | Manufacturer panel timings in the device tree |
| Touch | Goodix GT9xx | Kernel driver adapted to the RG3205W pinout |
| Audio | WCD9335 codec, 2 speakers and 4 microphones | Qualcomm audio HAL built from source, with the manufacturer's calibration |
| Wi-Fi | QCA9379, 2.4 and 5 GHz | qcacld-2.0 built from source |
| Bluetooth | QCA9379 over UART | Linux driver (hci_qca) in the kernel and the AOSP Bluetooth HAL |
| Camera | OV2735 | Camera HAL built from source; the manufacturer's imaging service is the only 32-bit part |
| Brightness | Panel backlight | Own lights HAL |
| Power | Always plugged in, no battery | Own HAL: Android knows there's no battery and never warns about low battery |
| Temperature | CPU sensors | Own thermal HAL |
| Clock | No RTC battery | Own service that keeps the time across reboots |
| Protected content | — | Widevine L3 |

</details>

<details>
<summary><b>Security and updates</b></summary>
<br>

| | In Home |
|---|---|
| Build | `user`, the production build. Signed with my own keys, which are never published |
| SELinux | Enforcing, with rules written for this hardware |
| Security patch | October 2026 |
| Data | File-based encryption (FBE) |
| Updates | Its own app, Updates, which checks this repository's releases. It only installs packages signed by me and newer than the installed one; TWRP installs them without wiping data. It also opens from Settings |
| Root | Magisk is in the boot image, but root is off by default. You turn it on in the setup wizard, under “Advanced options” ([how](guias/INSTALL.md#9-updates-adb-and-root)) |
| Recovery | TWRP with the Home design, with its own screen for installing updates |
| Debugging | ADB off by default. You turn it on in the setup wizard or in developer options, over USB or Wi-Fi ([how](guias/INSTALL.md#9-updates-adb-and-root)) |

</details>

## Source code

Each release includes the kernel source (`Home-<version>-kernel-src.tar.gz`) and the recovery source (`Home-<version>-twrp-src.tar.gz`) that version was built from.

## Credits

Home wouldn't exist without the work of a lot of people:

- [LineageOS](https://lineageos.org), the base of the system.
- [Qualcomm CodeLinaro](https://git.codelinaro.org/clo/la) and [Linux](https://kernel.org), where the kernel comes from.
- [xiaomi-msm8953-devs](https://github.com/xiaomi-msm8953-devs/android_kernel_xiaomi_msm8953), which I used as a reference for the msm8953 kernel.
- [zry98/movistar-home-hacks](https://github.com/zry98/movistar-home-hacks), for documenting the hardware, the unlock and EDL mode.
- [TWRP](https://twrp.me), [Magisk](https://github.com/topjohnwu/Magisk), [Aurora Store](https://gitlab.com/AuroraOSS/AuroraStore), [F-Droid](https://f-droid.org), [Snapcast](https://github.com/badaix/snapdroid) and [droidVNC-NG](https://github.com/bk138/droidVNC-NG).

## License

Home's own code is released under the [Apache License 2.0](LICENSE). The kernel is GPL-2.0, like Linux, and TWRP and third-party apps keep their own licenses.

<br>

<p align="center">
  <sub>Home is an independent project, not affiliated with Askey or any carrier. All trademarks belong to their respective owners.</sub>
</p>
