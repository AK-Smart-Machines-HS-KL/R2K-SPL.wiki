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
git config --global user.email "deine_email@beispiel.com"
```

## Die Codebase

Nachdem alle Voraussetzungen installiert und eingerichtet sind, kannst du nun die Codebase klonen. Wechsle hierzu mit dem `cd`-Befehl in ein Workspace-Verzeichnis deiner Wahl. Wenn du noch kein Workspace hast, kannst du dir erst ein Workspace-Verzeichnis einrichten. Wenn das alles schon feststeht kannst du direkt [zum nächsten Schritt springen](#ssh-einrichten)

### Workspace einrichten

<img width=30% alt="Opening a Terminal window from file-system" src="https://github.com/user-attachments/assets/f99244f3-b5ce-402a-b335-a120e55dccb8" align="left"/>

Die R-ZWEI KICKERS richten in der Regel im Home-Verzeichnis ein Workspace namens `Develop` ein und klonen relevante Repositories da hinein. Im folgenden Abschnitt arbeiten wir also mit einem Workspace namens `Develop`, auch wenn er bei euch anders heißen kann.

Im Terminal ist das Erstellen ein einfacher Drei-Schritte-Prozess:

1. Navigiere zum Home-Verzeichnis

   ```bash
   cd ~
   ```

2. Erstelle ein Verzeichnis für deinen Workspace.
   Wenn du schon ein gleichnamiges Verzeichnis hast, wird das System einen Fehler werfen:
   `mkdir: cannot create directory ‘Develop’: File exists`.
   Das ist in Ordnung, du kannst dann einfach mit dem nächsten Schritt weitermachen.

   ```bash
   mkdir Develop
   ```

3. Öffne deinen Workspace (hier den Ordner `Develop`)

   ```bash
   cd Develop
   ```

Alternativ kann man sich natürlich auch im File-Explorer das Verzeichnis erstellen und mit Rechtsklick ein Terminal-Fenster darin öffnen (s. Abbildung).

### SSH einrichten

Um effektiv mit GitHub-Repositories zu arbeiten verwenden wir SSH (=Secure Shell), ein Netzwerkprotokoll, welches deinem Computer erlaubt mit dem Remote Repository über das Internet zu kommunizieren.

#### Einen neuen SSH-Key anlegen

1. Öffne ein Terminal (oder verwende das noch offene Terminal, falls du es noch nicht geschlossen hast)

2.  Generiere den benötgten Key lokal auf deiner Maschine

   ```shell
   ssh-keygen -t ed25519 -C "deine_email@beispiel.com"
   ```

   > \[!Anmerkung]
   > Wenn du auf einem Legacy-System arbeitest, das den Ed25519-Algorithm nicht unterstützt, verwende:
   >
   > ```shell
   > ssh-keygen -t rsa -b 4096 -C "deine_email@beispiel.com"
   > ```

   Hiermit wird ein neuer SSH-Key angelegt, mit der angegebenen E-Mail-Adresse als Label.

   ```shell
   > Generating public/private ALGORITHMUS key pair.
   ```

   Es kommt evtl ein Prompt `Enter a file in which to save the key`. Drücke **Enter** um den default Speicherort zu akzeptieren.
   Bitte beachte, dass für zuvor generierte SSH-Keys `ssh-keygen` evtl danach fragt, diese zu überschreiben.
   In diesem Fall wird empfohlen einen selbst benannten SSH-Key zu erstellen.
   Um das zu bewerkstelligen, gib den default Speicherort an und ersetze `id\_ALGORITHMUS` mit deinem selbst erstellten Key-Namen.

   ```shell
   > Enter a file in which to save the key (/Users/DU/.ssh/id_ALGORITHMUS): [Press enter]
   ```
3. Wenn der Prompt kommt, gib zweimal ein sicheres Passwort an. Wenn du hier einfach **Enter** drückst, wird das Passwort übersprungen.
   Bei Arbeits-Computern und generell Rechnern, die nicht privat von dir genutzt werden, wird das Setzen eines Passworts aber dringend empfohlen.

   ```shell
   > Enter passphrase (empty for no passphrase): [Type a passphrase]
   > Enter same passphrase again: [Type passphrase again]
   ```

#### Den SSH-Key dem `ssh-agent` hinzufügen

Bevor du dem `ssh-agent` einen neuen SSH-Key zur Verwaltung deiner Keys hinzufügst, solltest du nach existierenden Keys geschaut und einen neuen SSH-Key generiert haben.

1. Starte den `ssh-agent` im Hintergrund.

   ```shell
   eval "$(ssh-agent -s)"   
   ```
   
   Die Ausgabe sollte eine Prozess-ID sein
   ```shell
   > Agent pid 59566
   ```

   Abhängig von deiner Umgebung könnte es sein, dass du einen anderen Befehl brauchst.
   Zum Beispiel könnte es sein, dass du root-Zugriff brauchst und `sudo -s -H` vorm Starten des `ssh-agent` ausführen musst.
   Oder es könnte sein, dass du `exec ssh-agent bash` oder `exec ssh-agent zsh` zum Ausführen des `ssh-agent` eingeben musst.

2. Füge deinen privaten Schlüssel dem `ssh-agent` hinzu.

   Wenn du einen Schlüssel mit einem anderen Namen generiert hast oder wenn du einen Schlüssel mit einem anderen Namen hinzufügst,
   ersetze *id\_ed25519* im folgenden Befehl mit dem Namen deiner privaten Key-Datei.

   ```shell
   ssh-add ~/.ssh/id_ed25519
   ```

3. Füge den öffentlichen SSH-Key deinem Account auf GitHub hinzu:
   + Öffne das GitHub-Web-Interface und logge dich mit deinen Zugangsdaten ein
   + Navigiere hierzu in die Einstellungen (oben rechts auf das Profilbild klicken, dann `Settings`)
   + Im Menü links findest du einen Punkt `SSH and GPG Keys`. Klicke drauf.
   + Wechsel zurück zu deinem Terminal und lasse dir deinen Public-Key anzeigen.
     Beachte dabei, dass du *id\_ed25519* im folgenden Befehl mit dem Namen deiner Key-Datei ersetzen solltest, wenn du einen eigenen Namen gesetzt hattest.

   ```shell
   more ~/.ssh/id_ed25519.pub
   ```
   + Auf der Konsole sollte dir dein Public-Key als Text angezeigt werden. Diesen möchtest du nun kopieren (`Strg + Shift + C` oder `Rechtsklick + Kopieren`
   + Wechsel zurück zum Browserfenster und klicke im SSH-Keys Menü auf den Button `New SSH Key` (ein grüner Button oben rechts)
   + Füge den vorhin kopierten Schlüssel unten in das Textfeld ein
   + Gib dem Key einen Titel (das Einfügen setzt in der Regel erst mal deine E-Mail als Titel, du möchtest dies ersetzen).
     Ich empfehle dir mit dem Titel den Rechner zu identifizieren, dessen Key du hinzufügst, so weißt du wenn der Key abläuft,
     an welchem Rechner du einen neuen generieren musst.

Du solltest nun in der Lage sein das Repository zu klonen.

### Repository klonen

Wir haben erfolgreich zum Workspace-Verzeichnis (hier `Develop`) navigiert und hier hinein klonen wir jetzt unser Repository. Führe dazu den folgenden Befehl aus:

```bash
git clone --recursive git@github.com:AK-Smart-Machines-HS-KL/R2K-SPL.git
```

 ❗ ACHTUNG: Vergiss das `--recursive` in dem Befehl nicht. Ohne rekursives Klonen bekommst du nicht das vollständige Repository und es wird an deinem Ende nicht bauen. ❗ 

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

Wir nutzen keine manuellen Makefiles im Terminal, sondern generieren die Konfiguration für VS Code.
In VSCode öffne nun ein Terminal (im Menü `Ansicht>Konsole` oder über das Kürzel ```Strg + Shift + ` ```) und führe dort die folgenden Kommandos aus:

