# (WIP) Codedokumentation: Armkontrolle Pointing & Gestures

**Datum:** 19.02.25  
**Autor:** jobr1005@stud.hs-kl.de  
**Version:** V12 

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

Zur Implementierung einer grundlegenden Kalibrierungsstruktur wurde die [PointingCalibrationCard](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/blob/16-Armkontrolle-Pointing/Src/Modules/BehaviorControl/BehaviorControl/Cards/Experimental/PointingCalibrationCard.cpp) hinzugefügt. Diese Karte eignet sich insbesondere für das Verständnis verschiedener [Skills](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/wiki/Skills-and-Cards#611-skills) sowie von Zustandsautomaten. Zudem ermöglicht sie ein besseres Verständnis der **`SayTasks`**.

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

## Umsetzung und Ablauf

In der aktuellen Implementierung wird die **`headRear`**-Taste genutzt. Es wäre jedoch problemlos möglich, andere Sensortasten zu verwenden oder dem Nao durch zwei verschiedene Tasten den Erfolg bzw. Misserfolg einer Aktion mitzuteilen.

Die Karte basiert auf der Annahme, dass der Nao die geforderten Aktionen korrekt ausführt. Ein mögliches Ziel zukünftiger Projekte könnte darin bestehen, die eigentliche Kalibrierung zu implementieren. Dies könnte beispielsweise die Erkennung einer fehlerhaften Zeigeposition, eines falschen Standortes oder einer fehlerhaften Ballerkennung umfassen.

## Ablauf der PointingCalibrationCard

Die Karte wird durch eine Berührung der hinteren Sensortaste **`headRear`** gestartet. Sie umfasst insgesamt drei Zustände **`States`**, welche auch direkt durch mehrmaliges Drücken der Taste erreicht werden können. Der Nao gibt über **`SayTasks`** und **`OUTPUT_TEXT`** an, in welchem Zustand er sich befindet. Der Wechsel zum nächsten Zustand ist jederzeit möglich.

1. **State 1:**

    - Der Nao begibt sich in seine **`DefaultPose`** und zeigt auf den Mittelpunkt.

2. **State 2:**

    - Der Nao bewegt sich zum Mittelpunkt und zeigt auf den Ball. Der Ball muss sich im Sichtfeld des Roboters befinden, da er ihn sonst nicht sehen kann.

    - Da der Ball innerhalb des Sicht- und somit auch innerhalb Zeigebereichs liegen muss, wurde auf eine zusätzliche Implementierung, wie sie in der [PointingCard](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/blob/16-Armkontrolle-Pointing/Src/Modules/BehaviorControl/BehaviorControl/Cards/Experimental/PointingCard.cpp) existiert, verzichtet (Drehung zum Ball falls er auserhalb des Zeigebereiches liegt).

    - Falls der Ball auch außerhalb des Sichtfeldes erkannt werden soll, müsste eine aktive Ballsuche implementiert werden (z. B. durch Drehung um die eigene Achse oder das ablaufen von Kreisförmigen bewegungen auf dem Spielfeld).

3. **State 3:**

    - Der Nao bewegt sich zum Ball und zeigt auf den rechten Torpfosten.

    - Dabei darf er sich nicht auf die exakte Ballkoordinate bewegen, da er den Ball sonst wegkicken würde und ihm hinterherlaufen müsste, wodurch er nie am Ziel ankommen würde.

    - Um dies zu vermeiden, wurde eine Schleife implementiert, die den **`thePointAtSkill`** erst aufruft, wenn der Nao sich in ausreichender Nähe zum Ball befindet.


## SayTasks und Konsolenausgaben

* Wird ein **`SayTask`** in einer Transition gesetzt, erfolgt die Sprachausgabe nur einmal beim Zustandsübergang.

* Wird ein **`SayTask`** im Action-Teil platziert, wird dieser kontinuierlich in einer Schleife aufgerufen, da die **`SayTasks`** in einer LiFo-Datenstruktur gespeichert werden und pro Frame einmal aufgerufen werden. Dies kann nicht das Ziel sein, so schnell kann der Nao nicht sprechen. Somit erfolgt die Ausgabe sehr oft bzw. stark verzögert.

* Falls eine zusätzliche Konsolenausgabe gewünscht ist, kann dies über **`OUTPUT_TEXT`** erfolgen.

* Für diesen gillt das gleiche wie für den **`SayTask`**.

```cpp
SystemCall::say("Calibration card completed");
OUTPUT_TEXT("Calibration card completed");
```


## Erweiterbarkeit

Es ist möglich, neue oder alternative Zustände **`States`** zu implementieren. Der Zustandsautomat speichert den aktuellen Zustand, sodass durch eine einfache Berührung der Sensortaste in den nächsten Zustand gewechselt werden kann.

Die Variable **`isActive`** ist essenziell, damit der Nao dauerhaft in der Karte bleibt. Sobald **`isActive == true`** gesetzt ist, wird die Karte solange ausgeführt, bis nach der Beendigung aller Zustände **`isActive`** auf **`false`** gesetzt wird. Dadurch kann die Karte nach jedem Ablauf erneut getriggert werden.
