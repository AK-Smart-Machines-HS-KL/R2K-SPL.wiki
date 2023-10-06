# Real RoboCup Matches
## Tools
bush, ssh, logs directories  

### GameController

GameController Repo: [Repo](https://github.com/RoboCup-SPL/GameController3)

```git clone https://github.com/RoboCup-SPL/GameController3```

Anschließend sollte man mit dem Kommando `` 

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
