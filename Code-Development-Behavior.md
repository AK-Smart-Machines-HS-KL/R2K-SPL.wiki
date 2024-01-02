# Code Development - Behavior
## Overview
where to start?  
what cards are documented here and why?  
what are the gamestate cards good for?  
gameplaycard.cfg game states  

## Programming my  first card
Als Einstieg zur Programmierung empfiehlt sich
* https://github.com/bhuman/BHumanCodeRelease/raw/coderelease2019/CodeRelease2019.pdf _Abschnitt 3.3 Modules and Representations_ - erklärt die grundlegenden Konzepte
* https://github.com/bhuman/BHumanCodeRelease/raw/coderelease2019/CodeRelease2019.pdf , _Abschnitt 6.1 Skills and Cards_- was ist ein card deck, was ist ein dealer, wie verwendet man skills in cards, dazu: CABSL, der Zustandsautomat, verfügbar für die cards 
* die Src\Modules\BehaviorControl\BehaviorControl\Cards\Experimental\TestCard.cpp  demonstriert eine minimale, funktionsfähige Card. 

Die Makros CARD und MAKE_CARD melden die Card beim Compilieren an, wonach man sie in Config\Scenarios\Default\BehaviorControl\gameplayCard.cfg für die jeweils passenden game states (Bsp.: normalPlay) beim Starten des Systems für den card dealer (aka dispatcher) eintragen - und damit aktivieren kann. Zu Test Zwecken kann sie dort - vor einem Neustart - auch aus kommentiert werden. Hinweis: die Reihenfolge in der .cfg wird beachtet. 

Die Methode `<yourCardName>.preconditions()` trigger'ed ihren Start, `postconditions()`, wann sie verlassen wird. 

Unsere Programmierpraxis: `postconditions() {!preconditions()}`, mit Ausnahmen.  Details zu den preconditons() - und dem gesamten Behaviuor Konzept der R-ZWEI KICKERS - diskutieren wir mit der Reference Card (s.u.)

`execute()` ist der Code, der mit der frame Rate des Cognition Threads (s. https://github.com/bhuman/BHumanCodeRelease/raw/coderelease2019/CodeRelease2019.pdf, `Abschnitt 3.3 Modules and Representations`, durchlaufen wird.

* Werden innerhalb der Cards Zustände und deren Verwaltung zwischen zwei execute() Aufrufen (also ein frame-persistenter Zustandsautomat) benötigt, empfiehlt sich der Einsatz von CABSL (Link s.o.). Ein Beispiel liefert die  Src\Modules\BehaviorControl\BehaviorControl\Cards\R2K\DefenseChaseBall.cpp, mit ihren zwei Zuständen `goToBallAndDribble `und `searchForBall`. `searchForBall `ist der Start-Zustand, die Übergänge triggert der Test `theFieldBall.ballWasSeen()`.

*Mit `theActivitySkill(BehaviorStatus::defenseChaseBallCard)` meldet sich die Card als `Activity `beim Debugging- und Monitoring System des Naos an. Diese Information ist im Simulator und durch die Representions zur Laufzeit abrufbar, und informiert den Programmierer über den aktiven Zustand (card) des Naos. Konvention: wir benennen die Aktivität mit dem Namen der Card. 

Hinweis: die - neue - Aktivität  (einer neuen Card) muss im ENUM(Activity) in Src\Representations\BehaviorControl\BehaviorStatus.h manuell eingetragen werden. Das gleiche gilt übrigens für (neue) Skills. 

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
