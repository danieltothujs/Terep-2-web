# Terep-2-web

[![Játék indítása / Play now](https://img.shields.io/badge/JÁTÉK_INDÍTÁSA_%2F_PLAY_NOW-238636?style=for-the-badge&logo=html5&logoColor=white)](https://danieltothujs.github.io/terep-2-web/terep2.html)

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

Az alábbiak az alapértelmezett billentyűk. A Num jelölés a numerikus billentyűzetet jelenti.

| Billentyű | Funkció |
| --- | --- |
| ↑ / Num 8 | Gáz |
| ↓ / Num 2 | Hátramenet |
| ← / Num 4 | Kormányzás balra |
| → / Num 6 | Kormányzás jobbra |
| Szóköz / Num 5 | Fék |
| 2 | Emelőimpulzus |
| F1–F5 | Kameranézetek |
| Tab | Következő követett autó |
| Q | Következő autó a második nézetben |
| Home / 4 | Követett autó visszaállítása |
| 5 | Második autó visszaállítása |
| F9 | Osztott képernyő kapcsolása |
| F10 | Tereptextúrák kapcsolása |
| N | Váltás a Classic és az Enhanced mód között |
| [ / ] | Gravitáció növelése / csökkentése |
| `Num /` / `Num *` | Kameratávolság növelése / csökkentése |
| Num + / Num - | Kameramagasság növelése / csökkentése |
| P / Esc | Szünet / folytatás (nyitott menünél az Esc bezárja a menüt) |
| R | Játék újrakezdése |

A **Settings → Controls** menüben az alapvető billentyűk átállíthatók, a **Reset key bindings** gombbal visszaállíthatók. A teljes képernyő és a hang a **Game and camera** menüben kapcsolható (Fullscreen, AdLib audio).

#### Közvetlen járművezérlés

A következő fix billentyűk a megadott autót vezérlik, függetlenül a követett autótól.

| Autó | Gáz | Hátramenet | Balra | Jobbra | Fék | Emelőimpulzus |
| --- | --- | --- | --- | --- | --- | --- |
| 2 | W | Z | A | D | S | 3 |
| 3 | I | M | J | L | K | — |
| 4 | T | V | F | H | G | — |
| 5 | Num 7 | Num 9 | Num 1 | Num 3 | Num . | — |

Érintőképernyőn a követett autó a képernyőn megjelenő kormányzás, Throttle, Brake, Reverse és Lift gombokkal vezérelhető.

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

The following are the default key bindings. Num denotes the numeric keypad.

| Key | Action |
| --- | --- |
| ↑ / Num 8 | Throttle |
| ↓ / Num 2 | Reverse |
| ← / Num 4 | Steer left |
| → / Num 6 | Steer right |
| Space / Num 5 | Brake |
| 2 | Lift impulse |
| F1–F5 | Camera views |
| Tab | Next followed car |
| Q | Next car in the second view |
| Home / 4 | Reset followed car |
| 5 | Reset second car |
| F9 | Toggle split screen |
| F10 | Toggle terrain textures |
| N | Switch between Classic and Enhanced |
| [ / ] | Increase / decrease gravity |
| `Num /` / `Num *` | Increase / decrease camera distance |
| Num + / Num - | Increase / decrease camera height |
| P / Esc | Pause / resume (Esc closes the settings panel when open) |
| R | Restart game |

Primary key bindings can be customized under **Settings → Controls** and restored using **Reset key bindings**. Fullscreen and sound are controlled under **Game and camera** (Fullscreen, AdLib audio).

#### Direct vehicle controls

These fixed keys control the specified car regardless of which car is followed.

| Car | Throttle | Reverse | Left | Right | Brake | Lift impulse |
| --- | --- | --- | --- | --- | --- | --- |
| 2 | W | Z | A | D | S | 3 |
| 3 | I | M | J | L | K | — |
| 4 | T | V | F | H | G | — |
| 5 | Num 7 | Num 9 | Num 1 | Num 3 | Num . | — |

On touchscreens, the followed car can be controlled using the on-screen steering, Throttle, Brake, Reverse, and Lift buttons.

### Modding

Edit the terrain material map, heightmaps, and vehicle textures as PNGs. Preserve image dimensions and palette indices in indexed maps, since these encode material types or heights. The standalone offline HTML uses embedded copies of its runtime PNGs.
