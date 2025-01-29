# Intercept Rolling Ball
## Beschreibung

Die Technical Challenge [Intercept a Rolling Ball](https://spl.robocup.org/downloads/) beschäftigt sich mit dem Fall vom Tritt an einen Rollenden Ball. Dieser muss schnell und Rechtzeitig durchgeführt werden, also Beschäftigt sich diese Arbeit mit der Reaktionzeit und auch dem Reaktionsverhalten um den Ball auf ein Ziel (in diesm Fall das) Tor zu schießen.

## Projektziel

Ein Shuss eines Rollenden Balls auf das Tor

## Ansatz

Da durch vorherrige Tests scih herausgestellt hat das die momentanen Kick Skill GoToBallAndKick und WalkToBallAndKick zu langsam für diese Challenge sind und deswegen kein direkter Kick Skill genutzt werden kann. </br> 
Stadessen fürht dieses Projekt den Kick durch indem der Roboter in den Ball rein läuft und damit den Ball ins Tor "schiebt". </br>

Dafür brauchen wir zwei Werte:
1. Eine Distanz die der Ball unterschreiten muss damit der Roboter reagiert, diese ist abhängig von der Distanz zu der Lauf-Linie des Balls und dessen Gescwindigkeit
2. Einen Punkt den der Roboter anläuft um den Ball ab zu fangen, dieser liegt hinter dem Ball damit der Roboter richtig in den Ball reinläuft  


## Funktionalitäten

Methode calcAngletoGoal kopiert aus GoalieLongShotCard, berechnet den Winkel zum Tor in die sich der Roboter dann dreht.</br>

Methode calcDistanceToBall berechnet die Distanz zum Ball.</br>

Methode calcMinDistance berechnet die min Distanz die der Ball unterschreiten muss damit der Roboter reagiert.</br>

minDistanceFactor wird von calcMinDistance genutzt, erhöere ihn um den Roboter früher reagieren zu lassen</br>

Methode calcInterceptPoint berechnet den Punkt den der Robeter anlaufen muss um in den Ball reinzulaufen.</br>

interceptFactor wird von calcInterceptPoint genutzt, verändere diesen Wert um den Interceptpoint zu verändern (höhrer Wert späterer InterceptPoint) </br>

## Kontaktinformationen

Der Projektveranwortliche:
- Name: Dennis Fuhrmann
- E-mail: defu1001@stud.hs-kl.de

## Zukünftige Entwicklung

Momentan funktioniert der Test mit echten Robotern nicht. </br>
Sie gehen nicht auf den Ball zu sondern machen nur ein Paar Schritte Rückwärtz (Stand 27.01). </br>
Es muss noch überprüft werden wie sehr das momentan Programmierte tatsächlich mit dem Regelwerk der Challenge übereinstimmt. </br>

## Dokumentierter Forschritt

Video vom Simulator im Fast Mode Stand 20.01: </br>

https://github.com/user-attachments/assets/43259bc9-b121-4996-844f-e535d9ac79ae

Video vom Simulator im Normal Mode Stand 27.01: </br>

https://github.com/user-attachments/assets/e13b2b6b-7c94-4a9b-9496-029e52637252

