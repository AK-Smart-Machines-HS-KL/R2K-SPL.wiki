# Intercept Rolling Ball
## Beschreibung

Die Technical Challenge [Intercept a Rolling Ball](https://spl.robocup.org/downloads/) beschäftigt sich mit dem Fall vom Tritt an einen Rollenden Ball. Dieser muss schnell und Rechtzeitig durchgeführt werden, also Beschäftigt sich diese Arbeit mit der Reaktionzeit und auch dem Reaktionsverhalten um den Ball auf ein Ziel (in diesm Fall das) Tor zu schießen.

## Projektziel

Ein Shuss eines Rollenden Balls auf das Tor entsprechend der Spezifikation der Rolling Ball Challenge gefunden in dem Regelwerk [Hier](https://spl.robocup.org/downloads/)

## Ansatz

Da durch vorherrige Tests scih herausgestellt hat das die momentanen Kick Skill GoToBallAndKick und WalkToBallAndKick zu langsam für diese Challenge sind und deswegen kein direkter Kick Skill genutzt werden kann. </br> 
Stadessen fürht dieses Projekt den Kick durch indem der Roboter in den Ball rein läuft und damit den Ball ins Tor "schiebt". </br>

Dafür brauchen wir zwei Werte:
1. Eine Distanz die der Ball unterschreiten muss damit der Roboter reagiert, diese ist abhängig von der Distanz zu der Lauf-Linie des Balls und dessen Gescwindigkeit
2. Einen Punkt den der Roboter anläuft um den Ball ab zu fangen, dieser liegt hinter dem Ball damit der Roboter richtig in den Ball reinläuft  


## Funktionalitäten

Methode calcAngletoGoal kopiert aus GoalieLongShotCard, berechnet den Winkel zum Tor in die sich der Roboter dann dreht.</br>

Methode calcDistanceToBall berechnet die Distanz zum Ball.</br>

    //Altenativ TimetoReachBall benutzen (konnte nicht herausfinden wie)  
    float calcDistanceToBall() const
    {
      Vector2f temp1 = theFieldBall.recentBallPositionRelative();
      float temp2 = temp1.x() * temp1.x();
      float temp3 = temp1.y() * temp1.y();
      return std::sqrt(temp2 + temp3);
    }

minDistanceFactor wird von calcMinDistance genutzt, erhöere ihn um den Roboter früher reagieren zu lassen</br>

Methode calcMinDistance berechnet die min Distanz die der Ball unterschreiten muss damit der Roboter reagiert.</br>

    

    float calcMinDistance() const
    {
      Vector2f temp1 = theBallModel.estimate.velocity;
      float temp2 = temp1.x() * temp1.x();
      float temp3 = temp1.y() * temp1.y();
      float result = std::sqrt(temp2 + temp3);
      float distance = 0.f;
        if (result >= 1) {
          distance = Geometry::getDistanceToLine(Geometry::Line(theFieldBall.recentBallPositionRelative(), temp1), Vector2f::Zero());
        }
      return (result + distance) * minDistanceFactor;
    }


interceptFactor wird von calcInterceptPoint genutzt, verändere diesen Wert um den Interceptpoint zu verändern (höhrer Wert späterer InterceptPoint) </br>

Methode calcInterceptPoint berechnet den Punkt den der Robeter anlaufen muss um in den Ball reinzulaufen.</br>


    //relative InterceptPoint wird berechnet durch propagateBallPosition und einem Festen Offset für einen besseren Schritt in den Ball
    Vector2f calcInterceptPoint() const
    {
      Vector2f temp = BallPhysics::propagateBallPosition(theFieldBall.recentBallPositionOnField(), theBallModel.estimate.velocity, interceptFactor, theBallSpecification.friction);
      Vector2f result = Vector2f::Zero();
      if (temp.x() > 0)
      {
        result = Vector2f(temp.x() + 100.f, temp.y() + 100.f);
      }
      else {
        result = Vector2f(temp.x() - 100.f, temp.y() - 50.f);
      }
      return result;
    }



## Kontaktinformationen

Der Projektveranwortliche:
- Name: Dennis Fuhrmann
- E-mail: defu1001@stud.hs-kl.de

## Zukünftige Entwicklung

 ~~Momentan funktioniert der Test mit echten Robotern nicht.~~ </br>
- ~~Sie gehen nicht auf den Ball zu sondern machen nur ein Paar Schritte Rückwärtz (Stand 27.01). </br>~~ -> Stand 29.01 x und y-Werte mussten invertiert werden beim echten Roboter
- Es muss noch überprüft werden wie sehr das momentan Programmierte tatsächlich mit dem Regelwerk der Challenge übereinstimmt. </br>
- Eine Card für die suche nach dem Ball. Aus dem Regelwerk liest es sich heraus das die Rampe einen Tag immer an der gleichen Stelle steht </br>
  -> Der Suchwinkel kann stark reduziert werden. </br>
- Bei dem Real-Live Test wird der Roboter von Penelized zu unPenlized gewechselt, dies updatet seine Position an den Rand des Spielfeldes. Dies stört sehr bei vorführungen bei denen der Roboter an bestimmten stellen Plaziert wird. </br>
  -> Schalte dies durch z.Bsp duch eine Testing Flag aus. </br>
- Real-Live laufen die Roboter nicht auf maximaler Geschwindigkeit um die gelenke zu schonen, dies ist allerdings für die wenigen Schrtitte die wir hier machen nicht Relevant.
  -> Default Geschwindigkeit anpassen auf wenn möglich 100%.

## Dokumentierter Forschritt

Video vom Simulator im Fast Mode Stand 20.01: </br>

https://github.com/user-attachments/assets/43259bc9-b121-4996-844f-e535d9ac79ae

Video vom Simulator im Normal Mode Stand 27.01: </br>

https://github.com/user-attachments/assets/e13b2b6b-7c94-4a9b-9496-029e52637252

Videos aus dem Feldtest Stand 29.01:


https://github.com/user-attachments/assets/c21c4225-807b-42c4-83b5-e52f1ef872ec


https://github.com/user-attachments/assets/e8de8c33-9848-424c-bbe2-e5bb06a3cf0d


https://github.com/user-attachments/assets/8e3c0286-4033-4ac3-b017-8374896d450c

## Testing
### Simulator:
Öffne im Simulator die Scene `IRBChallangeFast.ros2`  oder `IRBCHallangeNormal.ros2` </br>
diese führt den nötigen setup automatisch durch </br>

Alternativ:
using OneTeamFast.ros2 ignoriere einfach ddie Dummies  
First `gc playing` (ansonsten wird der CornerKick nicht ausgefürht)  
then ´mvb -4300 2900 0´  
then bewege robot 4 näher an den Ball damit er Diesen rechtzeigit erreicht   
then wähle robot 5 und benutze den Befehl ´mv -3550 0 300´  
then ´gc cornerKickForFirstTeam´  
die CornerKickCard wurde so modifizeirt das der Ball for die Füße des Roboters form Tor gespielt werden sollte  

### Real-Live Test
Deploy den Roboter auf der Nummer 3 in Release Mode (für schnellere Reaktionen) und Platziere ihn vor dem Mittelkreis (damit er besser seine Ödometrie anpassen kann) </br>
Warte bis der Roboter sicher steht und Plaziere den Ball sichtbar für ihn Rechts oder Links schräg (er schaut sich nach ihm langsam um). </br>
Nachdem er ihn gefunden hat, rolle den Ball dem Roboter vor die Füße. </br>
-> eine Markierung machen wo der Ball hingerollt werden soll und am besten auch wo der Roboter optimalerweise auch den Intercept macht. </br>
Jetzt sollte der Roboter den Ball abfangen. </br>




## Relevante Klassen
- [ChallangeCard.cpp](Src/Modules/BehaviorControl/BehaviorControl/Cards/Experimental/ChallangeCard.cpp)
- [FieldBall.h](Src/Representations/BehaviorControl/FieldBall.h)
- [BallModel.h](Src/Representations/Modeling/BallModel.h)
