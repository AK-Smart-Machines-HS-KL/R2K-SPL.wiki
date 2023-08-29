# Code Development: Communication
## Compressed Team Communication
SPLMessageHandler -> RobotMessage -> cognition.cpp (logging, modules, dann msg handler) 
wir senden soviel components wie in das hard limit hineinpassen , prios werden bei msg. compile() beachtet, aktuell gibt es keine Prios (wir senden weniger als möglich, und das alle. Ausnahme zu Test-Zwecken: BNTP s.u.)   
kein buffering , prio 0 = no message  / aktuell alle auf 1 , da sie reinpassen  
Module setzen Prio selbst 
setPriority() Bsp:  


max components 64, bool array,  akive header wird mit bitpacker compressed / andere felder werden nicht kompromimiert   



nicht gesendet werden z.Z:
-  TeamMateRoles (werden eh lokal je bot berechnet )
-  TTRB
-  BehaviorStaus: nur activy (passing target wurde eh nie verwendet)
-  Whistle Sync
-  ball velocity und varianz
-  robopose quality time lastjump,
-  robot status isUpright (könnte wieder rein)
-  ObstacleModell (hatte viele false posiive)

BNTP nur iniial auf 1, dann auf 0 (als POC, denn passt auch noch rein)
<componet name>::priority   [0 ... max]

how do we relate to B-Human, where do we differ from SPLMessageHandler.cpp ?  

## where to start reading?
TeamData.h , da auch bind() der callbacks  
RobotMessageHandler:send()  
compile() sammelt, was zu senden  

receive() check ob ich mein eigene Nachricht empfange -> verwerfen (UDB broadcast)  
TestMessage: do not use

### what information is sent?  what makes up a TeamMessage ?
BHumanTeamMessagePart legacy  
Folder MessageComponens definiert die Komponenenten = referenz für unseren Code   

Proto: WIP (compile Probleme ) idee: code generieren / memcpy obsolot machen

bitpacker

### control flow 
compile -> call callbacks
receive-> decompress -> doCallbacks  
die letzten 80bits je message sind vakant  

### Future work 

### git
- branch robocup23 -> review -> noch ohne 110 
- nach manual merge 114 game optimzation

communication
- msg: besser hash-value
- msg: daten in msg komprimieren 
- msg: richtiges hash. hash = version (wird aktuell arbiträr gesetzt) 
- msg: trailing bits wegschneiden
- msg: EBC: disable switch removed,prios und ebc verbinden
- msg: offen: UDP reconnect


### class RobotMessage, RobotMessageHandler
structure of a message (header, callback registry)  
- getSize() ist compile time statisch pro componente  
- variable size ist möglich, wird aber nur bei BNTP  
- BNTP response hat bspw. size 0 -> am Ende 1 bit im bitfield   
what are id's good for  player-number   
- trailing bits sind random value   

sample message (bit layout)  : see foto  
sequence: RobotMessageHandler::start() -> connect() , local vs. net  
sequence: RobotMessageHandler::send() -> compress(), when are the callbacks set?  
sequence: RobotMessageHandler::receive() -> decompress() -> doCallbacks()

## EventBasedCommunication
Message budget in simulator vs. im game-controller  
ebcMessageIntervalAdjust()  
what gets monitored, urgent messages,   

## Geometry, Pose
changes and improvements here  
fixed bug in RoboPose  

## Experimental Features - Audio  
where to start?  
tbw.
