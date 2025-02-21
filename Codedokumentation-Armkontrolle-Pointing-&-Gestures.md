<object width="425" height="350">
  <param name="movie" value="https://www.youtube.com/watch?v=D5d5V9rT32s" />
  <param name="wmode" value="transparent" />
  <embed src="https://www.youtube.com/watch?v=D5d5V9rT32s"
         type="application/x-shockwave-flash"
         wmode="transparent" width="425" height="350" />
</object>


# Codedokumentation: Armkontrolle Pointing & Gestures

**Datum:** 20.02.25  
**Autor:** jobr1005@stud.hs-kl.de  
**Version:** V14 

---
<table>
  <tr>
    <td>

## Einleitung

Das Ziel dieses Studienprojekts ist die Entwicklung einer Funktionalität, die es den Nao-Robotern ermöglicht, mit ihren Armen in bestimmte Richtungen oder auf spezifische Objekte zu zeigen.

Der Hintergrund für die Umsetzung dieser Funktionen sind unter anderem zukünftige Überlegungen der Anwendung für das In-Field-Debugging aber auch als potentieller zusätzlicher Kommunikationskanal zwischen den Robotern.  
    </td>
    <td>
<img src="https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/blob/16-Armkontrolle-Pointing/Pointing.png" alt="Pointing.png" 
style="width: 200px;">
    </td>
  </tr>
</table>

Es ist denkbar die Zeigebewegung in vielen verschiedenen Szenarien zu nutzen, unter anderem zur:

- **`Anzeigen der Passrichtung:`** Ermöglicht die Erkennung der angestrebten Passrichtung sowie die Erfolgskontrolle des Passes. 
- **`Validierung von Positionen:`** Überprüfung, ob die Ready- oder Default-Position korrekt eingenommen wurde. (z.B. Roboter zeigen auf ein bestimmtes Merkmal im Feld)  
- **`Objekterkennung:`** Unterstützung bei der Erkennung von Objekten wie Bällen und deren Positionierung im Raum. (z.B. direkte sichtbare Rückmeldung an Operator)   
- **`Kalibrierung der Kamera:`** Optimierung der Kameraeinstellungen anhand der gezeigten Positionen. (z.B. zum Testen bei geänderten Licht oder Feld Bedingungen)  
- **`Teamkommunikation:`** Ermöglichung einer nonverbalen Kommunikation zwischen Robotern. (z.B. durch das Zeigen auf gemeinsame Ziele)


---

## Wichtige Grundlagen

