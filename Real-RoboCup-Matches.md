# Real RoboCup Matches
In realen RoboCup-Matches müssen Dinge auch über den Simulator hinaus funktionieren und vor allem ist die idealisierte Simulator-Welt immer noch nur ein Modell der Realität. Und wie allgemein bekannt ist

> Was schief gehen kann, wird eventuell schief gehen.

***Murphy's Gesetz***

Deswegen kommt hier nun eine Übersicht der gängigen Tools und Strategien, mit denen man den Turnieralltag meistern kann.

## Tools

### Bush
Die "**B**Human **U**ser **SH**ell", kurz "bush" ist ein Software-Tool, welches mit dem Simulator des *BHuman Code Release 2021* ausgeliefert wurde, auf welchem unsere Codebasis aufbaut.

Mit diesem Tool lassen sich Bots in verschiedene Codebasen deployen, Logs auslesen, die Bots remote neu starten und vieles mehr.

*TODO: Funktionen der Bush kurz beschreiben*

### SSH
Zwar ist das eine in die **Bush** integrierte Funktion, aber es kommt vor, dass es Verbindungsprobleme mit der Bush gibt (z.B. nachdem man einen Bot aus einer anderen Codebase deployed hat und manchmal abhängig vom Betriebssystem). Wenn dies vorkommt, kann man immer noch über SSH mit dem Bot verbinden, wenn man weiß wie: Mit `ssh nao@192.168.<teamNr>.<botNr>` kann man sich aus einem LAN-Netz mit einem Bot verbinden, mit `ssh nao@10.0.<teamNr>.<botNr>` bekommt man das auch aus dem WLAN-Netz hin. So kann man im Zweifelsfall auch Logs lesen (z.B. nach einem Absturz) ohne sie explizit herunterladen zu müssen.

### Logs
Mit der **Bush** heruntergeladene Logs findet man im Repository unter `Config/Logs/<DatumDesDownloads>/<BotName>`. Es wird empfohlen Logs einzeln herunterzuladen, da es bei multiplen Downloads oft lang dauert bis einzelne Logs da sind, im Turnier aber häufig nur vereinzelt Spielsituationen direkt replayed werden wollen.

### GameController - die schnelle Installation

B-Human verwaltet unter [GameController3/releases](https://github.com/RoboCup-SPL/GameController3/releases) binare Distributionen für Windows und Linux.

- **Für Windows**: ZIP-file herunterladen, in passendem neuen Ordner entpacken, GameController.bat starten &rarr; fertig.
- **Für Linux**: *to be tested*

### GameController - selbst kompilieren

Die Anleitung umfasst mehrere Tools, die installiert werden müssen. Details im File `Readme.md` im [GameController Repository](https://github.com/RoboCup-SPL/GameController3)


```git clone https://github.com/RoboCup-SPL/GameController3```

Anschließend sollte man mit dem Kommando  ``` node --version ``` überprüfen, ob die richtige Nodejs Version installiert ist (muss > 14. sein).  

Um Nodejs zu updaten: 
```
sudo npm install -g n
sudo n latest
```

Jetzt sollte man eine neue Version haben (sehr wahrscheinlich 20.8.0). Um alte Versionen zu entfernen ```sudo n prune```.

Die Version nochmal checken mit ``` node --version ```.

Danach kann das Frontend des GameControllers compiled werden.
Siehe Anleitung auf [GameController Repo](https://github.com/RoboCup-SPL/GameController3)
```
cd frontend
npm ci
npm run build
```
Der GameController wird mit dem Befehl compiled:
```
cargo build
```

Um ihn zu starten:
```
cargo run
```

## Die Roboter deployen/verbinden
Zu diesem Zweck gibt es multiple Netzwerk-Setups:

**1. Schnelle Tests (ohne GameController)**
Es wird idR ein WLAN-Netzwerk verwendet, welches wir mit einem eigenen Router aufspannen. In diesem Netzwerk existieren dann nur die Bots und eventuell der GameController. Hier sind die Randdaten für dieses Test-Netzwerk
- SSID:`zwoogle4` (wird demnächst umbenannt in `SPL_X`)
- Passwort: *Captain oder Professor fragen.* Wir machen das PW nicht öffentlich, weil sonst das Risiko besteht das Leute unser Testnetzwerk mit mehr Traffic blockieren.
- WLAN-Adressen der Bots 10.0.50.x (wobei x die Nummer des Bots [derzeit ein Wert zwischen 1 und 12] ist und 50 unsere Teamnr. ist)

*TODO: fertig formatieren*

2. Archer c7 spannt zwoogle4
password Archer ???
? fire up -> ok
remote, deployment WLAN

3. own Turnier Modus, incl. Logs 
Archer c7 spannt zwoogle4 UND LAN switch-tree (2+x Netgear switch) 
Logs 
LAN 192.168.50.x
4. real Turnier
- kein WLAN .50.

WLAN  
- IP Adresse Roboter   
- IP Adresse GameController

LAN 
- patch cable Robot - PC direkt, welche Adressen wo konfigurieren  
    - Unterschiede Ubuntu vs. Windows  
- LAN via Router router (mit WPR). LAN zum PC, Zugriff auf Bots und GC dabei auch per WLAN möglich 8-) 

## Deploying the code
develop or optimize?  
usage of ASSERT  

## Checklist - **Before the Match**
TODO: Commit rest of checklists
no more calibration?  
read and understand configs  

where to wake up the bots?  
what do the LEDs tell us? trouble shooting  
## Setting Up the robots
walk-in positions  
preparing the logs  

## Checklist: during the break
- During the break the Team Captain asines someone to download the logs from Bush so as to analyse and find out what went wrong with a particular. To download, yoou click on the Symbol Replay Robot, then modus, then download. 
- The Bots are to be plugged for recharge

## Checklist: after the match
tbw.

## Saving and analysing the logs



### Saving the logs

- Wenn du Bush geöffnet habe, wählst dein Bot dann auf **Download logs** klicken

![image1](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/87072073/bbfade27-9327-4034-ba98-ded3c3849876)


### Analysing
Um die kürzlich gespielte Macht zu analysieren:
- Öffnen Sie Ihre IDE (VS2019) 
- Kompilieren Sie Ihren Code mit Präferenz unter Develop Mode
- Gehe zu deiner SimRobot.exe die Scene **ReplayRobot** 
- Es öffnet sich ein Fenster und du folgst folgendem Pfad C:\mkdir R2K\R2K-SPL\Config\Logs\Datum\\{wähle den Namen des Roboters, den du analysieren möchtest}
