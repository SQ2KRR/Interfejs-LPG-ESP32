<!-- Ten plik tworzy SQ2KRR/standard/zbuduj.py. Zmieniaj dane w SQ2KRR/standard/projekty/Interfejs-LPG-ESP32.json. -->
<p align="center"><img src="grafiki/naglowek.webp" width="100%" alt="Interfejs LPG ESP32"></p>

# Interfejs LPG ESP32 0.17.1

**Polski** · [English](README.en.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Русский](README.ru.md)

**Dwukanałowy interfejs diagnostyczny LPG z ekranem, Bluetooth i Wi-Fi.**

Jedno urządzenie do różnych instalacji gazowych. Przekazuje dane między sterownikiem a programem na komputerze lub telefonie, a ustawienia zmieniasz na jego ekranie.

| Wersja | Stan | Wymagania | Licencja |
|:---:|:---:|:---:|:---:|
| 0.17.1 | do prób | ESP32-WROOM-32, ST7735 | [MIT](LICENSE) |

### [⬇ Pobierz wersję 0.17.1](https://github.com/SQ2KRR/Interfejs-LPG-ESP32/releases/tag/v0.17.1-public)

<table>
<tr>
<td width="33%" align="center"><img src="images/dwa-kanaly.jpg" alt="Dwa kanały"><br><sub>Dwa kanały</sub></td>
<td width="33%" align="center"><img src="images/menu.jpg" alt="Menu ustawień"><br><sub>Menu ustawień</sub></td>
<td width="33%" align="center"><img src="images/pomiary.jpg" alt="Pomiary diagnostyczne"><br><sub>Pomiary diagnostyczne</sub></td>
</tr>
</table>

## Możliwości

- Jeden lub dwa niezależne kanały UART
- Bluetooth Classic SPP oraz Wi-Fi 2,4 GHz (TCP 5001 i 5002)
- 34 profile fabryczne i 8 miejsc na własne
- Ręczny wybór prędkości i formatu oraz zamiana RX/TX
- Liczniki transmisji, błędów i sesji

## Instalacja

1. Pobierz gotowy firmware (BIN) lub źródła PlatformIO z wydania.
2. Wgraj program przez USB przy odłączonym zasilaniu z samochodu. Kroki opisuje [instrukcja instalacji](docs/INSTALACJA.md).
3. Sprawdź pinout i napięcia, a dopiero potem podłącz sterownik.

## Pierwsze kroki

1. Zbierz części i połącz je według [opisu budowy](docs/BUDOWA.md): ESP32, ekran, enkoder, dwa przyciski i przetwornica 12 V na 5 V.
2. Uruchom urządzenie bez sterownika i sprawdź menu. Zmień fabryczne hasło i PIN.
3. Zmierz napięcie na linii danych sterownika. Powyżej 3,3 V użyj konwertera poziomów.
4. Wybierz profil, połącz się przez Bluetooth lub Wi-Fi i zacznij od samego odczytu.

## Zanim użyjesz

- **Nie podawaj 12 V na GPIO ESP32.** K-Line wymaga właściwego transceivera.
- U autora działa z LPGTECH TECH-324, KING/Vogels i BRC Sequent 32. Pozostałe profile pochodzą z dokumentacji albo są próbne.
- Pełnych prób sprzętowych wersji 0.17.1 nie potwierdzono. Nie zmieniaj ustawień podczas jazdy.
- TCP nie ma hasła, więc używaj tylko zaufanej sieci.

## Dokumentacja

- [Budowa: części i połączenia](docs/BUDOWA.md)
- [Obudowa — 3MF i FreeCAD](hardware/3d/README.md)
- [Instrukcja PDF](docs/Instrukcja_PL.pdf)
- [Instalacja](docs/INSTALACJA.md)
- [Stan projektu](STAN_PROJEKTU.md)
- [Szczegółowy opis](docs/OPIS_SZCZEGOLOWY.md)
- [Zgłoś błąd](https://github.com/SQ2KRR/Interfejs-LPG-ESP32/issues)

## Licencja

Kod i dokumentacja projektu: [MIT](LICENSE). Biblioteki i materiały innych autorów zachowują własne licencje.

Projekt niezależny. Nazwy producentów służą tylko do wskazania zgodności.

---

<p align="center"><a href="https://github.com/SQ2KRR">Wszystkie projekty</a> · <a href="https://github.com/SQ2KRR/SQ2KRR/blob/main/KONSTYTUCJA.md">Zasady projektów</a></p>
