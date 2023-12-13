Nachdem ihr im Team angekommen seid und den Simulator erfolgreich getestet habt, kommt für euer Projekt die Notwendigkeit auch selbst am Code arbeiten zu können und eure Änderungen in das Repository pushen zu können. Je nach Setup empfiehlt es sich hierzu SSH-Keys einzurichten, in manchen Setups wird es gar nicht ohne gehen.

Ohne die Verknüpfung mit einem solchen Key ist eventuell nur der Upload von Dateien über das Web-Interface möglich, welches bei der späteren Verwendung von Git eher störend und langwierig sein kann. Vor allem lässt sich Git ohne SSH nicht immer mit der Entwicklungsumgebung auf Ihrem Rechner integrieren.

Es folgt eine kleine Anleitung, wie ihr das bewerkstelligt.


## Über SSH
SSH ist ein Protokoll, das mithilfe eines Schlüsselpaars (=Key-Pair) ein System mit Ihrem Account authentifiziert. Ein Key wird dabei `public`, d.h. öffentlich, an den GitLab-Server weitergegeben, während der zweite Key `private`, also privat auf Deinem Rechner lebt. Das Key-Pair wird auf Deinem Rechner generiert und der Public-Key an der Server weitergegeben. Das bedeutet: Wenn Du mit mehreren Rechnern auf Ihre Projekte zugreifen möchtest, musst Du pro Rechner ein Key-Pair generieren und den Public-Key hochladen.


## Prüfen auf vorhandene SSH-Keys

Es kann gut sein, dass Du für andere Dienste bereits SSH verwendet hast und dementsprechend bereits ein Key-Pair existiert. Deshalb sehen wir, bevor wir ein Key-Pair generieren erst nach, ob es überhaupt notwendig ist:
1. Navigiere zu Deinem `Home`-Verzeichnis:
    - im Terminal: `cd ~` (cd ist das Programm **change directory**, mit dem Sie in das Verzeichnis **~** wechseln. Die Tilde **~** ist dabei plattformübergreifend das Symbol für das Home-Verzeichnis
    - unter Linux: Je nach Distribution wird sich der Ort des Home-Verzeichnis leicht unterscheiden. In der Regel findet ihr dieses aber unter `/u/username` oder `/home/username`, wobei **username** ein Platzhalter für den eigenen Benutzernamen ist.
    - unter Windows: Der Home-Ordner befindet sich für Windows-Nutzer in `C:/Users/username`
    - bei MacOS: im Allgemeinen finde ihr euren Home-Ordner unter `Users/username`  
2. Öffne den `.ssh`-Unterordner. Wenn Du diesen nicht finden kannst, vergewissere dich, dass du dich wirklich im `Home`-Verzeichnis befindest. Wenn ja und er existiert nicht, dann bedeutet das, dass du SSH bisher nicht verwendet hast [und erst ein Key-Pair generieren musst](#ein-ssh-key-pair-generieren).
3. Sieh nach, ob ein File mit einem der folgenden Formate existiert:

| Algorithmus                        | Public-Key          | Private-Key     |
| ---------------------------------- | ------------------- | --------------- |
| ED25519 (bevorzugt)                | `id_ed25519.pub`    | `id_ed25519`    |
| ED25519_SK                         | `id_ed25519_sk.pub` | `id_ed25519_sk` |
| ECDSA_SK                           | `id_ecdsa_sk.pub`   | `id_ecdsa_sk`   |
| RSA (mindestens 2048-bit key size) | `id_rsa.pub`        | `id_rsa`        |
| DSA (veraltet)                     | `id_dsa.pub`        | `id_dsa`        |
| ECDSA                              | `id_ecdsa.pub`      | `id_ecdsa`      |


## Ein SSH-Key-Pair generieren

Wenn du kein vorhandenes SSH-Key-Pair findest oder nur eine veraltete, eventuell nicht mehr unterstützte, Version, musst du ein neues generieren:
1. Öffne ein Konsolenfenster (oder die Windows-Powershell).
2. Führe `ssh-keygen -t` gefolgt von einem Schlüsseltyp und einem optionalen Kommentar aus. Dieser Kommentar wird später in der `.pub`-Datei hinzugefügt, die generiert wird. Es empfiehlt sich als Kommentar eine E-Mail zu hinterlegen.

Zum Beispiel für ED25519:

```{bash}
ssh-keygen -t ed25519 -C "<comment>"
```

Oder für 2048-Bit-RSA:

```{bash}
ssh-keygen -t rsa -b 2048 -C "<comment>"
```

3. Drücke `Enter`. Es wird ein Output generiert, der ähnlich zu folgendem aussieht.
```
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/user/.ssh/id_ed25519):
```
4. Akzeptiere das vorgeschlagene Default-Verzeichnis
5. Spezifiziere und bestätige eine Passphrase (wenn du das nicht für nötig erachtest einfach leer lassen und wieder `ENTER` drücken):
```
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
```
Eine Bestätigung wird angezeigt, mit Informationen darüber wo Dateien gespeichert wurden.

## Das Key-Pair dem Repository hinzufügen
Spätestens jetzt solltest du ein funktionierendes Key-Pair gefunden/erstellt haben.

In deinem Profil unter den Einstellungen ("Klick aufs Profilbild --> Settings") findest du im Kontextmenü links einen Punkt `SSH und GPG Keys`, den du anklickst. Du solltest dich nun auf der SSH-Konfigurations-Seite befinden

1. Auf dieser Seite findest du oben rechts einen Button zum Hinzufügen von Keys. Diesen bitte anklicken.
2. Öffne auf deinem Rechner die `.pub`-Datei, die du generiert oder ermittelt hast, in einem Editor deiner Wahl.
3. Kopiere den Inhalt der Datei in das Textfeld `Key`
4. Setze einen sinnvollen Titel. Automatisch wird in der Regel der Kommentar in dieses Textfeld übernommen. Wenn du Git mit mehreren Geräten nutzen willst (z.B. Laptop und Standrechner), ergibt es Sinn den Key entsprechend zu bezeichnen.
5. Im letzten Schritt wird gefragt, ob du den Key zum Authentifizieren oder für Signing brauchst. Per Default ist beides ausgewählt. Lasse hier einfach den Default.
6. Speichere den Key in deinem Profil

:exclamation: Es kann vorkommen, dass trotz erfolgreichem Generieren eines Schlüsselpaars der Zugang verwehrt wird. Dies kann an den Berechtigungen im eigenen Rechner liegen. Wir empfehlen hier zuerst eines der anderen Verschlüsselungsverfahren auszuprobieren. Sollte es trotz allen Bemühungen nicht funktionieren, kontaktiere bitte jemand aus dem Team. :exclamation: 

:exclamation: Unter Windows (sowohl CMD als auch PowerShell) kann es vorkommen, dass die neu generierten Dateien nach ihrer Erstellung nicht sichtbar sind. Es scheint, dass das Betriebssystem die Generierung nicht in der Konsoleninstanz registriert, weswegen diese eventuell neu gestartet werden muss, bevor du weiter machen kannst. :exclamation: 

# Herzlichen Glückwunsch! Du hast deinem GitLab-Account einen SSH-Key hinzugefügt.