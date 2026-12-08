# Instalacja / Installation

Polski | [English](#english)

## Polski

Wydanie publiczne 0.17.1 ma neutralne napisy zamiast znaków graficznych producentów. Kod komunikacji i profile zachowano. Oryginalny prototyp został uruchomiony przez autora; publiczny wariant wymaga jeszcze próby na sprzęcie.

### 1. Przygotowanie
- ESP32-WROOM-32 (klasyczny ESP32, 4 MB Flash), ST7735, enkoder, dwa przyciski. Nie ESP32-S3/C3: nie obsługują Bluetooth Classic SPP.
- Odłącz oba sterowniki LPG oraz zasilanie samochodowe. Do wgrywania użyj wyłącznie przewodu USB z transmisją danych.
- Jeżeli port nie jest widoczny, sprawdź sterownik mostka USB (CH340 lub CP210x, zależnie od płytki).
- Zachowaj kopię wcześniejszego firmware i konfiguracji, jeśli aktualizujesz istniejące urządzenie.

### 2. Gotowy firmware – bez kompilacji

Po udanej kompilacji pliki będą dostępne na stronie [Releases](https://github.com/SQ2KRR/Interfejs-LPG-ESP32/releases) (wydanie wstępne). Jeśli nie ma wydania, użyj metody 3 po opublikowaniu źródeł. Nie pobieraj przypadkowych BIN.

Zainstaluj Python 3 i esptool 4.9.0. W Windows:
```powershell
py -3 -m pip install esptool==4.9.0
```
Rozpakuj pobrany pakiet BIN, otwórz PowerShell w jego katalogu. Zastąp COM4 swoim portem. Nowa płytka (pełny obraz od 0x0; może nadpisać nastawy):
```powershell
py -3 -m esptool --chip esp32 --port COM4 --baud 460800 write_flash -z 0x0 Interfejs_LPG_0_17_1_PELNY_OBRAZ_0x0.bin
```
Aktualizacja istniejącej wersji o tej samej tablicy partycji (tylko aplikacja; zachowuje NVS):
```powershell
py -3 -m esptool --chip esp32 --port COM4 --baud 460800 write_flash -z 0x10000 Interfejs_LPG_0_17_1_FIRMWARE.bin
```
Nie wykonuj erase_flash przy zwykłej aktualizacji. Zamknij monitor portu przed wgrywaniem. Jeśli połączenie nie działa, przytrzymaj BOOT, naciśnij EN, zwolnij EN, a następnie BOOT. Spróbuj 115200 bit/s zamiast 460800. Po zakończeniu naciśnij EN.

Linux: użyj python3 zamiast py -3 i portu np. /dev/ttyUSB0; sprawdź uprawnienia. Sumy SHA-256 sprawdzisz przez sha256sum -c SHA256SUMS.txt; w PowerShell przez Get-FileHash -Algorithm SHA256 NAZWA_PLIKU (porównaj z listą).

### 3. Kod źródłowy i PlatformIO
Po opublikowaniu źródeł pobierz plik `Interfejs_LPG_0_17_1_PUBLIC_PlatformIO.zip` z głównego katalogu repozytorium lub z Releases. Rozpakuj. Zainstaluj Visual Studio Code i rozszerzenie PlatformIO IDE lub Python 3 oraz PlatformIO Core 6.1.18:
```powershell
py -3 -m pip install platformio==6.1.18
```
Otwórz folder zawierający platformio.ini (nie sam ZIP). W PlatformIO wybierz esp32dev, Build, następnie Upload. Alternatywnie:
```powershell
py -3 -m platformio run -e esp32dev
py -3 -m platformio run -e esp32dev -t upload --upload-port COM4
```
Na Linux użyj python3 -m platformio i właściwego portu. W Windows dostępne są również 01_ZBUDUJ_I_WGRAJ.cmd oraz 02_TYLKO_KOMPILUJ.cmd (automatyczne wykrywanie portu; przy kilku urządzeniach wskaż go jawnie). Kompilacja wytwarza aplikację i pełny obraz w WYDANIE/. Pierwsza instalacja narzędzi wymaga Internetu; późniejsze kompilacje mogą działać bez sieci po pobraniu zależności.

### 4. Pierwsze uruchomienie
Po resecie sprawdź TFT, enkoder i przyciski bez ECU. Przytrzymaj enkoder 4 s, wybierz tryb 1/2 kanałów, BT lub Wi-Fi i profil. Zmień fabryczne hasła/PIN. Przetestuj UART w pętli na poziomach 3,3 V, dopiero potem podłącz odpowiedni tor elektryczny ECU. Nie podawaj 12 V na GPIO. K-Line wymaga transceivera. Szczegóły: [instrukcja obsługi](Instrukcja_PL.pdf). Urządzenie nie potrzebuje własnej aplikacji Android.

## English

Public firmware 0.17.1 uses neutral brand labels instead of manufacturer artwork. Bridge logic and profiles are unchanged. The author reports the original device works; the public variant still requires hardware validation.

### 1. Preparation
Use a classic ESP32-WROOM-32 with 4 MB flash (not C3/S3), ST7735, rotary encoder and two buttons. Disconnect LPG ECUs and vehicle power. Use a USB data cable, install the appropriate USB serial driver if needed, and retain your existing firmware/settings backup.

### 2. Prebuilt firmware
After a successful build, download the prerelease package from [Releases](https://github.com/SQ2KRR/Interfejs-LPG-ESP32/releases). If unavailable, use method 3 once the source archive is published. Install Python 3 and esptool:
```powershell
py -3 -m pip install esptool==4.9.0
```
Extract the BIN archive. In PowerShell, replace COM4 with your actual port. New board (full image, may overwrite settings):
```powershell
py -3 -m esptool --chip esp32 --port COM4 --baud 460800 write_flash -z 0x0 Interfejs_LPG_0_17_1_PELNY_OBRAZ_0x0.bin
```
Existing installation with the same partition layout (application only, preserves NVS):
```powershell
py -3 -m esptool --chip esp32 --port COM4 --baud 460800 write_flash -z 0x10000 Interfejs_LPG_0_17_1_FIRMWARE.bin
```
Do not erase flash for routine updates. Close serial monitors. If connection fails, hold BOOT, press and release EN, then release BOOT; retry at 115200 baud. Reset with EN after flashing. Linux: use python3 and e.g. /dev/ttyUSB0. Verify SHA-256 against the supplied checksum file.

### 3. Build from source
Once published, download `Interfejs_LPG_0_17_1_PUBLIC_PlatformIO.zip` from the repository root or Releases, extract and open the directory containing platformio.ini in VS Code with PlatformIO IDE. Choose esp32dev and Build/Upload. Alternatively:
```powershell
py -3 -m pip install platformio==6.1.18
py -3 -m platformio run -e esp32dev
py -3 -m platformio run -e esp32dev -t upload --upload-port COM4
```
Use python3 on Linux. On Windows the included CMD scripts also build/upload; specify the port explicitly if several boards are attached. Output is in WYDANIE/. Initial toolchain installation requires Internet; later builds may work offline with cached dependencies.

### 4. First startup
Check the display and controls without ECUs. Hold the encoder for four seconds to enter settings. Select channels, radio mode and profile; change default credentials. Test 3.3 V UART loopbacks first. Use an appropriate electrical interface; never connect vehicle voltage directly to GPIO. K-Line requires a suitable transceiver. No dedicated Android configuration app is needed.
