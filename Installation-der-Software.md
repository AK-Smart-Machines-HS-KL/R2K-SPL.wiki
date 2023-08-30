## Voraussetzungen

### Unterstützte Betriebssysteme
- Ubuntu (ab 20.04)
- Windows 10
- MacOS

### Unterstützte IDE:
- Visual Studio Community 2019 Version 16.11.2
- Visual Studio Code
- CodeLite
- XCode

## Installation unter Windows

### Voraussetzungen / Ressourcen

#### Visual Studio
Zunächst installiere Visual Studio Community 2019 Version 16.11.2
Der Code-Release von B-Human 2021 benötigt explizit Visual Studio Community 2019 Version 16.11.2. Neuere Versionen funktionieren nicht mit dem später in diesem Guide erwähnten Build-Prozess.

Hierzu folge einfach dem Link hierunter und wähle den "Download Community 2019"-Button oben auf der Seite.
https://docs.microsoft.com/en-us/visualstudio/releases/2019/release-notes

![downloadVS](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25372247/3606b3ff-2a25-45fb-8214-e2f9e26cd3d4)

Führe die heruntergeladene Datei `vs_community.exe` aus, bis Du den 'Visual Studio Installer' Screen siehst. Wähle den Tab für 'Verfügbare' Versionen von Visual Studio und wähle 'Installieren' für 'Visual Studio 2019 Community'. In einem darauffolgenden Fenster musst Du nun die folgenden Optionen wählen:

- "Workload 'Desktop development with C++' (etwa 1.5GB)"
- "Packages: MSVC v142 - VS 2019 C++ x86/x64 buildtools (right)"
- Windows 10 SDK 10.0.18362.0
- C++-ATL for v142 build tools (x86 & x64)

❗ ❗ Die Optionen können je nach Sprache Deines Systems etwas andere Bezeichnungen haben, die aber i.d.R. direkte Übersetzungen sind. ❗ ❗ 

![was_installieren](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25372247/2dc297cf-5dac-4532-bdcb-3480fcbb93bc)

Wähle abschließend 'Installieren' um die Installation von Visual Studio 2019 Community abzuschließen. Wir kommen später zu Visual Studio zurück, sobald alles installiert ist.

#### CMake
Der Simulator und alle dazugehörigen Dateien müssen mit CMake gebaut werden. Bevor wir das Repository aus dem Internet ziehen, müssen wir daher CMake installieren. Folge einfach dem unten stehenden Link, lade den Installer herunter und folge den Installationsanweisungen.

![CMakeInstaller](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25372247/12cdc561-b814-4ae6-8d48-21e9a51cc0ff)

❗ ❗  Bei der Installation möchtest du das Häkchen bei 'CMake zum System-PATH für alle Nutzer hinzufügen' setzen. ❗ ❗ 

![setPATH](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25372247/0eda69c0-62b8-4f34-8be5-ecbf1b131e94)

#### WSL
WSL steht für 'Windows Subsystem for Linux' und befähigt Windows-Nutzer dazu eine Linux-Distribution unter Windows zu installieren. Wir brauchen WSL, um später an der CodeBase zu arbeiten, sowie für den Build-Prozess des Simulators.

Zum Installieren von WSL findest Du hier eine Anleitung:
- https://docs.microsoft.com/de-de/windows/wsl/setup/environment

Folge diesen Anweisungen bis zum Abschnitt: 'Update and Upgrade Packages'. Dann starte WSL, indem Du `wsl` in der PowerShell oder im cmd-Terminal eingibst. Sobald WSL aktiv ist gib die folgenden Kommandos ein, um die notwendigen Packages und Module zu installieren:

`sudo apt update && sudo apt upgrade`

`sudo apt install clang cmake git graphviz libasound-dev libglew-dev libqt5opengl5-dev libqt5svg5-dev lld llvm net-tools ninja-build pigz qtbase5-dev rsync wish xterm xxd`

Sobald alles fertig ist, gib `exit` in die Konsole ein, um WSL wieder zu verlassen.

#### Git

Zu guter letzt benötigen wir Git, um mit Versionskontrolle gemeinsam am Projekt arbeiten zu können. Downloade Git für dein Windows10-System und installiere es über folgenden Link:

- https://git-scm.com/download/win

Um Probleme mit der Zeichensetzung zu vermeiden und zu überprüfen, dass die Installation erfolgreich war, öffne erneut deine Powershell und gib folgende Befehle ein:

`git config --global core.autocrlf input`
`git config --global core.eol lf`

Wenn diese Befehle ohne weiteren Kommentar durchlaufen, bedeutet dies, dass Git auf deinem System installiert ist und die Konfiguration der Zeichensetzung erfolgreich war.

### Die Codebase

Nachdem alle Voraussetzungen installiert und eingerichtet sind, kannst du nun die Codebase klonen. Hierzu öffnest du erneut die PowerShell und wechselst zunächst in das Verzeichnis `C:` mit Hilfe des Befehls

`cd C:\` ❗ Wichtig! Vergiss nicht den Backslash, sonst wird das Verzeichnis gar nicht erst gewechselt. ❗ 

Richte mit `mkdir R2K` einen Ordner für die Arbeit am Projekt ein, dieser darf wenn Du möchtest auch gerne anders als `R2K` heißen. Ich empfehle diesen Namen aber, weil dieses Setup auch in anderen Teilen dieses Wikis referenziert wird und Du damit im Zweifelsfall das gleiche Setup hast, wie im Wiki.

Mit `cd R2K` kannst du nun in dein neu angelegtes Verzeichnis wechseln und hier hinein klonen wir jetzt unser Repository. Führe dazu den folgenden Befehl aus:
`git clone --recursive https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL.git`

❗ ❗ ACHTUNG: Vergiss das `--recursive` in dem Befehl nicht. Ohne rekursives Klonen bekommst du nicht das vollständige Repository und es wird an deinem Ende nicht bauen. ❗ ❗ 

📓 Ein gutes Indiz dafür, dass man es falsch gemacht hat ist, wenn das Repository quasi sofort geklont ist. Wegen der Rekursion sollte es eigentlich einen Moment dauern.

#### Den Simulator bauen

Nachdem du das Repository geklont hast, navigiere in der PowerShell zum Ordner `Make/VS2019`:
`cd R2K-SPL/Make/VS2019`
Führe dort das folgende Kommando aus:
`./generate`
Dieses Kommando führt ein Skript aus, welches die notwendigen Konfigurationen vornimmt, damit das Projekt aus der IDE oder Konsole heraus gebaut werden kann. Wenn es erfolgreich durchgelaufen ist, sollte es in Deiner PowerShell wie im folgenden Bild aussehen.

![generateGood](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25372247/2967dfab-e28e-4be8-8e97-83ec790970fd)

Im nächsten Schritt möchten wir Visual Studio 2019 und darin die Datei `B-Human.sln` öffnen. Man findet diese Datei im Projektordner unter `R2K-SPL/Build/Windows/CMake`. Sobald Du die Datei geladen hast kannst du oben im Fenster in einem Dropdown-Menü die gewünschte Konfiguration (Debug, Develop, Release) laden. Nun hast du mehrere Optionen das Projekt zu bauen:

- Rechtsklick im Solution-Explorer
- mit dem Tastaturkürzel 'Strg + F5'
- "Debug -> Start Without Debugging"

Der Simulator wird einige Zeit brauchen, um gebaut zu werden.

![VisualStudioWhereButtons](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25372247/92cdad5d-f28c-4651-8636-029549a8ddef)