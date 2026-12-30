<!-- Ten plik tworzy SQ2KRR/standard/zbuduj.py. Zmieniaj dane w SQ2KRR/standard/projekty/Interfejs-LPG-ESP32.json. -->
<p align="center"><img src="grafiki/naglowek.webp" width="100%" alt="Interfejs LPG ESP32"></p>

# Interfejs LPG ESP32 0.17.1

[Polski](README.md) · **English** · [Русский](README.ru.md)

**Dual-channel LPG diagnostic interface with a screen, Bluetooth and Wi-Fi.**

One device for different LPG systems. It passes data between the controller and software on a computer or phone, and you change its settings on its own screen.

| Version | Status | Requires | Licence |
|:---:|:---:|:---:|:---:|
| 0.17.1 | for testing | ESP32-WROOM-32, ST7735 | [MIT](LICENSE) |

### [⬇ Download version 0.17.1](https://github.com/SQ2KRR/Interfejs-LPG-ESP32/releases/tag/v0.17.1-public)

<table>
<tr>
<td width="33%" align="center"><img src="images/dwa-kanaly.jpg" alt="Two channels"><br><sub>Two channels</sub></td>
<td width="33%" align="center"><img src="images/menu.jpg" alt="Settings menu"><br><sub>Settings menu</sub></td>
<td width="33%" align="center"><img src="images/pomiary.jpg" alt="Diagnostic measurements"><br><sub>Diagnostic measurements</sub></td>
</tr>
</table>

## Features

- One or two independent UART channels
- Bluetooth Classic SPP and 2.4 GHz Wi-Fi (TCP 5001 and 5002)
- 34 factory profiles and 8 custom slots
- Manual speed and format selection, with RX/TX swap
- Transmission, error and session counters

## Installation

1. Download the ready firmware (BIN) or PlatformIO source from the release.
2. Flash it over USB with vehicle power disconnected. See the [installation guide](docs/INSTALACJA.md) for the steps.
3. Check the pinout and voltages before connecting a controller.

## Before you use it

- **Never apply 12 V to the ESP32 GPIO pins.** K-Line needs a suitable transceiver.
- Communication parameters are verified for LPGTECH TECH-324 and BRC Sequent 32. Other profiles come from documentation or are experimental.
- Full hardware tests of version 0.17.1 have not been confirmed. Do not change settings while driving.
- TCP has no password, so use a trusted network only.

## Documentation

- [User guide, PDF (Polish)](docs/Instrukcja_PL.pdf)
- [Installation](docs/INSTALACJA.md)
- [Project status (Polish)](STAN_PROJEKTU.md)
- [Detailed description (Polish)](docs/OPIS_SZCZEGOLOWY.md)
- [Report a problem](https://github.com/SQ2KRR/Interfejs-LPG-ESP32/issues)

## Licence

Project code and documentation: [MIT](LICENSE). Third-party libraries and materials keep their own licences.

Independent project. Manufacturer names only indicate compatibility.

---

<p align="center"><a href="https://github.com/SQ2KRR">All projects</a> · <a href="https://github.com/SQ2KRR/SQ2KRR/blob/main/KONSTYTUCJA.md">Project standard (Polish)</a></p>
