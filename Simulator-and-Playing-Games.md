# Simulator and Playing Games
Die Naos lassen sich auf zwei Arten anwenden - in echt, als autonome Roboter auf dem Spielfeld, und im Simulator, genannt SimRobot. Entsprechend gibt es drei Teilprojekte, die kompiliert werden können
1. Nao 
2. SimRobot
3. Simulated Nao

Um auf dem PC ein Spiel zu starten müssen 2. und 3. gebaut werden. Es genügt 3. zu bauen, beim ersten Mal wird 2. automatisch mit kompiliert. Der Simulator wird von VisualStudio übrigens automatisch  - nach dem Kompilieren - gestartet. Alternativ lässt er sich starten mit 

<project directory>\Build\Windows\SimRobot\Develop\SimRobot.exe

![SimRobot](https://wiki.b-human.de/coderelease2021/images/at-a-glance/sim-robot.png)

## Using the GUI
SimRobot liest Informationen beim Starten (File/Open) aus der ausgewählten "Scene" Konfiguration; darin steht jeweils u.a. wie viele Mannschaften, Roboter etc., Größe des Feldes, welche Debugging Information eingeblendet wird, usw. 

Empfehlung: nach dem Starten mit File/Open/GameFast.ros2 beginnen. "Fast" bedeutet, die rechen-aufwändige Simulationen der Kameras und der Positionsbestimmung im Simulator sind deaktiviert, die Roboter erhalten die Umgebungsinformation direkt vom Simulator ("ground truth"). 

Mehr Infos unter  [BHuman Manual: Scene Views](https://wiki.b-human.de/coderelease2021/simrobot/#scene-view)

## Konfiguration 
So ziemlich alles an der B-Human Code Base ist durch .cfg Dateien parametrisierbar; d.h., der C++ Code liest nach dem Starten des Naos - egal ob echt oder simuliert - diese (Text-) Dateien aus, und setzt die Werte in den laufenden Prozessen. Der Vorteil ist, dass man ohne rekompilieren das Verhalten der Roboter schnell ändern kann; zu Hause, und in der Halbzeit-Pause ;-) 

Wichtige Dateien in <project directory>\Config\
* settings.cfg darin unsere Team Nummer (50), Trikot Farben, Scenario usw.
* teamList.cfg alle RoboCup SPL Teams der Welt 


Wichtige Dateien in Config\Scenarios\Default
* threads.cfg Welche Threads im Nao stellen welche Information ("representation") bereit. Hier muss man strukturelle Änderung am Code eintragen
* defaultPoseProvider.cfg Wo stehen die Naos by default. Wir haben insgesamt sechs Spieler-Rollen definiert (offense|defense) x (left|middle|right), und zwei Torwart Rollen (goalieOse|goalieForwardPose). Die Rollen werden den fünf Spielern dynamisch zugewiesen, je nach Spielstand, verbleibender Spielzeit, und Zahl der Ausfälle ("penalties", oder technischer Defekt). Der Code für die Taktik-Steuerung findet sich in der <project directory>Src\Modules\BehaviorControl\BehaviorControl\Cards\R2K\R2K_TeamCard.cpp

Wichtige Dateien in Config\Scenarios\Default\BehaviorControl
* Ein RoboCup SPL Spiel kennt unterschiedliche Situation ("game states"): Anstoß ("kick-off"), Freistoß ("free kick"), normales Spiel ("normal play") u.v.a.m. Je Situation müssen sich die Roboter unterschiedlich verhalten, z.Bsp. darf muss man beim gegnerischen Freistoß (game state "opponent free kick") warten bis die gegnerische Mannschaft den Ball berührt hat. Dies wird durch viele, jeweils angepasste Programmabschnitte ("cards") gesteuert. Den Zusammenhang zwischen Situation und Code regelt die gameplayCard.cfg. Die "cards" (.cpp Code) sind in mehreren Ordnern in <project directory>Src\Modules\BehaviorControl\BehaviorControl\Cards organisiert.


`ownKickoff = {
  sticky = false;
  cards = [
    	ReadyOwnKickoffCard,
	DefaultCard
  ];
};
`

`opponentKickoff = {
  sticky = false;
  cards = [
    	ReadyOppKickoffCard,
	DefaultCard
  ];
};
`
</nobr>
## Console commands im Simulator  
Die Console findet sich nach dem Starten einer Scene ganz oben im SceneGraph. Sie erlaubt 
* das Steuern der Simulation (z.B. setzen des "game state" - s.o. gameplayCard.cfg)
* Information und Anweisungen an ausgewählte Roboter zu senden und zu lesen
* hat eine sehr hilfreiche Auto-Completion, für commands und auch für deren Parameter
* und ein help 

`help gc
  gc initial | ready | set | playing | finished | goalByFirstTeam | goalBySecondTeam | kickOffFirstTeam | kickOffSecondTeam | ...`

Empfehlung: 

1. gc ready --> Roboter laufen auf ihre Anstoß-Position
2. gc playing -> das Spiel startet


Weitere nützliche Kommandos 
* `gc goalByFirstTeam` ein Tor "vergeben"
* `mvb 0 0 200`  den Ball am Mittelkreis fallen lassen
* Einen Roboter mit Doppel-Click selektieren, dann `mv 100 200 240`
 
console commands im Simulator  
auto completion   
gamestates: gc ready ... playing  
gamestates: other important states  
help command  
verweis auf B-Human Wiki  
2019 report see  all commands console 


## Using the scene graph
display information: behavior, teamBehavior  
## Advanced tips
getting and seting representations  
 .ros tricks and usefull commands  
plot (s.a. macros), usefull for debugging 
 
