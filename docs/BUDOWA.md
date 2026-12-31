# Budowa interfejsu LPG

Opis prototypu wykonanego przez autora, z firmware 0.17.1. Pozwala zbudować takie samo urządzenie.

> **Najpierw przeczytaj.** Autor łączył linie UART sterownika bezpośrednio z ESP32 i tak działały LPGTECH TECH-324 oraz KING/Vogels. Wejścia ESP32 znoszą jednak tylko 3,3 V. Jeśli linia Twojego sterownika ma 5 V lub więcej, połączenie bezpośrednie może uszkodzić ESP32. Zmierz napięcie, a gdy nie masz pewności, użyj konwertera poziomów.

## Części

| Część | Uwagi |
|---|---|
| ESP32-WROOM-32, 4 MB Flash | klasyczny ESP32; S3 i C3 nie mają Bluetooth Classic |
| Ekran ST7735, 160 × 128, SPI | kolorowy TFT |
| Enkoder obrotowy z przyciskiem | obsługa menu |
| Dwa przyciski | wybór kanałów ECU1 i ECU2 |
| Przetwornica 12 V → 5 V | zasilanie ze złącza sterownika |
| Konwerter poziomów 3,3/5 V | zalecany; autor pracował bez niego |
| L9637D z rezystorem 1 kΩ | tylko dla BRC Sequent 32, linia K-Line |

## Połączenia

| Funkcja | GPIO |
|---|---|
| ECU1: RX / TX | 26 / 27 |
| ECU2: RX / TX | 16 / 17 |
| Ekran: SCK / MOSI / CS / DC / RST | 18 / 23 / 21 / 22 / 19 |
| Enkoder: A / B / przycisk | 13 / 14 / 4 |
| Przycisk ECU1 / ECU2, do GND | 32 / 33 |

| Zasilanie | Dokąd |
|---|---|
| +12 V ze złącza sterownika | wejście przetwornicy |
| +5 V z przetwornicy | pin 5V/VIN płytki ESP32 |
| masa sterownika, przetwornicy i ESP32 | połączone razem |

TX sterownika idzie do RX interfejsu i odwrotnie. Jeśli profil tego wymaga, kierunki zamienisz w menu, bez przelutowania.

Dla BRC Sequent 32 zbuduj tor z L9637D według [schematu projektu BRC](https://github.com/SQ2KRR/BRC-Sequent32-Diagnostics/blob/main/hardware/WIRING.md). Linii K-Line nie wolno łączyć bezpośrednio z ESP32.

## Kolejność prac

1. Ustaw przetwornicę na 5,0 V, zanim podłączysz do niej ESP32. Zmierz wynik miernikiem.
2. Wgraj firmware przez USB według [instrukcji instalacji](INSTALACJA.md). Zasilanie 12 V ma być odłączone.
3. Podłącz ekran, enkoder i przyciski. Sprawdź menu bez sterownika.
4. Połącz RX z TX tego samego kanału i sprawdź, czy liczniki pokazują wysłane i odebrane dane.
5. Znajdź opis złącza swojego sterownika. Zmierz napięcie na zasilaniu i na linii danych względem masy.
6. Podłącz masę, potem dane, a na końcu zasilanie. Wybierz profil i zacznij od samego odczytu.

## Co sprawdzono

| Sterownik | Ustawienia | U autora |
|---|---|---|
| LPGTECH TECH-324 | 19200, 8O1 | działa, połączenie bezpośrednie |
| KING / Vogels | 9600, 8N1, zamiana RX/TX | działa, połączenie bezpośrednie |
| BRC Sequent 32 | 19200, 8N1 | działa przez tor K-Line |

Pozostałe profile czekają na próby. Urządzenie jest przenośnym prototypem: na stałe w samochodzie potrzebuje bezpiecznika oraz ochrony przed przepięciami i odwrotną polaryzacją.

## Obudowa do druku 3D

[Korpus, pokrywa i przycisk — modele 3MF oraz źródło pokrywy FreeCAD](../hardware/3d/README.md).

## Czego tu jeszcze brakuje

- opisu wyprowadzeń złączy poszczególnych sterowników,
- parametrycznych źródeł korpusu i przycisku.
