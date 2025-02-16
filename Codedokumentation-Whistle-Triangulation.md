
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
 #. Ein NAO-Roboter mit integrierten Mikrofonen.
 #. Eine kontrollierte Umgebung, um Störungen und Interferenzen zu minimieren.
 #. Ein Computer, um die von den NAO-Robotern erfassten Daten aufzuzeichnen und zu analysieren.

2.2 Experimentelles Protokoll:
  1.Platzierung des NAO-Roboters in verschiedenen vordefinierten Entfernungen zum Lautsprecher (z. B.z. B. 50Cm,100Cm 150CM 2 m, 3 m usw.).
  2.Erzeugung des Schiedsrichterpfiffs durch den Lautsprecher.
  3.Aufzeichnung der Audiodaten durch den NAO-Roboter:
    ### Messung der Amplitude des empfangenen Tons.
    ### Analyse der Frequenz des Signals, um mögliche Verzerrungen durch die Entfernung zu erkennen.
  4.Mehrfache Wiederholung des Experiments, um die Genauigkeit der Ergebnisse zu verbessern.

https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/pull/47
https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/issues/48

4. Werkzeuge und Methoden zur Datenanalyse
4.1. Verwendete Softwaretools
Zur Verarbeitung und Analyse der Audiosignale wurden verschiedene Tools eingesetzt:

Python mit folgenden Bibliotheken:

numpy: Für numerische Berechnungen und Datenverarbeitung.
matplotlib: Zur Visualisierung der Signale in Diagrammen.
scipy.signal: Zur Signalanalyse (Filterung, Spitzenwertdetektion, Fourier-Transformation).
librosa: Zur Verarbeitung von Audiodateien und Extraktion von Merkmalen.
pandas: Zur Organisation der Daten und Durchführung statistischer Analysen.
Zusätzliche Software:

Audacity: Zur Visualisierung und Überprüfung der aufgezeichneten Audiosignale.
MATLAB (optional): Zur Modellierung von Filtern und Berechnung der TDOA (Time Difference of Arrival).
4.2. Methoden zur Analyse der Audiosignale
a) Extraktion der Signalhüllkurve
Die Amplitude des Signals wurde durch eine Signalhüllkurve analysiert, die durch Tiefpassfilterung gewonnen wurde.
Dadurch konnte die Dämpfung der Amplitude mit zunehmender Entfernung besser sichtbar gemacht werden.
b) Spitzenwertdetektion
Die Hauptspitzen der Signale wurden mit scipy.signal.find_peaks() identifiziert.
Diese Methode ermöglichte es, den exakten Zeitpunkt der Pfeifenerkennung durch jeden Roboter zu bestimmen.
c) Analyse der Zeitverzögerung (Δt)
Die Differenz der Ankunftszeiten (Δ𝑡) zwischen BIGMAMA und DIKDIK wurde anhand der erkannten Spitzen berechnet.
Diese Werte wurden genutzt, um die Position der Schallquelle zu bestimmen.
d) Visualisierung und Vergleich der Signale
Die Signale wurden überlagert und in Zeit-Amplituden-Diagrammen analysiert, um die Kurven von BIGMAMA und DIKDIK zu vergleichen.
Die Entwicklung der Amplitude wurde in Abhängigkeit von der Entfernung betrachtet, um die Schalldämpfung gemäß dem quadratischen Abstandsgesetz zu validieren.








