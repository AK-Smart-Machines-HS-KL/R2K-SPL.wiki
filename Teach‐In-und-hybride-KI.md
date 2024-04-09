## Motivation

Während das von B-Human entwickelte [Skills und Cards](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/wiki/Skills-and-Cards)-System für eine sinnvolle hierarchische Abfolge strategischer Handlungen sorgt und die Implementierung von komplexem Verhalten durch das Schreiben von Verhaltenskarten stark erleichtert wird, ist die Wartung dieses Systems an Strategien alles andere als einfach. Je mehr Strategien für den Card-Stack implementiert werden, desto komplexer wird deren Verwaltung. Die Pre- und Post-Conditions müssen immer passen und die Strategien nicht gegenseitig interferieren. Beim Hinzufügen einer einzigen Strategie müssen potentiell mehrere Karten angefasst und überarbeitet werden, um die Strategie sinnvoll ins Geschehen zu integrieren. Es wäre vorteilhaft dieses System nutzen zu können, aber das Einarbeiten von Strategien in den Card Stack zu automatisieren. Gleichzeitig erlaubt es einem Coding-Laien, aber Fußball-Experten, bekannte Standard-Situationen mit dem Controller einzuspielen ohne die Codebase dafür anfassen zu müssen.

## Teach-In in unserer Codebase (Übersicht)


