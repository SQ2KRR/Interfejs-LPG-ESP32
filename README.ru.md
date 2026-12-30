<!-- Ten plik tworzy SQ2KRR/standard/zbuduj.py. Zmieniaj dane w SQ2KRR/standard/projekty/Interfejs-LPG-ESP32.json. -->
<p align="center"><img src="grafiki/naglowek.webp" width="100%" alt="Interfejs LPG ESP32"></p>

# Interfejs LPG ESP32 0.17.1

[Polski](README.md) · [English](README.en.md) · **Русский**

**Двухканальный диагностический интерфейс ГБО с экраном, Bluetooth и Wi-Fi.**

Одно устройство для разных систем ГБО. Оно передаёт данные между блоком управления и программой на компьютере или телефоне, а настройки меняются на его экране.

| Версия | Состояние | Требования | Лицензия |
|:---:|:---:|:---:|:---:|
| 0.17.1 | для испытаний | ESP32-WROOM-32, ST7735 | [MIT](LICENSE) |

### [⬇ Скачать версию 0.17.1](https://github.com/SQ2KRR/Interfejs-LPG-ESP32/releases/tag/v0.17.1-public)

<table>
<tr>
<td width="33%" align="center"><img src="images/dwa-kanaly.jpg" alt="Два канала"><br><sub>Два канала</sub></td>
<td width="33%" align="center"><img src="images/menu.jpg" alt="Меню настроек"><br><sub>Меню настроек</sub></td>
<td width="33%" align="center"><img src="images/pomiary.jpg" alt="Диагностические измерения"><br><sub>Диагностические измерения</sub></td>
</tr>
</table>

## Возможности

- Один или два независимых канала UART
- Bluetooth Classic SPP и Wi-Fi 2,4 ГГц (TCP 5001 и 5002)
- 34 заводских профиля и 8 мест для собственных
- Ручной выбор скорости и формата, перестановка RX/TX
- Счётчики передачи, ошибок и сеансов

## Установка

1. Скачайте готовую прошивку (BIN) или исходники PlatformIO из релиза.
2. Прошейте устройство по USB при отключённом питании от автомобиля. Шаги описаны в [инструкции](docs/INSTALACJA.md).
3. Проверьте распиновку и напряжения и только потом подключайте блок управления.

## Перед использованием

- **Не подавайте 12 В на GPIO ESP32.** Для K-Line нужен подходящий трансивер.
- Параметры связи проверены для LPGTECH TECH-324 и BRC Sequent 32. Остальные профили взяты из документации или являются пробными.
- Полные аппаратные испытания версии 0.17.1 не подтверждены. Не меняйте настройки во время движения.
- TCP не защищён паролем, поэтому используйте только доверенную сеть.

## Документация

- [Инструкция, PDF (на польском)](docs/Instrukcja_PL.pdf)
- [Установка (на английском)](docs/INSTALACJA.md)
- [Состояние проекта (на польском)](STAN_PROJEKTU.md)
- [Подробное описание (на польском)](docs/OPIS_SZCZEGOLOWY.md)
- [Сообщить об ошибке](https://github.com/SQ2KRR/Interfejs-LPG-ESP32/issues)

## Лицензия

Код и документация проекта: [MIT](LICENSE). Библиотеки и материалы других авторов сохраняют свои лицензии.

Независимый проект. Названия производителей лишь указывают на совместимость.

---

<p align="center"><a href="https://github.com/SQ2KRR">Все проекты</a> · <a href="https://github.com/SQ2KRR/SQ2KRR/blob/main/KONSTYTUCJA.md">Правила проектов (на польском)</a></p>
