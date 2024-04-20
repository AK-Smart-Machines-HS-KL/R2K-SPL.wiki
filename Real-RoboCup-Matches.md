#Inhalt
- <details>
  <summary>
  Tools und Utilities
  </summary>

  * [Bush](#bush)
  * [SSH](#ssh)
  * [Logs](#logs)
  * [GameController](#game-controller)
  </details>


- <details>
  <summary>
  Roboter deployen
  </summary>

  * [Netzwerk-Setup](#netzwerk-setup)
  * [Deployment-Modi](#deployment-modi)
  </details>

- <details>
  <summary>
  Wichtige Checklisten
  </summary>

  * [Vor einem Turnier / Packliste](#packliste)
  * [Vor einem Match](#vor-einem-match)
  * [In der Halbzeitpause](#in-der-halbzeitpause)
  * [Nach einem Match](#nach-einem-match)
  </details>

***

In realen RoboCup-Matches müssen Dinge auch über den Simulator hinaus funktionieren und vor allem ist die idealisierte Simulator-Welt immer noch nur ein Modell der Realität. Und wie allgemein bekannt ist

> Was schief gehen kann, wird eventuell schief gehen.

***Murphy's Gesetz***

Deswegen kommt hier nun eine Übersicht der gängigen Tools und Strategien, mit denen man den Turnieralltag meistern kann.

# Tools und Utilities

## Bush
Die "**B**Human **U**ser **SH**ell", kurz "bush" ist ein Software-Tool, welches mit dem Simulator des *BHuman Code Release 2021* ausgeliefert wurde, auf welchem unsere Codebasis aufbaut.

Mit diesem Tool lassen sich Bots in verschiedene Codebasen deployen, Logs auslesen, die Bots remote neu starten und vieles mehr.

*TODO: Funktionen der Bush kurz beschreiben*

## SSH
Zwar ist das eine in die **Bush** integrierte Funktion, aber es kommt vor, dass es Verbindungsprobleme mit der Bush gibt (z.B. nachdem man einen Bot aus einer anderen Codebase deployed hat und manchmal abhängig vom Betriebssystem). Wenn dies vorkommt, kann man immer noch über SSH mit dem Bot verbinden, wenn man weiß wie: Mit `ssh nao@192.168.<teamNr>.<botNr>` kann man sich aus einem LAN-Netz mit einem Bot verbinden, mit `ssh nao@10.0.<teamNr>.<botNr>` bekommt man das auch aus dem WLAN-Netz hin. So kann man im Zweifelsfall auch Logs lesen (z.B. nach einem Absturz) ohne sie explizit herunterladen zu müssen.

## Logs
Mit der **Bush** heruntergeladene Logs findet man im Repository unter `Config/Logs/<DatumDesDownloads>/<BotName>`. Es wird empfohlen Logs einzeln herunterzuladen, da es bei multiplen Downloads oft lang dauert bis einzelne Logs da sind, im Turnier aber häufig nur vereinzelt Spielsituationen direkt replayed werden wollen.

## GameController
### Die schnelle Installation

B-Human verwaltet unter [GameController3/releases](https://github.com/RoboCup-SPL/GameController3/releases) binare Distributionen für Windows und Linux.

- **Für Windows**: ZIP-file herunterladen, in passendem neuen Ordner entpacken, GameController.bat starten &rarr; fertig.
- **Für Linux**: *to be tested*

### Selbst kompilieren

Die Anleitung umfasst mehrere Tools, die installiert werden müssen. Details im File `Readme.md` im [GameController Repository](https://github.com/RoboCup-SPL/GameController3)


```git clone https://github.com/RoboCup-SPL/GameController3```

Anschließend sollte man mit dem Kommando  ``` node --version ``` überprüfen, ob die richtige Nodejs Version installiert ist (muss > 14. sein).  

Um Nodejs zu updaten: 
```
sudo npm install -g n
sudo n latest
```

Jetzt sollte man eine neue Version haben (sehr wahrscheinlich 20.8.0). Um alte Versionen zu entfernen ```sudo n prune```.

Die Version nochmal checken mit ``` node --version ```.

Danach kann das Frontend des GameControllers compiled werden.
Siehe Anleitung auf [GameController Repo](https://github.com/RoboCup-SPL/GameController3)
```
cd frontend
npm ci
npm run build
```
Der GameController wird mit dem Befehl compiled:
```
cargo build
```

Um ihn zu starten:
```
cargo run
```

# Roboter deployen/verbinden

Zu diesem Zweck gibt es multiple Setups. Der Übersicht wegen hier aber zunächst einige öfter wiederkehrende Daten:
- ***Netzwerkadressen der Roboter:***
    - Im WiFi: 10.0.50.1 bis 10.0.50.12 (werden demnächst aber mehr)
    - Im LAN: 192.168.50.1 bis 192.168.50.12
- ***WiFi-Netzwerk eines Developer-PCs***:
    - statisch/manuell anstelle von automatisch/DHCP
    - IPv4-Adresse: 10.0.50.x, wobei x nicht ein Bot sein darf (1-12) oder einer der im Einsatz befindlichen Minis-PCs (123 & 234)
    - Subnetzmaske: 255.255.255.0 bzw. Länge 24
- ***LAN-Netzwerk eines Developer-PCs***:
    - statisch/manuell anstelle von automatisch/DHCP
    - IPv4-Adresse: 192.168.50.x, wobei x nicht ein Bot sein darf (1-12) oder einer der im Einsatz befindlichen Minis-PCs (123 & 234)
    - Subnetzmaske: 255.255.255.0 bzw. Länge 24
- ***Netzwerk bei Deployment des GameControllers (hier gezeigt als LAN, WiFi analog mit Präfix 10.0...***:
    - statisch/manuell anstelle von automatisch/DHCP
    - IPv4-Adresse: 192.168.50.123 oder 192.168.50.234 (es wird nämlich in der Regel einer der Minis-PCs eingesetzt), wenn nicht, dann gilt wie oben, dass es einfach nur keinen Bot überschreiben soll
    - Subnetzmaske: 255.255.0.0 bzw. Länge 16 (ist die Maske zu groß, kann der GC Nachrichten der Bots nicht zählen und es sieht aus, als wenn die Kommunikation kaputt ist)

## **1. Schnelle Tests (ohne GameController)**

Für schnelle Tests ohne GameController kommt es auf die Art des Tests an, ob wir ein Netzwerk verwenden. In der Regel wird aber ein WLAN-Netzwerk verwendet, welches wir mit einem eigenen Router aufspannen. In diesem Netzwerk existieren dann nur die Bots und eventuell der GameController. Das Netzwerk ist wie folgt eingerichtet:
- *SSID*:`zwoogle4` (vom Router Archer c7 aufgespannt, bei Tests in der Schwankhalle verwenden wir `SPL_X`, um Interferenzen zu meiden)
- *Passwort*: *Captain oder Professor fragen.* Wir machen das PW nicht öffentlich, weil sonst das Risiko besteht das Leute unser Testnetzwerk mit mehr Traffic blockieren.
- *WLAN-Adressen* der Bots `10.0.50.x` (wobei x die Nummer des Bots [derzeit ein Wert zwischen 1 und 12] und 50 unsere Teamnr. ist)
- Wenn GameController notwendig, Einrichtung aus Punkt 2 beachten.


## **2. Spielsimulation in der Schwankhalle**

Die Spielsimulation, sei es jetzt gegen Dummies, Invisibles oder ein gegnerisches Team, ist in erster Linie ein Robustheitstest. Die Roboter werden in einem Vollzeitspiel mit GameController genau beobachtet und Fehler notiert, sodass diese später in Logs genau einsehbar sind.
- Die Roboter sind wie gehabt eingerichtet und werden im Netzwerk `zwoogle4` deployed
- Für den Rechner, auf dem der *Gamecontroller* läuft, gilt zusätzlich folgende Einrichtung einzuhalten:
    - Die *Netzwerkadresse* wird nicht automatisch via DHCP gesetzt, sondern *statisch/manuell*
    - Als *IPv4-Adresse* wird `10.0.x.y` erwartet, wobei wir x in der Regel auf unsere Team-Nr. (=50) setzen, um Probleme in der Bush zu vermeiden und y beliebig sein kann. Die Adresse darf aber natürlich nicht belegt sein, weswegen `10.0.50.1` bis `10.0.50.12` tabu sind.
    - Als *Länge der Subnetzmaske* wird 16Bit festgelegt, wenn das Betriebssystem nicht nach der Länge, sondern nach der Maske selbst fragt, so ist diese als `255.255.0.0` anzugeben.
- Als Gegner werden entweder Dummies, ein alter Codestand oder der Code eines anderen Teams deployed.

## **3. Turniermodus simulieren, inkl. Logs**

Mit diesem Aufbau testen wir die Roboter in einem möglichst realitätsnahen Turniersetting, aufgebaut in der Schwankhalle in St. Ingbert. Diese Tests dienen gleichzeitig dem Training unserer Line Assisstants, der Praxis mit dem GameController (vor Allem weil sich dieser periodisch zu ändern scheint) und dem Training unserer Schiedsrichterkandidaten.
- Router spannt `zwoogle4` und LAN-Netzwerk über zwei Netgear-Switches
- Rechner, die über LAN mit dem Router kommunizieren müssen den Präfix ihrer IP-Adresse von `10.0...` auf `192.168...` ändern, sonst bleiben die Einstellungen wie oben
- Nach einem fertigen Spiel werden die Logs für alle Bots über das LAN-Netzwerk gezogen
- Es ist besser die Logs nacheinander zu ziehen und nicht alle auf einmal, da man so bereits mit der Log-Analyse anfangen kann, wenn die ersten Logs fertig sind anstelle von auf bis zu 10 parallele Downloads zu warten. 
- ***WICHITG!!! BEIM DOWNLOAD VON LOGS ÜBER DIE BUSH DEN ETHERNET MODUS VERWENDEN!!! WIFI IST LANGSAM!***

## **4. Reale Turniersituation**

Im Grunde ist diese Situation wie Nr. 3, bis auf die Tatsache, dass wir das Netzwerk nicht stellen.
- Wir verwenden `zwoogle4` zum Testen, da wegen der Art wie `SPL_X` eingerichtet ist, fremde Teams in unser Netzwerk könnten.
- Die IP-Adressen der Roboter bleiben, wie in der Software vorkonfiguriert (192.168.50.1 - 192.168.50.12 im LAN, bzw. 10.0.50.1 - 10.0.50.12 im WiFi)
- Es werden multiple GameController gestellt die buchstabierten Feldern zugeordnet sind (z.B. `SPL_A` für Feld A), die zugehörigen Netzwerke sind eingerichtet wie `SPL_X`. Wenn es also mehr als 5 Felder gibt kann man weitere Felder (z.B. Feld F) schnell konfigurieren, indem man `Install/Profiles/SPL_X` kopiert und die Kopie dem Feld entsprechend umbenennt (im Beispiel `SPL_F`). Zuletzt muss man mit einem Texteditor die Datei bearbeiten und die Umbenennung in der ersten Zeile der Textdatei fortführen.
- Wie beim Training werden nach jedem Spiel Logs gezogen und eine Sicherheitskopie auf einen dafür bereitgestellten Datenträger kopiert (dies ist notwendig, da wir bei mehreren Spielen am Tag nicht immer dazu in der Lage sein werden alle Logs sofort auszuwerten).

## Deploying the code
develop or optimize?  
usage of ASSERT  

# Wichtige Checklisten

## Vor einem Turnier

Es gibt einiges, was vor einem Turnier zu erledigen ist, aber essentiell ist immer, dass alles mitkommt, was mitkommen soll. Daher steht hier an erster Stelle nun die ...
### Packliste
- Roboter: Wir spielen 5vs5, daher MÜSSEN 5 Roboter mit, jedoch sollten wir 2-3 Spares (insgesamt 7-8 Bots) zum Austauschen mitnehmen.
> *Erfahrung zeigt, dass im Laufe eines Turniers bis zu 30-40% Roboter ein Issue haben könnten, wegen dem wir sie vorübergehend nicht spielen lassen möchten. Daher empfiehlt sich bis zu 50% extra Roboter mitzunehmen, wenn möglich.*
Sollten wir in Zukunft 7vs7 spielen, müssen wir überlegen, dass wir mit dieser Regel auch 10-11 Bots insgesamt auf Reisen schicken müssen.
- **Ladegeräte!!! Es sollten immer genug Ladegeräte mitkommen. Bestenfalls wird etabliert, dass anstelle einer Kabelkiste jeder Bot mit seinem eigenen Ladegerät verstaut wird. *Hierbei aufpassen: Neuere Bots (im Moment Nr. 11 & 12) haben spezielle Charger!!!* 
- WLAN-Router für Netzwerk-Konfiguration
- Patchkabel und Switches in einer Menge abhängig von der Anzahl der auf das Event mitfahrenden Teammitglieder und der spielenden Bots:

|                | Anzahl Teammitglieder | Switches nötig | Patchkabel nötig | Mehrfachsteckdosen nötig |
|----------------|-----------------------|----------------|------------------|--------------------------|
| 5 Bots spielen |                     3 |              2 |               10 |                       12 |
|                |                     4 |              2 |               11 |                       13 |
|                |                     5 |              2 |               12 |                       14 |
|                |                     6 |              3 |               14 |                       15 |
|                |                     7 |              3 |               15 |                       16 |
|                |                     8 |              3 |               16 |                       18 |
| 7 Bots spielen |                     3 |              2 |               12 |                       14 |
|                |                     4 |              3 |               14 |                       15 |
|                |                     5 |              3 |               15 |                       16 |
|                |                     6 |              3 |               16 |                       18 |
|                |                     7 |              4 |               18 |                       19 |
|                |                     8 |              4 |               19 |                       20 |

- **Zu den (Netgear-)Switches und dem Router die Stromkabel nicht vergessen!!!**
- Deployment-Station(s):
    - Windows 10 - Minis PC (a.k.a. `MatchMaker`) mit Zubehör (Netzteil, HDMI-Kabel, Monitor, Netzteil zum Monitor)
    - Ubuntu 20 - Minis PC (a.k.a. `TroubleMaker`) mit Zubehör (Netzteil, DVI- oder DSP-Kabel, Monitor mit DVI- oder DSP-Möglichkeiten, Netzteil zum Monitor)
- 3+ extra Tastaturen und Mäuse (MatchMaker und min. zwei Dev-Stationen), Batterien für die Funk-Mäuse.
- Robot-Jerseys (Schwarz 1, Rot 1 bist 5 und Blau 1 bis 6: vorher explizit durchzählen. Es ist wichtig, dass wir alle Nummern haben.)
- 2 Bälle (während den Matches gibt es Bälle, aber wir brauchen sie für Tests zwischendurch. Am besten die eigenen Bälle beschriften.)
- 2 Handwhistles für Tests
- Duct-Tape zum Abkleben von Kabelbrücken (später leichter aufzuräumen) und zum Befestigen des Team-Banners
- weißes Tape zum Kleben der Roboter Hände
- doppelseitiges Klebeband für das festmachen der Jerseys, damit die Chest-Buttons sichtbar bleiben
- Schere
- Team-Banner
- Diverse Sticker zum Verteilen (sorgt für gute PR)
- Stifte und Papier
- Müllsäcke
- Robot-Repair-Kit (1te Hilfe Kasten)
- Kühlbox
- Tassen und Teller, sowie Besteck

## Vor einem Match

Vor einem Match gilt folgender Ablaufplan:

1. Der Team-Captain verhandelt beim nächsten gegnerischen Team mit welchen Jersey-Farben gespielt wird.
2. Ein Roboter (nicht unbedingt einer der mitspielt) wird zum Testen aufs Feld gebracht und performt folgende Tests:
  - Field-Line Kalibrierung: Für die aktuellen Lichtverhältnisse werden die Kamera-Kontrast-Werte so kalibriert, dass der Bot die Linien besser erkennt.
  - ... (weitere sinnvolle Kalibrierungen)
3. Den Bots werden die Jerseys (bei Bedarf) in den entsprechenden Farben und entsprechend ihrer Reihenfolge beim Deployment angezogen.
4. Je nach Gegner und evtl. strategischen Ideen werden kleine Änderungen am Code vorgenommen (in der Regel nur Konfigurationen).
5. In der Deployment-Station wird der aktuellste Codestand **im `Release`-Modus** gebaut und eine Bush hochgefahren.
6. Alle am Spiel teilnehmenden Roboter werden aufgeladen.
7. Alle am Spiel teilnehmenden Roboter werden an das LAN-Netzwerk angeschlossen.
8. Die Roboter werden (wenn noch nicht eingeschaltet) für das Deployment hochgefahren.
9. Wenn noch Logs vom vorherigen Match oder von Tests offen sind, sollten diese von den Bots gelöscht werden. (Wenn Logs für spätere Analyse relevant waren, sollten sie zu diesem Zeitpunkt bereits kopiert worden sein, daher immer selbstbewusst löschen!)
10. Für alle Bots im Einsatz sollte der Ladestand in der Bush sichtbar sein (derzeit unter Linux und besonders nach dem Flashen öfter mal problematisch, Ursache noch unbekannt). Wenn nicht, wird der Bot mit einem funktionierenden Exemplar ausgetauscht und der fehlerhafte Bot unterzieht sich einem Troubleshooting (oft reicht es den Bot über Ethernet neu zu deployen).
11. In der Deployment-Station wird der aktuelle Codestand über die Bush auf die Roboter kopiert.
12. Die Bots sind nach erfolgreichem Deployment herunterzufahren
13. Alle Bots werden im ausgeschalteten Zustand an den Spielfeldrand gebracht, dort auf den Rücken gelegt und so hochgefahren (**ACHTUNG: Die Bots sollten beim Hochfahren nicht bewegt werden, weil das die Kalibrierung der internen Gyroskope stören kann und die Bots dann schlechter das Gleichgewicht halten!**)
14. Im GameController wird nachgesehen, ob alle Feldspieler sichtbar sind. Ist dies für einen Spieler nicht der Fall, so ist dieser nach einer Grace Period von 15 Sekunden, in denen er noch sichtbar werden könnte, zu rebooten. Ist der Roboter wiederholt nicht sichtbar, sollte er unverzüglich an die Deployment-Station gebracht und neu deployed werden. Zur Sicherheit sollte ein weiterer Bot auf die selbe Position deployed werden. Ist nach dem Redeployment der Roboter immer noch nicht sichtbar, ist er durch den als Sicherheit deployten Bot zu ersetzen (= ersteren herunterfahren, Jersey umziehen, zweiteren hochfahren ... IN DER REIHENFOLGE!!!)
**Achtung: Nicht zu knapp mit dem Hochfahren anfangen, sonst kann es Zeitprobleme mit einem Reboot geben)**
15. Roboter an Startpositionen bringen
16. Auf Kommando werden die Roboter gestiffed (**Chestbutton KURZ ANTIPPEN, kein langer Druck!!!**) Ab hier sind sie auf sich allein gestellt.

## In der Halbzeitpause

1. Alle spielenden Roboter werden sofort vom Feld genommen und zur Deployment-Station gebracht.
2. Die Roboter werden an Strom angeschlossen.
3. Die Roboter werden außerdem ans Netzwerk angeschlossen.
4. Interessante Logs werden heruntergeladen (diese teilt der Captain oder Lead-Dev mit) und die für den jeweiligen Bots interessanten Stellen im Schnelldurchlauf analysiert. **Andere Logs werden noch nicht angefasst!!!**
5. Captain und/oder Lead-Dev übernehmen die Anpassung von Roboter-Verhalten **direkt an der Deployment-Station**, bevorzugt via Anpassung von Kalibrierungen in Config-Files. Das Arbeiten an Behavior-Karten oder anderen tiefer liegenden Code-Segmenten sollte vermieden werden, da bei dem Zeitdruck in der Halbzeitpause eventuell nicht genügend Zeit bleibt, um Dinge zu testen.

## Nach einem Match
1. Alle spielenden Roboter werden sofort vom Feld genommen und zur Deployment-Station gebracht.
2. Die Roboter werden an Strom angeschlossen.
3. Die Roboter werden außerdem ans Netzwerk angeschlossen.
4. Alle Logs werden heruntergeladen und eine Sicherungskopie wird für die Analyse auf einen externen Datenträger heruntergeladen.
5. Alle Logs werden mit dem Simulator *getestet* (bei einem "corrupt download"-Fehler wären sie z.B. nicht spielbar) und fehlerhafte Logs bei Bedarf erneut heruntergeladen.
6. Wenn für alle Bots abspielbare Logs vorhanden sind, werden die Logs von den Bots gelöscht.


# Logs herunterladen, speichern und analysieren

### Logs herunterladen

- Bei geöffneter Bush, wählst Du einen Bot und klickst dann auf **Download logs** (Buttons unten am Rand)
![image1](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/87072073/bbfade27-9327-4034-ba98-ded3c3849876)
- Die Logs werden automatisch in `Config/Logs/<Datum und Uhrzeit des Downloads>/Botname` gespeichert
- Es ist zwar technisch möglich die Logs parallel herunterzuladen, dann wartet man aber auch parallel auf alle. Sequenzelle Downloads ermöglichen hier interessante Logs zuerst herunterzuladen und die Analyse anzufangen, während andere Downloads im Hintergrund laufen.

### Analysieren
Um ein kürzlich gespieltes Match zu analysieren:
- Öffne Deine IDE (VS2019) 
- Wenn nötig, kompiliere Deinen Code (präferiert im Develop Mode)
- Starte den Simulator `SimRobot` und lade darin die Scene **ReplayRobot** 
- Es öffnet sich ein Such-Fenster in welchem Du folgendem Pfad folgst: `<Pfad zum Repository>\R2KSPL\Config\Logs\<Datum>\<Name des Roboters>
    - als Datum wählt man dabei die Logs, die mit dem Download zum relevanten Spiel übereinstimmen
    - als Roboter wählt man den zu analysierenden Bot
- Wenn keine Logs für einen Bot bei einem bestimmten Spiel vorhanden sind und diese noch nicht vom Bot gelöscht wurden, sofort herunterladen!!!
