## Teach-In

Als Teach-In bezeichnen wir folgendes Szenario:
- unsere Roboter handeln anhand des Card Stacks im implementierten [Skills und Cards](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/wiki/Skills-and-Cards) - System
- ein menschlicher Operator kann während einer Simulation in dieses Geschehen eingreifen und einem Roboter eine alternative Handlungsweise vorschlagen. Dies wird gemacht, in dem - mit Hilfe eines Controllers - die Kontrolle übernommen, der Roboter gesteuert und die gespielte Sequenz an Aktionen aufgenommen wird.
- diese Interventionen werden einer Datenanalyse unterzogen, welche strategisch wertvolle Handlungen ermittelt
- über eine bestimmte Karte im Stapel, die Teach-In-Card, wird in bekannten Aufzeichnungen nach einer aktuell sinnvollen Strategie gesucht und entsprechendes Handeln eingeleitet. Die Teach-In-Card wird vom Roboter z.B. in einer unbekannten Spielsituation gezogen, wenn bereits häufigere, als eigene Karten implementierte, Standard-Situationen nicht qualifiziert haben. Sie erlaubt das Trainieren sinnvoller Handlungen ohne für jeden Randfall ein eigenes Verhalten zu überlegen und implementieren zu müssen.
- die Datenanalyse ermittelt auf Dauer auch besonders häufig gebrauchte oder besonders erfolgreiche Strategien, welche dann wiederum die Entwicklung voran treiben, weil sie Verhalten identifizieren, welches man mit einer eigenen Karte optimieren kann.

### Teach-In Cards

Bei diesen Cards handelt es sich um festgelegte Abläufe, die von einem menschlichen Operator aufgezeichnet wurden. Die Daten befinden sich in _<Repo>/Config/TeachIn_. Diese Playbacks bestehen immer aus 2 Dateien: einem WorldModel, welches als Triggerpunkt zum Ausführen verwendet wird und einer Playback-Datei, die eine Abfolge von Skills und Parametern enthält, die beim Abfahren ausgeführt werden.

Diese Playbacks verwenden immer einen Prefix, der vor dem Aufzeichnen vom menschlichen Operator spezifiziert wird. Dieses Prefix wird als Unterordner in _<Repo>/Config/TeachIn/<Prefix>_ angelegt und beinhaltet alle Dateien, die unter diesem Prefix angelegt wurden.

Eine mögliche Ordnerstruktur wäre z.B.:

```
PassingChallenge
 - worldmodel.0001.csv
 - playback.0001.csv
 - worldmodel.0002.csv
 - playback.0002.csv
ObstacleChallenge
 - worldmodel.0001.csv
 - playback.0001.csv
```

Die Dateien folgen alle dem gleichen Format: _worldmodel.XXXX.csv_ und _playback.XXXX.csv_

Die Playbacks werden beim Laden auf Fehler überprüft (z.B. falsches Format, nonexistente Skills, etc.). Zu jedem WorldModel gehört immer eine Playback Datei.

Nach dem Ladevorgang werden WorldModels ohne Playbacks aus der Liste entfernt.

Für mehr Informationen in _TI_WorldModelPlayback.h_, _TI_WorldModelPlaybackProvider.h_ und _TI_WorldModelPlaybackProvider.cpp_ im  Repository nachschauen.