# Simulator and Playing Games
Die Naos lassen sich auf zwei Arten anwenden - in echt, als autonome Roboter auf dem Spielfeld, und im Simulator, genannt SimRobot. Entsprechend gibt es drei Teilprojekte, die kompiliert werden können
1. Nao 
2. SimRobot
3. Simulated Nao

Um auf dem PC ein Spiel zu starten müssen 2. und 3. gebaut werden. Es genügt 3. zu bauen, beim ersten Mal wird 2. automatisch mit kompiliert. Der Simulator wird von VisualStudio übrigens automatisch  - nach dem Kompilieren - gestartet. Alternativ lässt er sich starten mit 

<project directory>\Build\Windows\SimRobot\Develop\SimRobot.exe

## Using the GUI
SimRobot liest Informationen aus den "Scenes" Konfigurationen, darin steht u.a. wie viele Mannschaften, Roboter etc., Größe des Feldes, welche Debugging Information eingeblendet wird usw. 

Empfehlung: nach dem Starten mit File/Open/GameFast.ros2 beginnen. "Fast" bedeutet, die rechen-aufwändige Simulation der Kameras und der Positionsbestimmung im Simulator sind deaktiviert, die Roboter erhalten die Umgebungsinformation direkt vom Simulator ("ground truth"). 

Mehr Infos unter  [BHuman Manual: Scene Views](https://wiki.b-human.de/coderelease2021/simrobot/#scene-view)

## Konfiguration 
So ziemlich alles an der B-Human Code Base ist durch .cfg Dateien parametrisierbar; d.h., der C++ Code liest nach dem Starten des Naos - egal ob echt oder simuliert - die Dateien aus, und setzt die Werte in den laufenden Prozessen. Der Vorteil ist, dass man ohne re-kompilieren das Verhalten der Roboter schnell ändern kann; zu Hause, und auch in der Halbzeit-Pause ;-) 

Wichtige Dateien in <project directory>\Config\
* settings.cfg Darin unsere Team Nummer (50), Trikot Farben, Scenario usw.
* teamList.cfg Alle RoboCup SPL teams


Wichtige Dateien in Config\Scenarios\Default
* threads.cfg Welche Threads im Nao stellen welche Information ("representation") bereit. Hier muss man strukturelle Änderung am Code eintragen
* defaultPoseProvider.cfg Wo stehen die Naos by default. Wir haben insgesamt sechs Spieler-Rollen definiert (offense|defense) x (left|middle|right), und zwei Torwart Rollen (goalieOse|goalieForwardPose). Die Rollen werden den fünf Spielern dynamisch zugewiesen, je nach Spielstand, verbleibender Spielzeit, und Zahl der Ausfälle ("penalties", oder technischer Defekt). Der Code für die Taktik-Steuerung findet sich in der Src\Modules\BehaviorControl\BehaviorControl\Cards\R2K\R2K_TeamCard.cpp




cfg files 
## Console commands im Simulator  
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
 
