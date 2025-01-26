# Intercept Rolling Ball
## Beschreibung

Die Technical Challenge [Intercept a Rolling Ball](https://spl.robocup.org/downloads/) beschäftigt sich mit dem Fall vom Tritt an einen Rollenden Ball. Dieser muss schnell und Rechtzeitig durchgeführt werden, also Beschäftigt sich diese Arbeit mit der Reaktionzeit und auch dem Reaktionsverhalten um den Ball auf ein Ziel (in diesm Fall das) Tor zu schießen.

## Projektziel

Ein Shuss eines Rollenden Balls auf das Tor

## Ansatz

Da durch vorherrige Tests scih herausgestellt hat das die momentanen Kick Skill GoToBallAndKick und WalkToBallAndKick zu langsam für diese Challenge sind und deswegen kein direkter Kick SKill genutzt werden kann. </br> 
Stadessen fürht dieses Projekt den Kick durch indem der Roboter in den Ball rein läuft und damit den Ball ins Tor "schiebt". </br>

Dafür brauchen wir zwei Werte:
1. Eine Distanz die der Ball unterschreiten muss damit der Roboter reagiert, diese ist abhängig von der Distanz zu der Lauf-Linie des Balls und dessen Gescwindigkeit
2. Einen Punkt den der Roboter anläuft um den Ball ab zu fangen, dieser liegt hinter dem Ball damit der Roboter richtig in den Ball reinläuft  


## Funktionalitäten

Methode calcAngletoGoal kopiert aus GoalieLongShotCard, berechnet den Winkel zum Tor in die sich der Roboter dann dreht. </br> </br>
Methode calcDistanceToBall berechnet die Distanz zum Ball. </br> </br>
Methode calcMinDistance berechnet die min Distanz die der Ball unterschreiten muss damit der Roboter reagiert. </br> </br>
Methode calcInterceptPoint berechnet den Punkt den der Robeter anlaufen muss um in den Ball reinzulaufen </br></br>