Im Rahmen der Lehre an der Hochschule finden auch regelmäßig Projektarbeiten von Studierenden bei den R-ZWEI Kickers statt. Diese werden hier kurz und auf ihren entsprechenden Wiki-Seiten (wenn vorhanden) ausführlicher dokumentiert.

## Winter 2024/2025

### [A. Armkontrolle - Pointing & Gestures](Codedokumentation-Armkontrolle-Pointing-&-Gestures)
Im Roboterfußball ist das Steuern / Bewegen der Arme in der Regel Nebensache. Immerhin zählt im Fußball Handspiel bereits als Fehler. Dennoch sind die Arme wichtig, z.B. zum Stabilisieren der Roboter während oder zur Verhinderung eines Sturzes. Mit einem Ansprechen der Motorik in diesem Bereich soll Studierenden ein Einstieg in die Aktuatorik eines Roboters gegeben werden.

Ziel dieses Projekts ist die Roboter anhand von Gestikulation mit ihren Armen in bestimmte Richtungen oder auf bestimmte Objekte deuten zu lassen. Solche Gesten können später für In-Field Debugging, aber auch als zusätzlicher Kommunikationskanal zwischen den Robotern genutzt werden.

In der bestehenden Codebasis existieren bereits Basis-Skills für Armbewegungen, welche die R-ZWEI-Kickers bisher weitestgehend unberührt gelassen haben. Auf diesen Skills aufbauend soll eine Routine entwickelt werden, welche den Robotern ermöglicht zu gestikulieren. Als erste Geste soll hierzu der Roboter in eine vorgegebene Richtung in seiner Umgebung zeigen. Eine mögliche Testroutine für diese Funktionalität wäre, wenn Roboter auf dem Spielfeld in der Einlaufphase kurz in Richtung des Balls zeigen.

### [B. Whistle Triangulation](Codedokumentation-Whistle-Triangulation)

Eine der Herausforderungen beim RoboCup ist die Ortung des Schiedsrichterpfiffs, insbesondere wenn mehrere Spielfelder nebeneinander liegen. Falsch positive Erkennungen von Pfiffen aus parallel laufenden Spielen können das eigene Spiel negativ beeinflussen. Die Roboter erkennen z.B. einen Pfiff und verhalten sich entsprechend, unterbrechen dabei aber eventuell kritische Spielzuge. 

Das Hauptziel dieses Projekts ist die Entwicklung eines Moduls zur Lokalisation von Audioquellen, insbesondere Schiedsrichterpfiffen, für die Nao-Roboter. Quellen, die zu weit entfernt sind, können ausgeschlossen werden, um so False Positives zu minimieren. Dies wird den Robotern ermöglichen, schnell und genau auf den Schiedsrichterpfiff zu reagieren. Dadurch werden Störungen von benachbarten Spielfeldern minimiert, wodurch die Chancen auf einen erfolgreichen Turnierverlauf steigen.

### [1. CPS - Corners, Passes and Standards](Projekt-CPS-2025)
Das Verhalten der Roboter in einigen Standard-Fällen (z.B. Eckball) ist noch recht primitiv. Oft wird nicht strategisch gespielt und an vielen Stellen einfach in Richtung Tor drauf gehauen. In den letzten Jahren war dies noch kein großartiges Problem, jedoch wird dies mit neuen Regeln im RoboCup(z.B. Indirect-Kick-Rule) zunehmend regelwidrig. Wenn das Team in der Lage sein möchte auch beim Champions Cup mitzuspielen, sollte wir diese Lücke in der Umsetzung von Regeln und Strategien überbrücken.

Das Studierendenprojekt mit der Kennung 2025-01-CPS soll genau dies versuchen: Es wird zunächst das aktuelle Spiel der R-ZWEI Kickers Roboter untersucht und das Regelwerk studiert. Im Nachgang sollen mithilfe des Skills- und Cards-Systems Add-Ons für die Verhaltenssteuerung entwickelt werden, die es den Robotern erlauben regelkonformer, sowie strategisch sinnvoller zu agieren.

