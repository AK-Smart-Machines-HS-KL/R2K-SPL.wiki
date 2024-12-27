# Simulator and Playing Games
Die Naos lassen sich auf zwei Arten anwenden - in echt, als autonome Roboter auf dem Spielfeld, und im Simulator, genannt SimRobot. Entsprechend gibt es drei Teilprojekte, die kompiliert werden können
1. Nao 
2. SimRobot
3. Simulated Nao

Um auf dem PC ein Spiel zu starten müssen 2. und 3. gebaut werden. Es genügt 3. zu bauen, beim ersten Mal wird 2. automatisch mit kompiliert. Der Simulator wird von VisualStudio übrigens automatisch  - nach dem Kompilieren - gestartet. Alternativ lässt er sich starten mit 

`<project directory>\Build\Windows\SimRobot\Develop\SimRobot.exe`

Eine Verknüpfung zu dieser Executable findet sich auf den Rechnern im Labor oft auch auf dem Desktop als `SimRobot - Develop` und kann mit einem Doppelklick schnell gestartet werden.

![SimRobot](https://wiki.b-human.de/coderelease2021/images/at-a-glance/sim-robot.png)

## Using the GUI
SimRobot liest Informationen beim Starten (File/Open) aus der ausgewählten "Scene" Konfiguration; darin steht jeweils u.a. wie viele Mannschaften, Roboter etc., Größe des Feldes, welche Debugging Information eingeblendet wird, usw. 

Empfehlung: nach dem Starten mit File/Open/GameFast.ros2 beginnen. "Fast" bedeutet, die rechen-aufwändige Simulationen der Kameras und der Positionsbestimmung im Simulator sind deaktiviert, die Roboter erhalten die Umgebungsinformation direkt vom Simulator ("ground truth"). 

Empfehlung: Eine sehr informative Scene ist die "OneTeamPerceptOracle". Im SceneGraph wird dort je Robot unter field/worldstate eine Darstellung seiner internen Sicht anzeigt. 
![View "worldstate"](https://wiki.b-human.de/coderelease2022/images/simrobot/fieldview.png)

Mehr Infos unter  [BHuman Manual: Scene Views](https://wiki.b-human.de/coderelease2021/simrobot/#scene-view)

## Konfiguration 
So ziemlich alles an der B-Human Code Base ist durch .cfg Dateien parametrisierbar; d.h., der C++ Code liest nach dem Starten des Naos - egal ob echt oder simuliert - diese (Text-) Dateien aus, und setzt die Werte in den laufenden Prozessen. Der Vorteil ist, dass man ohne rekompilieren das Verhalten der Roboter schnell ändern kann; zu Hause, und in der Halbzeit-Pause ;-) 

Wichtige Dateien in <project directory>\Config\
* settings.cfg darin unsere Team Nummer (50), Trikot Farben, Scenario usw.
* teamList.cfg alle RoboCup SPL Teams der Welt 


Wichtige Dateien in Config\Scenarios\Default

* defaultPoseProvider.cfg Wo stehen die Naos by default. Wir haben insgesamt sechs Spieler-Rollen definiert 
    * (offense|defense) x (left|middle|right), 
    * und zwei Torwart Rollen (goaliePose|goalieForwardPose). 

Die insgesamt acht Rollen werden den fünf Spielern dynamisch zugewiesen, je nach Spielstand, verbleibender Spielzeit, und Zahl der Ausfälle ("penalties", oder technischer Defekt). Der Code für diese Taktik-Steuerung findet sich in der <project directory>Src\Modules\BehaviorControl\BehaviorControl\Cards\R2K\R2K_TeamCard.cpp

* threads.cfg Welche Threads im Nao stellen welche Information ("representation") bereit. Hier muss man strukturelle Änderung am Code eintragen

Wichtige Dateien in Config\Scenarios\Default\BehaviorControl
* Ein RoboCup SPL Spiel kennt unterschiedliche Situation ("game states"): Anstoß ("kick-off"), Freistoß ("free kick"), normales Spiel ("normal play") u.v.a.m. Je Situation müssen sich die Roboter unterschiedlich verhalten, z. Bsp. muss man beim gegnerischen Freistoß (game state "opponent free kick") warten bis die gegnerische Mannschaft den Ball berührt hat. Dies wird durch viele, jeweils angepasste Programmabschnitte ("cards") gesteuert. 

Den Zusammenhang zwischen Situation und Code regelt die gameplayCard.cfg, hier ein Auszug:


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

Die "cards" (.cpp Code) sind in mehreren Ordnern in <project directory>Src\Modules\BehaviorControl\BehaviorControl\Cards organisiert. 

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
* `gc goalByFirstTeam` ein Tor "pfeifen"
* `mvb 0 0 200`  den Ball am Mittelkreis fallen lassen
* Einen Roboter mit Doppel-Click selektieren, dann `mv 100 200 240`, bewegt ihn zu dieser Positon
* `dr debugDrawing3d:representation:RobotInfo` zeigt die Roboter Nummer über den Köpfen
 
Kommandos werden an alle aktiven Spieler (Roboter) gesendet. Die eventuelle Fehlermeldung "Syntax Error" wird deswegen mehrfach angezeigt. 

## Using the scene graph

Für die Code Entwicklung werden typischerweise folgende Views aus dem Scene Graph benötigt
* Das Spielfeld: Doppel-Click auf "RoboCup"
* Je Roboter: robot_i/annotations/behavior: zeigt game-state und Zustand ("state") des Roboters 
* Je Roboter:  robot_i/annotations/teamBehavior: zeigt 
    * seine "Role"; supporter0 : letzter Spieler (meist der Torwart) - kein Spieler ist hinter mir, supporter1 - ein Spieler ist hinter mir, usw. 
    * "captain" - welcher Spieler ist dem Ball am nächsten. 
    * TeamActivity, teammatesRoles: zur Bedeutung s. R2KTeamCard

## Advanced tips
* Plots: Zum Tracken von Werten aus den Representations kann man diese in einem oder mehreren Plots anzeigen lassen: [zur Beschreibung](vpd orientationX representation:InertialData:angle:x)

Im Code sind die default Parameter mit dem Makro "DEFINES_PARAMETERS()" gut erkennbar, im Kopf der Dateien, gelistet. Diese Werte können mit 
* `get parameters:DefenseLongShotCard` zeigt die aktuellen Werte der <projectdir>\Src\Modules\BehaviorControl\BehaviorControl\Cards\R2K\DefenseLongShotCard.cpp
* Darunter erscheint das `set` Kommando. Hier können diese Werte überschrieben werden, und mit return an die Roboter gesendet werden.

Weitere Verwendungen von `get` und `set` s. [Robot commands](https://wiki.b-human.de/coderelease2021/simrobot/#robot-commands)

