# Inhalt
- <details>
  <summary>
  Voraussetzungen 
  </summary>

  * [Unterstützte Betriebssysteme](#unterstützte-betriebssysteme)
  * [Unterstützte IDE](#unterstützte-ide)
 </details>

- <details>
  <summary>
  Installation unter Windows
  </summary>

  * [Voraussetzungen / Ressourcen](#voraussetzungen--ressourcen)
    + [Visual Studio](#visual-studio)
    + [CMake](#cmake)
    + [WSL](#wsl)
    + [Git](#git)
  * [Die Codebase](#die-codebase)
    + [Den Simulator bauen](#den-simulator-bauen)
  </details>

- <details>
  <summary>
  Installation unter Ubuntu (Linux)  
  </summary>

  * [Voraussetzungen / Ressourcen](#voraussetzungen--ressourcen-1)
    + [Known Issues](#known-issues)
    + [Visual Studio Code](#visual-studio-code)
    + [Benötigte Packages und Software installieren](#benötigte-packages-und-software-installieren)
    + [Git konfigurieren](#git-konfigurieren)
  * [Die Codebase](#die-codebase-1)
    + [Den Simulator bauen](#den-simulator-bauen-1)
  </details>

- <details>
  <summary>
  Den NAO flashen  
  </summary>
  
  * [Kindschen Modus](#kindschen)
  * [RoboCup Spieler](#robocup)
</details>


***


# Voraussetzungen

## Unterstützte Betriebssysteme
- Ubuntu 20.04
- Ubuntu 22.04 (wenn man den Code über die Konsole mit `NO_CLION=true` baut)
- Windows 10 (bis End of Life im Oktober 2025)
- Windows 11
- ~~MacOS~~ (zwar theoretisch unterstützt, wird es derzeit von keinem Team-Mitglied aktiv genutzt)

## Unterstützte IDE
- Visual Studio Community Edition 2022
- Visual Studio Community Edition 2019
- Visual Studio Code
- ~~CodeLite~~
- ~~XCode~~

# Installation unter Windows

## Voraussetzungen / Ressourcen

### Visual Studio
Zunächst installiere Visual Studio Community Edition 2022 in der aktuellsten Version (derzeit 17.11.4).

Hierzu folge einfach dem Link hierunter und klicke den "Herunterladen"-Button oben auf der Seite.
https://visualstudio.microsoft.com/de/vs/community/

![DownloadVS2022](https://github.com/user-attachments/assets/eb9109d7-be48-4b77-a008-ea8d1ce66d24)

Führe die heruntergeladene Datei `VisualStudioSetup.exe` aus, bis Du den 'Visual Studio Installer' Screen siehst. Wähle den Tab für 'Verfügbare' Versionen von Visual Studio und wähle 'Installieren' für 'Visual Studio 2019 Community'. In einem darauffolgenden Fenster musst Du nun die folgenden Optionen wählen:

- Workload 'Desktop development with C++'
- Packages: MSVC v143 - VS 2022 C++ x86/x64 buildtools
- Packages: MSVC v142 - VS 2019 C++ x86/x64 buildtools (für Kompatibilität)
- Windows 10/11 SDK (neueste)
- C++-ATL für die neuesten Build-Tools (derzeit v143)

❗ ❗ Die Optionen können je nach Sprache Deines Systems etwas andere Bezeichnungen haben, die aber i.d.R. direkte Übersetzungen sind. ❗ ❗ 

![FeaturesToInstallVSCE22](https://github.com/user-attachments/assets/23fc37fd-e960-471e-be04-2cb7aef90551)

Wähle abschließend 'Installieren' um die Installation von Visual Studio 2019 Community abzuschließen. Wir kommen später zu Visual Studio zurück, sobald alles installiert ist.

### CMake
Der Simulator und alle dazugehörigen Dateien müssen mit CMake gebaut werden. Bevor wir das Repository aus dem Internet ziehen, müssen wir daher CMake installieren. Folge einfach [diesem Link](https://cmake.org/download/), lade den Installer herunter (in der angegebenen Liste die .msi-Datei) und folge den Installationsanweisungen.

![CMakeInstaller](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25372247/12cdc561-b814-4ae6-8d48-21e9a51cc0ff)

❗ ❗  Bei der Installation möchtest du das Häkchen bei 'CMake zum System-PATH für alle Nutzer hinzufügen' setzen. ❗ ❗ 

![setPATH](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25372247/0eda69c0-62b8-4f34-8be5-ecbf1b131e94)

### WSL
WSL steht für 'Windows Subsystem for Linux' und befähigt Windows-Nutzer dazu eine Linux-Distribution unter Windows zu installieren. Wir brauchen WSL, um später an der CodeBase zu arbeiten, sowie für den Build-Prozess des Simulators.

Zum Installieren von WSL findest Du hier eine Anleitung:
- https://docs.microsoft.com/de-de/windows/wsl/setup/environment

Folge diesen Anweisungen bis zum Abschnitt: 'Update and Upgrade Packages'. Dann starte WSL, indem Du `wsl` in der PowerShell oder im cmd-Terminal eingibst. Sobald WSL aktiv ist gib die folgenden Kommandos ein, um die notwendigen Packages und Module zu installieren:

`sudo apt update && sudo apt upgrade`

`sudo apt install clang cmake git graphviz libasound-dev libglew-dev libqt5opengl5-dev libqt5svg5-dev lld llvm net-tools ninja-build pigz qtbase5-dev rsync wish xterm xxd`

Sobald alles fertig ist, gib `exit` in die Konsole ein, um WSL wieder zu verlassen. Es wird empfohlen nach der Installation aller notwendigen Komponenten in WSL das System neu zu starten.

### Git

Zu guter letzt benötigen wir Git, um mit Versionskontrolle gemeinsam am Projekt arbeiten zu können. Downloade Git für dein Windows10-System und installiere es über folgenden Link:

- https://git-scm.com/download/win

Um Probleme mit der Zeichensetzung zu vermeiden und zu überprüfen, dass die Installation erfolgreich war, öffne erneut deine Powershell und gib folgende Befehle ein:

`git config --global core.autocrlf input`
`git config --global core.eol lf`

Wenn diese Befehle ohne weiteren Kommentar durchlaufen, bedeutet dies, dass Git auf deinem System installiert ist und die Konfiguration der Zeichensetzung erfolgreich war.

## Die Codebase

Nachdem alle Voraussetzungen installiert und eingerichtet sind, kannst du nun die Codebase klonen. Hierzu wählst du zuerst einen Ort aus, wo du das Repository speichern möchtest. Gängig ist ein Ordner `Workspace` oder `Development` im Home-Verzeichnis.

### Einrichten des Speicherorts in der Konsole
Wenn du mit der Konsole noch wenig vertraut bist und den Speicherort lieber von Hand anlegen willst, überspringe diesen Schritt

Für dieses Tutorial gehen wir davon aus, dass wir einen Ordner `Development` im Home-Verzeichnis anlegen wollen, also müssen wir in einer Konsole unserer Wahl (empfohlen: Powershell) erst da hin navigieren. Das geht mit dem Shortcut `cd ~` (die Tilde bringt einen immer zu HOME)

Hier erstellen wir nun ein neues Verzeichnis namens Development mit `mkdir Development`

Zuletzt müssen wir in dieses Verzeichnis wechseln mit `cd Development`.

### Einrichten des Speicherorts ohne Konsole
Wenn du deinen Speicherort schon mit Konsole eingerichtet hast, überspringe diesen Schritt.

Für dieses Tutorial gehen wir davon aus, dass wir einen Ordner `Development` im Home-Verzeichnis anlegen wollen, also müssen wir erst da hin navigieren:
- Öffne den Dateiexplorer und suche links in der Leiste nach `Dieser PC`
- Aus dieser Ansicht heraus kannst du dann die Festplatte anwählen, auf der dein Betriebssystem installiert ist (i.d.R. C)
- Hier navigierst du dann in den Ordner Benutzer (wenn dein Betriebssystem in einer anderen Sprache eingerichtet wurde, ist dieser Ordnername evtl übersetzt)
- Zuletzt öffnest du den Ordner mit deinem Benutzernamen und du befindest dich im Home-Verzeichnis

Einmal im Home-Verzeichnis angekommen, kannst du mit `Rechtsklick > Neuer Ordner` ein neues Verzeichnis anlegen, welches du dann in Development umbenennst und öffnest.

Spätestens ab hier brauchen wir aber die Konsole. Bestenfalls hast du eine Konsolen-App, wie `Terminal` installiert, dann kannst du einfach in den noch leeren Ordner rechtsklicken und aus dem Dropdown-Menü `In Terminal öffnen` auswählen.

Ansonsten öffne die Powershell (Start>Powershell) und gib ein `cd ~` um ins Home-Verzeichnis zu wechseln.
Nutze von hier aus den `cd`-Befehl, um zu deinem Verzeichnis zu gelangen. Im Beispielfall `cd Development`

### Das Repository klonen
Mit `git clone --recursive https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL.git` klonst du nun das Repository in deinen lokalen Ordner

❗ ❗ ACHTUNG: Vergiss das `--recursive` in dem Befehl nicht. Ohne rekursives Klonen bekommst du nicht das vollständige Repository und es wird an deinem Ende nicht bauen. ❗ ❗ 

📓 Ein gutes Indiz dafür, dass man es falsch gemacht hat ist, wenn das Repository quasi sofort geklont ist. Wegen der Rekursion sollte es eigentlich einen Moment dauern.

### Den Simulator bauen

Nachdem du das Repository geklont hast, navigiere in der PowerShell zum Ordner `Make/VS2022`:
`cd R2K-SPL/Make/VS2022`
Führe dort das folgende Kommando aus:
`./generate`
Dieses Kommando führt ein Skript aus, welches die notwendigen Konfigurationen vornimmt, damit das Projekt aus der IDE oder Konsole heraus gebaut werden kann. Wenn es erfolgreich durchgelaufen ist, sollte es in Deiner PowerShell wie im folgenden Bild aussehen. Wichtig ist zu bemerken, dass vier verschiedene Build-Targets (im Bild rot unterstrichen) erfolgreich gebaut wurden. Wenn mit einem dieser Targets etwas nicht stimmt, könnte später der Simulator evtl nicht funktionieren.

![GoodGenerate](https://github.com/user-attachments/assets/da8c5ea0-fcc7-4ccc-a201-2ad69a6bd6fd)

❗ ❗Achtung: Nach aktuellem Stand funktioniert das `generate`-Skript nicht auf allen Maschinen und es gibt einen `CMake Error: Unable to (re)create the private pkgRedirects directory`. Wenn ihr auf diesen Error stoßen solltet, müssen die Befehle aus dem Skript manuell ausgeführt werden. Wir arbeiten daran die Ursache für diesen Bug zu finden und zu beheben.❗ ❗

#### Projekt manuell generieren
Wenn das `generate`-Skript funktioniert hat, könnt ihr diesen Unterpunkt überspringen.

Um manuell das Generier-Skript auszuführen, müssen die folgenden Befehle nacheinander in der Konsole ausgeführt werden:
- `cmake.exe -G "Visual Studio 17 2022" -A x64 -S ../Common -B ../../Build/Windows/CMake` um das Windows-Target und die SLN-Datei zu bauen
- `bash`, um das Terminal in ein Bash-Terminal umzuwandeln
- `ln -s ../../Build/Windows/CMake/B-Human.sln B-Human.sln`, um die SLN-Datei im aktuellen Ordner zu linken (Dies ist nur notwendig, wenn keine SLN-Datei im Ordner vorhanden ist. Wenn man es trotz vorhandener Datei tut passiert aber auch nichts schlimmes, es gibt nur eine weitere Fehlermeldung.
- `cmake -DCMAKE_BUILD_TYPE=Debug -DBUILD_NAO=ON -G Ninja -S ../Common -B ../../Build/Linux/CMake/Debug`
- `cmake -DCMAKE_BUILD_TYPE=Develop -DBUILD_NAO=ON -G Ninja -S ../Common -B ../../Build/Linux/CMake/Develop`
- `cmake -DCMAKE_BUILD_TYPE=Release -DBUILD_NAO=ON -G Ninja -S ../Common -B ../../Build/Linux/CMake/Release`

Die letzten drei Befehle generieren die Targets für die jeweiligen Build-Modi. Wenn diese Befehle durchgelaufen sind, ist das Ganze äquivalent dazu, dass `generate`-Skript ausgeführt zu haben.

#### Den Code bauen
Im nächsten Schritt möchten wir Visual Studio 2022 und darin die Datei `B-Human.sln` öffnen. Man findet diese Datei im Projektordner unter `R2K-SPL/Build/Windows/CMake`. Sobald Du die Datei geladen hast kannst du oben im Fenster in einem Dropdown-Menü die gewünschte Konfiguration (Debug, Develop, Release) laden:
- `Debug` braucht am längsten zu Laden und liefert die langsamste Simulation, dafür bekommt man ALLES an Debug-Information ausgewertet
- `Release` ist die schnellste Option und schaltet sämtliche Sammlung von Debugging-Information ab, sodass man die Rechenleistung für die reine Simulation verwenden kann.
- `Develop` ist ein Zwischending, welches die wichtigsten Debug-Infos sammelt, aber dennoch Abstriche macht, um performant zu bleiben. In der Regel verwenden wir für die Entwicklung die Einstellung `Develop`.

Nun hast du mehrere Optionen das Projekt zu bauen:
- Rechtsklick im Solution-Explorer und dann `Erstellen`/`Neu erstellen` anwählen (dies ist vor allem dann sinnvoll, wenn man bestimmte Teile des Projekts bauen will, nicht aber das gesamte Projekt neu bauen muss.
- mit dem Tastaturkürzel 'Strg + F5' (baut die aktuell eingestellte Konfiguration, ähnlich dem Play-Button)
- "Debuggen -> Ohne Debuggen Starten" aus den Dropdown-Menüs in der oberen Zeile
- Der grüne Play-Button am oberen Ende

Der Simulator wird einige Zeit brauchen, um gebaut zu werden.

![VisualStudioWhereButtons](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25372247/92cdad5d-f28c-4651-8636-029549a8ddef)

# Installation unter Ubuntu (Linux)

## Voraussetzungen / Ressourcen

❗ Achtung: Der Simulator, sowie dazugehörige und dafür benötigte Komponenten und Software werden mit Ubuntu-Versionen neuer als 20.04 zwar funktionieren, es kann aber vereinzelt zu Problemen kommen, zu denen individuell nachgebessert werden muss. ❗ 

### Known Issues
- VSCode: Installiert man VSCode über das Software-Center oder die Konsole, kann es sein, dass ein neueres Ubuntu Probleme damit hat und einige Funktionen der IDE nicht richtig funktionieren. Es wird empfohlen die `.deb`-Datei von der VSCode-Webseite herunterzuladen und VSCode damit zu installieren.
- Clang: Es kann vorkommen, dass trotz scheinbar fehlerfreier Installation ein Fehler auftaucht, bei dem der C-Compiler sich darüber beschwert nicht richtig zu funktionieren. Der Fehler liest sich in etwa als `Clang can't build a simple test program`. In der Regel lässt sich dieser Fehler beheben, indem man die Paketliste aus dieser Anleitung nochmal installiert. Ubuntu repariert/aktualisiert dann bei einer Reinstallation alle möglicherweise fehlerhaften und/oder inaktuallen Pakete, was den Fehler bisher immer behoben hat.

### Visual Studio Code
Zunächst installiere Visual Studio Code. Dies geht normalerweise über das Software-Center oder, wenn man das bevorzugt, über die Konsole. Wie oben erwähnt kann die Version aus dem Paketmanager mit neueren Ubuntu-Versionen aber Probleme machen, weswegen wir empfehlen die `.deb`-Datei auf der Download-Seite von VSCode herunterzuladen: https://code.visualstudio.com/download

### Benötigte Packages und Software installieren

Man kann die benötigten Pakete und Software in Ubuntu einfach in einem Rutsch über die Konsole installieren. Gib die folgenden Kommandos ein, um die notwendigen Packages und Module zu installieren:

`sudo apt update && sudo apt upgrade`

`sudo apt install clang cmake git graphviz libasound-dev libglew-dev libqt5opengl5-dev libqt5svg5-dev lld llvm net-tools ninja-build pigz qtbase5-dev rsync wish xterm xxd`

### Git konfigurieren

Um Probleme mit der Zeichensetzung zwischen Betriebssystemen zu vermeiden, gib folgende Befehle in die Konsole ein:

`git config --global core.autocrlf input`
`git config --global core.eol lf`

## Die Codebase

Nachdem alle Voraussetzungen installiert und eingerichtet sind, kannst du nun die Codebase klonen. Wechsle hierzu mit dem `cd`-Befehl in das Verzeichnis deiner Wahl, in welches du das Repository klonen willst oder alternativ: Navigiere mit dem installierten File-Explorer zu diesem Ordner und öffne darin eine Konsole.

Richte mit `mkdir R2K` einen Ordner für die Arbeiten am Projekt ein, dieser darf wenn Du möchtest auch gerne anders als `R2K` heißen. Ich empfehle diesen Namen aber, weil dieses Setup auch in anderen Teilen dieses Wikis referenziert wird und Du damit im Zweifelsfall das gleiche Setup hast, wie im Wiki.

Mit `cd R2K` kannst du nun in dein neu angelegtes Verzeichnis wechseln und hier hinein klonen wir jetzt unser Repository. Führe dazu den folgenden Befehl aus:
`git clone --recursive https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL.git`

❗ ❗ ACHTUNG: Vergiss das `--recursive` in dem Befehl nicht. Ohne rekursives Klonen bekommst du nicht das vollständige Repository und es wird an deinem Ende nicht bauen. ❗ ❗ 

📓 Ein gutes Indiz dafür, dass man es falsch gemacht hat ist, wenn das Repository quasi sofort geklont ist. Wegen der Rekursion sollte es eigentlich einen Moment dauern.

### Den Simulator bauen

Nachdem du das Repository geklont hast, öffne es mit VSCode. In VSCode öffne nun eine integrierte Konsole (im Menü `Ansicht>Konsole` oder über das Kürzel `Strg + Shift + ~`) und führe dort das folgende Kommando aus:
`Make/VSCode/generate`

Dies kopiert die Einstellungen von Make/VSCode/default_settings in den _.vscode_ ordner. Diese Settings sind nur ein Anfang. Konfiguriere dein VSCode so, wie du es gerne hast!

Um empfehlenswerte Extentions zu installieren, navigiere zum Extentions Tab, gebe in die Suchleiste `@recommended` ein und drücke auf das Cloud Icon.

📓 Notiz: Es ist möglich, dass die Workspace Settings nicht direkt von VSCode gesehen werden. Im diesem Fall muss VSCode neu gestartet werden.

![recommended_extensions](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25372247/2eb295f2-8e57-445c-9034-58c4da4dea01)

Mit diesen Extensions ist das Arbeiten an diesem Projekt erleichtert:

* CSV Dateien können als Preview geöffnet werden (r-click > open as preview)
* Git Blame wird am Ende jeder Zeile angezeigt
* mit /\*\* ENTER können Doxygen Comment Blocks generiert werden
* Auf der unteren Taskleiste gibt es Build und Run Buttons für den Simulator

![Buttons](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25372247/13a96ccd-a3eb-49f3-bc2b-904901087c15)

Der Code kann nun mit diesen Buttons gebaut werden, die Konfiguration (ob Debug, Develop oder Release) ist dabei in der jeweiligen Beschriftung der Buttons gegeben.

Der Simulator wird einige Zeit brauchen, um gebaut zu werden.


# Den NAO flashen

## Vom Fußball- in den Kindchen-Modus

Als Kindchen-Modus bezeichnen wir intern den vom Hersteller gestellten Modus mit dem NAOQi Betriebssystem, welches standardmäßig in Schul-Settings eingesetzt wird. Zu Einsätzen außerhalb des RoboCup (z.B. in der Lehre) kann man einem NAO das Default-Image wieder aufspielen. 

### Vorbereitung

Zur Vorbereitung sollte man 4 Dinge bereit halten:

1. Den NAO Flasher (Download [hier](https://www.aldebaran.com/en/support/nao-6/downloads-softwares))
2. Ein Image-File mit dem [Betriebssystem NAOQi](https://www.robotlab.com/hubfs/2.8.7.4_20210820_094013.opn) vom Hersteller
3. Einen unformatierten USB-Stick
4. Einen (bestenfalls) voll aufgeladenen NAO

### Flashen

Das Flashen selbst ist dank des Flasher-Programms ziemlich einfach:

1. Kopiere das Betriebssystem auf den USB-Stick
- Starte den Flasher im Admin-Modus (Rechtsklick + "Als Administrator ausführen" oder mit "sudo" unter Linux)
- Suche in der Dateisuche nach der OPN-Datei mit dem Betriebssystem-Image und wähle sie an
- Wähle aus dem Dropdown-Menü den vorbereiteten USB-Stick
- Starte den Prozess mit dem Button `Write`
- Das Konsolenfenster informiert dich über den Prozess und sagt dir, wann du den USB-Stick entfernen darfst

2. Flashe den NAO mit dem USB Stick
- Sorge dafür, dass der NAO ausgeschaltet ist
- Stecke den USB-Stick in die vorgesehene Aussparung am Hinterkopf des NAO
- Drücke für etwa 6 Sekunden auf den Chest-Button, bis dieser blau aufleuchtet
- Wenn der Chestbutton beim Loslassen nicht weiter blau flimmert, fahre den Roboter herunter und versuche es erneut
- Sobald der Chestbutton blau flimmert ist der Flashing-Prozess eingeleitet, lass dem Roboter etwas Zeit um diesen Prozess abzuschließen
- Wenn der Roboter fertig ist, spielt er einen Startup-Sound ab

### Quelle

Als Quelle für diesen Teil der Anleitung dient diese [Anleitung von RobotLab](https://www.robotlab.com/hubfs/NAO%20V6%202.8.7%20Guide.pdf?hsCtaTracking=22aaeced-52b8-4bdc-8e1a-869a379ad39e%7Cdf690622-6b7f-4607-8531-15a4862cf0ae). Wir haben Sie hier nochmal verlinkt, für den Fall, dass es bei Robotlab auf der Seite Änderungen gibt und unsere Links nicht mehr aktuell sind. Sollte der Link zu dieser Anleitung auch ins Leere führen, bitte meldet euch bei uns.

## Vom Kindchen zum RoboCup-Spieler

Gleich, wie in der Anleitung von RobotLab, wird auch das RoboCup-Betriebssystem auf die NAOs geflasht. Hierzu wird eine spezielle ```.opn```-Datei benötigt, die öffentlich nicht zugänglich gemacht werden soll. Bei Bedarf kann man das Team über [E-Mail](mailto:rzwei.kickers@hs-kl.de) oder im [Discord](https://discord.gg/pSPruthy6T) nach Zugang fragen.