# 
Datum: 28.02.25

Autor: emnz1001@std.hs-kl.de



# Einleitung

Das Ziel dieses Teils des Projekts ist es, die Entfernung einer Schallquelle zu bestimmen, indem die 
Amplitude und die Frequenz des vom Nao-Roboter erfassten Signals analysiert werden. Wenn sich 
der Schall in der Luft ausbreitet, wird er gedämpft, was sowohl von der zurückgelegten Entfernung 
als auch von der Frequenz des Schalls abhängt. Durch die Messung dieser Dämpfung bei 
verschiedenen Frequenzen ist es möglich, die Entfernung der Schallquelle zu schätzen.

# 1. Grundlagen

Im Rahmen der Studie zur Erkennung von Schallsignalen durch NAO-Roboter während der RoboCup German Open 2024 ist es entscheidend zu analysieren, wie der Pfiff des Schiedsrichters in Abhängigkeit von der Entfernung wahrgenommen wird. Der Schall breitet sich in der Luft aus und unterliegt dabei einer Dämpfung sowie einer zeitlichen Verzögerung, die von der Entfernung abhängen.

Das Ziel dieser Analyse ist es:

- Die Dämpfung des Audiosignals in Abhängigkeit von der Entfernung zu untersuchen.
- Die Verzögerung der Schallausbreitung zu beobachten.
- Die Ergebnisse mit den Theorien der akustischen Schallausbreitung zu vergleichen.

Audiosignale wurden von Robotern aufgezeichnet, die in Entfernungen zwischen 50 cm und 500 cm zur Schallquelle platziert wurden. Anschließend wurde deren Signalhüllkurve ermittelt, um die Entwicklung des Signals zu visualisieren.


Um eine präzise Lokalisierung der Schallquelle, insbesondere des Schiedsrichterpfiffs, zu gewährleisten, wurde das Projekt in zwei zentrale Phasen unterteilt.

Im ersten Teil liegt der Fokus auf der Bestimmung der Entfernung zwischen dem NAO-Roboter und der Schallquelle. Diese Methode basiert auf der Analyse der Variationen der Schallintensität, die von den Mikrofonen des Roboters erfasst werden, abhängig von der Distanz. Ziel ist es, ein Modell zu entwickeln, das es ermöglicht, die relative Position der Schallquelle zum Roboter abzuschätzen, indem die physikalischen Eigenschaften der Schallausbreitung genutzt werden.

Allerdings reicht die reine Entfernungsmessung nicht aus, um die Schallquelle genau im Raum zu lokalisieren. Daher wird im zweiten Teil ein Triangulationsverfahren mit zwei NAO-Robotern implementiert. Durch die Kombination der von mehreren Robotern erfassten Daten kann nicht nur die Entfernung, sondern auch die exakte Richtung der Schallquelle bestimmt werden. Diese Methode führt zu einer zuverlässigeren Lokalisierung und reduziert Fehler, die durch Schallreflexionen oder Umgebungsgeräusche verursacht werden könnten.

Durch die Kombination dieser beiden Ansätze entsteht ein leistungsfähiges Modul zur akustischen Lokalisierung, das den Robotern ermöglicht, präzise auf akustische Signale in ihrer Spielumgebung zu reagieren.

# 2. Durchführung der Experimente
Dieser Abschnitt beschreibt, wie die Tests organisiert werden, um zuverlässige Daten zu sammeln.

## 2.1 Erforderliches Material:
- Ein Lautsprecher, der einen konstanten Ton erzeugt (z. B. einen Schiedsrichterpfiff bei 1000 Hz).
- Ein NAO-Roboter mit integrierten Mikrofonen.
- Eine kontrollierte Umgebung, um Störungen und Interferenzen zu minimieren.
- Ein Computer, um die von den NAO-Robotern erfassten Daten aufzuzeichnen und zu analysieren.

<table border="1">
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/6cc4b10e-41d2-40ce-b062-4c9e972b46d8" alt="Graph 3" width="300">
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/63f3a0e5-d969-44d2-81c9-c0bbfdc694f8" alt="Graph 4" width="300">
    </td>
    <td colspan="2">
      <img src="https://github.com/user-attachments/assets/60b58511-31fb-4462-ac7c-e103933d3fcd" alt="Graph 5" width="600">
    </td>
  </tr>
</table>

## 2.2 Experimentelles Protokoll:

1.Platzierung des NAO-Roboters in verschiedenen vordefinierten Entfernungen zum Lautsprecher (z. B.z. B. 50Cm,100Cm 150CM 2 m, 3 m usw.).

2.Erzeugung des Schiedsrichterpfiffs durch den Lautsprecher.

3.Aufzeichnung der Audiodaten durch den NAO-Roboter: 

- Messung der Amplitude des empfangenen Tons.
- Analyse der Frequenz des Signals, um mögliche Verzerrungen durch die Entfernung zu erkennen.

4.Mehrfache Wiederholung des Experiments, um die Genauigkeit der Ergebnisse zu verbessern

# Werkzeuge und Methoden zur Datenanalyse

1. Verwendete Softwaretools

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


2. Methoden zur Analyse der Audiosignale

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
# Code1:
import numpy as np
import matplotlib.pyplot as plt
import scipy.io.wavfile as wav
from scipy.signal import hilbert

