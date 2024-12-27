# Code Development - Behavior
## Übersicht
where to start?  
what cards are documented here and why?  
what are the gamestate cards good for?  
gameplaycard.cfg game states  

## Meine erste Karte / Mein erstes selbst programmiertes Roboterverhalten
Als Einstieg zur Programmierung empfiehlt sich als Lektüre
* https://github.com/bhuman/BHumanCodeRelease/raw/coderelease2019/CodeRelease2019.pdf _Abschnitt 3.3 Modules and Representations_ - erklärt die grundlegenden Konzepte
* https://github.com/bhuman/BHumanCodeRelease/raw/coderelease2019/CodeRelease2019.pdf , _Abschnitt 6.1 Skills and Cards_- was ist ein Card Deck, was ist ein Dealer, wie verwendet man Skills in Cards, dazu: CABSL, der Zustandsautomat, verfügbar für die Cards 
* unter `Src\Modules\BehaviorControl\BehaviorControl\Cards\Experimental\TestCard.cpp` ist eine minimale, funktionsfähige Card demonstriert. Beim Entwickeln eigener Karten wird empfohlen sich hieran zu orientieren, aber auch gerne bereits bestehende Karten zu referenzieren. 

Die Makros `CARD` und `MAKE_CARD` melden die Card beim kompilieren an, wonach man sie in `Config\Scenarios\Default\BehaviorControl\gameplayCard.cfg` für die jeweils passenden Game States (Bsp.: normalPlay) beim Starten des Systems für den Card Dealer (aka Dispatcher) eintragen - und damit aktivieren kann. Zu Testzwecken kann sie dort - vor einem Neustart - auch auskommentiert werden. Hinweis: die Reihenfolge in der `.cfg` wird beachtet. 

Die Methode `<yourCardName>.preconditions()` triggert ihren Start, `postconditions()`, wann sie verlassen wird. 

Unsere Programmierpraxis: `postconditions() {!preconditions()}`, mit Ausnahmen.  Details zu den preconditons() - und dem gesamten Behavior-Konzept der R-ZWEI KICKERS - diskutieren wir mit der Reference Card (s.u.)

`execute()` ist der Code, der mit der Framerate des Cognition-Threads (s. https://github.com/bhuman/BHumanCodeRelease/raw/coderelease2019/CodeRelease2019.pdf, `Abschnitt 3.3 Modules and Representations`, durchlaufen wird.

* Werden innerhalb der Cards Zustände und deren Verwaltung zwischen zwei `execute()`-Aufrufen (also ein frame-persistenter Zustandsautomat) benötigt, empfiehlt sich der Einsatz von CABSL (Link s.o.). Ein Beispiel liefert die `Src\Modules\BehaviorControl\BehaviorControl\Cards\R2K\DefenseChaseBall.cpp`, mit ihren zwei Zuständen `goToBallAndDribble `und `searchForBall`. `searchForBall` ist der Start-Zustand, die Übergänge triggert der Test `theFieldBall.ballWasSeen()`.

* Mit `theActivitySkill(BehaviorStatus::defenseChaseBallCard)` meldet sich die Card als `Activity` beim Debugging- und Monitoring System des Naos an. Diese Information ist im Simulator und durch die Representations zur Laufzeit abrufbar, und informiert den Programmierer über den aktiven Zustand (Card) des Naos. Konvention: wir benennen die Aktivität mit dem Namen der Card. 

Hinweis: die - neue - Aktivität (einer neuen Card) muss im ENUM(Activity) in `Src\Representations\BehaviorControl\BehaviorStatus.h` manuell eingetragen werden. Das gleiche gilt übrigens für (neue) Skills. 

## ReferenceCard  
 to be written 

## R2KTeamCard and friends
TeamateRoles, PlayerRole, TeamBehaviorStatus  
gamestates, #active bots, dynamic role assignment  

## GoalShotCard
designed as module  
wichtiges Konzept: cool down  

## cards (updates during WM)
- ReadyOppKickOff: driter Spieler ok
- ReadyOwnKickOff: positionsänderung -> in config
- ChaseBallCard -> split Offense/Defense, redundance vertrebar
- ClearOwnHalfCard-> fast alle Tests auf anderes Behavior ist offf , inaktiv , durch ChaseBall ersetzt
- DefaultCard: ok (Vekor -> Pose
- DefenseCoverBack: needs improvemens ! ( 2 defender auf einer x Achse)
- DefenseLongShot : trigger Punkte -> config
- GoalShotCard: prob in precond kleiner als im Code , Feldtest
- Passing: targetAbsolute wird berechnet, REVIEWS neended
- R2K TeamCard: andere Aufsetellungen: aktiver (mind. 1 OFFENSE, trigger STRATEGIE
- SearchForBall: parameters,  vor drehung last known, l. OK
- SetCard: kopf bewegen erlaubt. OK
- LED Handler: TeamMates im rechten Ohr OK


## Passing the ball
wichtiges Konzept: how to sync the behavior of two or more robots?

## KickOff
wichtiges Konzept: timer, extended game info
