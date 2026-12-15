# Anyka AK3918EV330 (`WZ132-IPC`) — Stock & Local RTSP Firmware (No Tuya Cloud)

[🇵🇱 Wersja polska](#-wersja-polska) | [🇬🇧 English version](#-english-version)

---

## 🇵🇱 Wersja polska

Repozytorium zawiera **oczyszczony oryginalny wsad pamięci SPI NOR Flash (8 MiB)** oraz **zmodyfikowany wsad do pracy wyłącznie lokalnej (RTSP/RTP bez chmury Tuya)** dla obrotowej kamery IP Wi-Fi 1080p opartej o układ **Anyka AK3918EV330** (`WZ132-IPC` / OEM Powell / BWL).

> **Prywatność:** oba obrazy `.bin` zostały przed publikacją w pełni oczyszczone — odbudowano czystą partycję JFFS2 `CONFIG` bez prywatnych haseł Wi-Fi, bez domeny lokalnej i bez unikalnych kluczy licencyjnych Tuya (`tuya.bin`, `tuya_user.db`, `tuya_enckey.db`).

### Obsługiwany sprzęt

| Element | Specyfikacja |
| :--- | :--- |
| **Model / OEM** | `WZ132-IPC` (OEM Powell / BWL, SDK `V330 / 200wan_HT_YAO`) |
| **SoC** | **Anyka AK3918EV330** (ARM926EJ-S, 64 MiB RAM) |
| **Pamięć Flash** | **Winbond W25Q64** (8 MiB / 64 Mbit SPI NOR, JEDEC `0xEF4017`) |
| **Matryca** | **MIS2006** (2 MP, 1920×1080, MIPI 2-lane, I2C0 `0x30`) |
| **Wi-Fi** | **Realtek RTL8188FTV** (USB, 2.4 GHz b/g/n) |
| **Silniki PTZ** | 2× `HZF-24BYJ48` (`motor0`: 2500 kroków, `motor1`: 600 kroków) |
| **Bootloader / Kernel** | `U-Boot 2013.10.0-V3.1.28` / `Linux 4.4.192V2.1` |
| **UART** | `ttySAK0`, `115200 8N1` |

### Zawartość repozytorium

- **`firmware/stock_sanitized_w25q64.bin`** — oryginalny wsad 8 MiB z wyczyszczoną fabryczną partycją `CONFIG` (JFFS2).
  - SHA-256: `c75ee4973ccdff5a2af996c456c1552c856e5ec43383987ed8106e986f95d804`
- **`firmware/local_rtsp_no_tuya_w25q64.bin`** — zmodyfikowany wsad 8 MiB **bez chmury Tuya**:
  - SHA-256: `69d8acf0e4b879c1f35461857b9cf3d154b580175ea69521766bcae2dc7fd078`
  - nie uruchamia `anyka_ipc` (brak komunikacji z chmurą Tuya),
  - uruchamia wbudowany lokalny serwer **RTSP/RTP (port 554)** + automatyczny filtr IR-cut (dzień/noc),
  - ustawia konto systemowe **`root`** z hasłem **`admin123`** (działają **FTP port 21** i **Telnet port 23** — zalecana zmiana hasła po pierwszym uruchomieniu poleceniem `passwd`),
  - obsługuje konfigurację Wi-Fi przez plik `wifi.txt` na karcie microSD lub bezpośrednio w `/etc/config/anyka_cfg.ini` przez FTP.
- **`sd_card/Ageing/`** — alternatywna metoda bez lutowania i bez programatora (dla kamer z oryginalnym wsadem): kopiujesz folder `Ageing` na kartę microSD (FAT32), uzupełniasz `Ageing/config.txt` i uruchamiasz kamerę.
- **`sd_card/wifi.txt.example`** — przykładowy plik konfiguracji Wi-Fi dla zmodyfikowanego wsadu `local_rtsp_no_tuya_w25q64.bin`.
- **`hardware/ak3918ev330_wz132.dts`** — zdekompilowane drzewo urządzeń (Device Tree) z pełną mapą pinów GPIO.

### Układ partycji Flash (`mtdparts`)

```text
spi0.0:200K@0x0(UBOOT),4K@0x32000(ENV),4K@0x33000(ENVBK),48K@0x34000(DTB),
1600K@0x40000(KERNEL),1960K@0x1D0000(ROOTFS),300K@0x3BA000(CONFIG),4076K@0x405000(APP)
```

### Jak wgrać i skonfigurować `local_rtsp_no_tuya_w25q64.bin`

1. **Zrób kopię zapasową oryginalnego wsadu** ze swojej kości W25Q64 (zawiera unikalną licencję Tuya Twojej kamery).
2. Wgraj `firmware/local_rtsp_no_tuya_w25q64.bin` na pamięć SPI NOR **W25Q64** (np. programatorem CH341A + AsProgrammer / NeoProgrammer) i zweryfikuj zapis (**Verify**).
3. Na karcie microSD (FAT32) utwórz w głównym katalogu plik **`wifi.txt`** na wzór `sd_card/wifi.txt.example`:
   ```ini
   WIFI_SSID=NazwaTwojegoWiFi
   WIFI_PASS=HasloTwojegoWiFi
   ```
4. Włóż kartę microSD do kamery i podłącz zasilanie — kamera zapisze dane Wi-Fi w `/etc/config/anyka_cfg.ini` (przy kolejnych uruchomieniach karta nie jest już potrzebna) i połączy się z siecią.
5. Otwórz podgląd na żywo np. w **VLC**, **Home Assistant**, **Frigate**, **go2rtc** lub rejestratorze **NVR**:
   - **Strumień główny (1080p H.264):** `rtsp://<IP_KAMERY>:554/main_ch`
   - **Strumień pomocniczy (360p H.264):** `rtsp://<IP_KAMERY>:554/sub_ch`
6. Dostęp serwisowy:
   - **FTP (port 21) / Telnet (port 23):** login `root`, hasło `admin123` *(zmień je po zalogowaniu poleceniem `passwd`)*.

### Znane ograniczenia

- Oryginalny zestaw bibliotek tego firmware (`libak_rtsp.so`) przesyła przez RTSP **sam obraz H.264** (bez ścieżki audio).
- W tym firmware **nie ma wbudowanego serwera ONVIF** — kamerę dodaje się ręcznie po adresie RTSP.

---

## 🇬🇧 English version

This repository provides a **sanitized stock 8 MiB SPI NOR flash dump** and a **modified local-only RTSP firmware (no Tuya cloud)** for the **Anyka AK3918EV330** (`WZ132-IPC` / OEM Powell / BWL) 1080p Wi-Fi PTZ IP camera.

> **Privacy note:** Both `.bin` images have been fully sanitized before publication — the JFFS2 `CONFIG` partition was rebuilt from scratch with clean factory defaults, containing **no personal Wi-Fi credentials, no local domain, and no device-specific Tuya credentials** (`tuya.bin`, `tuya_user.db`, `tuya_enckey.db` removed).

### Hardware Specifications

| Component | Details |
| :--- | :--- |
| **Model / OEM** | `WZ132-IPC` (OEM Powell / BWL, SDK `V330 / 200wan_HT_YAO`) |
| **SoC** | **Anyka AK3918EV330** (ARM926EJ-S, 64 MiB RAM) |
| **SPI NOR Flash** | **Winbond W25Q64** (8 MiB / 64 Mbit, JEDEC `0xEF4017`) |
| **Image Sensor** | **MIS2006** (2 MP, 1920×1080, MIPI 2-lane, I2C0 `0x30`) |
| **Wi-Fi Module** | **Realtek RTL8188FTV** (USB, 2.4 GHz b/g/n) |
| **PTZ Motors** | 2× `HZF-24BYJ48` (`motor0`: 2500 steps, `motor1`: 600 steps) |
| **Bootloader / Kernel** | `U-Boot 2013.10.0-V3.1.28` / `Linux 4.4.192V2.1` |
| **UART Console** | `ttySAK0`, `115200 8N1` |

### Repository Contents

- **`firmware/stock_sanitized_w25q64.bin`** — clean 8 MiB stock dump with freshly rebuilt sanitized JFFS2 `CONFIG` partition.
  - SHA-256: `c75ee4973ccdff5a2af996c456c1552c856e5ec43383987ed8106e986f95d804`
- **`firmware/local_rtsp_no_tuya_w25q64.bin`** — modified 8 MiB **cloud-free local RTSP firmware**:
  - SHA-256: `69d8acf0e4b879c1f35461857b9cf3d154b580175ea69521766bcae2dc7fd078`
  - disables `anyka_ipc` completely (zero Tuya cloud / MQTT / P2P traffic),
  - launches the built-in native **RTSP/RTP server (port 554)** with automatic Day/Night IR-cut switching,
  - sets **`root`** password to **`admin123`** for **FTP (port 21)** and **Telnet (port 23)** *(change it after first login via `passwd`)*,
  - loads Wi-Fi credentials from `/etc/config/anyka_cfg.ini` and supports one-time provisioning from `/mnt/wifi.txt` on a FAT32 microSD card.
- **`sd_card/Ageing/`** — non-invasive SD card method (no soldering / no SPI programmer) for cameras running stock firmware: copy `Ageing/` to the root of a FAT32 microSD card and edit `Ageing/config.txt`.
- **`sd_card/wifi.txt.example`** — example Wi-Fi provisioning file for `local_rtsp_no_tuya_w25q64.bin`.
- **`hardware/ak3918ev330_wz132.dts`** — decompiled Device Tree Source with full GPIO/peripheral pinout.

### Flash Partition Layout (`mtdparts`)

```text
spi0.0:200K@0x0(UBOOT),4K@0x32000(ENV),4K@0x33000(ENVBK),48K@0x34000(DTB),
1600K@0x40000(KERNEL),1960K@0x1D0000(ROOTFS),300K@0x3BA000(CONFIG),4076K@0x405000(APP)
```

### Flashing & Setup (`local_rtsp_no_tuya_w25q64.bin`)

1. **Always back up your original W25Q64 dump first** (it holds your unit's unique Tuya license).
2. Flash `firmware/local_rtsp_no_tuya_w25q64.bin` to the **Winbond W25Q64** chip (e.g. CH341A + AsProgrammer / NeoProgrammer) and enable **Verify**.
3. Create a **`wifi.txt`** file in the root of a FAT32 microSD card (based on `sd_card/wifi.txt.example`):
   ```ini
   WIFI_SSID=YourWiFiSSID
   WIFI_PASS=YourWiFiPassword
   ```
4. Insert the microSD card and power on the camera. On boot, credentials are saved persistently into `/etc/config/anyka_cfg.ini` (the SD card is no longer required afterwards) and the camera joins your Wi-Fi.
5. Open the live stream in **VLC**, **Home Assistant**, **Frigate**, **go2rtc**, or any **NVR**:
   - **Main stream (1080p H.264):** `rtsp://<CAMERA_IP>:554/main_ch`
   - **Sub stream (360p H.264):** `rtsp://<CAMERA_IP>:554/sub_ch`
6. Management access:
   - **FTP (port 21) / Telnet (port 23):** username `root`, password `admin123` *(change it via `passwd` after login)*.

### Known Limitations

- The built-in `libak_rtsp.so` streams **H.264 video only** (no audio track in RTSP SDP).
- There is **no ONVIF server** in this firmware — add the camera manually via its RTSP URL.

### Disclaimer

Use at your own risk. Always keep a verified backup of your original SPI flash dump before flashing.
