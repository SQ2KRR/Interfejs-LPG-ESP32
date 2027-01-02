<!-- Ten plik tworzy SQ2KRR/standard/zbuduj.py. Zmieniaj dane w SQ2KRR/standard/projekty/Interfejs-LPG-ESP32.json. -->
<p align="center"><img src="grafiki/naglowek.webp" width="100%" alt="Interfejs LPG ESP32"></p>

# Interfejs LPG ESP32 0.17.1

[Polski](README.md) · [English](README.en.md) · **Deutsch** · [Français](README.fr.md) · [Русский](README.ru.md)

**Zweikanaliges LPG-Diagnoseinterface mit Display, Bluetooth und WLAN.**

Ein Gerät für verschiedene Autogasanlagen. Es leitet Daten zwischen Steuergerät und Software auf Computer oder Telefon weiter, und die Einstellungen änderst du am eigenen Display.

| Version | Stand | Voraussetzungen | Lizenz |
|:---:|:---:|:---:|:---:|
| 0.17.1 | zum Testen | ESP32-WROOM-32, ST7735 | [MIT](LICENSE) |

### [⬇ Herunterladen: Version 0.17.1](https://github.com/SQ2KRR/Interfejs-LPG-ESP32/releases/tag/v0.17.1-public)

<table>
<tr>
<td width="33%" align="center"><img src="images/dwa-kanaly.jpg" alt="Zwei Kanäle"><br><sub>Zwei Kanäle</sub></td>
<td width="33%" align="center"><img src="images/menu.jpg" alt="Einstellungsmenü"><br><sub>Einstellungsmenü</sub></td>
<td width="33%" align="center"><img src="images/pomiary.jpg" alt="Diagnosemessungen"><br><sub>Diagnosemessungen</sub></td>
</tr>
</table>

## Funktionen

- Ein oder zwei unabhängige UART-Kanäle
- Bluetooth Classic SPP und WLAN mit 2,4 GHz (TCP 5001 und 5002)
- 34 Werksprofile und 8 eigene Speicherplätze
- Manuelle Wahl von Geschwindigkeit und Format, Tausch von RX und TX
- Zähler für Übertragung, Fehler und Sitzungen

## Installation

1. Lade die fertige Firmware (BIN) oder den PlatformIO-Quellcode aus dem Release herunter.
2. Spiele sie über USB auf, bei getrennter Fahrzeugversorgung. Die Schritte stehen in der [Installationsanleitung](docs/INSTALACJA.md).
3. Prüfe Pinbelegung und Spannungen, bevor du ein Steuergerät anschließt.

## Erste Schritte

1. Besorge und verbinde die Teile nach der [Bauanleitung (Polnisch)](docs/BUDOWA.md): ESP32, Display, Encoder, zwei Taster und ein Wandler von 12 V auf 5 V.
2. Starte das Gerät ohne Steuergerät und prüfe das Menü. Ändere Werkspasswort und PIN.
3. Miss die Spannung auf der Datenleitung des Steuergeräts. Über 3,3 V brauchst du einen Pegelwandler.
4. Wähle ein Profil, verbinde dich über Bluetooth oder WLAN und beginne nur mit dem Auslesen.

## Vor der Verwendung

- **Lege niemals 12 V an die GPIO-Pins des ESP32.** K-Line braucht einen passenden Transceiver.
- Beim Autor funktioniert es mit LPGTECH TECH-324, KING/Vogels und BRC Sequent 32. Die übrigen Profile stammen aus Dokumentation oder sind experimentell.
- Vollständige Hardwaretests der Version 0.17.1 sind nicht bestätigt. Ändere keine Einstellungen während der Fahrt.
- TCP hat kein Passwort, nutze daher nur ein vertrauenswürdiges Netz.

## Dokumentation

- [Bauanleitung: Teile und Anschlüsse (Polnisch)](docs/BUDOWA.md)
- [Gehäuse: 3MF und FreeCAD](hardware/3d/README.md)
- [Benutzerhandbuch, PDF (Polnisch)](docs/Instrukcja_PL.pdf)
- [Installation](docs/INSTALACJA.md)
- [Projektstand (Polnisch)](STAN_PROJEKTU.md)
- [Ausführliche Beschreibung (Polnisch)](docs/OPIS_SZCZEGOLOWY.md)
- [Fehler melden](https://github.com/SQ2KRR/Interfejs-LPG-ESP32/issues)

## Lizenz

Code und Dokumentation des Projekts: [MIT](LICENSE). Bibliotheken und Materialien anderer Urheber behalten ihre eigenen Lizenzen.

Unabhängiges Projekt. Herstellernamen weisen nur auf die Kompatibilität hin.

---

<p align="center"><a href="https://github.com/SQ2KRR">Alle Projekte</a> · <a href="https://github.com/SQ2KRR/SQ2KRR/blob/main/KONSTYTUCJA.md">Projektstandard (Polnisch)</a></p>