Die Studierenden arbeiten sich hier also in ein laufendes Robotersystem ein und leisten im Ende des Projekts einen eigenen Beitrag, um das strategische Verhalten der Roboter zu optimieren.

### [2. WIO - Whistle Identification Optimization](Projekt-WIO-2025)

Bei Turnieren im Rahmen der vergangenen RoboCup-Wettbewerbe ist aufgefallen, dass unsere Roboter zwar recht gut darin sind die verwendeten Whistles zu erkennen (wenige bis gar keine False Negatives, Erkennung von 60-70% aller Whistles im Game), aber einige Geräusche zu viel als solche interpretieren (einiges an False Positives).

Um False Positives zu vermeiden, soll in diesem Projekt die Signatur verwendeter Whistles (mit FFTs) untersucht werden, um festzustellen, ob und wenn ja welche weiteren Optimierungen nötig/möglich sind, damit Störgeräusche (z.B. Kinderjauchzen) gefiltert werden können.

Die Studierenden untersuchen also die von verschiedenen Whistles generierten Daten und versuchen so, die für den Roboter relevanten Marker zu isolieren, um das Reaktionsverhalten eben dieser zu optimieren. Hierbei können Daten selbst generiert oder aus den Logs vergangener Wettbewerbe extrahiert werden.

### [3. IRB - Intercept Rolling Ball (Technical Challenge 2025)](Projekt-IRB-2025)

Eine technische Challenge beim RoboCup2025 wird sein einen von einer Rampe rollenden Ball abzufangen und direkt zu spielen. Bestenfalls wird dabei erwartet, dass der Ball angefangen und dann zu einem Mitspieler gepasst wird, sodass wir direkt die Indirect-Kick-Rule beachten und das Verhalten somit auch ins Turnierspiel integrieren können.

Die Idee hierbei ist die Ballannahme beim Pass, sowie das Abfangen schneller Bälle vom Gegner zu optimieren.

Studierende, die mit an der Challenge arbeiten, erhalten einen Einblick in die aktuellen Challenges im RoboCup und somit in die Hürden, die der Robotik softwareseitig noch auferlegt sind. Es gilt sich in die Verhaltens-, aber auch einen Schritt tiefer, in die Körpersteuerung einzuarbeiten, um aus dem Roboter eine erhöhte Reaktionszeit und ein angemessenes Abfangverhalten herauszuholen.

### [4. ABC - Audio Beep Communication](Projekt-ABC-2025)

Aufbauend auf den (Teil-) Projekten der Studien-Kollegen Fortune, Hobelsberger und Simus, soll die Audio-Kommunikation erweitert werden. Bisher ist es dem Team gelungen erfolgreich Sender und Empfänger für ein Audio-Kommunikationsprotokoll in einer "Proof of Concept"-Variante umzusetzen. Der nächste Schritt ist, dem Ganzen ein Protokoll zuzuweisen, über welches die Bots ihren Nachrichten Sinn verleihen und welches im Spiel eingesetzt werden kann. Gleichzeitig dient dies als Robustness-Test für den bisherigen Code, da die Roboter darin bisher immer nur das gleiche Signal erkannt haben.

Studierende erarbeiten sich hier also das Wissen aus vorhergehenden Projekten, um deren Funktionalität zu erweitern. Hierzu gehören hier die Verarbeitung und das Erzeugen von Audio-Signalen, sowie die Analyse von Daten bzgl. welche Befehle am sinnvollsten in ein solches Protokoll zu integrieren sind.

### [5. SYN - Selfmade YOLO-Net](Projekt-SYN-2025)

Die Erkennung der Feldlinien in den letzten Spielen hat zu Wünschen übrig gelassen und das von uns verwendete YOLO-Netzwerk zur Feature-Erkennung innerhalb der vom Roboter wahrgenommenen Bilder ist mittlerweile auch veraltet. Im Rahmen eines Studienprojekts soll versucht werden die Bilderkennung mit einem neuen, eigens trainierten Netz, zu optmieren.

Studierende arbeiten sich in das Erstellen/Trainieren von neuronalen Netzen für die Bilderkennung ein und setzen dieses Wissen dann in einem eigens trainierten Netz um, welches gegen bestehende Netze gebenchmarkt wird.