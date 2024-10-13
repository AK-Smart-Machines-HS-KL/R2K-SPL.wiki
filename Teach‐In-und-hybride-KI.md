## Motivation

Regel-basiertes Programmieren der Roboter stößt schnell an die Grenzen der Nachvollziehbarkeit und der vielen Seiteneffekte in einer dynamischen Umgebung mit multiplen Agenten. Simulation stoßen schnell an die Grenzen der exponentiellen Komplexität. Die KICKERS verfolgen daher einen hybriden Ansatz, mit klassischen wenn-dann Regeln für offensichtliche, eindeutige Situationen ("Roboter mit dem Ball am Fuß, allein vor dem Torwart") und fall-back Regeln ("gehe auf deine Standard-Positionen"). Für den mittleren Bereich ermöglicht unser TeachIn System
* den Eingriff des Experten in ein laufendes Spiel (im Simulator)
* Steuerung individueller Bots mit einem Controller, Aufrufen von spezifischen Skills ("gehe nach vorne über rechts")
* Abspeichern des WorldModells und der PlaybackSpur
* Mit einer offline Mining Analyse wird die Signatur der manuellen Eingriffs-Momente ("trigger points") global auf maximale Sensitivität errechnet
* In spätere Spielen werden die Trigger Punkte kontinuierlich evaluiert und die PlayBack Spuren dementsprechend gestartet.

"_c:\mkdir r2k\r2k-spl\Src\Modules\BehaviorControl\BehaviorControl\TI/<Unterordner>, bspw /TIPlayBackCard_". Mit diesem Paket können wir die Roboter im SimRobot-Simulator steuern, Spielaktionen ausführen und Daten speichern (Data Mining).

Das Paket bietet folgende Funktionalitäten:

Steuerung der Roboter: Durch den integrierten Controller können wir die Roboter im Simulator gezielt steuern. Dies ermöglicht es uns, verschiedene Verhaltensmuster zu testen und zu analysieren.

Ausführung von Spielaktionen: Das Paket ermöglicht es uns, vordefinierte Spielaktionen auszuführen. Diese Aktionen können beispielsweise Bewegungen, Interaktionen mit Objekten oder taktische Manöver umfassen.

Daten speichern (Data Mining): Während die Roboter im Simulator agieren, werden verschiedene Daten generiert. Das offline Paket in (KNIME)  ermöglicht es uns, diese Daten zu erfassen, zu speichern und zu analysieren. Auf diese Weise können wir Erkenntnisse über das Verhalten der Roboter gewinnen und Verbesserungsmöglichkeiten identifizieren.

Durch die Implementierung dieses Pakets streben wir eine kontinuierliche Verbesserung der Leistung unserer Roboter im SimRobot-Simulator an. Dies unterstützt uns dabei, innovative Lösungen zu entwickeln und unsere Wettbewerbsfähigkeit zu stärken.


