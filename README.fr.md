<!-- Ten plik tworzy SQ2KRR/standard/zbuduj.py. Zmieniaj dane w SQ2KRR/standard/projekty/Interfejs-LPG-ESP32.json. -->
<p align="center"><img src="grafiki/naglowek.webp" width="100%" alt="Interfejs LPG ESP32"></p>

# Interfejs LPG ESP32 0.17.1

[Polski](README.md) · [English](README.en.md) · [Deutsch](README.de.md) · **Français** · [Русский](README.ru.md)

**Interface de diagnostic GPL à deux canaux, avec écran, Bluetooth et Wi-Fi.**

Un seul appareil pour différents systèmes GPL. Il transmet les données entre le calculateur et un logiciel sur ordinateur ou téléphone, et ses réglages se changent sur son propre écran.

| Version | État | Prérequis | Licence |
|:---:|:---:|:---:|:---:|
| 0.17.1 | pour essais | ESP32-WROOM-32, ST7735 | [MIT](LICENSE) |

### [⬇ Télécharger la version 0.17.1](https://github.com/SQ2KRR/Interfejs-LPG-ESP32/releases/tag/v0.17.1-public)

<table>
<tr>
<td width="33%" align="center"><img src="images/dwa-kanaly.jpg" alt="Deux canaux"><br><sub>Deux canaux</sub></td>
<td width="33%" align="center"><img src="images/menu.jpg" alt="Menu des réglages"><br><sub>Menu des réglages</sub></td>
<td width="33%" align="center"><img src="images/pomiary.jpg" alt="Mesures de diagnostic"><br><sub>Mesures de diagnostic</sub></td>
</tr>
</table>

## Fonctions

- Un ou deux canaux UART indépendants
- Bluetooth Classic SPP et Wi-Fi 2,4 GHz (TCP 5001 et 5002)
- 34 profils d'usine et 8 emplacements personnels
- Choix manuel de la vitesse et du format, inversion RX/TX
- Compteurs de transmission, d'erreurs et de sessions

## Installation

1. Téléchargez le micrologiciel prêt (BIN) ou les sources PlatformIO depuis la page de la version.
2. Installez-le en USB, alimentation du véhicule débranchée. Les étapes sont dans le [guide d'installation](docs/INSTALACJA.md).
3. Vérifiez le brochage et les tensions avant de brancher un calculateur.

## Premiers pas

1. Réunissez et reliez les pièces d'après le [guide de construction (en polonais)](docs/BUDOWA.md) : ESP32, écran, encodeur, deux boutons et un convertisseur 12 V vers 5 V.
2. Démarrez l'appareil sans calculateur et parcourez le menu. Changez le mot de passe et le PIN d'usine.
3. Mesurez la tension sur la ligne de données du calculateur. Au-dessus de 3,3 V, ajoutez un convertisseur de niveau.
4. Choisissez un profil, connectez-vous en Bluetooth ou Wi-Fi et commencez uniquement par la lecture.

## Avant l'utilisation

- **N'appliquez jamais 12 V aux broches GPIO de l'ESP32.** K-Line demande un émetteur-récepteur adapté.
- Chez l'auteur, l'appareil fonctionne avec LPGTECH TECH-324, KING/Vogels et BRC Sequent 32. Les autres profils viennent de la documentation ou sont expérimentaux.
- Les essais matériels complets de la version 0.17.1 ne sont pas confirmés. Ne changez pas les réglages en conduisant.
- TCP n'a pas de mot de passe : utilisez uniquement un réseau de confiance.

## Documentation

- [Guide de construction : pièces et câblage (en polonais)](docs/BUDOWA.md)
- [Boîtier : 3MF et FreeCAD](hardware/3d/README.md)
- [Manuel d'utilisation, PDF (en polonais)](docs/Instrukcja_PL.pdf)
- [Installation](docs/INSTALACJA.md)
- [État du projet (en polonais)](STAN_PROJEKTU.md)
- [Description détaillée (en polonais)](docs/OPIS_SZCZEGOLOWY.md)
- [Signaler un problème](https://github.com/SQ2KRR/Interfejs-LPG-ESP32/issues)

## Licence

Code et documentation du projet : [MIT](LICENSE). Les bibliothèques et éléments d'autres auteurs gardent leurs propres licences.

Projet indépendant. Les noms de fabricants indiquent seulement la compatibilité.

---

<p align="center"><a href="https://github.com/SQ2KRR">Tous les projets</a> · <a href="https://github.com/SQ2KRR/SQ2KRR/blob/main/KONSTYTUCJA.md">Norme des projets (en polonais)</a></p>
