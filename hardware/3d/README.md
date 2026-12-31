# Obudowa dwukanałowego interfejsu LPG ESP32 / Dual-channel enclosure

Oryginalne modele autora, przeznaczone do przenośnego interfejsu z ekranem i przyciskami.

| Element | Wymiary z 3MF (mm) | Do druku | Do edycji |
|---|---:|---|---|
| Korpus / Body | 105 × 60 × 25 | [3MF](obudowa.3mf) | Brak źródła parametrycznego |
| Pokrywa / Cover | 105 × 60 × 7 | [3MF](pokrywa.3mf) | [FreeCAD](pokrywa.FCStd) |
| Przycisk / Button | 8,5 × 8,5 × 2,5 | [3MF](przycisk.3mf) | Brak źródła parametrycznego |

## Druk i montaż

- Importuj pliki 3MF w skali 100% (milimetry). Orientację, podpory i liczbę przycisków dobierz w slicerze.
- Zalecany materiał: PETG; ewentualnie ASA przy odpowiednich warunkach druku.
- Zweryfikuj miejsce na ST7735, ESP32, enkoder, przyciski, złącza i prowadzenie przewodów względem posiadanych elementów. Zapewnij odciążenie przewodów.
- Obudowa nie ma potwierdzonej szczelności ani kwalifikacji do stałego montażu w samochodzie.

## Stan źródeł i weryfikacja

31.12.2026: odzyskano komplet siatek do druku oraz oryginalny plik FreeCAD pokrywy. Nie znaleziono źródłowej bryły korpusu ani przycisku wśród projektów o rozpoznanym przeznaczeniu. Nie zastępowano ich atrapami. Wszystkie pliki przeszły kontrolę integralności ZIP; wszystkie krawędzie siatek mają dokładnie dwa sąsiednie trójkąty. Zapisana bryła BREP pokrywy jest poprawna i jednoczęściowa. Źródło pochodzi z FreeCAD 1.1; dostępna wersja 1.0 nie odtworzyła pełnego drzewa Part Design. Brak nowej próby druku i potwierdzenia dopasowania fizycznego. Geometrii nie zmieniano, w źródle ujednolicono metadane licencji.

**English:** Original printable 3MF body, cover and button. Editable FreeCAD 1.1 source is available for the cover only. Print at 100% scale, check physical fit, orientation and supports; PETG is recommended. Mesh edge closure and saved cover BREP were checked; no new print or parametric rebuild test was performed.

Modele autorskie: [MIT](../../LICENSE).
