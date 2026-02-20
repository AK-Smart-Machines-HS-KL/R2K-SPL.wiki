# Installation unter Ubuntu (Linux)

## Voraussetzungen / Ressourcen

- Rechner mit Ubuntu 22.04 LTS oder neuer

Zunächst möchten wir dafür sorgen, dass euer Ubuntu-System allgemein bereits auf dem aktuellsten Stand ist. Daher empfehlen wir zunächst die die folgenden Update-Befehle auszuführen

```bash
sudo apt update && sudo apt upgrade
```

### Visual Studio Code
<img width=70% alt="VSCode Interface" src="https://github.com/user-attachments/assets/a0b70698-a33d-41ab-a069-24343dd29265" align="left" />
Visual Studio Code ist ein umfangreicher Editor und im Rahmen dieses Projekts die Entwicklungsumgebung, die wir verwenden. Man kann es einfach über den Ubuntu-eigenen App-Store installieren. Möchte man die Installation über das Terminal ausführen, so ist der Befehl

```bash
sudo snap install code
```

Sollte die VSCode-Version aus dem Snap-Store aus irgendeinem Grund Probleme machen, empfehlen wir die `.deb`-Datei auf der Download-Seite von VSCode herunterzuladen (https://code.visualstudio.com/download) und VSCode damit zu installieren.

Die heruntergeladene Datei sollte in etwa `code_1.109.4-1771257466_amd64.deb` heißen. (die Zahlen haben was mit Versionierung zu tun und könnten bei euch anders ausfallen).

Die `.deb`-Datei könnt ihr im Terminal mit folgenden Befehlen installieren:
+ mit `apt` (empfohlen)

```bash
sudo apt install ./dateiname.deb
```
+ mit `dpkg`

```bash
sudo dpkg -i filename.deb
```
### Benötigte Packages und Software installieren

<img width=35% alt="Terminal during update" align="left" src="https://github.com/user-attachments/assets/9a9531e8-8d65-4a0c-a810-8bb6c58df036" />

Zur Ausführung der Software werden mehrere verschiedene Packages benötigt, die man in Ubuntu einfach in einem Rutsch über die Konsole installieren kann. Gib die folgenden Kommandos ein, um die notwendigen Packages und Module zu installieren:

```
sudo apt update && sudo apt upgrade
```
um dein System sicher auf dem aktuellsten Stand zu haben (und für den Fall, dass du es oben übersprungen hast)

```bash
sudo apt install clang cmake git graphviz libasound-dev libglew-dev libqt5opengl5-dev libqt5svg5-dev lld llvm net-tools ninja-build pigz qtbase5-dev rsync wish xterm xxd build-essential
```

### Git

<img src="https://github.com/user-attachments/assets/955ab867-7d6b-4e82-95fe-549d796d21ac" align="left" width=10% alt="Git Logo">
Die Versionskontrollsoftware Git wurde eben mit den vielen anderen Software-Paketen zusammen installiert. Da wir Entwickler mit verschiedenen Betriebssystemen haben und dein System noch nicht weiß wer du online bist, müssen wir kurz einige Kleinigkeiten konfigurieren.

+ Um Probleme mit der Zeichensetzung (im Speziellen Zeilenumbrüche) zwischen Betriebssystemen zu vermeiden, gib folgende Befehle in die Konsole ein:

```bash
git config --global core.autocrlf input
git config --global core.eol lf
```
+ Um deine Identität auf dem System einzurichten (achte hier darauf, dass du deine persönlichen Daten für die Platzhalter einsetzt). Wenn du `git` bereits für andere Projekte verwendest, führe diesen Schritt erst nach dem Klonen des Repository im selbigen aus und lasse dabei den Teil `--global` weg (`global` ist eine Einstellung für das ganze System und könnte die Daten in bereits eingerichteten Repositories überschreiben).

```bash
git config --global user.name "Vorname Nachname"
```

```bash
git config --global user.email "deine.mail@provider.endung"
```

## Die Codebase

Nachdem alle Voraussetzungen installiert und eingerichtet sind, kannst du nun die Codebase klonen. Wechsle hierzu mit dem `cd`-Befehl in ein Workspace-Verzeichnis deiner Wahl. Wenn du noch kein Workspace hast, kannst du dir erst ein Workspace-Verzeichnis einrichten. Wenn das alles schon feststeht kannst du den Teil überspringen und direkt [das Repository klonen](#repository-klonen)

### Workspace einrichten

<img width=30% alt="Opening a Terminal window from file-system" src="https://github.com/user-attachments/assets/f99244f3-b5ce-402a-b335-a120e55dccb8" align="left"/>

Die R-ZWEI KICKERS richten in der Regel im Home-Verzeichnis ein Workspace namens `Develop` ein und klonen relevante Repositories da hinein. Im folgenden Abschnitt arbeiten wir also mit einem Workspace namens `Develop`, auch wenn er bei euch anders heißen kann.

Im Terminal ist das Erstellen ein einfacher Drei-Schritte-Prozess:
+ Navigiere zum Home-Verzeichnis

```bash
cd ~
```
+ Erstelle ein Verzeichnis für deinen Workspace. Wenn du schon ein gleichnamiges Verzeichnis hast, wird das System einen Fehler werfen: `mkdir: cannot create directory ‘Develop’: File exists`. Das ist in Ordnung, du kannst dann einfach mit dem nächsten Schritt weitermachen.

```bash
mkdir Develop
```
+ Öffne deinen Workspace (hier den Ordner `Develop`)

```bash
cd Develop
```
Alternativ kann man sich natürlich auch im File-Explorer das Verzeichnis erstellen und mit Rechtsklick ein Terminal-Fenster darin öffnen (s. Abbildung).

### Repository klonen

Wir haben erfolgreich zum Workspace-Verzeichnis (hier `Develop`) navigiert und hier hinein klonen wir jetzt unser Repository. Führe dazu den folgenden Befehl aus:

```bash
git clone --recursive https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL.git
```

❗ ❗ ACHTUNG: Vergiss das `--recursive` in dem Befehl nicht. Ohne rekursives Klonen bekommst du nicht das vollständige Repository und es wird an deinem Ende nicht bauen. ❗ ❗ 

📓 Ein gutes Indiz dafür, dass man es falsch gemacht hat ist, wenn das Repository quasi sofort geklont ist, selbst auch schwächeren Rechnern. Wegen der Rekursion sollte es eigentlich einen Moment dauern, da hintereinander Submodule mit geklont werden.

### Das Projekt in VSCode öffnen

Nachdem du das Repository geklont hast, öffne es mit VSCode. Vom Terminal aus geht das in zwei Befehlen:
+ Navigiere in den Repository Ordner

```bash
cd R2K-SPL
```

+ Öffne VSCode an dieser Stelle

```bash
code .
```

Alternativ kannst du über das grafische Interface VSCode öffnen und dann mit `Strg + K + O` den `Projekt öffnen` Dialog triggern, über den du dann zum Projekt `R2K-SPL` navigieren und das Projekt öffnen kannst.

### Den Simulator bauen

In VSCode öffne nun eine integrierte Konsole (im Menü `Ansicht>Konsole` oder über das Kürzel `Strg + Shift + ~`) und führe dort die folgenden Kommandos aus:
+ Navigiere ins Verzeichnis `Make/VSCode`

```bash
cd Make/VSCode
```

+ Führe das `generate`-Skript aus

```bash
./generate
```

+ Navigiere zurück zum Projektverzeichnis

```bash
cd ../..
```

Diese Sequenz kopiert unsere Voreinstellungen von `Make/VSCode/default_settings` in den `_.vscode_`-Ordner. Diese Voreinstellungen sind nur ein Anfang. Konfiguriere dein VSCode gerne so, wie du es magst!

![recommended_extensions](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25372247/2eb295f2-8e57-445c-9034-58c4da4dea01)

Um empfehlenswerte Extentions zu installieren, navigiere zum Extentions Tab, gebe in die Suchleiste `@recommended` ein und drücke auf das Cloud Icon.

📓 Notiz: Es ist möglich, dass die Workspace Settings nicht direkt von VSCode gesehen werden. Im diesem Fall muss VSCode neu gestartet werden.

Mit diesen Extensions sollte das Arbeiten an diesem Projekt erleichtert werden:

+ CSV Dateien können als Preview geöffnet werden (r-click > open as preview)
+ Git Blame wird am Ende jeder Zeile angezeigt
+ mit /\*\* ENTER können Doxygen Comment Blocks generiert werden
+ Auf der unteren Taskleiste werden dank des vorhin ausgeführten `generate`-Skripts `Build`- und `Run`-Buttons für den Simulator gerendert

![Buttons](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25372247/13a96ccd-a3eb-49f3-bc2b-904901087c15)

Der Code kann nun mit diesen Buttons gebaut werden ohne dass man jedes Mal die Konsolenbefehle ausführen muss. Die Konfiguration (ob `Debug`, `Develop` oder `Release`) ist dabei in der jeweiligen Beschriftung der Buttons gegeben.

Der Simulator wird einige Zeit brauchen, um gebaut zu werden.