<p align="center">
  <img src="cover.jpg" width="240" alt="xbased Installer for Batocera">
</p>

<h1 align="center">xbased Installer für Batocera</h1>

<p align="center">
  <a href="https://github.com/DeLorean23/xbased-Installer-for-Batocera-/releases/latest"><b>⬇️ Download (Release v1)</b></a>
  &nbsp;|&nbsp;
  <a href="#-english">English ⬇️</a>
</p>

---

## 🇩🇪 Deutsch

Mit diesem Installer bekommt dein Batocera den Original-Xbox-Emulator **xbased** als Erweiterung des bestehenden Xbox-Systems. Neben den normalen Xbox-Spielen laufen damit auch **Chihiro-Spiele** (Arcade-Plattform auf Xbox-Basis). Du installierst ihn direkt auf dem Gerät, ganz ohne Terminal und ohne Dateien hin- und herzukopieren.

xbased ist ein Projekt von crazyriddler: https://github.com/crazyriddler/xbased
Dieser Installer ist nur die Einbindung in Batocera. Der Emulator selbst und alle Rechte daran gehören dem Original-Projekt.

### Was er macht
- Lädt die aktuelle Version von xbased von GitHub herunter, prüft sie und richtet alles ein.
- Erweitert das vorhandene **Xbox-System** um xbased. Es gibt kein neues System und keinen neuen ROM-Ordner. Deine Spiele liegen weiter in `roms/xbox`.
- Legt im Ports-Menü einen Eintrag **xbased Installer** mit Cover an. Darüber installierst du, aktualisierst, änderst Einstellungen, reparierst oder deinstallierst.
- Fragt beim Start zuerst nach der Sprache (**Deutsch** oder **English**). Die ganze Oberfläche ist dann in dieser Sprache.
- Zeigt bei jedem Vorgang einen Ladebalken mit Prozentanzeige.

### Voraussetzungen
- Batocera 43 und 44 (x86_64), **erfolgreich getestet**
- Eine **aktive Internetverbindung** auf dem Batocera für die Installation und für Updates

### Installation
1. Die ZIP aus dem [Release v1](https://github.com/DeLorean23/xbased-Installer-for-Batocera-/releases/latest) herunterladen, entpacken und den Ordner `ports` in `/userdata/roms/ports` kopieren.
2. In Batocera die Spieleliste aktualisieren und im Ports-Menü **xbased Installer** starten.
3. Mit **Installieren** den Vorgang starten und am Ende **Neu starten** wählen. Batocera startet dann komplett neu, damit alles sauber aktiv wird.

### Emulator-Auswahl
xbased arbeitet **zusammen mit xemu**. Für jedes Spiel kannst du im Batocera-Menü wählen:
- **Auto**: startet das Spiel mit xbased
- **xemu**
- **xbased**

So kannst du pro Spiel entscheiden, welcher Emulator besser läuft. Die Auswahl findest du wie gewohnt in den Spieloptionen und in den Optionen des Xbox-Systems.

### Einstellungen
Die xbased-Einstellungen findest du im Batocera-Menü beim Xbox-System, entweder für alle Spiele oder pro Spiel:
- Skalierung und Seitenverhältnis
- Hochskalierung, Downsampling und FXAA
- CRT-Filter und Signalart
- Bildrate und Shader
- Netzwerk, DNS und Online
- Spielsprache und Menüsprache

Änderungen kannst du auch direkt im Installer machen. Die Einstellung „Standard“ lässt den Wert unverändert.

### Im Spiel
- Mit **F1** rufst du **jederzeit** das xbased-Menü auf und änderst Einstellungen.
- Auch das **Rendering** kannst du jederzeit ändern. Weder Spiel noch System müssen dafür neu gestartet werden.
- Mit **Hotkey + Start** beendest du das Spiel und kommst zurück zur Spieleliste.

### Unterstützte Formate
`.iso` `.xiso` `.cci` `.chd` `.xbe` `.cue` `.gdi` `.bin` `.squashfs`

Mit `.gdi` laufen auch Chihiro-Spiele.

### xemu-Spielstände
Die Spielstände aus xemu kannst du im xbased-Menü importieren. Diese Funktion ist experimentell und ohne Garantie.

### Aktualisieren, Reparieren, Deinstallieren
- **Aktualisieren**: holt die neueste xbased-Version.
- **Reparieren**: richtet die Einbindung neu ein, falls etwas fehlt.
- **Deinstallieren**: entfernt alles restlos. Auf Wunsch bleiben deine Spielstände erhalten, oder du löschst sie mit.

---

<a name="english"></a>
## 🇬🇧 English

With this installer your Batocera gets the original Xbox emulator **xbased** as an extension of the existing Xbox system. Besides regular Xbox games, **Chihiro games** (arcade platform based on the Xbox) run as well. You install it right on the device, with no terminal and no copying files back and forth.

xbased is a project by crazyriddler: https://github.com/crazyriddler/xbased
This installer only integrates it into Batocera. The emulator itself and all rights to it belong to the original project.

### What it does
- Downloads the current version of xbased from GitHub, verifies it and sets everything up.
- Extends the existing **Xbox system** with xbased. There is no new system and no new ROM folder. Your games stay in `roms/xbox`.
- Adds an **xbased Installer** entry with a cover to the Ports menu. From there you install, update, change settings, repair or uninstall.
- Asks for the language first when it starts (**Deutsch** or **English**). The whole interface then uses that language.
- Shows a progress bar with a percentage for every action.

### Requirements
- Batocera 43 and 44 (x86_64), **successfully tested**
- An **active internet connection** on the Batocera for installation and updates

### Installation
1. Download the ZIP from [Release v1](https://github.com/DeLorean23/xbased-Installer-for-Batocera-/releases/latest), unzip it and copy the `ports` folder to `/userdata/roms/ports`.
2. In Batocera, update the game list and start **xbased Installer** from the Ports menu.
3. Start the process with **Install** and choose **Restart** at the end. Batocera then restarts completely so everything is active cleanly.

### Emulator selection
xbased works **together with xemu**. For every game you can choose in the Batocera menu:
- **Auto**: starts the game with xbased
- **xemu**
- **xbased**

This lets you decide per game which emulator runs better. You find the choice as usual in the game options and in the options of the Xbox system.

### Settings
You find the xbased settings in the Batocera menu at the Xbox system, either for all games or per game:
- Scaling and aspect ratio
- Upscaling, downsampling and FXAA
- CRT filter and signal type
- Frame rate and shaders
- Network, DNS and online
- Game language and menu language

You can also change settings directly in the installer. The setting "Default" leaves the value unchanged.

### In the game
- Press **F1** **at any time** to open the xbased menu and change settings.
- You can also change the **rendering** at any time. Neither the game nor the system has to be restarted.
- Press **Hotkey + Start** to quit the game and return to the game list.

### Supported formats
`.iso` `.xiso` `.cci` `.chd` `.xbe` `.cue` `.gdi` `.bin` `.squashfs`

With `.gdi`, Chihiro games run as well.

### xemu saves
You can import saves from xemu in the xbased menu. This feature is experimental and comes without any guarantee.

### Update, repair, uninstall
- **Update**: fetches the latest xbased version.
- **Repair**: sets up the integration again if something is missing.
- **Uninstall**: removes everything completely. If you want, your saves are kept, or you delete them too.

---

<p align="center">Created by DeLorean23</p>