1. Navigiere ins Verzeichnis `Make/VSCode`

   ```bash
   cd Make/VSCode
   ```

2. Führe das `generate`-Skript aus

   ```bash
   ./generate
   ```

3. Navigiere zurück zum Projektverzeichnis

   ```bash
   cd ../..
   ```

Diese Sequenz kopiert unsere Voreinstellungen von `Make/VSCode/default_settings` in den `_.vscode_`-Ordner. Diese Voreinstellungen sind nur ein Anfang. Konfiguriere dein VSCode gerne so, wie du es magst!

<img width=50% align="right" alt="recommended extensions" src="https://github.com/user-attachments/assets/d28b2ed0-9bb5-411d-b64f-daa007d6dd66" />

Um empfehlenswerte Extentions zu installieren, navigiere zum Extentions Tab, gebe in die Suchleiste `@recommended` ein und drücke auf das Cloud Icon.

📓 Notiz: Es ist möglich, dass die Workspace Settings nicht direkt von VSCode gesehen werden. In diesem Fall muss VSCode neu gestartet werden.

Mit diesen Extensions sollte das Arbeiten an diesem Projekt erleichtert werden:

+ CSV Dateien können als Preview geöffnet werden (r-click > open as preview)
+ Git Blame wird am Ende jeder Zeile angezeigt
+ mit /\*\* ENTER können Doxygen Comment Blocks generiert werden
+ Auf der unteren Taskleiste werden dank des vorhin ausgeführten `generate`-Skripts `Build`- und `Run`-Buttons für den Simulator gerendert

<img width=50% align="right" alt="Buttons" src="https://github.com/user-attachments/assets/87349ab2-0316-49cc-bb84-9d99d0cecb1f" />

Der Code kann nun mit diesen Buttons gebaut werden ohne dass man jedes Mal die Konsolenbefehle ausführen muss. Die Konfiguration (ob `Debug`, `Develop` oder `Release`) ist dabei in der jeweiligen Beschriftung der Buttons gegeben.

Der Simulator und die Roboter-Build-Targets werden einige Zeit brauchen, um gebaut zu werden. Klicke zum Verifizieren auf `Sim Dev`, was den Simulator im `Develop`-Modus bauen und ausführen sollte. Wenn der Build erfolgreich war sollte der Simulator mit folgendem Fenster starten.

<div align="center">
<img width=50% alt="image" src="https://github.com/user-attachments/assets/ef559d37-3c29-4c4b-b928-d85fc62b8072" />
</div>
