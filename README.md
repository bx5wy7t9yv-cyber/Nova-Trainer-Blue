# Nova Trainer Blue – By Árpi

![Nova Trainer Blue](menu/assets/header.png)

**v0.7.0 Release · PS5 · GTA VI Story Mode · Magyar / English**

**[⬇ Letöltés / Download · Nova Trainer Blue v0.7.0 (ZIP)](https://github.com/bx5wy7t9yv-cyber/Nova-Trainer-Blue/raw/refs/heads/main/downloads/Nova-Trainer-Blue-v0.7.0.zip)**

[Magyar útmutató](#magyar) · [English guide](#english) · [Változások / Release notes](RELEASES.md) · [MIT](LICENSE)

[Teljes forráskód / Full source code](downloads/Nova-Trainer-Blue-v0.7.0-source.zip)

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

*Képernyőképek / Screenshots: v0.7.0-beta5.*

## Magyar

A Nova Trainer Blue a GTA VI egyjátékos történetmódjához készült. A kék menüben többek között a karakter testalkatát, a járműveket, az időjárást és a napszakot állíthatod. A gyorskerékre nyolc kedvenc funkciót tehetsz. A szabad kamerával a karakter mozgatása nélkül nézhetsz körül.

### Telepítés és első indítás

1. Készíts külön játékmentést. A pénz és a statisztikák változásait a játék mentheti.
2. Töltsd le a [Nova-Trainer-Blue-v0.7.0.zip](https://github.com/bx5wy7t9yv-cyber/Nova-Trainer-Blue/raw/refs/heads/main/downloads/Nova-Trainer-Blue-v0.7.0.zip) fájlt. A teljes forráskód külön csomagban tölthető le.
3. Csomagold ki a ZIP-et. A futtatható fájl neve **Nova-Trainer-Blue-v0.7.0.elf**. Olyan PS5 szükséges, amelyen már működik kompatibilis ELF-betöltő. A csomag nem tartalmaz betöltőt vagy játékfájlokat.
4. A már beállított kezelőben válaszd ki az ELF-et, és indítsd el egyszer. Az értesítésben a **Nova Trainer 0.7.0** névnek kell megjelennie. A betöltő indulását jelző üzenet után várd meg a történetmódot.
5. Amikor a karaktert már irányíthatod, tartsd lenyomva a jobb kart (R3), és nyomd meg a bal iránygombot.
6. Nyisd meg a **Settings Menu → Language / Nyelv** sort, majd a jobb iránygombbal válaszd a **Magyar** lehetőséget. A beállítás megmarad.

### Használat és hibaelhárítás

- **FPS** – Az Egyéb → Kijelzett adatok → FPS sorban kapcsolható be. A képkockaidő csak az FPS mellett jelenik meg.
- **Szabad kamera** – A karok a kamerát vezérlik. A négyzet a kamera helyére viszi a karaktert. Ha helyben hagynád, R3 + ↑ kombinációval lépj ki.
- **Nem nyílik meg** – Ellenőrizd a verziót az értesítésben, majd nézd meg a `/data/novablue/loader.log` módosítási idejét és első sorát. Egy régi napló nem igazolja az új kiadás indulását. Hibajelentésben add meg a rendszer és a játék verzióját, valamint a napló utolsó sorait személyes adatok nélkül.
- **Frissítés** – Zárd be a játékot, mentsd el a régi ELF-et és a `/data/novablue/settings.ini` fájlt. Cseréld a korábbi ELF-et az újra. Egyszerre egy trainert futtass.
- **Eltávolítás** – Zárd be a játékot, és távolítsd el az ELF-et a kezelőből. A beállítások külön maradnak. A játékmentésbe került módosítások visszaállításához használd a mentésed másolatát.

## English

Nova Trainer Blue is a bilingual menu for GTA VI single-player story mode. Adjust character build, vehicles, weather and time of day, assign up to eight shortcuts to the quick wheel, or move the free camera independently of your character.

### Installation and first launch

1. Make a separate game save. Changes to money and stats may persist in your save.
2. Download [Nova-Trainer-Blue-v0.7.0.zip](https://github.com/bx5wy7t9yv-cyber/Nova-Trainer-Blue/raw/refs/heads/main/downloads/Nova-Trainer-Blue-v0.7.0.zip). The complete source code is available as a separate archive.
3. Extract **Nova-Trainer-Blue-v0.7.0.elf**. Your PS5 must already have a compatible ELF loader. The package includes no loader or game files.
4. Select the ELF in your existing manager and launch it once. Look for **Nova Trainer 0.7.0** in the notification. The first message confirms loader startup. Wait for story mode to finish loading.
5. Once you can control your character, hold the right stick down (R3) and press D-pad Left.
6. Choose **Settings Menu → Language / Nyelv** to switch languages. If the menu is in Hungarian, open **Beállítások** and select **English** in the first row. Your selection is saved.

### Usage and troubleshooting

- **FPS** – Enable Misc Menu → Overlay Menu → FPS. Frame time appears alongside FPS when enabled.
- **Free camera** – Both sticks control the camera. Square moves your character to the camera. Exit with R3 + ↑ to leave the character in place.
- **Menu missing** – Check the version in the notification and the timestamp and first line of `/data/novablue/loader.log`. An old log cannot confirm a new launch. Include system and game versions and the last few log lines in bug reports. Remove personal information first.
- **Update** – Close the game, back up the old ELF and `/data/novablue/settings.ini`, then replace the ELF. Run one trainer at a time.
- **Remove** – Close the game and remove the ELF from your manager. Settings remain separate. Restore your backup to undo any changes saved by the game.

## Gombok / Controls

| Gomb / Button | Magyar | English |
| --- | --- | --- |
| R3 + ← | Menü nyitása és bezárása | Open or close menu |
| R3 + → | Gyorskerék, választás a jobb karral | Quick wheel, select with right stick |
| R3 + ↑ | Szabad kamera zárt menünél | Toggle free camera with menu closed |
| ↑ / ↓ | Sorváltás | Navigate |
| ← / → | Érték módosítása | Change value |
| × / ○ | Kiválasztás / vissza | Select / back |
| △ | Gyorskerékhez adás vagy levétel | Add to or remove from quick wheel |
| R3 | Keresés a menüben, ha engedélyezett | Search menu when enabled |
| L1 / R1 | Kamera le / fel | Lower / raise camera |
| L3 | Kamera gyorsítása | Speed up camera |
| □ | Ugrás a kamera helyére | Teleport to camera |

## Tesztelt konfiguráció / Tested configuration

A kiadás alapjául szolgáló, azonos funkciókat tartalmazó változat és a magyar menü hibátlanul működött a PS5 Slim 14.42-es rendszerszoftverén, a GTA VI 01.003.001-es verziójával (PPSA38500). A 0.7.0 kiadás a tesztelt változat új verziójelzéssel fordított változata.

The build underlying this release and its Hungarian menu worked without issues on a PS5 Slim running firmware 14.42 with GTA VI version 01.003.001 (PPSA38500). Release 0.7.0 retains the tested functionality and was rebuilt with the new version identifier.