### TeachIn als Verfahren - Aufnahme :
- Game im Simulator starten. In der gamePlay.cfg muss die TIRecording.cpp enthalten. Die check als pre-cond auf Taste "share" -s.u. für mehr .bindings. Toggle start/stopp recording wird unterstützt
Aufnahme: Sequenz von Aktionen aufnehmen. Auslösen s. u. bindings.
- Binding: Mapping ist definiert in Keylogger.h (controlle ->  symb.constanten) und in der TIRecorderCard.cpp (bspw. "actionCallbacks[Keys::Circle] = standAction;"
- Deployment: Sequenzen von Aktionen anhand von vorher definierten und aktivierten Triggern abspielen

### TeachIn als Verfahren - Wiedergabe :
Für unsere Fußball spielenden Roboter spielt sich das Teach-In in etwa wie folgt ab:
- **Aufnahme**:
    - im Simulator `SimRobot` wird eine Spielsituation simuliert
    - zunächst spielen die simulierten Roboter anhand der im Card Stack implementierten Karten vollautomatisch
    - ein menschlicher Operator kann in entscheidenden Situationen (spätere Trigger-Points) in das Geschehen eingreifen, mit einem Controller die Kontrolle über einen Roboter übernehmen und eine alternative Handlungsweise einspielen
    - der Roboter wird hierzu mit dem Controller gesteuert und die gespielte Sequenz an Aktionen wird in einem passenden Dateiformat aufgenommen
- **Binding**:
    - damit Roboter möglichst genau eine gegebene Spielsituation erkennen können, wird mit jeder Sequenz an Aktionen auch ein Abbild des Roboter-Weltmodells gespeichert, zu dem Zeitpunkt, als das Teach-In getriggert wurde
    - die aufgenommenen Interventionen werden einer Datenanalyse unterzogen, welche aus den Weltmodellen die relevanten Parameter ermittelt, die nötig sind, damit ein Roboter die gegebene Spielsituation wiedererkennen kann
    - die so ermittelten Weltbild-Parameterlisten werden als Trigger an geeigneter Stelle festgehalten
- **Deployment**:
    - damit Roboter das erlernte Verhalten im Spiel strategisch deployen können, wird in das Kartensystem eine neue Karte eingeführt, die Teach-In-Card
    - wenn die Teach-In-Card qualifiziert, wird in bekannten Aufzeichnungen nach einer aktuell sinnvollen Strategie gesucht und entsprechendes Handeln eingeleitet
- **Patching**:
    - die Datenanalyse ermittelt auf Dauer auch besonders häufig gebrauchte oder besonders erfolgreiche Strategien, welche dann wiederum die Entwicklung voran treiben, weil sie Verhalten identifizieren, welches man mit einer eigenen Karte optimieren kann

## Der Teach-In Code

### Teach-In Cards

Bei diesen Cards handelt es sich um festgelegte Abläufe, die von einem menschlichen Operator aufgezeichnet wurden. Die Daten befinden sich in _<Repo>/Config/TeachIn/<Unterordner>, bspw. /Recording_. 

Diese Playbacks bestehen immer aus 2 Dateien: einem WorldModel, welches als Triggerpunkt zum Ausführen verwendet wird und einer Playback-Datei, die eine Abfolge von Skills und Parametern enthält, die beim Abfahren ausgeführt werden.

Diese Playbacks verwenden immer einen Prefix, der vor dem Aufzeichnen vom menschlichen Operator spezifiziert wird. Dieses Prefix wird als Unterordner in _<Repo>/Config/TeachIn/<Prefix>_ angelegt und beinhaltet alle Dateien, die unter diesem Prefix angelegt wurden.

Eine mögliche Ordnerstruktur wäre z.B.:

```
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

```

Die Dateien folgen alle dem gleichen Format: _worldmodel.XXXX.csv_ und _playback.XXXX.csv_

Die Playbacks werden beim Laden auf Fehler überprüft (z.B. falsches Format, nonexistente Skills, etc.). Zu jedem WorldModel gehört immer eine Playback Datei.

Nach dem Ladevorgang werden WorldModels ohne Playbacks aus der Liste entfernt.

Für mehr Informationen 
* in _TIPlaybackProvider.h/.cpp"_ file i/o,
* in _TIRecordingProvider.h/.cpp  start/stop recording, buffering, ...

## Der Conroller und die Bindings

![imageTI](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/87072073/cb5331ba-1970-44b6-bd5e-659c2c5c0b15)



## Aufbau der .csv Dateien
Warum die „Wordmodel“ Dateien 20 Datenreihen _vor_ dem eigentlichen Datenreihe (Trigger Point in Zeile 21) haben?

DM Training positiv Daten, Evaluierungsdaten (20 Zeilen KEIN Trigger Punkt) Sensitivät / je näher an der 21 Zeile akzebellere false-positive. 
x evaluierung ob 20 spuren trigger point andere Aufnahmen drin 

- FASLCH Initialisierung: 
Diese 21 Datenreihen dient dazu, um die Anfangsbedingungen der Szene ("trigger point") festzulegen, z. B. die Position des Balls, der Roboter, Hindernisse usw. Dies ermöglicht es dem System, eine selektive Ausgangsbeindng für die Ausführung einer bestimmten Plaback zu schaffen -ys .thisIsATriggerPoint() in TIPlaybackCard.cpp

- FALSCH orlaufzeit: Die Datenreihen vor dem Trigger-Punkt könnten dazu dienen, dem System genügend Vorlaufzeit zu geben, um sich auf den bevorstehenden Trigger-Punkt vorzubereiten. Dies kann dazu beitragen, dass das System reibungslos und konsistent auf den eingehenden Trigger reagiert.

- FALSCH Kontextualisierung: Die zusätzlichen Datenreihen könnten Kontextinformationen liefern, die für die Interpretation des Trigger-Punkts wichtig sind. Zum Beispiel könnten Informationen über die Bewegung des Roboters, die Position anderer Objekte im Spielfeld usw. hilfreich sein, um den Trigger-Punkt besser zu verstehen und angemessen darauf zu reagieren.


### welche TeachIn Recordings sind aktuell vorhanden 
TODO(das ist jetzt noch leer, wird sich aber ändern)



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

- Sobald Sie Ihre SimRobot.exe geöffnet haben, stehen Ihnen die folgenden Tasten und ihre Funktionen zur Verfügung
  - Sobald du auf einen Roboter klickst und sein Name in der Konsole erscheint, klicke auf die **Options Taste** auf deinem Controller, um die Kontrolle über den Roboter zu übernehmen
  - Taste **Share** zum Starten und Stoppen der Aufnahme
  - **L1** (nummer 4)zum Speichern der aufgezeichneten Daten
  - **Kreisknopf** (nummer 2) zum Auslösen der Fähigkeit **StandAction**
  - **Dreieck** (nummer 1) die **GoalKickAction**
  - **Viereck** (nummer 3) die **goToBallAction**
  - **Die nummer 5** dienst dazu den Robot zu bewegen. 


