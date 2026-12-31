> Detailed description moved from the main page on 30 December 2026. See the [project page](../README.en.md) for the current version and download.

# LPG Interface

**Dual-channel ESP32 diagnostic interface with an integrated display, Bluetooth and Wi-Fi**

[Polski](OPIS_SZCZEGOLOWY.md) | English

<p align="center"><a href="../images/prototyp.jpg"><img src="../images/prototyp.jpg" width="100%" alt="Actual dual-channel ESP32 prototype and TFT display"></a></p>

*Photographs of the author’s actual prototype and display. Click to enlarge.*

## Installation and source code

[Installation guide PL / EN](../docs/INSTALACJA.md) • [Firmware releases](https://github.com/SQ2KRR/Interfejs-LPG-ESP32/releases)

The 0.17.1 source package with neutral brand labels is distributed in the repository root. Automated compilation starts when it is added. Check firmware releases for prebuilt BIN availability.

## Why this project?

The idea was to work with different LPG systems without building a separate interface for each one. I wanted a device that could be configured without an additional configuration app, with the option to connect two ECUs and run independent diagnostic sessions.

The device is a communication bridge, not a replacement for LPG service software. It transfers data between an ECU and compatible software on a computer or phone. It does not interpret fuel maps. All device settings are accessible from the front panel, with no account, cloud service or Internet connection required.

## Main features

- One or two independent UART channels, separate settings and counters; one client per channel.
- Bluetooth Classic SPP: two serial ports for compatible desktop clients or one selected channel for a phone.
- 2.4 GHz Wi-Fi: access point, router, phone hotspot and automatic mode.
- 34 factory profiles, 8 custom profile slots and a quick list of up to 16 profiles.
- Manual baud rate, serial framing and software RX/TX swapping.
- Colour TFT, rotary encoder with push switch, two channel buttons, green, amber and high-contrast themes.
- Local editing of network settings, Bluetooth name and PIN; CRC-protected NVS settings.
- Traffic, error and session counters, disconnect reasons, bridge and display timing measurements.

## Controls and display

| Single channel | Dual channel |
| --- | --- |
| <img src="../images/stag.jpg" width="320"> | <img src="../images/dwa-kanaly.jpg" width="320"> |
| Settings menu | Quick profile selection |
| <img src="../images/menu.jpg" width="320"> | <img src="../images/profile.jpg" width="320"> |

The ECU1 and ECU2 buttons open the corresponding profile list. Hold the encoder for four seconds to enter settings. When changing a profile during an active session, follow the session termination prompts. Changing the communication mode or channel count requires a restart.

## Connectivity

| Mode | Application |
| --- | --- |
| Bluetooth SPP | Compatible mobile apps and Windows COM ports |
| Wi-Fi AP | Direct connection without a router |
| Wi-Fi router / hotspot | Shared 2.4 GHz local network |
| Wi-Fi AUTO | Tries router, hotspot, then its own AP |

TCP ports: **5001** for ECU1 and **5002** for ECU2. The bridge uses raw TCP, not HTTP or RFC2217. Software requiring a COM port needs an external TCP-to-COM bridge. Two SPP services do not guarantee two sessions on a single phone. Bluetooth and Wi-Fi are alternative operating modes. TCP has no independent authentication; use trusted networks only.

## Profiles and compatibility

The catalogue includes STAG, KME, LPGTECH, BRC, AEB, KING, Vogels, OMVL, Zavoli, Bigas, Romano, Emer, Elpigaz, Landi, Lovato, Tartarini, Prins, AGIS, Optima, Alex, Zenit and EuropeGAS, among others.

| Profile | bit/s | Framing | Parameter status |
| --- | ---: | --- | --- |
| LPGTECH TECH-324 | 19200 | 8O1 | Verified |
| BRC Sequent 32 | 19200 | 8N1 | Verified, K-Line path |
| STAG 4 / 300 | 9600 | 8N1 | Technical sources |
| STAG Q / GoFast | 57600 | 8N1 | Technical sources |
| KME NEVO / PRO | 9600 | 8N1 | Technical sources |
| KME NEVO-SKY | 38400 | 8N1 | Experimental |
| AEB MP48 / KING MP32/MP48 / Vogels VGI MP48 | 9600 | 8N1 | Experimental, RX/TX swapped |

Verified parameters do not imply that every ECU function has been tested. See the manual for the complete catalogue and confidence levels. Profiles with unknown baud rates disable UART until explicitly configured. CAN/AFC 3.0 DI is not supported; the K-Line path is intended for BRC Sequent 32.

## Technical specifications

| Component | Specification |
| --- | --- |
| Microcontroller | ESP32-WROOM-32, 4 MB Flash |
| Display | ST7735, SPI, 160 × 128 px |
| ECU1 / ECU2 UART | RX/TX GPIO 26/27 and 16/17 |
| Baud rates | 1200–460800 bit/s, discrete settings |
| Framing | 7/8 data bits, N/E/O, 1/2 stop bits |
| USB diagnostics | 115200 8N1 |
| Logic | 3.3 V; appropriate electrical interface required |
| Build environment | PlatformIO, esp32dev |

<p align="center"><img src="../images/pomiary.jpg" width="320" alt="Diagnostic timing measurements"></p>

## Documentation and project status

[User manual (Polish, PDF, revision 1.1)](../docs/Instrukcja_PL.pdf) covers initial setup, menus, connectivity, profile catalogue, GPIO mapping, troubleshooting and a gallery of actual display screens.

This description covers firmware **0.17.1**. The documentation reports 580/580 passing computer-based tests for the patch; target compilation and comprehensive hardware testing of this version were not confirmed in the package. Photographs document the physical prototype. The public variant uses neutral brand labels instead of the logos shown in prototype photographs. Check the Installation section for source and build availability.

## Safety

An independent hobby project, not certified and with no guarantee of compatibility with every ECU. Verify the pinout, voltage levels and electrical interface before connecting. Never apply 12 V to ESP32 GPIO. K-Line requires a suitable transceiver. Start with read-only diagnostics and do not configure the device while driving. Use at your own risk.

Manufacturer names and logos are used for profile identification only. This is not an official product of those companies.

## Enclosure

[3MF files and FreeCAD cover source](../hardware/3d/README.md).

## Licencja / License

Własny kod i dokumentacja projektu: [MIT](../LICENSE). Zewnętrzne biblioteki i materiały zachowują własne licencje. / Original project code and documentation: MIT; third-party libraries and materials retain their own licences.

MIT covers the author's original implementation, not third-party libraries, protocol data, trademarks or third-party materials. The historical ZIP remains unchanged.
