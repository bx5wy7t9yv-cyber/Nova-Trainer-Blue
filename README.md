# Nova Trainer Blue – By Árpi

![Nova Trainer Blue](menu/assets/header.png)

**v0.7.1 Release · PS5 · GTA VI Story Mode · English / Magyar**

**Támogatott játékverziók / Supported game versions: 01.002.001 · 01.003.001 · 01.003.002**

**[Letöltés / Download – Nova Trainer Blue v0.7.1 (ZIP)](https://github.com/bx5wy7t9yv-cyber/Nova-Trainer-Blue/raw/refs/heads/main/downloads/Nova-Trainer-Blue-v0.7.1.zip)**

[Korábbi / Previous v0.7.0 baseline source code](https://github.com/bx5wy7t9yv-cyber/Nova-Trainer-Blue/blob/main/downloads/Nova-Trainer-Blue-v0.7.0-source.zip) · A v0.7.1 forrásdiffje és reprodukálható javítása a ZIP `technical/` mappájában található / The v0.7.1 source diff and reproducible hotfix are in the ZIP's `technical/` folder.

[Projekt / Project on GitHub](https://github.com/bx5wy7t9yv-cyber/Nova-Trainer-Blue) · [Magyar](#magyar) · [English](#english) · [Release notes](RELEASES.md) · [MIT License](LICENSE)

## 📸 Screenshots / Képernyőképek

<table align="center">
  <tr>
    <th>🇭🇺 Magyar / Hungarian</th>
    <th>🇬🇧 English / Angol</th>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="https://github.com/user-attachments/assets/defa617c-210d-44dd-9518-0c45ebaa6d82" alt="Nova Trainer Blue – Magyar menü" width="293" height="520" /></td>
    <td align="center" valign="top"><img src="https://github.com/user-attachments/assets/036e70cf-322f-42ff-95f3-4a96784b4068" alt="Nova Trainer Blue – English menu" width="300" height="520" /></td>
  </tr>
</table>

*Képernyőképek / Screenshots: earlier v0.7.0 build.*

## Magyar

A Nova Trainer Blue a GTA VI PS5-ös, egyjátékos történetmódjához készült kétnyelvű trainer. A 0.7.1-es kiadás javítja a 01.003.002-es játékverzió kompatibilitását. A sikeres konzolos visszajelzés után a tesztelt ELF változatlan tartalommal került a végleges kiadásba.

### Funkciók

- Magyar és angol nyelv, mentett nyelvválasztás.
- Kék menüdizájn, gyorskerék és keresés.
- Szabad kamera, a karakter önálló mozgatása nélkül.
- Karakter- és testalkat-testreszabás.
- Járművek lehívása, teleportálás, időjárás és napszak.
- FPS-számláló és képkockaidő-kijelzés.
- További történetmódos funkciók.

### Támogatott játékverziók

| Játékverzió | Támogatott Title ID | Állapot |
| --- | --- | --- |
| 01.002.001 | PPSA01547, PPSA38500 | Meglévő címtábla; külön konzolos újratesztelés nem történt. |
| 01.003.001 | PPSA01547, PPSA29660, PPSA38500 | A 0.7.0 alapverzió tesztelve PPSA38500-on, PS5 Slim FW 14.42-n. |
| 01.003.002 | PPSA01547, PPSA29660, PPSA38500 | Új kompatibilitás; a 0.7.1 működését a felhasználó megerősítette. Az összes Title ID és firmware külön-külön nem tesztelt. |

A 01.003.002 ugyanazt a játékkód-elrendezést használja, mint a 01.003.001. A trainer továbbra is ellenőrzi a játékot, mielőtt betöltené a menüt. Az ettől eltérő, ismeretlen játékverziók nem automatikusan támogatottak.

**Konzol:** PS5, működő kompatibilis ELF-betöltővel. A korábbi tesztelt környezet PS5 Slim FW 14.42.

### Telepítés

1. Készíts külön biztonsági másolatot a játékmentésedről.
2. Csomagold ki a kiadás ZIP-fájlját.
3. Zárd be a játékot. Ha az előző trainer még fut, indítsd újra a konzolt.
4. A megszokott payload-/ELF-betöltőddel töltsd be a **Nova-Trainer-Blue-v0.7.1.elf** fájlt.
5. Indítsd el a GTA VI-ot, és várd meg, amíg a történetmód betölt.
6. Nyomd le egyszerre az **R3 + bal iránygombot** a menü megnyitásához.
7. A nyelvet a **Settings Menu → Language / Nyelv** menüpontban állíthatod át Magyarra vagy Englishre.

Egyszerre csak egy trainert futtass. A csomag nem tartalmaz játékfájlokat vagy payload-betöltőt.

### Frissítés és hibaelhárítás

- Az előző ELF-et és a `/data/novablue/settings.ini` fájlt érdemes biztonsági másolatként elmenteni.
- Ha nem nyílik meg a menü, ellenőrizd a **Nova Trainer 0.7.1** értesítést, a játékverziót és a `/data/novablue/loader.log` naplót.
- A 01.003.002-es játék esetén a napló az alkalmazott 01.003.001-es címtáblát is jelezheti. Ez normális.
- Hibajelentésnél add meg a PS5 firmware-t, a játékverziót, a Title ID-t és a napló utolsó sorait.
- A játékmentésbe kerülő módosítások visszaállításához használd a mentésed biztonsági másolatát.

## English

Nova Trainer Blue is a bilingual trainer for GTA VI single-player Story Mode on PS5. Version 0.7.1 adds compatibility with game version 01.003.002. Following a successful console test reported by the user, the exact tested ELF has been promoted to the final release without binary changes.

### Features

- English and Hungarian language support with a saved preference.
- Blue menu theme, quick wheel and search.
- Free camera without independently moving the player character.
- Character and body customization.
- Vehicle spawning, teleportation, weather and time of day.
- FPS counter and frame-time display.
- Additional Story Mode features.

### Supported game versions

| Game version | Supported Title IDs | Status |
| --- | --- | --- |
| 01.002.001 | PPSA01547, PPSA38500 | Existing offset table; not retested on a console for this release. |
| 01.003.001 | PPSA01547, PPSA29660, PPSA38500 | The underlying 0.7.0 build was tested on PPSA38500, PS5 Slim FW 14.42. |
| 01.003.002 | PPSA01547, PPSA29660, PPSA38500 | New compatibility; the user confirmed that 0.7.1 works. Not every Title ID or firmware has been individually tested. |

Version 01.003.002 uses the same game code layout as 01.003.001. The trainer still verifies the game before loading its menu. Unsupported game versions are not automatically accepted.

**Console:** PS5 with a working compatible ELF loader. The previously tested configuration is PS5 Slim FW 14.42.

### Installation

1. Make a separate backup of your game save.
2. Extract the release ZIP.
3. Close the game. Restart the console if an earlier trainer is still running.
4. Load **Nova-Trainer-Blue-v0.7.1.elf** using your existing payload/ELF loader.
5. Launch GTA VI and wait until Story Mode is fully loaded.
6. Hold **R3 and press D-pad Left** to open the menu.
7. Select your preferred language in **Settings Menu → Language / Nyelv**.

Run only one trainer at a time. This package does not include game files or an ELF loader.

### Updating and troubleshooting

- Back up your old ELF and `/data/novablue/settings.ini`.
- If the menu does not open, check the **Nova Trainer 0.7.1** notification, game version and `/data/novablue/loader.log`.
- On game version 01.003.002, the log may show the selected 01.003.001 offset table. This is expected.
- Include your PS5 firmware, game version, Title ID and last relevant log lines in bug reports.
- Restore a backup save to undo changes that were persisted to your game save.

## Gombok / Controls

| Gomb / Button | Magyar | English |
| --- | --- | --- |
| R3 + ← | Menü nyitása és bezárása | Open or close menu |
| R3 + → | Gyorskerék, választás a jobb karral | Quick wheel, select with right stick |
| R3 + ↑ | Szabad kamera zárt menünél | Toggle free camera with menu closed |
| ↑ / ↓ | Sorváltás | Navigate |
| ← / → | Érték módosítása | Change value |
| × / ○ | Kiválasztás / vissza | Select / back |
| △ | Gyorskerékhez adás vagy levétel | Add to/remove from quick wheel |
| R3 | Keresés, ha engedélyezett | Search menu when enabled |
| L1 / R1 | Kamera le / fel | Lower / raise camera |
| L3 | Kamera gyorsítása | Speed up camera |
| □ | Ugrás a kamera helyére | Teleport to camera |

## Technikai adatok / Technical details

The release contains the byte-identical ELF tested by the user. It is a reproducible binary hotfix of v0.7.0 rather than a full PS5 SDK rebuild. Only version-selection logic and two internal version labels were modified compared with v0.7.0; the existing safeguards and feature code were retained. Source-level changes, the patch reproduction script and the isolated selector tests are included in `technical/`. SHA-256 integrity information is in `SHA256SUMS.txt`.

Upstream version-layout information: [OpenLeonidaMenu commit c2132d4](https://github.com/jamesst20/OpenLeonidaMenu/commit/c2132d44ef838d88ab099272afb1334758364294).

Nova Trainer Blue modifications and Hungarian localization by Árpi. The project is based on OpenLeonidaMenu by James St-Pierre; the original MIT license is included.

**By Árpi · Nova Trainer Blue v0.7.1**
