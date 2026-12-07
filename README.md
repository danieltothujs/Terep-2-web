# Terep-2-web

[![Játék indítása / Play now](https://img.shields.io/badge/JÁTÉK_INDÍTÁSA_%2F_PLAY_NOW-238636?style=for-the-badge&logo=html5&logoColor=white)](https://danieltothujs.github.io/Terep-2-web/terep2.html)

![Terep 2 Screenshot](Screenshot.png)

[🇭🇺 Magyar](#magyar) | [🇬🇧 English](#english)

---

## Magyar

A klasszikus [Terep 2 (Deformers)](https://hu.wikipedia.org/wiki/Terep_2) nem hivatalos webes portja, szebb grafikával és több beállítási lehetőséggel. A cél az volt, hogy a játék minél többféle eszközön futtatható legyen, az asztali gépektől a telefonokig és a tabletekig.

Az eredeti játék Nagymáthé Dénes alkotása. Minden jog, érdem és elismerés őt illeti. Az itt látható webes változat az eredeti játék alapján, vibe coding módszerrel készült.

### A webes port újdonságai

- **Enhanced** mód natív felbontással, nagyobb látótávolsággal és opcionális terepárnyalással. A **Classic** mód megőrzi a 320×200-as megjelenítést.
- Böngészős futtatás asztali és mobil eszközökön, érintéses vezérléssel és offline lehetőséggel.
- Szerkeszthető PNG textúrák.

### Futtatás

Indítsd el a játékot a fenti gombbal, vagy töltsd le a repót, csomagold ki, és nyisd meg a játék HTML-fájlját egy WebGL 2-t támogató böngészőben. A GitHub Pages belépési pontja a `terep2.html`. A letöltött, önálló HTML offline is fut, telepítés és emulátor nélkül.

### Irányítás

| Billentyű | Funkció |
| --- | --- |
| WASD vagy nyilak | Irányítás |
| Szóköz | Fék |
| 1–5 | Kameranézetek |
| E | Autóváltás |
| R | Autó talpra állítása |
| B | Osztott képernyő |
| C | Váltás a Classic és az Enhanced mód között |
| X | Tereptextúrák kapcsolása |
| [ vagy ] | Gravitáció módosítása |
| P vagy Esc | Szünet |
| Shift + M | Némítás |
| N | Teljes képernyő |
| U | Súgó |
| Shift + Backspace | Újrakezdés |

### Modding

A terep anyagtérképe, a magasságtérképek és a járműtextúrák PNG-ben szerkeszthetők. Az indexelt térképeknél tartsd meg a képméretet és a palettaindexeket, mert ezek anyagtípusokat vagy magasságértékeket kódolnak. Az önálló offline HTML a futtatáshoz szükséges PNG-k beágyazott példányait használja.

---

## English

An unofficial web port of the classic [Terep 2 (Deformers)](https://hu.wikipedia.org/wiki/Terep_2), with improved graphics and more options. The goal was to make the game playable on as many devices as possible, from desktop computers to phones and tablets.

The original game was created by Dénes Nagymáthé. All rights, credit, and recognition belong to him. This web-based version is an adaptation of the original game, created using vibe coding.

### What the web port adds

- **Enhanced** mode with native resolution, longer draw distance, and optional terrain lighting. **Classic** mode preserves the 320×200 presentation.
- Browser play on desktop and mobile, with touch controls and offline support.
- Editable PNG assets.

### Getting started

Use the play button above, or download the repository, extract it, and open the game's HTML file in a browser with WebGL 2 support. The GitHub Pages entry point is `terep2.html`. The downloaded standalone HTML runs offline without installation or an emulator.

### Controls

| Key | Action |
| --- | --- |
| WASD or arrow keys | Vehicle controls |
| Space | Brake |
| 1–5 | Camera views |
| E | Switch vehicle |
| R | Flip vehicle upright |
| B | Split screen |
| C | Switch between Classic and Enhanced |
| X | Toggle terrain textures |
| [ or ] | Adjust gravity |
| P or Esc | Pause |
| Shift + M | Mute |
| N | Fullscreen |
| U | Help |
| Shift + Backspace | Restart |

### Modding

Edit the terrain material map, heightmaps, and vehicle textures as PNGs. Preserve image dimensions and palette indices in indexed maps, since these encode material types or heights. The standalone offline HTML uses embedded copies of its runtime PNGs.