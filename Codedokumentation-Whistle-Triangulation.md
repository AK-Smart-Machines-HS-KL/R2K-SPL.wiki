
1. Einleitung
 Das Ziel dieses Teils des Projekts ist es, die Entfernung einer Schallquelle zu bestimmen, indem die 
Amplitude und die Frequenz des vom Nao-Roboter erfassten Signals analysiert werden. Wenn sich 
der Schall in der Luft ausbreitet, wird er gedämpft, was sowohl von der zurückgelegten Entfernung 
als auch von der Frequenz des Schalls abhängt. Durch die Messung dieser Dämpfung bei 
verschiedenen Frequenzen ist es möglich, die Entfernung der Schallquelle zu schätzen.

 2. Grundlagen

Im Rahmen der Studie zur Erkennung von Schallsignalen durch NAO-Roboter während der RoboCup German Open 2024 ist es entscheidend zu analysieren, wie der Pfiff des Schiedsrichters in Abhängigkeit von der Entfernung wahrgenommen wird. Der Schall breitet sich in der Luft aus und unterliegt dabei einer Dämpfung sowie einer zeitlichen Verzögerung, die von der Entfernung abhängen.

Das Ziel dieser Analyse ist es:

Die Dämpfung des Audiosignals in Abhängigkeit von der Entfernung zu untersuchen.
Die Verzögerung der Schallausbreitung zu beobachten.
Die Ergebnisse mit den Theorien der akustischen Schallausbreitung zu vergleichen.
Audiosignale wurden von Robotern aufgezeichnet, die in Entfernungen zwischen 50 cm und 500 cm zur Schallquelle platziert wurden. Anschließend wurde deren Signalhüllkurve ermittelt, um die Entwicklung des Signals zu visualisieren.


Um eine präzise Lokalisierung der Schallquelle, insbesondere des Schiedsrichterpfiffs, zu gewährleisten, wurde das Projekt in zwei zentrale Phasen unterteilt.

Im ersten Teil liegt der Fokus auf der Bestimmung der Entfernung zwischen dem NAO-Roboter und der Schallquelle. Diese Methode basiert auf der Analyse der Variationen der Schallintensität, die von den Mikrofonen des Roboters erfasst werden, abhängig von der Distanz. Ziel ist es, ein Modell zu entwickeln, das es ermöglicht, die relative Position der Schallquelle zum Roboter abzuschätzen, indem die physikalischen Eigenschaften der Schallausbreitung genutzt werden.

Allerdings reicht die reine Entfernungsmessung nicht aus, um die Schallquelle genau im Raum zu lokalisieren. Daher wird im zweiten Teil ein Triangulationsverfahren mit zwei NAO-Robotern implementiert. Durch die Kombination der von mehreren Robotern erfassten Daten kann nicht nur die Entfernung, sondern auch die exakte Richtung der Schallquelle bestimmt werden. Diese Methode führt zu einer zuverlässigeren Lokalisierung und reduziert Fehler, die durch Schallreflexionen oder Umgebungsgeräusche verursacht werden könnten.

Durch die Kombination dieser beiden Ansätze entsteht ein leistungsfähiges Modul zur akustischen Lokalisierung, das den Robotern ermöglicht, präzise auf akustische Signale in ihrer Spielumgebung zu reagieren.

3. Durchführung der Experimente
Dieser Abschnitt beschreibt, wie die Tests organisiert werden, um zuverlässige Daten zu sammeln.

 3.1 Erforderliches Material:
 #. Ein Lautsprecher, der einen konstanten Ton erzeugt (z. B. einen Schiedsrichterpfiff bei 1000 Hz).
 #. Ein Mikrofon in ROBOT NAO, das mit einem Aufnahmesystem verbunden ist.
 #. Ein kontrollierter#  Raum (ruhige Umgebung oder standardisiertes Spielfeld).
 #. Ein Computer oder Mikrocontroller, um die Daten aufzuzeichnen und zu analysieren.
2.2 Experimentelles Protokoll:
Platzierung des Lautsprechers an einer festen, bekannten Position.
Platzierung des Mikrofons in verschiedenen vordefinierten Entfernungen (z. B. 50Cm,100Cm 150CM 2 m, 3 m usw.).
Erzeugung des Tons (Schiedsrichterpfiff) und Aufzeichnung der Signale in jeder Entfernung.
Messung der Parameter:
Amplitude des Signals (Intensitätsabnahme mit der Entfernung).
Mögliche Verzerrungen oder Frequenzveränderungen.
Mehrfache Wiederholung der Messungen, um einen zuverlässigen Mittelwert zu erhalten
![](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/pull/47)

# Messungen: erster Teil - Amplitude nach Distanz 
Test gemacht ... Amplitude bei verschiedenen Distanzen

![Figure_1](https://github.com/user-attachments/assets/03aa5de7-204c-46d4-9700-ae84c68c392c)