### TeachIn als Verfahren - Aufnahme :
- Game im Simulator starten. In der gamePlay.cfg muss die TIRecording.cpp enthalten. Die check als pre-cond auf Taste "share" -s.u. für mehr .bindings. Toggle start/stopp recording wird unterstützt
Aufnahme: Sequenz von Aktionen aufnehmen. Auslösen s. u. bindings.
- Binding: Mapping ist definiert in Keylogger.h (controlle ->  symb.constanten) und in der TIRecorderCard.cpp (bspw. "actionCallbacks[Keys::Circle] = standAction;"
- Deployment: Sequenzen von Aktionen anhand von vorher definierten und aktivierten Triggern abspielen

### TeachIn als Verfahren - Wiedergabe :
Für unsere Fußball spielenden Roboter spielt sich das Teach-In in etwa wie folgt ab:

 - im Simulator `SimRobot` wird eine Spielsituation simuliert
 - zunächst spielen die simulierten Roboter anhand der im Card Stack implementierten Karten vollautomatisch
 - ein menschlicher Operator kann in entscheidenden Situationen (spätere Trigger-Points) in das Geschehen eingreifen, mit einem Controller die Kontrolle über einen Roboter übernehmen und eine alternative Handlungsweise einspielen
 - der Roboter wird hierzu mit dem Controller gesteuert und die gespielte Sequenz an Aktionen wird in einem passenden Dateiformat aufgenommen
 - damit Roboter möglichst genau eine gegebene Spielsituation erkennen können, wird mit jeder Sequenz an Aktionen auch ein Abbild des Roboter-Weltmodells gespeichert, zu dem Zeitpunkt, als das Teach-In getriggert wurde
 - die aufgenommenen Interventionen werden einer Datenanalyse unterzogen, welche aus den Weltmodellen die relevanten Parameter ermittelt, die nötig sind, damit ein Roboter die gegebene Spielsituation wiedererkennen kann
 - die so ermittelten Weltbild-Parameterlisten werden als **Trigger** an geeigneter Stelle festgehalten
 - damit Roboter das erlernte Verhalten im Spiel strategisch deployen können, wird in das Kartensystem eine neue Karte eingeführt, die Teach-In-Card
 - wenn die Teach-In-Card qualifiziert, wird in bekannten Aufzeichnungen nach einer aktuell sinnvollen Strategie gesucht und entsprechendes Handeln eingeleitet
 - die Datenanalyse ermittelt auf Dauer auch besonders häufig gebrauchte oder besonders erfolgreiche Strategien, welche dann wiederum die Entwicklung voran treiben, weil sie Verhalten identifizieren, welches man mit einer eigenen Karte optimieren kann

## Der Teach-In Recordings

### Teach-In Card

Bei diesen Cards handelt es sich um festgelegte Abläufe, die von einem menschlichen Operator aufgezeichnet wurden. Die Daten befinden sich in _<Repo>/Config/TeachIn/<Unterordner>, bspw. /Recording_. 

Diese Playbacks bestehen immer aus 2 Dateien: einem WorldModel, welches als Triggerpunkt zum Ausführen verwendet wird und einer Playback-Datei, die eine Abfolge von Skills und Parametern enthält, die beim Abfahren ausgeführt werden.

Diese Playbacks verwenden immer einen Prefix, der vor dem Aufzeichnen vom menschlichen Operator spezifiziert wird. Dieses Prefix wird als Unterordner in _<Repo>/Config/TeachIn/<Prefix>_ angelegt und beinhaltet alle Dateien, die unter diesem Prefix angelegt wurden.

Eine mögliche Ordnerstruktur wäre z.B.:

```
- Teachin

Recording     // general purpose
 - worldmodel.0001.csv
 - playback.0001.csv
 - worldmodel.0002.csv
 - playback.0002.csv
Standards       // KICK-IN, CORNER_KICK - Achtung: dazu muss der gamestate in den trigger check integriert 
 - worldmodel.0001.csv
 - playback.0001.csv
Sparse       // z.Bsp. Überzahlspiel -> mehr direkte Fernschüsse etc.
 - worldmodel.0001.csv
 - playback.0001.csv

...

```


Jeder Unterordner innerhalb des Verzeichnisses "TeachIn" entspricht einem bestimmten Szenario oder einer bestimmten Klasse von Aufnahmen. Die Namen der Unterordner dienen als mnemonische Präfixe, die vom Bediener während der Aufnahme festgelegt werden, z. B. "Recording", "Standards" usw.

In jedem Unterordner befinden sich sowohl die Worldmodel- als auch die Playback-Dateien. Die Worldmodel-Dateien enthalten Informationen über den Zustand des Simulators (z. B. Ballposition, Bot-Position, Positionen des Teams / Gegners usw.), während die Playback-Dateien die Aktionen oder Bewegungen enthalten, die ausgeführt werden sollen.

Die Implementierung stellt sicher, dass alle Worldmodel-Dateien und ihre entsprechenden Playback-Dateien geladen werden, indem sie durch die Unterordner innerhalb des "TeachIn"-Verzeichnisses iteriert. Diese Dateien werden automatisch eingelesen und geladen, ohne dass manuell Code geschrieben werden muss, um sie zu identifizieren oder zu laden.
Die Dateien folgen alle dem gleichen Format: _worldmodel.XXXX.csv_ und _playback.XXXX.csv_

Die Playbacks werden beim Laden auf Fehler überprüft (z.B. falsches Format, nonexistente Skills, etc.). Zu jedem WorldModel gehört immer eine Playback Datei.

Nach dem Ladevorgang werden WorldModels ohne Playbacks aus der Liste entfernt.

Für mehr Informationen 
* in _TIPlaybackProvider.h/.cpp"_ file i/o,
* in _TIRecordingProvider.h/.cpp  start/stop recording, buffering, ...

## Was kann man machen, wenn ein Datei Fehlerhaft ist


Wenn Sie die CSV-Dateien lokal ändern und dann beim Versuch, sie mit Ihrem Programm zu lesen, auf Probleme stoßen, gibt es dafür mehrere mögliche Gründe:

1. **Dateiformat:** Stellen Sie sicher, dass Sie die CSV-Dateien mit einem Texteditor oder einer Tabellenkalkulationssoftware bearbeiten, die keine Formatierungsprobleme verursacht. Manchmal fügen bestimmte Programme Sonderzeichen oder Formatierungen hinzu, die die CSV-Datei beschädigen können.

2. **Kodierung:** Achten Sie darauf, dass die Kodierung der CSV-Datei konsistent bleibt. Wenn Sie Nicht-ASCII-Zeichen oder Sonderzeichen verwenden, stellen Sie sicher, dass die Dateikodierung mit dem Lesemechanismus Ihres Programms kompatibel ist.

3. **Trennzeichen:** Überprüfen Sie, ob die Änderungen, die Sie an den CSV-Dateien vorgenommen haben, das in der Datei verwendete Trennzeichen verändert haben. CSV-Dateien verwenden in der Regel Kommas (`,`), Tabulatoren (`\t`) oder Semikolons (`;`) als Begrenzungszeichen. Vergewissern Sie sich, dass das Trennzeichen mit dem übereinstimmt, was Ihr Programm erwartet.

4. **Dateiberechtigungen:** Vergewissern Sie sich, dass Sie über die erforderlichen Berechtigungen zum Ändern der CSV-Dateien verfügen und dass das Programm über ausreichende Berechtigungen zum Lesen der geänderten Dateien verfügt.

Durch die Überprüfung dieser Aspekte sollten Sie in der Lage sein, das Problem beim Ändern und Lesen der CSV-Dateien in Ihrem Programm zu identifizieren und zu beheben. Wenn Sie weiterhin Probleme haben, kann es hilfreich sein, genauere Details oder Codeschnipsel zur Verfügung zu stellen, um weitere Unterstützung zu erhalten.

Um diese zu vermeiden es ist empfehlenswert Text-Editoren wie **Notepad(Windows)**, **TextEdit(Mac)** und **Visual Studio Code** für die öffnen und Bearbeitung des Datei zu nutzen.   

## Der Controller und die Bindings

* actionCallbacks[Keys::Circle] = standAction;  RIGHT
* actionCallbacks[Keys::Triangle] = goalKickAction; TOP
* actionCallbacks[Keys::Square] = goToBallAction; LEFT
* actionCallbacks[Keys::Cross] = goToPointAction; //WalkToPoint



## Aufbau der .csv Dateien

Der Datenraum dieses Projekts umfasst eine Vielzahl von Variablen, die verschiedene Aspekte des Spiels und der Umgebung im Roboterfußball beschreiben. Die Datenpunkte werden in einem hochdimensionalen Raum dargestellt und dienen als Eingabe für die Analyse und Klassifizierung von Trigger-Punkten.. Im Folgenden werden die einzelnen Variablen und ihre Bedeutung erläutert:

- **gameState**: Ein numerischer Wert, der den aktuellen Spielzustand angibt.
- **setPlay**: Eine Kennzahl für die laufende Spielaktion.
- **timeLeft**: Die verbleibende Spielzeit in Millisekunden.
- **robotNumber**: Die Identifikationsnummer des Roboters.
- **robotPose X/Y/R**: Die Position und Orientierung des Roboters im Spielfeld.
- **distanceToGoal**: Die Entfernung des Roboters zum gegnerischen Tor.
- **ballIsNear**: Ein binärer Wert, der angibt, ob sich der Ball in der Nähe des Roboters befindet.
- **ballPosition X/Y**: Die Position des Balls auf dem Spielfeld.
- **ballDistanceToBot**: Die Entfernung des Balls zum nächsten Roboter.
- **ballDistanceToGoal**: Die Entfernung des Balls zum gegnerischen Tor.
- **team1-5 X/Y**: Die Positionen der Spieler im Team.
- **opponent1-5 X/Y**: Die Positionen der gegnerischen Spieler.

## Variablen Deskription

| gameState | Value |    | setPlay            | Value |
|-----------|-------|----|--------------------|-------|
| initial   | 0     |    | None               | 0     |
| ready     | 1     |    | Goal_kick          | 1     |
| set       | 2     |    | pushing_free_kick  | 2     |
| playing   | 3     |    | corner_kick        | 3     |
| finished  | 4     |    | kick_in            | 4     |
|           |       |    | Penalty_kick       | 5     |



Diese Datenpunkte werden kontinuierlich während des Spielverlaufs aufgezeichnet und bilden die Grundlage für die Analyse und Identifizierung von Trigger-Punkten.

![image](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/87072073/d05eb05e-cd77-46a7-b85a-622fd3f40ff6)

TODO
  // world model consists off 33 dimensions 
  // eg     // model.ballDistanceToBot, model.gameState, model.timeLeft
  // combinations of some dimesions and conditions define selectivity of trigger points
  // layout
  // DCT sample:  A timeleft < 10 sec -> B robot.number = 4 or 5 && C ballDistanceToBot <= 100 EQUIV CLASS === trigger 
  //                 time left >= 10 sec
  // 
  // TODO in code
  // => if (A)
  //      if(B) 
  //         id(C) {do it sequence}
  //     else {
 //      ASSERT(timeleft >= 10sex)
         //

### Wieviel .csv Dateien findet man im Ordner?
Es wird immer .csv Dateien im Ordner finden. Es ist durch den pfad _\mkdir R2K\R2K-SPL\Config\TeachIn\Recording_ zugreifbar und sieht es aus:

![image](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/87072073/bd1f291d-6220-44c3-8bb7-290745a884f0)


### Warum 20 Datenreihen vor dem Triggerpunkt in den "Worldmodel"-Dateien?

- DM Training positiv Daten, Evaluierungsdaten (20 Zeilen KEIN Trigger Punkt) Sensitivität / je näher an der 21 Zeile akzeptablere false-positive. 
x Evaluierung ob 20 spuren trigger point andere Aufnahmen drin 

- Diese 21 Datenreihen dient dazu, um die Anfangsbedingungen der Szene ("trigger point") festzulegen, z. B. die Position des Balls, der Roboter, 
  Hindernisse usw. Dies ermöglicht es dem System, eine selektive Ausgangsbedingung für die Ausführung einer bestimmten Playback zu schaffen
 -ys .thisIsATriggerPoint() in TIPlaybackCard.cpp

- Die Datenreihen vor dem Trigger-Punkt könnten dazu dienen, dem System genügend Vorlaufzeit zu geben, um sich auf den bevorstehenden Trigger-Punkt vorzubereiten. Dies kann dazu beitragen, dass das System reibungslos und konsistent auf den eingehenden Trigger reagiert.

- Die zusätzlichen Datenreihen könnten Kontextinformationen liefern, die für die Interpretation des Trigger-Punkts wichtig sind. Zum Beispiel könnten Informationen über die Bewegung des Roboters, die Position anderer Objekte im Spielfeld usw. hilfreich sein, um den Trigger-Punkt besser zu verstehen und angemessen darauf zu reagieren.
- Die 21 Zeil( trigger Point) wird auch genutzt, um zu überprüfen, ob die trigger point sich im der andere Datensatz finden. 

## Wo sind die Triggerpunkte unserer gespeicherten Dateien?

Im unter gegebene Abbildung, wird die Punkte von 0 bis 3 nummeriert. Diese Nummer entspricht die Triggerpunkte von je Worldmodel 

![triggerpoints](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/87072073/967f2b41-ccf3-473b-823a-2e91f5f5fb14)



## Koppeln des Controllers mit Ihrem PC

- Öffnen Sie Bluetooth auf Ihrem PC und stellen Sie sicher, dass Ihr PC von anderen Geräten gefunden werden kann.
- Klicken Sie dann auf Gerät hinzufügen und wählen Sie die erste Option mit dem Bluetooth-Logo.
- Nun zu Ihrem Controller.
- Dein Controller hat zwei Blinkmodi: einen, wenn er darauf wartet, sich mit seinem Gegner zu koppeln, und einen anderen, wenn sein Bluetooth-Modus aktiv ist und darauf wartet, sich mit deinem PC zu koppeln. Um diesen Modus zu aktivieren, musst du Folgendes tun:

  - Halten Sie die PS-Taste und die Share-Taste an Ihrem Controller gleichzeitig gedrückt.
  - Der Lichtbalken auf der Rückseite des Controllers beginnt zu blinken, sobald der Pairing-Modus aktiviert ist.
- Dann wird der Controller auf Ihrem PC sichtbar. 
- Er erscheint meist als **WirelessController**. Klicken Sie darauf und Ihre beiden Geräte werden verbunden.

## Wie benutzt man den Controller für TeachIn?

- Sobald Sie Ihre SimRobot.exe geöffnet haben und das Spiel-Szenario ausgewählt haben (wie im unteren Bild gezeigt, haben wir das OneTeamPerceptOracle-Szenario ausgewählt), stehen Ihnen die folgenden Tasten und Funktionen zur Verfügung

![image](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/87072073/d7c81496-d2a2-45e8-adff-0ba73b5f457a)


  - Sobald du auf einen Roboter klickst und sein Name in der Konsole erscheint, klicke auf die **Options Taste** auf deinem Controller, um die Kontrolle über den Roboter zu übernehmen. Wie im unteren Bild gezeigt, haben wir die robot3 gewählt und nachdem wir auf die Options Taste gedruckt haben, schneit eine Nachricht im Console **TIRecording triggered**. Diese sagt uns, dass wir die Control von Robot3 erfolgreich genommen haben.

![image](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/87072073/c65d35c6-2801-404e-98b2-ea57e1be3cff)

  - Taste **Share** zum Starten und Stoppen der Aufnahme. Bei erst Druck auf den Share Taste sieht man eine Nachricht **"Recording Started"** im Consol, die uns sagt, dass Aufnahme startet.

![image](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/87072073/8e8907e1-3d60-4cc2-96cd-ca936fe67413)

  - **L1** (nummer 4)zum Speichern der aufgezeichneten Daten.
  - **Kreisknopf** (nummer 2) zum Auslösen der Fähigkeit **StandAction**
  - **Dreieck** (nummer 1) die **GoalKickAction**
  - **Viereck** (nummer 3) die **goToBallAction**
  - **Die nummer 5** dienst dazu den Robot zu bewegen. 


