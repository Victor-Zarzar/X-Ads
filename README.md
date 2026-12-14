<h1 align="center" id="header">
    XôAds (ESP32 Ad Blocker)
</h1>

<p align="center">
  <img src="https://img.shields.io/badge/ESP32-0F3D2E?style=for-the-badge&logo=espressif&logoColor=white" alt="ESP32">
  <img src="https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white" alt="Arduino">
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/DNS_over_HTTPS-FFB000?style=for-the-badge" alt="DNS over HTTPS">
</p>

<p align="center">
  <b>On your network, ads don't get in.</b><br>
  Whole-home ad and tracker blocking with parental controls,
  a web dashboard, and encrypted DNS, running on an ESP32.
</p>

---

<h2 id="table-of-contents">Table of Contents</h2>

- [Tech Stack](#stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [First-Time Setup](#setup)
- [Usage](#usage)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)
- [Credits](#credits)

---

<h2 id="stack">Tech Stack</h2>

<p>
<img src="https://github.com/tandpfun/skill-icons/blob/main/icons/Arduino.svg" width="48" title="Arduino">
<img src="https://github.com/tandpfun/skill-icons/blob/main/icons/CPP.svg" width="48" title="C++">
<img src="https://github.com/tandpfun/skill-icons/blob/main/icons/HTML.svg" width="48" title="HTML5">
<img src="https://github.com/tandpfun/skill-icons/blob/main/icons/CSS.svg" width="48" title="CSS">
<img src="https://github.com/tandpfun/skill-icons/blob/main/icons/JavaScript.svg" width="48" title="JavaScript">
</p>

### Features

- **DNS blocking**: hosts, AdGuard, or plain domain lists
- **Default lists**: AdGuard DNS Filter and URLHaus
- **Encrypted DNS**: DNS-over-HTTPS for upstream queries
- **Parental controls**: YouTube Restricted Mode, SafeSearch, categories, and schedules
- **Web dashboard**: identifies the devices on your network

---

<h2 id="prerequisites">Prerequisites</h2>

- An ESP32, ESP32-C3, S2, S3, or C6 board with at least 4 MB of flash
- A USB **data** cable
- A 2.4 GHz Wi-Fi network
- [arduino-cli](https://arduino.github.io/arduino-cli/) or [Arduino IDE 2](https://www.arduino.cc/en/software)

> ESP8266 and ESP32-H2 are not supported.

---

<h2 id="installation">Installation</h2>

### Option A: From the Browser

1. Open `https://YOUR-USERNAME.github.io/XoAds/` in Google Chrome or Microsoft Edge (desktop).
2. Connect the board, click install, and select the serial port.

### Option B: From the Terminal

#### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/XoAds
cd XoAds
```

#### 2. Open in your editor (example: Zed)

```bash
zed .
```

#### 3. Install ESP32 support

```bash
URL=https://espressif.github.io/arduino-esp32/package_esp32_index.json
arduino-cli core update-index --additional-urls $URL
arduino-cli core install esp32:esp32 --additional-urls $URL
```

#### 4. Compile and upload

Pick the FQBN for your board:

| Board    | FQBN                                                                     |
| -------- | ------------------------------------------------------------------------ |
| ESP32    | `esp32:esp32:esp32:FlashMode=dio,PartitionScheme=no_ota`                 |
| ESP32-C3 | `esp32:esp32:esp32c3:CDCOnBoot=cdc,FlashMode=dio,PartitionScheme=no_ota` |
| ESP32-S2 | `esp32:esp32:esp32s2:FlashMode=dio,PartitionScheme=no_ota`               |
| ESP32-S3 | `esp32:esp32:esp32s3:CDCOnBoot=cdc,FlashMode=dio,PartitionScheme=no_ota` |
| ESP32-C6 | `esp32:esp32:esp32c6:CDCOnBoot=cdc,FlashMode=dio,PartitionScheme=no_ota` |

```bash
FQBN="esp32:esp32:esp32c3:CDCOnBoot=cdc,FlashMode=dio,PartitionScheme=no_ota"
arduino-cli board list                      # find your port
arduino-cli compile --fqbn "$FQBN" .
arduino-cli upload -p YOUR_PORT --fqbn "$FQBN" .
```

---

<h2 id="setup">First-Time Setup</h2>

1. Connect your phone to the `XoAds-Setup` network and open `http://192.168.4.1`.
2. Create the admin username and password.
3. Select your Wi-Fi network and enable a static IP (example: `192.168.1.53`).
4. In your router, set that IP as the primary DNS, with no external secondary DNS.

---

<h2 id="usage">Usage</h2>

Open the dashboard at your static IP, for example `http://192.168.1.53`.

To view the board logs:

```bash
arduino-cli monitor -p YOUR_PORT -c baudrate=115200
```

### Building the Web Installer

On Windows, run `build-web-installer.bat`, push the files to GitHub, and enable **Settings → Pages** using the `main` branch and the `/docs` folder.

---

<h2 id="troubleshooting">Troubleshooting</h2>

| Problem                      | Solution                                                  |
| ---------------------------- | --------------------------------------------------------- |
| Serial port does not show up | Use a data cable and close the serial monitor             |
| Ads still appear             | Turn off Android Private DNS and the browser's Secure DNS |
| Forgot your password         | Hold the BOOT button for 5 seconds while the board is on  |

> DNS blocking does not remove most YouTube ads.

<!-- Once you have dashboard images, add a "Screenshots" section here. -->

---

<h2 id="contributing">Contributing</h2>

1. Fork the project
2. Create your feature branch
3. Commit your changes
4. Push the branch
5. Open a Pull Request

---

<h2 id="license">License</h2>

License to be determined, pending permission from the original project's author.

---

<h2 id="credits">Credits</h2>

- [DáUmBlock](https://github.com/celobytes/DaUmBlock) by celobytes: original project
- [Pi-hole](https://pi-hole.net/): inspiration
- AdGuard, URLHaus, and HaGeZi: blocklists
- Maintained by [@YOUR-USERNAME](https://github.com/YOUR-USERNAME)