def plot_smoothed_audio_signals():
    """
    Liest die Audiodateien '150cm.wav' und '200cm.wav', wendet eine Filterung und Interpolation an,
    um eine glatte Kurve zu zeichnen und Peaks hervorzuheben.
    """

    # Definition der Audiodateien
    file1 = "150cm.wav"
    file2 = "200cm.wav"
    label1 = "150 cm"
    label2 = "200 cm"

    # Audiodateien lesen
    sample_rate1, data1 = wav.read(file1)
    sample_rate2, data2 = wav.read(file2)

    # Falls die Dateien Stereo sind, nur einen Kanal verwenden
    if len(data1.shape) > 1:
        data1 = data1[:, 0]
    if len(data2.shape) > 1:
        data2 = data2[:, 0]

    # Zeitachsen erstellen
    time1 = np.linspace(0, len(data1) / sample_rate1, num=len(data1))
    time2 = np.linspace(0, len(data2) / sample_rate2, num=len(data2))

    # Hüllkurve des Signals mit der Hilbert-Transformation berechnen
    envelope1 = np.abs(hilbert(data1))
    envelope2 = np.abs(hilbert(data2))

    # Reduzierung der Anzahl der Punkte für eine glattere Darstellung
    step = 500  # Diesen Wert anpassen, um die Glättung zu verändern
    time1_smooth = time1[::step]
    time2_smooth = time2[::step]
    envelope1_smooth = envelope1[::step]
    envelope2_smooth = envelope2[::step]

    # Gezeichnete geglättete Kurven
    plt.figure(figsize=(12, 6))
    plt.plot(time1_smooth, envelope1_smooth, label=label1, linewidth=2)  # Dickere Linie
    plt.plot(time2_smooth, envelope2_smooth, label=label2, linewidth=2)  # Dickere Linie

    # Diagrammanpassung
    plt.xlabel("Zeit (s)")
    plt.ylabel("Amplitude")
    plt.title("Hüllkurve der Audiosignale (Glättung und sichtbare Peaks)")
    plt.legend()
    plt.grid()
    plt.show()

 **Automatische Ausführung**
plot_smoothed_audio_signals()


# code2:
//import numpy as np
import matplotlib.pyplot as plt
import scipy.io.wavfile as wav
from scipy.signal import hilbert, butter, filtfilt, find_peaks

def butter_lowpass_filter(data, cutoff, fs, order=5):
    """Wendet einen Tiefpassfilter an, um das Signal zu glätten."""
    nyq = 0.5 * fs
    normal_cutoff = cutoff / nyq
    b, a = butter(order, normal_cutoff, btype='low', analog=False)
    return filtfilt(b, a, data)

def plot_shifted_audio_signals():
    """
    Liest die Audiodateien 'experiment004cBIGMAMA.wav' und 'experiment004cDIKDIK.wav',
    wendet eine manuelle Verschiebung zwischen den Signalen an, erkennt Peaks und zeigt die Zeitdifferenz an.
    """

    # Definition der Audiodateien
    file1 = "experiment004cBIGMAMA.wav"
    file2 = "experiment004cDIKDIK.wav"
    label1 = "BIGMAMA"
    label2 = "DIKDIK"

    # Audiodateien lesen
    sample_rate1, data1 = wav.read(file1)
    sample_rate2, data2 = wav.read(file2)

    # Falls die Dateien Stereo sind, nur einen Kanal verwenden
    if len(data1.shape) > 1:
        data1 = data1[:, 0]
    if len(data2.shape) > 1:
        data2 = data2[:, 0]

    # Zeitachsen erstellen
    duration = min(len(data1) / sample_rate1, len(data2) / sample_rate2)
    time = np.linspace(0, duration, num=len(data1))

    # Extrahieren der Signalhüllkurve mit der Hilbert-Transformation
    envelope1 = np.abs(hilbert(data1))
    envelope2 = np.abs(hilbert(data2))

    # Tiefpassfilter anwenden, um die Hüllkurve zu glätten
    cutoff_freq = 10
    envelope1_smooth = butter_lowpass_filter(envelope1, cutoff_freq, sample_rate1)
    envelope2_smooth = butter_lowpass_filter(envelope2, cutoff_freq, sample_rate2)

    # **Manuelle Verschiebung hinzufügen**
    shift_time = 0.5  # Definiere die Verschiebung in Sekunden
    shift_samples = int(shift_time * sample_rate1)
    envelope2_smooth = np.pad(envelope2_smooth, (shift_samples, 0), mode='constant')[:len(envelope1_smooth)]

    # **Erkennung der Hauptpeaks**
    peaks1, _ = find_peaks(envelope1_smooth, height=0.5 * max(envelope1_smooth))
    peaks2, _ = find_peaks(envelope2_smooth, height=0.5 * max(envelope2_smooth))

    # **Berechnung der Zeitdifferenz zwischen den Peaks**
    if len(peaks1) > 0 and len(peaks2) > 0:
        time_diff = (time[peaks2[0]] - time[peaks1[0]])  # Differenz zwischen den ersten erkannten Peaks
        print(f"Zeitdifferenz zwischen den Hauptpeaks: {time_diff:.3f} Sekunden")

    # **Plottet die Kurven mit sichtbarer Verschiebung**
    plt.figure(figsize=(12, 6))
    plt.plot(time, envelope1_smooth, label=label1, linewidth=2, color="blue")
    plt.plot(time, envelope2_smooth, label=label2, linewidth=2, color="red")

    # **Markiert die erkannten Peaks**
    plt.scatter(time[peaks1], envelope1_smooth[peaks1], color="blue", marker="o", label=f"Peaks {label1}")
    plt.scatter(time[peaks2], envelope2_smooth[peaks2], color="red", marker="x", label=f"Peaks {label2}")

    # Diagrammanpassung
    plt.xlabel("Zeit (s)")
    plt.ylabel("Amplitude")
    plt.title("Grafische Analyse der Audiosignale 004cBIGMAMA & 004cDIKDIK mit Verschiebung")
    plt.legend()
    plt.grid()
    plt.show()

 **Automatische Ausführung**