Ein fundiertes Verständnis der [Skills](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/wiki/Skills-and-Cards#611-skills) und des [Kartensystems](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/wiki/Skills-and-Cards#612-cards) sowie der B-Human spezifischen [Makros](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/wiki/Skills-and-Cards#usefull-macros-functions-and-defines) ist essenziell für die erfolgreiche Umsetzung von Projekten. Durch die korrekte Anwendung dieser Konzepte können viele potenzielle Fehler vermieden werden, welche aber schwer zu identifizieren sind, aber einfach zu beheben wären.

Im ersten Schritt zur Umsetzung eines Projektes sollte immer sein, sich vorhandenes anzusehen. Gute Anlaufstellen sind hierfür das [Wiki](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/wiki) bzw. die entsprechenden [Code Releases](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/blob/16-Armkontrolle-Pointing/CodeRelease2021.pdf). Weitere nützliche Anlaufstellen ist die [Skills.h](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/blob/16-Armkontrolle-Pointing/Src/Representations/BehaviorControl/Skills.h) für bereits vorhandene Fähigkeiten und die verschiedenen Cards der Verhaltenssteuerung.

Skills können als die ausführbaren Bausteine für spezifische Verhaltensaufgaben betrachtet werden. Cards als Steuerelemente, die entscheiden, wann bestimmte Aktionen oder Skills aktiviert werden sollen basierend auf bestimmten Bedingungen.


---

## Technische Umsetzung

Komplexe Projekte sollten immer abstrahiert werden. Daher war der erste Schritt des Projektes eine neue Spielszene zu erstellen und den Nao auf einen festen Punkt zeigen zu lassen.
**`1_Robot.ros2`** beinhaltet nur einem Spieler. Dieser steht direkt vor dem Ball und hat
freie Sicht auf das gegnerische Tor.

Um die Bewegungen der Roboter zu verstehen ist es essenziell das Koordinatensystem des Naos zu verstehen. Dies lässt sich einfach mit **`1_Robot.ros2`** und verschiedenen Konsolenbefehlen veranschaulichen.
Der Befehl **`help`** gibt eine gute Übersicht und Beschreibung der möglichen Befehle in der Konsole.

![mvb](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/blob/16-Armkontrolle-Pointing/Koordinatensystem.png)

In der Skills.h befinden sich drei passende Skills für dieses Projekt.
-	**`PointAt`** 		welcher Arm benutzt werden soll muss angegeben werden.
-	**`PointAtWithArm`**  	der klügere Arm wird gewählt. Daher bevorzugt genutzt.
-	**`TurnToPoint`** 		Nao dreht sich zu Roboter relativer Koordinate.


---
## Umrechnung von Spielfeld in Roboterkoordinaten

Ein zentraler Bestandteil des Projekts ist es die Spielfeldkoordinaten in Roboter relative Koordinaten umzurechnen. Dies ist bereits auch im bestehenden Code implementiert und kann mit folgenden Befehlen genutzt werden:
- **`theRobotPose.toRelative()`**
- **`theRobotPose.rotation.toDegrees()`**

Im zweiten Projektschritt wird die Funktionalität erweitert, sodass der Roboter sowohl auf bestimmte Punkte als auch auf die aktuelle Ballposition zeigen kann. Hierfür stehen zwei Ansätze zur Verfügung:
- **`recentBallPositionRelative:`** Liefert die Ballposition direkt in Roboter relativen Koordinaten und erfordert keine zusätzliche Umrechnung.
- **`recentBallPositionOnField:`** Gibt die Ballposition in Spielfeldkoordinaten aus und muss vor der Nutzung in Roboter relative Koordinaten umgerechnet werden.

Da das Ziel darin besteht, sowohl auf den Ball als auch auf feste Punkte im Spielfeld zeigen zu können, wurde **`recentBallPositionOnField`** für die Implementierung bevorzugt. Diese Variante bietet eine größere Kompatibilität, da für feste Zielpunkte ohnehin eine Umrechnung erforderlich wäre. Sollte hingegen ausschließlich die Ballposition relevant sein, vereinfacht die Nutzung von **`recentBallPositionRelative`** den Prozess, da die zusätzliche Umrechnung entfällt.

Um zu entscheiden, ob auf den Ball oder eine feste Koordinate gezeigt werden soll, müssen die entsprechenden beschriebenen Stellen im Code ein/aus-kommentiert werden.


---

## Begrenzte Gelenke

Der **`PointAtWithArm`** Skill ermöglicht es den Naos, auf bestimmte Koordinaten zu zeigen. Allerdings stoßen die Roboter dabei auf physikalische Einschränkungen. Ähnlich wie beim Menschen haben die Gelenke der Roboter eine begrenzten Bewegungsradius. Wenn die Zielkoordinaten außerhalb dieses Bereichs liegen, ist es daher nicht möglich, direkt auf den Punkt zu zeigen.

Zur Lösung dieses Problems, wurde das Konzept [Konzept Zeigebereich.cpp](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/blob/16-Armkontrolle-Pointing/Konzept%20Zeigebereich.cpp) entwickelt. Zum besseren Verständnis dieser Logik in dieser Datei nachsehen. Bei dem sich der Roboter nur dann zum Zielpunkt hin dreht, falls sich dieser außerhalb des erreichbaren Bereichs befindet. Um Zeit und Ressourcen zu sparen, erfolgt diese Bewegung jedoch nur dann, wenn sie tatsächlich notwendig ist.

---

## Das Kartensystem der Naos

Das [Kartensystem](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/wiki/Code-Development-Behavior#Programming-my-first-card) der Naos bietet eine flexible Grundlage, um die entwickelte Zeigefunktion in verschiedensten Szenarien einzusetzen. Durch Anpassung der **`preconditions`** kann die [PointingCard](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/blob/16-Armkontrolle-Pointing/Src/Modules/BehaviorControl/BehaviorControl/Cards/Experimental/PointingCard.cpp) leicht erweitert und in neue Kontexte integriert werden.

Hier die bereits umgesetzen Szenarien: 

- Die PointingCard wird aktiviert, wenn eine Pfeife erkannt wird und folgende weitere Bedingungen erfüllt sind.
Die Zeit seit der letzten Pfeifenerkennung liegt unterhalb eines definierten Timeouts.
Die Zuverlässigkeit des letzten Pfeifensignals übersteigt einen vorgegebenen Schwellenwert.
Die Cooldown Zeit abgelaufen ist.

    ```cpp
    bool whistleDetected =
        (theFrameInfo.getTimeSince(theWhistle.lastTimeWhistleDetected) < whistleTimeout)
        && (theWhistle.confidenceOfLastWhistleDetection >= confidenceThreshold);

    int timeSinceLastStart = theFrameInfo.getTimeSince(startTime);

    return whistleDetected && isActive && (timeSinceLastStart < maxRuntime ||
           timeSinceLastStart > maxRuntime + cooldown);
    ```

- Die Karte wird aktiviert, wenn der Roboter in einer offensiven Rolle agiert und ein eigener Freistoß ausgeführt wird.
Außerdem kann die Karte erst nach Ablauf eines definierten Cooldowns erneut aktiviert werden.  
    
    ```cpp
    //alternative
    //Karte triggert bei ownFreeKick
    int timeSinceLastStart = theFrameInfo.getTimeSince(startTime);

    return isActive && (timeSinceLastStart < maxRuntime || timeSinceLastStart >
    maxRuntime + cooldown)
      && theGameInfo.setPlay == SET_PLAY_CORNER_KICK
      && theTeammateRoles.isTacticalOffense(theRobotInfo.number)
    ```

- Die Karte kann erst nach Ablauf eines definierten Cooldowns erneut aktiviert werden, um ungewollte Wiederholungen zu vermeiden.
   
    ```cpp
    //alternative
    //Karte kann erst wieder aufgerufen werden, wenn cooldown abgelaufen ist
    int timeSinceLastStart = theFrameInfo.getTimeSince(startTime);

    return isActive && (timeSinceLastStart < maxRuntime || timeSinceLastStart >
    maxRuntime + cooldown);
    ```

---

## In-Field-Kalibrierungsstruktur

Zur Implementierung einer grundlegenden Kalibrierungsstruktur wurde die [PointingCalibrationCard](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/blob/16-Armkontrolle-Pointing/Src/Modules/BehaviorControl/BehaviorControl/Cards/Experimental/PointingCalibrationCard.cpp) entwickelt. Diese Karte eignet sich insbesondere zum Untersuchen und Optimieren verschiedener [Skills](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/wiki/Skills-and-Cards#611-skills) und erleichtert deren Verständnis. Zusätzlich kann die Karte zur Validierung der Kameraerkennung sowie des Weltmodells eingesetzt werden. Der integrierte Zustandsautomat macht die Karte zudem für eine Vielzahl weiterer Anwendungen nutzbar. Zudem ermöglicht die Karte ein besseres Verändnis zur Nutzung der **`SayTasks`**.
Also wer eine erweiterbare Ablaufsteuerung für einen Nao sucht, ist hier genau richtig.

## Technische Umsetzung

In der aktuellen Implementierung wird die hintere Sensortaste **`headRear`** zur Steuerung verwendet. 
Alternativ wäre es einfach möglich, andere Sensortasten zu nutzen. Den Naos könnte aber auch über zwei verschiedene Tasten Rückmeldung über den Erfolg bzw. Misserfolg einer Aktion gegeben werden.

Die Kalibrierungskarte basiert auf der Annahme, dass der Nao die vorgegebenen Aufgaben korrekt ausführt. Ein zukünftiges Ziel könnte die Implementierung von Mechanismen zur Fehlererkennung und -behebung sein. Dadurch könnten unter anderem folgende Dinge kalibriert und optimiert werden:

- **`Zeigeposition:`** Minimierung von Abweichungen durch Optimierung der Zielgenauigkeit.
- **`Standortwahl:`** Verbesserung der Positionsbestimmung für präzisere Orientierung.
- **`Ball- und Objekterkennung:`** Optimierungen zur korrekten Identifikation des Balls sowie zur zuverlässigen Erkennung von Feldlinien.

Durch eine solche Erweiterung ließe sich das Weltmodell der Naos weiter verbessern und an veränderte Umgebungsbedingungen, wie z. B. unterschiedliche Lichtverhältnisse, anpassen.

<table>
  <tr>
    <td>

## Kopf-Sensortasten

Die Naos verfügen über drei Sensortasten auf dem Kopf:
* **`theEnhancedKeyStates.hitStreak[KeyStates::headRear]`**
* **`theEnhancedKeyStates.hitStreak[KeyStates::headMiddle]`**
* **`theEnhancedKeyStates.hitStreak[KeyStates::headFront]`**

Diese Sensortasten ermöglichen eine einfache Interaktion mit den Robotern und könnten beispielsweise auch zum Triggern der [PointingCard](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/blob/16-Armkontrolle-Pointing/Src/Modules/BehaviorControl/BehaviorControl/Cards/Experimental/PointingCard.cpp) verwendet werden. Die Tasten sind in **`HeadFront`**, **`HeadMiddle`** und **`HeadRear`** unterteilt.

Wenn eine Berührung erkannt wird, leuchtet der weiße Ring auf und signalisiert diese. Zudem ist es möglich, Mehrfachberührungen auszulesen, beispielsweise:

**`if (theEnhancedKeyStates.hitStreak[KeyStates::headRear] == 3)`**
    </td>
    <td>
<img src="https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/blob/16-Armkontrolle-Pointing/HeadButton.png" 
style="width: 200px;">
    </td>
  </tr>
</table>

Da die Sensortasten des Naos im Simulator nicht direkt getestet werden können, besteht die Möglichkeit, die entsprechenden **`if`**-Bedingungen manuell auf **`true`** zu setzen. Auf diese Weise können die jeweiligen Tasks gezielt ausgelöst und im Simulator getestet werden.

Diese Vorgehensweise erleichtert den Entwicklungsprozess erheblich, da nicht jede Codeänderung unmittelbar auf den physischen Roboter übertragen und getestet werden muss. Stattdessen kann die grundlegende Funktionalität zunächst im Simulator verifiziert und optimiert werden, bevor eine Validierung auf dem realen Nao erfolgt.

---

## Ablauf der PointingCalibrationCard

Die Karte wird durch eine Berührung der hinteren Sensortaste **`headRear`** gestartet. Sie umfasst insgesamt drei Zustände **`States`**, welche auch direkt durch mehrmaliges Drücken der Taste erreicht werden können. Der Nao gibt über **`SayTasks`** und **`OUTPUT_TEXT`** an, in welchem Zustand er sich befindet. Der Wechsel zum nächsten Zustand ist jederzeit möglich.

1. **State 1:**

    - Der Nao begibt sich in seine **`DefaultPose`** und zeigt auf den Mittelpunkt.

2. **State 2:**

    - Der Nao bewegt sich zum Mittelpunkt und zeigt auf den Ball. Der Ball muss sich im Sichtfeld des Roboters befinden, da er ihn sonst nicht sehen kann.

    - Da der Ball innerhalb des Sicht- und somit auch innerhalb Zeigebereichs liegen muss, wurde auf eine zusätzliche Implementierung, wie sie in der [PointingCard](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/blob/16-Armkontrolle-Pointing/Src/Modules/BehaviorControl/BehaviorControl/Cards/Experimental/PointingCard.cpp) existiert, verzichtet (Drehung zum Ball falls er außerhalb des Zeigebereiches liegt).

    - Falls der Ball auch außerhalb des Sichtfeldes erkannt werden soll, müsste eine aktive Ballsuche implementiert werden (z. B. durch Drehung um die eigene Achse oder das Ablaufen von kreisförmigen Bewegungen auf dem Spielfeld).

3. **State 3:**

    - Der Nao bewegt sich zum Ball und zeigt auf den rechten Torpfosten.

    - Dabei darf er sich nicht auf die exakte Ballkoordinate bewegen, da er den Ball sonst wegkicken und ihm hinterherlaufen müsste, wodurch er nie am Ziel ankommen würde.

    - Um dies zu vermeiden, wurde eine Schleife implementiert, die den **`thePointAtSkill`** erst aufruft, wenn der Nao sich in ausreichender Nähe zum Ball befindet.

# Video hier einfügen (soll noch eingebettet eingefügt werden)
https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/blob/16-Armkontrolle-Pointing/Schwankhalle%20Test%20bearbeitet.mp4

## SayTasks und Konsolenausgaben

Die Verwendung von **`SayTask`** ermöglicht es gezielte Sprachausgaben zu tätigen. Dabei ist die Platzierung innerhalb des Codes entscheidend für die Art und Weise der Ausgabe.

* Wird ein **`SayTask`** in einer Transition gesetzt, erfolgt die Sprachausgabe nur einmal beim Zustandsübergang.

* Wird ein **`SayTask`** hingegen im Action-Teil hinzugefügt, wird dieser kontinuierlich in einer Schleife aufgerufen. Da die **`SayTasks`** in einer Last-in-First-out (LiFo)-Datenstruktur gespeichert sind und pro Frame einmal aufgerufen werden, kann dies zu unerwünschtem Verhalten führen. Da der Nao nicht in der Lage ist, so schnell zu sprechen, führt diese Platzierung entweder zu einer stark verzögerten oder einer übermäßig häufigen Sprachausgabe.

### Zusätzliche Konsolenausgaben

* Falls eine zusätzliche textbasierte Ausgabe auf der Konsole gewünscht ist, kann dies über **`OUTPUT_TEXT`** erfolgen.

* Die Logik von **`OUTPUT_TEXT`** entspricht der von **`SayTasks`**, d. h., die Platzierung muss wieder im Transitionsteil erfolgen.

```cpp
SystemCall::say("Calibration card completed");
OUTPUT_TEXT("Calibration card completed");
```


## Erweiterbarkeit

Durch die Verwendung der [PointingCalibrationCard](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/blob/16-Armkontrolle-Pointing/Src/Modules/BehaviorControl/BehaviorControl/Cards/Experimental/PointingCalibrationCard.cpp) können neue oder alternative Zustände **`states`** einfach implementiert werden. Der Zustandsautomat speichert den aktuellen Zustand, sodass durch eine einfache Berührung der Sensortaste ein Wechsel in einen anderen Zustand erfolgen kann. Dies gewährleistet eine intuitive und erweiterbare Steuerung.

Eine wichtige Rolle spielt dabei die Variable **`isActive`**. Diese wird durch die Precondition auf **`true`** gesetzt. Erst nach Abschluss aller Zustände wird **`isActive`** auf **`false`** gesetzt, wodurch die Ausführung der Karte endet. Dadurch kann die Karte nach jedem vollständigen Ablauf erneut getriggert werden.

Durch diese Erweiterungsmöglichkeiten lässt sich die bestehende Struktur gezielt an spezifische Anforderungen anpassen.
Die aktuelle Implementierung soll einen guten Überblick über alle Möglichkeiten bieten und kann nach Belieben angepasst werden.


---