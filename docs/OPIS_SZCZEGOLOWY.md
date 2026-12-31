> Szczegółowy opis przeniesiony ze strony głównej 30.12.2026. Aktualną wersję i pobieranie podaje [strona projektu](../README.md).

# Interfejs LPG

**Dwukanałowy interfejs diagnostyczny ESP32 z własnym ekranem, Bluetooth i Wi-Fi**

Polski | [English](OPIS_SZCZEGOLOWY.en.md)

<p align="center"><a href="../images/prototyp.jpg"><img src="../images/prototyp.jpg" width="100%" alt="Rzeczywisty dwukanałowy prototyp ESP32 i ekran TFT"></a></p>

*Fotografie własnego prototypu oraz rzeczywistego ekranu. Kliknij, aby powiększyć.*

## Instalacja i kod źródłowy

[Instrukcja instalacji PL / EN](../docs/INSTALACJA.md) • [Wydania firmware](https://github.com/SQ2KRR/Interfejs-LPG-ESP32/releases)

Pakiet źródłowy 0.17.1 z neutralnymi napisami marek jest publikowany w katalogu głównym. Automatyczna kompilacja rozpoczyna się po jego dodaniu. Dostępność gotowego BIN sprawdź w wydaniach firmware.

## Skąd pomysł?

Projekt powstał z potrzeby korzystania z różnych instalacji gazowych bez budowania osobnego interfejsu do każdej z nich. Chciałem mieć urządzenie, które można obsługiwać bez dodatkowej aplikacji konfiguracyjnej, a w razie potrzeby podłączyć dwa sterowniki i prowadzić niezależną diagnostykę.

Interfejs jest mostem komunikacyjnym, a nie zamiennikiem programu serwisowego LPG. Przekazuje dane pomiędzy sterownikiem a zgodnym oprogramowaniem na komputerze lub telefonie. Nie interpretuje map paliwowych. Wszystkie nastawy urządzenia można zmieniać bezpośrednio z jego panelu. Nie potrzeba konta, chmury ani dostępu do Internetu.

## Najważniejsze możliwości

- Jeden lub dwa niezależne kanały UART, osobne nastawy i liczniki; jeden klient na kanał.
- Bluetooth Classic SPP: dwa porty szeregowe dla zgodnego klienta komputerowego lub jeden wybrany kanał dla telefonu.
- Wi-Fi 2,4 GHz: własny punkt dostępowy, router, hotspot telefonu oraz tryb automatyczny.
- 34 profile fabryczne, 8 miejsc na własne profile, szybka lista do 16 pozycji.
- Ręczny wybór prędkości, formatu transmisji i programowa zamiana RX/TX.
- Kolorowy TFT, enkoder z przyciskiem, dwa przyciski wyboru kanału, motywy zielony, bursztynowy i kontrastowy.
- Lokalna edycja ustawień sieci, nazwy i PIN-u Bluetooth; pamięć NVS z CRC.
- Liczniki transmisji, błędów, sesji i przyczyn rozłączenia oraz pomiary czasu pracy mostu i rysowania ekranu.

## Obsługa i wygląd

| Jeden kanał | Dwa kanały |
| --- | --- |
| <img src="../images/stag.jpg" width="320"> | <img src="../images/dwa-kanaly.jpg" width="320"> |
| Menu ustawień | Szybki wybór profilu |
| <img src="../images/menu.jpg" width="320"> | <img src="../images/profile.jpg" width="320"> |

Przyciski ECU1 i ECU2 otwierają listę profili danego kanału. Przytrzymanie enkodera przez 4 sekundy otwiera ustawienia. Zmiana profilu podczas aktywnej sesji wymaga uwzględnienia komunikatów o jej zakończeniu. Zmiana trybu łączności lub liczby kanałów wymaga restartu.

## Łączność

| Tryb | Zastosowanie |
| --- | --- |
| Bluetooth SPP | Zgodne aplikacje mobilne i porty COM w Windows |
| Wi-Fi AP | Bezpośrednie połączenie bez routera |
| Wi-Fi router / hotspot | Wspólna sieć lokalna 2,4 GHz |
| Wi-Fi AUTO | Próba routera, hotspotu, następnie własnego AP |

Port TCP ECU1: **5001**, ECU2: **5002**. Jest to surowy TCP, nie HTTP ani RFC2217. Program wymagający COM potrzebuje zewnętrznego mostu TCP–COM. Dwa porty SPP nie gwarantują dwóch sesji w jednym telefonie. Bluetooth i Wi-Fi są alternatywnymi trybami pracy. TCP nie ma własnego uwierzytelniania; używać wyłącznie w zaufanej sieci.

## Profile i zgodność

Katalog obejmuje m.in. STAG, KME, LPGTECH, BRC, AEB, KING, Vogels, OMVL, Zavoli, Bigas, Romano, Emer, Elpigaz, Landi, Lovato, Tartarini, Prins, AGIS, Optima, Alex, Zenit i EuropeGAS.

| Profil | bit/s | Format | Status parametrów |
| --- | ---: | --- | --- |
| LPGTECH TECH-324 | 19200 | 8O1 | Sprawdzony |
| BRC Sequent 32 | 19200 | 8N1 | Sprawdzony, tor K-Line |
| STAG 4 / 300 | 9600 | 8N1 | Źródła techniczne |
| STAG Q / GoFast | 57600 | 8N1 | Źródła techniczne |
| KME NEVO / PRO | 9600 | 8N1 | Źródła techniczne |
| KME NEVO-SKY | 38400 | 8N1 | Próbny |
| AEB MP48 / KING MP32/MP48 / Vogels VGI MP48 | 9600 | 8N1 | Próbny, zamiana RX/TX |

Sprawdzone parametry nie oznaczają sprawdzenia wszystkich funkcji sterownika. Pełny katalog i poziomy pewności znajdują się w instrukcji. Profile o nieznanej prędkości blokują UART do czasu świadomego ustawienia. Brak obsługi CAN/AFC 3.0 DI; tor K-Line przewidziano dla BRC Sequent 32.

## Dane techniczne

| Element | Parametry |
| --- | --- |
| Mikrokontroler | ESP32-WROOM-32, 4 MB Flash |
| Ekran | ST7735, SPI, 160 × 128 px |
| UART ECU1 / ECU2 | RX/TX GPIO 26/27 oraz 16/17 |
| Prędkości | 1200–460800 bit/s, dostępne nastawy dyskretne |
| Format | 7/8 bitów danych, N/E/O, 1/2 bity stopu |
| USB diagnostyczne | 115200 8N1 |
| Logika | 3,3 V; wymagany właściwy tor elektryczny |
| Środowisko | PlatformIO, esp32dev |

<p align="center"><img src="../images/pomiary.jpg" width="320" alt="Pomiary diagnostyczne na TFT"></p>

## Dokumentacja i stan projektu

[Instrukcja obsługi PL (PDF, wydanie 1.1)](../docs/Instrukcja_PL.pdf) zawiera pierwsze uruchomienie, obsługę menu, konfigurację łączności, katalog profili, mapę GPIO, diagnostykę oraz atlas ekranów.

Opis dotyczy firmware **0.17.1**. Według dokumentacji poprawka przeszła 580/580 testów komputerowych; kompilacja docelowa i pełne próby sprzętowe tej wersji nie zostały potwierdzone w pakiecie. Fotografie dokumentują fizyczny prototyp. Wariant publiczny używa neutralnych napisów marek zamiast logotypów widocznych na zdjęciach prototypu. Dostępność pakietu i wynik kompilacji sprawdź w sekcji Instalacja.

## Bezpieczeństwo

Projekt hobbystyczny, bez certyfikacji i bez gwarancji zgodności ze wszystkimi ECU. Przed podłączeniem sprawdź pinout, napięcia i tor elektryczny. Nie podawaj 12 V na GPIO ESP32. K-Line wymaga właściwego transceivera. Rozpoczynaj od odczytu danych, nie konfiguruj podczas jazdy. Użytkowanie na własną odpowiedzialność.

Nazwy i logotypy producentów służą wyłącznie identyfikacji profili. Projekt nie jest oficjalnym produktem tych firm.

## Obudowa

[Modele 3MF i źródło pokrywy FreeCAD](../hardware/3d/README.md).

## Licencja / License

Własny kod i dokumentacja projektu: [MIT](../LICENSE). Zewnętrzne biblioteki i materiały zachowują własne licencje. / Original project code and documentation: MIT; third-party libraries and materials retain their own licences.

MIT dotyczy autorskiej implementacji, nie bibliotek, danych protokołów, znaków producentów ani materiałów osób trzecich. Historyczny pakiet ZIP pozostaje niezmieniony.