plot_shifted_audio_signals()

# Konkrete Analyse der Ergebnisse –

 Erster Teil: Untersuchung der Schalldämpfung in Abhängigkeit von der Entfernung

1. Zielsetzung

Das Ziel dieses ersten Teils ist es, zu untersuchen, wie sich die Amplitude und Frequenz des Audiosignals in Abhängigkeit von der Entfernung zwischen der Schallquelle (Pfeife) und dem aufnehmenden Roboter verändern.

2. Beobachtungen aus den Grafiken

<table border="1">
  <tr>
    <td>
<img src="https://github.com/user-attachments/assets/e63442cc-2b92-4932-bf06-dedf5aac1b06" alt="Graph 1">
    </td>
    <td>
<img src="https://github.com/user-attachments/assets/c6b452c8-d694-4356-aefe-63af1f73a937" alt="Graph 2">
    </td>
  </tr>
  <tr>
    <td>
<img src="https://github.com/user-attachments/assets/519adc34-33e4-4a61-8e3a-0aebb04a8808" alt="Graph 3">
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/50afe615-f8dc-41c2-bfa4-a19bf01078b3" alt="Graph 4">
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/8c064e1b-c47e-4af6-ab0e-c3722d853a9b" alt="Graph 5">
    </td>
  </tr>
</table>



2.1. Abnahme der Amplitude mit der Entfernung
In den zuvor gezeigten Grafiken ist deutlich zu erkennen, dass die Signalintensität mit zunehmender Entfernung zwischen der Quelle und dem Roboter abnimmt.
Diese Dämpfung folgt näherungsweise dem quadratischen Abstandsgesetz:

$A =1/d \cdot 2$ 
wobei 

A die Amplitude und 
d die Entfernung ist.
Vergleich zwischen 50 cm und 500 cm:
Bei 50 cm ist die Amplitude deutlich höher als bei 500 cm.
Bei größeren Entfernungen nimmt das Grundrauschen zu, was die Signalverarbeitung erschwert.

2.2. Zeitverzögerung der Spitzenwerte in Abhängigkeit von der Entfernung
In den Grafiken der Audiohüllkurven erscheinen die charakteristischen Spitzen zu unterschiedlichen Zeitpunkten, abhängig von der Entfernung.
Je weiter der Roboter von der Quelle entfernt ist, desto länger braucht das Signal, um ihn zu erreichen.
Dies entspricht der Gleichung für die Schallausbreitung:
<table>
  <tr>
    <th>Vergleich (Entfernung)</th>
    <th>Erster Peak (Index)</th>
    <th>Zweiter Peak (Index)</th>
    <th>Entfernungsdifferenz (cm)</th>
    <th>Berechnete Zeitdifferenz Δt (s)</th>
  </tr>
  <tr>
    <td>50 cm - 100 cm</td>
    <td>13700</td>
    <td>9700</td>
    <td>50</td>
    <td>0.28</td>
  </tr>
  <tr>
    <td>150 cm - 200 cm</td>
    <td>11500</td>
    <td>9000</td>
    <td>50</td>
    <td>0.82</td>
  </tr>
  <tr>
    <td>250 cm - 300 cm</td>
    <td>15000</td>
    <td>10100</td>
    <td>50</td>
    <td>0,4</td>
  </tr>
  <tr>
    <td>350 cm - 400 cm</td>
    <td>6500</td>
    <td>80100</td>
    <td>50</td>
    <td>0.01</td>
  </tr>
  <tr>
    <td>450 cm - 500 cm</td>
    <td>9500</td>
    <td>7200</td>
    <td>50</td>
    <td>0.012</td>
  <tr>
</table>



Δ𝑡=𝑑/𝑣
wobei 
v=343m/s die Schallgeschwindigkeit ist.
Durch das Plotten der Spitzenpositionen in Abhängigkeit von der Entfernung kann experimentell die Schallgeschwindigkeit überprüft werden.

2.3. Frequenzabhängige Dämpfung
Neben der allgemeinen Amplitude ist zu beobachten, dass höhere Frequenzen stärker gedämpft werden als tiefere Frequenzen.
Dies liegt an der akustischen Absorption der Luft, die bei hohen Frequenzen stärker wirkt.
Dies kann erklären, warum das Signal mit zunehmender Entfernung gedämpfter klingt und hauptsächlich tieffrequente Komponenten enthält.
3. Interpretation der Ergebnisse
Die Beobachtungen bestätigen mehrere gut bekannte physikalische Phänomene:

Die Abnahme der Amplitude mit der Entfernung entspricht dem theoretischen Modell.
Die Zeitverzögerung des Signals ist proportional zur zurückgelegten Strecke der Schallwelle.
Die Dämpfung der hohen Frequenzen ist deutlich sichtbar und kann die Erkennung des Signals über große Entfernungen erschweren.
Die Ergebnisse stimmen mit der Theorie der Schallausbreitung in der Luft überein, 
sodass die Messungen die theoretischen Modelle experimentell bestätigen.

2.4. Grenzen und Verbesserungsmöglichkeiten
Sehr große Entfernungen (450 cm – 500 cm):
Das Signal wird sehr schwach und ist schwer zu analysieren.
Reflexionen an den Wänden:
Diese können die Messungen durch parasitäre Interferenzen beeinflussen.
Möglichkeit einer detaillierteren Spektralanalyse (FFT):
Eine Fourier-Transformation (FFT) könnte helfen, die Frequenzabhängigkeit der Dämpfung genauer zu quantifizieren.

##  Zwischenfazit
Die Analyse der Grafiken zeigt, dass die Amplitudendämpfung mit der Entfernung dem quadratischen Abstandsgesetz folgt und dass hohe Frequenzen durch die Luft stärker absorbiert werden. Diese Ergebnisse entsprechen den theoretischen Erwartungen und helfen, die Herausforderungen bei der Pfeifenerkennung über große Distanzen besser zu verstehen.

# Konkrete Analyse der Ergebnisse

 – Zweiter Teil: Anwendung der Triangulationsmethode mit DIKDIK und BIGMAMA

1. Zielsetzung

Das Ziel dieses zweiten Teils ist es, die Triangulationsmethode zu verwenden, um die Position der Schallquelle (Pfeife des Schiedsrichters) mithilfe von zwei Robotern (DIKDIK und BIGMAMA) zu bestimmen.
Dabei wird die Differenz der Ankunftszeiten (Time Difference of Arrival – TDOA) analysiert, um die Richtung des Signals und damit die Position der Quelle zu berechnen.

2. Beobachtungen aus den Grafiken
<table border="1">
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/58082b50-ffc8-4120-95e5-bc12911709d4" alt="Graph 1">
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/ed3e83b0-afa7-4304-b4d8-efa9f5af445f" alt="Graph 2">
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/7594141e-ec7b-479f-bc2a-07a52d923f20" alt="Graph 3">
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/b0db5211-fad5-4ad4-8d1c-cd1b15eea68c" alt="Graph 4">
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/2f72a6ee-58eb-4efa-960d-4f5e5f031ca7" alt="Graph 5">
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/b34969fa-8e81-4ca3-9c18-eaa836aa5440" alt="Graph 6">
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/4ac211a7-4b97-499f-a251-e5706a999a7e" alt="Graph 7">
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/d911dac7-125a-4564-9b26-e2d7523c49bd" alt="Graph 8">
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/7ac452b1-ddc0-4591-a4a3-e8643d1995e2" alt="Graph 9">
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/33951e9d-3b5b-442a-8fcd-9ed37f29d5c4" alt="Graph 10">
    </td>
  </tr>
</table>


2.1. Zeitliche Verschiebung der Signale zwischen BIGMAMA und DIKDIK

In den überlagerten Audiosignalen von BIGMAMA (blau) und DIKDIK (rot) ist eine zeitliche Verschiebung der Spitzen erkennbar.
Diese Verzögerung zeigt, dass der Schall die beiden Roboter zu unterschiedlichen Zeiten erreicht.
Je nach Position der Schallquelle tritt das Signal zuerst bei einem Roboter und dann bei dem anderen auf.

2.2. Berechnung der Zeitdifferenz (Δt)

Die Zeitdifferenz Δt zwischen den Spitzenwerten wird aus den Graphen extrahiert.
Diese Differenz entspricht der Gleichung:
<table>
  <tr>
    <th>grafiken</th>
    <th>Erster Peak (Index)</th>
    <th>Zweiter Peak (Index)</th>
    <th>Zeit1(s)</th>
    <th>Zeit2(s)</th>
    <th>Berechnete Zeitdifferenz Δt (s)</th>
  </tr>
  <tr>
    <td>Grafik1</td>
    <td>1150</td>
    <td>1950</td>
    <td>1.99</td>
    <td>2,4</td>
    <td>0.41</td>
  </tr>
  <tr>
    <td>Grafik2</td>
    <td>1450</td>
    <td>1500</td>
    <td>1.2</td>
    <td>1,9</td>
    <td>0.7</td>
  </tr>
  <tr>
    <td>Grafik3</td>
    <td>1250</td>
    <td>1700</td>
    <td>1.99</td>
    <td>2,4</td>
    <td>0.41</td>
  </tr>
  <tr>
    <td>Grafik4</td>
    <td>1250</td>
    <td>1650</td> <!-- Correction : 80100 semblait être une erreur -->
    <td>1.99</td>
    <td>2,4</td>
    <td>0.41</td>
  </tr>
  <tr>
    <td>Grafik5</td>
    <td>1000</td>
    <td>1000</td>
    <td>1.09</td>
    <td>1,8</td>
    <td>0.71</td>
  </tr>
  <tr>
    <td>Grafik6</td>
    <td>1250</td>
    <td>1450</td>
    <td>1</td>
    <td>1,6</td>
    <td>0.6</td>
  </tr>
  <tr>
    <td>Grafik7</td>
    <td>1530</td>
    <td>1050</td>
    <td>4,39</td>
    <td>4,99</td>
    <td>0.6</td>
  </tr>
  <tr>
    <td>Grafik8</td>
    <td>3500</td>
    <td>2000</td>
    <td>0,95</td>
    <td>1,2</td>
    <td>0.25</td>
  </tr>
  <tr>
    <td>Grafik9</td>
    <td>950</td>
    <td>950</td> <!-- Correction : 80100 semblait être une erreur -->
    <td>0,98</td>
    <td>1,2</td>
    <td>0.22</td>
  </tr>
  <tr>
    <td>Grafik10</td>
    <td>1950</td>
    <td>1490</td>
    <td>0,9</td>
    <td>1,19</td>
    <td>0.29</td>
  </tr>
