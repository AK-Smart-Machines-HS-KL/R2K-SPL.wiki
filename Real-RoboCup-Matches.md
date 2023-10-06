# Real RoboCup Matches
## Tools
bush, ssh, logs directories  

### GameController - die schnelle Installation

B-Human verwaltet unter [GameController3/releases](https://github.com/RoboCup-SPL/GameController3/releases) binare Distributionen für Windows und Linux.

Für Windows: zip download, auspacken in frischen Ordner, GameController.bat starten -> fertig.

Für Linux: to be tested

### GameController - selbst kompilieren

Die Anleitung umfasst mehrere Tools, die installiert werden müssen. Details im Readme.md auf 

GameController Repo: [GameController Repo](https://github.com/RoboCup-SPL/GameController3)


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

# connecting the robots
Multiple setups

1. Schnelle Test, ohne GameController
zwoogle4 (ubuntu ist einfach, da Windows nativ LAN mit Internet für hotspot voraussetzt)
pass: nao1234
WLAN 10.0.50.x 
Naos 1..12
GC= ???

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
## Checklist before the match
no more calibration?  
read and understand configs  

where to wake up the bots?  
what do the LEDs tell us? trouble shooting  
## Setting Up the robots
walk-in positions  
preparing the logs  

## Checklist: during the break
tbw.

## Checklist: after the match
tbw.

## Saving and analysing the logs
use scene "Replay..."
tbw.
