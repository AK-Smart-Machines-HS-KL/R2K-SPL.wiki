# 3 Code Development - Behavior
## Overview
where to start?  
what cards are documented here and why?  
what are the gamestate cards good for?  
gameplaycard.cfg game states  
## Programming my  first card
see ReferenceCard  
postcondition() = !precondition()  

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


## Programming my first skill
skills.h  
cards können skills aufrufen, aber keine anderen cards  
skilss können skills aufrufen  


## Usefull functions, macros, and defines
Was sind Macros bei B-Human? 
OUTPUT_TEXT()  
PLOT()  
ASSERT(), VERIFY()  

compiling: #ifdef TARGET_ROBOT  
debugging: DEBUG DRAW  