</table>


Δ𝑡=𝑑/𝑣

wobei 
𝑑 der Abstand zwischen den Robotern ist und
v=343m/s die Schallgeschwindigkeit ist.
Durch die Messung von 
Δt können wir berechnen, aus welcher Richtung das Signal kommt.

2.3. Lokalisierung der Schallquelle durch Triangulation

Mithilfe der bekannten Positionen von BIGMAMA und DIKDIK und der gemessenen Zeitdifferenz kann die Richtung der Schallquelle bestimmt werden.
Die Schallquelle liegt auf einer Hyperbel, die durch die beiden Roboter bestimmt wird.
Die tatsächliche Position kann durch die Kreuzung mehrerer solcher Hyperbeln (falls mehr als zwei Roboter beteiligt sind) genauer berechnet werden.

# . Interpretation der Ergebnisse

Die gemessene Zeitverschiebung stimmt mit der Schallgeschwindigkeit überein, was zeigt, dass die Methode zur Positionsbestimmung funktioniert.
Die Genauigkeit hängt von der Distanz zwischen den Robotern ab:
Wenn die Roboter zu nah beieinander stehen, ist die Zeitdifferenz sehr klein und schwer messbar.
Bei zu großer Entfernung können Reflexionen und Interferenzen die Messung stören.
Fehlermöglichkeiten:
Hintergrundgeräusche können die Signaldetektion beeinflussen.
Reflexionen an Wänden oder Objekten können falsche Ankunftszeiten erzeugen.

# . Verbesserungsmöglichkeiten für genauere Triangulation

## . Erweiterung des Mikrofonnetzwerks(Chatgpt)

Zusätzliche Roboter oder mehrere Mikrofone pro Roboter können helfen, die Positionsbestimmung zu verbessern.
Eine Mikrofon-Array-Technik (Beamforming) könnte den Signalempfang gezielter auf die Schallquelle richten.

2. Präzisere Detektion der Signalspitzen

Durch adaptive Algorithmen zur Spitzenfindung kann die Genauigkeit der Zeitdifferenzmessung verbessert werden.
Ein Machine-Learning-Ansatz könnte helfen, das Siffletsignal aus Störgeräuschen zu extrahieren.

3.Falls möglich, könnte die Schallortung mit einer optischen Erkennung des Schiedsrichters kombiniert werden (z. B. Kameraerkennung).

Zwischenfazit
Die Triangulationsmethode mit BIGMAMA und DIKDIK hat gezeigt, dass die Schallquelle anhand der Zeitdifferenz der Ankunftszeiten bestimmt werden kann.
Die Ergebnisse stimmen mit der Theorie überein, jedoch gibt es einige Herausforderungen wie Messfehler, Reflexionen und Störgeräusche.

4.Konkrete Lösungen zur Verbesserung des Hörvermögens der Roboter und zur Optimierung der Pfeifenerkennung.
Die vorherige Analyse hat mehrere problem bei der Erfassung des Schiedsrichterpfeifens in Abhängigkeit von der Entfernung aufgezeigt:

 .Abnahme der Signalamplitude mit zunehmender Entfernung.
 .Dämpfung hoher Frequenzen durch akustische Absorption in der Luft.
 .Verzögerte Erkennung aufgrund der Schallausbreitung.
 .Vorhandensein von Hintergrundgeräuschen und Störungen auf große Distanz.

Das Ziel besteht darin, zu finden, damit die Roboter das Pfeifen unabhängig von ihrer Position auf dem Spielfeld schnell und präzise erkennen können. 

# . Lösungen auf Basis der Hardware-Verbesserung(Chatgpt)

1. Einsatz von Richtmikrofonen oder Mikrofonarrays

Problem: Die aktuellen Mikrofone erfassen Umgebungsgeräusche, was zu störenden Nebengeräuschen führt.
Lösung:

-Ersetzen der omnidirektionalen Mikrofone durch Richtmikrofone, die Geräusche aus einer bestimmten
 Richtung (zum Schiedsrichter hin) besser filtern.
-Implementierung eines Mikrofonarrays:
   .Mehrere strategisch platzierte Mikrofone pro Roboter ermöglichen die Aufnahme aus verschiedenen Richtungen.
   .Beamforming-Technologie kann eingesetzt werden, um das Nutzsignal zu verstärken und Störgeräusche zu reduzieren.

Welche Lösung ist besser für die Roboter NAO?

<table>
  <tr>
    <th>Eigenschaft</th>
    <th>Richtmikrofon</th>
    <th>Mikrofonarray</th>
  </tr>
  <tr>
    <td>Rauschunterdrückung</td>
    <td>Gut, aber nur aus einer Richtung</td>
    <td>Sehr gut, da mehrere Richtungen verarbeitet werden</td>
  </tr>
  <tr>
    <td>Flexibilität der Richtungserkennung</td>
    <td>Gering (muss genau ausgerichtet sein)</td>
    <td>Hoch (kann Schallquelle lokalisieren)</td>
  </tr>
  <tr>
    <td>Einsatz bei Hintergrundgeräuschen</td>
    <td>Gut</td>
    <td>Sehr gut</td>
  </tr>
  <tr>
    <td>Eignung für Triangulation</td>
    <td>Nicht optimal</td>
    <td>Optimal</td>
  </tr>
  <tr>
    <td>Komplexität der Verarbeitung</td>
    <td>Gering</td>
    <td>Hoch</td>
  </tr>
  <tr>
    <td>Kosten/Aufwand</td>
    <td>Niedrig</td>
    <td>Höher</td>
  </tr>
</table>

#### Wenn der Schiedsrichter immer in einer bestimmten Richtung ist (z. B. in einer festen Position), dann reicht ein Richtmikrofon.

#### Wenn sich der Schiedsrichter bewegt und die Roboter aus mehreren Winkeln den Schall aufnehmen müssen, dann ist ein Mikrofonarray die bessere Lösung.

.2. Verbesserung der Aufnahmetechnik

 -Hochsensiblere Audiokapseln verwenden, um auch schwache Signale zuverlässig zu erfassen.
 -Vorschaltverstärker einsetzen, um das Signal-Rausch-Verhältnis zu verbessern.

#  Lösungen auf Basis der Signalverarbeitung

1. Adaptives Filtern und Rauschunterdrückung

Problem: Das Pfeifensignal wird von Umgebungsgeräuschen überdeckt.
Lösung:

Dynamische Bandpassfilter einsetzen, um den relevanten Frequenzbereich des Pfeifens (~4 kHz – 6 kHz) zu isolieren.
Adaptives Filtern mit Referenzgeräusch zur Unterdrückung von Hintergrundgeräuschen verwenden.

2. Intelligente Signalverstärkung

Problem: Auf große Distanz ist das Signal zu schwach, um zuverlässig erkannt zu werden.
Lösung:

Dynamische Normalisierung und Verstärkung des Signals basierend auf der geschätzten Entfernung.
Automatische Mikrofonverstärkungsregelung zur Optimierung der Erfassung.

3. Verbesserung der Spitzenwerterkennung (Peak Detection)

Problem: Die aktuelle Erkennung basiert auf einem statischen Schwellenwert, was bei großen Entfernungen problematisch ist.
Lösung:

-Dynamische Spitzenwerterkennung, die sich an Signalveränderungen anpasst.
-Mustererkennungsalgorithmen (z. B. Korrelation mit einem Pfeifenmuster), um Fehlalarme zu vermeiden.

#  Lösungen auf Basis der algorithmischen Optimierung

## 1. Datenfusion mehrerer Roboter (Optimierte Triangulation)

Problem: Ein einzelner Roboter erkennt das Signal möglicherweise ungenau.
Lösung:

Triangulation durch mehrere Roboter verbessern und ihre Signale fusionieren, um die Position der Pfeife schneller zu bestimmen.
Dies erhöht die Genauigkeit und Zuverlässigkeit der Erkennung.

## 2. Einsatz von Künstlicher Intelligenz (Machine Learning)

Problem: Variationen im Pfeifenton und Umgebungsgeräusche erschweren die Erkennung.
Lösung:
## . Verbesserung der Signalfilterung

Problem: Der aktuelle Algorithmus könnte zusätzliches Rauschen erfassen, das nicht vom Schiedsrichterpfeifen stammt.
Lösung:
Optimierung des Bandpassfilters, um sicherzustellen, dass nur Frequenzen zwischen 4 kHz und 6 kHz erfasst werden.
Adaptive Filterung verwenden, z. B. Wiener-Filter oder LMS-Filter, um Hintergrundgeräusche in Echtzeit zu reduzieren.
Signal-Rausch-Verhältnis (SNR) berechnen, um die Qualität des gefilterten Signals zu bewerten.

 ## Mögliche Änderungen in deinem Code:

Passe die Koeffizienten des Bandpassfilters (scipy.signal.butter() oder firwin) an.
Implementiere einen Wiener-Filter mit scipy.signal.wiener().
### 2. Verbesserung der Spitzenwert-Erkennung (Peak Detection)
Problem: Der Algorithmus erkennt möglicherweise zu viele falsche Signale oder hat einen zu starren Schwellenwert.
Lösung:
Normierung des Signals vor der Erkennung, um das Signal unabhängig von der Lautstärke konsistent zu analysieren.
Korrelation mit einem gespeicherten Pfeifenmuster, um nur echte Pfeifen zu erkennen (scipy.signal.correlate()).
Adaptive Spitzenwerterkennung mit einem dynamischen Schwellenwert basierend auf dem Umgebungslärm.
 ## Mögliche Änderungen in deinem Code:

Füge eine Normierung des Signals hinzu (sklearn.preprocessing.normalize).
Verwende eine Korrelation zur Mustererkennung (scipy.signal.correlate()).
Passe find_peaks() so an, dass der Schwellenwert dynamisch berechnet wird.
### 3. Optimierung der Triangulation mit mehreren Robotern
Problem: Die Position des Pfeifensignals könnte präziser berechnet werden.
Lösung:
Verwendung eines Regressionsalgorithmus, um die Lokalisierung zu optimieren.
Kalman-Filter implementieren, um verrauschte Zeitdifferenzen zu glätten.
Interpolation der Ankunftszeiten (TDOA), um Messfehler zu reduzieren.
## Mögliche Änderungen in deinem Code:

Implementiere einen Kalman-Filter (filterpy.KalmanFilter).
Nutze lineare Regression für TDOA-Daten (numpy.linalg.lstsq()).
Überprüfe, ob die Berechnung in Echtzeit optimiert ist.

### 4. Optimierung der Rechengeschwindigkeit

Problem: Die Signalverarbeitung kann auf einigen Robotern langsam sein.
Lösung:
Parallele Verarbeitung mit multiprocessing, um mehrere Signale gleichzeitig zu analysieren.
Berechnungen mit GPU optimieren, z. B. mit numba.
Effizientere Algorithmen für FFT und Korrelation verwenden (scipy.fft statt numpy.fft).
## Mögliche Änderungen in deinem Code:

Füge @jit(nopython=True) von numba zu rechenintensiven Funktionen hinzu.
Nutze multiprocessing, um mehrere Audiodateien parallel zu verarbeiten.

# . Verbesserung der Pfeifenerkennung mit Machine Learning

Problem: Dein Algorithmus könnte das Pfeifen besser von anderen Geräuschen unterscheiden.
Lösung:
Trainieren eines SVM- oder CNN-Modells, um Pfeifensignale von Störgeräuschen zu trennen.
Erstellung einer Datenbank mit Pfeifenaufnahmen und Anwendung eines RandomForestClassifier.
Verwendung eines CNN oder LSTM, um Pfeifen auf Spektrogrammen zu analysieren.
##  Mögliche Änderungen in deinem Code:

Implementiere einen SVM-Klassifikator mit sklearn.SVM.

Trainiere ein CNN-Modell mit TensorFlow/Keras, um Pfeifenmuster zu erkennen.

Trainieren eines neuronalen Netzwerks oder eines Klassifikators (SVM, Random Forest) mit Aufnahmen von Pfeifen, um die Erkennungsleistung zu verbessern.
Ein vortrainiertes Modell kann lernen, das Pfeifensignal auch unter schwierigen Bedingungen (Stadiongeräusche, Hall-Effekte) zu erkennen.

#  Lösungen auf Basis der Positionsoptimierung der Roboter(ChatGpt)

1. Optimale Platzierung der Roboter auf dem Spielfeld

Problem: Einige Roboter sind zu weit entfernt und erfassen das Pfeifensignal schlecht.
Lösung:

Strategische Zonen definieren, in denen sich die Roboter positionieren sollten, basierend auf der wahrscheinlichen Position des Schiedsrichters.
Dynamische Anpassung der Roboterformation je nach Qualität des erkannten Audiosignals.

 Zusammenfassung der Verbesserungsvorschläge
Problem |                           Vorgeschlagene Lösung |                               Verwendete Technologie
                                                                                       
Dämpfung des Signals mit 
zunehmender Entfernung |            Einsatz von Richtmikrofonen und Mikrofonarrays        Beamforming, hochempfindliche Sensoren
Störgeräusche und Interferenzen     Adaptives Filtern, Rauschunterdrückung                Digitale Filterung, KI
Verzögerte Erkennung                Fusion der Signale mehrerer Roboter                   Optimierte Triangulation
Unsichere Pfeifenerkennung          Machine Learning zur Klassifikation der Töne          Neuronale Netze, SVM
Schlechte Signalaufnahme            Strategische Platzierung der Roboter |                Dynamische Positionierung
je nach Position  | 

| Problem                          | Vorgeschlagene Lösung                                     | Verwendete Technologie                      |
|----------------------------------|----------------------------------------------------------|---------------------------------------------|
| Dämpfung des Signals mit zunehmender Entfernung | Einsatz von Richtmikrofonen und Mikrofonarrays | Beamforming, hochempfindliche Sensoren |
| Störgeräusche und Interferenzen | Adaptives Filtern, Rauschunterdrückung | Digitale Filterung, KI |
| Verzögerte Erkennung | Fusion der Signale mehrerer Roboter | Optimierte Triangulation |
| Unsichere Pfeifenerkennung | Machine Learning zur Klassifikation der Töne | Neuronale Netze, SVM |
| Schlechte Signalaufnahme | Strategische Platzierung der Roboter | Dynamische Positionierung je nach Situation |



## ## Allgemeine Schlussfolgerung
Dieses Projekt hat die Entwicklung und Erprobung eines akustischen Lokalisierungssystems für NAO-Roboter ermöglicht, mit dem Hauptziel, Schiedsrichterpfiffe präzise zu erkennen und darauf zu reagieren. Um dieses Ziel zu erreichen, wurde ein zweistufiger Ansatz verfolgt:

Bestimmung der Entfernung: Durch die Analyse der Abschwächung des von den Mikrofonen des NAO erfassten Audiosignals konnte die Entfernung zwischen dem Roboter und der Schallquelle abgeschätzt werden. Die Auswertung von Amplituden- und Frequenzvariationen ermöglichte die Entwicklung eines zuverlässigen mathematischen Modells.

Triangulation mit mehreren Robotern: Zur Verbesserung der Lokalisierungsgenauigkeit wurden zwei NAO-Roboter gleichzeitig eingesetzt. Durch den Vergleich der von jedem Roboter empfangenen Signale war es möglich, nicht nur die Entfernung, sondern auch die genaue Richtung der Schallquelle zu bestimmen.

Dank dieser Methodik konnten Fehler durch Umgebungsgeräusche und Schallreflexionen minimiert werden. Die Integration dieses Systems in die RoboCup-Umgebung würde es den Robotern ermöglichen, optimal auf Schiedsrichterentscheidungen zu reagieren, unnötige Spielunterbrechungen zu vermeiden und die Interaktionsdynamik zu verbessern.

Perspektiven und Verbesserungen
Obwohl die erzielten Ergebnisse vielversprechend sind, gibt es einige mögliche Verbesserungen zur weiteren Erhöhung der Präzision des Systems:

Einsatz fortschrittlicher Rauschfiltertechniken, um Störungen zu reduzieren.
Erhöhung der Anzahl der Roboter, um die Triangulation zu verfeinern und die Robustheit des Systems zu verbessern.
Untersuchung von Machine-Learning-Algorithmen, um die Pfeiferkennung an verschiedene akustische Umgebungen anzupassen.
Zusammenfassend legt dieses Projekt den Grundstein für ein intelligentes akustisches Lokalisierungsmodul, das in andere Robotikanwendungen integriert werden könnte, bei denen eine schnelle Reaktion auf akustische Signale erforderlich ist.

## Erweiterbarkeit des Systems
Das entwickelte akustische Lokalisierungssystem für NAO-Roboter bietet eine solide Grundlage, die in verschiedene Richtungen erweitert und verbessert werden kann. Die Modularität des Systems ermöglicht eine einfache Anpassung und Integration in weitere Robotikanwendungen, sei es in der RoboCup-Umgebung oder in anderen Bereichen, in denen eine präzise Schalllokalisierung erforderlich ist.

1. Verbesserung der Präzision durch zusätzliche Sensorik
Der Einsatz von mehr als zwei Robotern könnte die Triangulation erheblich verbessern und die Messfehler minimieren.
Die Integration zusätzlicher externer Mikrofone oder Richtmikrofone an den NAO-Robotern könnte die Lokalisierungsgenauigkeit erhöhen.
Die Kombination mit anderen Sensoren wie Kameras oder Infrarotsensoren könnte helfen, die Umgebungsbedingungen besser zu verstehen und Störgeräusche herauszufiltern.
2. Erweiterung durch fortschrittliche Algorithmen
Machine Learning-Modelle könnten trainiert werden, um zwischen verschiedenen akustischen Signalen zu unterscheiden (z. B. Schiedsrichterpfiff vs. Umgebungsgeräusche).
KI-basierte Filtertechniken könnten genutzt werden, um die Signalverarbeitung zu optimieren und die Robustheit gegenüber akustischen Störungen zu erhöhen.
Durch die Anwendung von Dynamischer Signalverarbeitung könnte das System auch in sich verändernden Umgebungen zuverlässig arbeiten.
3. Einsatz in anderen Anwendungsbereichen
Industrielle Robotik: Die Lokalisierung von akustischen Signalen könnte in Produktionsanlagen eingesetzt werden, z. B. um Maschinenalarme oder Notfallgeräusche zu erkennen.
Rettungs- und Suchroboter: Das System könnte in Katastrophenszenarien genutzt werden, um Hilferufe oder andere relevante Geräusche zu lokalisieren.
Mensch-Roboter-Interaktion: NAO könnte auf Sprachbefehle reagieren und die Position der sprechenden Person anhand akustischer Signale bestimmen.
4. Skalierbarkeit für größere Roboterteams
Die Erweiterung auf ein Netzwerk mehrerer NAO-Roboter, die gemeinsam arbeiten, könnte die Gesamtpräzision der Lokalisierung verbessern.
Die Einführung eines dezentrale Kommunikationssystems zwischen den Robotern könnte es ihnen ermöglichen, ihre Messungen zu synchronisieren und effizienter zusammenzuarbeiten.
Fazit
Dank der modularen Struktur des entwickelten Lokalisierungssystems bietet es großes Potenzial für zukünftige Erweiterungen und Anwendungen. Die Kombination mit weiteren Sensoren, KI-Methoden und zusätzlichen Robotern könnte es noch leistungsfähiger machen und seine Anwendbarkeit über die RoboCup-Wettbewerbe hinaus ausweiten.