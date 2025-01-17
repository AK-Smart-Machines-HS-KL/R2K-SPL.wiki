# DISCLAIMER

Die hier aufgeführten Projekte sind aus einer Zeit, als die R-ZWEI Kickers noch einen eigenen Gitlab-Server betrieben haben. Die erwähnten Repositories existieren zwar noch lokal auf besagtem Server, der Server selbst ist aber mittlerweile offline. Die Projekte sind aber noch nicht (vollständig) an andere Orte umgezogen. Entsprechend könnte es auf dieser Seite tote Links geben. Dies wird nach der aktuellen Prüfungsphase behoben. (Wilhelm Simus - 18.01.2025)

# Table of Contents
1. [R2K Objekterkennung](#r2k-objekterkennung)
   - [Voraussetzungen](#voraussetzungen)
   - [Setup](#setup)
   - [Repository klonen](#repository-klonen)
   - [Datensätze herunterladen](#datensätze-herunterladen)
   - [Die virtuelle Umgebung installieren](#die-virtuelle-umgebung-installieren)
   - [Arbeiten mit Jupyter Notebooks](#arbeiten-mit-jupyter-notebooks)
   - [Weights & Biases](#weights--biases)
   - [Datenvorverarbeitung](#datenvorverarbeitung)
   - [Bounding Boxes](#bounding-boxes)
   - [TFRecords](#tfrecords)
   - [Die Vorverarbeitungspipeline](#die-vorverarbeitungspipeline)
   - [Trainieren des Modells](#trainieren-des-modells)
   - [Evaluation](#evaluation)
   - [Testkonzept](#testkonzept)
2. [PlayersDeeptector (B-Human Code)](#playersdeeptector)
   - [Übersicht](#übersicht)
   - [Wie man das CNN anwendet](#wie-man-das-cnn-anwendet)
   - [Links zum Thema CNN und ObjectDetection](#links-zum-thema-cnn-und-objectdetection)


# R2K Objekterkennung

## Voraussetzungen

**Untested unter Windows**

- Alle Pfadangaben beziehen sich auf den Repository Ordner R2K-ObjectDetection
- Die folgenden Terminal Befehle sind für UNIX-Systeme (macOS, Ubuntu)
- Die Tastenkombinationen beziehen sich auf Ubuntu

### Setup

Es wird empfohlen mit dem Editor Visual Studio Code zu arbeiten, denn es existiert ein vorgefertigter Workspace mit allen benötigten Einstellungen und Erweiterungen.

Der _Workspace_ wird automatisch beim Öffnen von _Visual Studio Code_ geladen, jedoch muss man die Erweiterungen manuell installieren. Dies geschieht links im Menü über den Reiter Extensions. Dort muss man unter dem Punkt Recommended die Auswahl Install Recommended bestätigen.

Bevor man mit dem Trainieren des Modells beginnen kann, muss man das Repository und einen Datensatz herunterladen.

#### Repository klonen

Das Klonen des Repository erfolgt mit dem Befehl:

```
git clone https://zwoogle3.informatik.hs-kl.de/rzwei_kickers/r2k-objectdetection.git
```

#### Datensätze herunterladen

Die von uns benutzten Datensätze sind in gezippter Form auf Dropbox hinterlegt.

URL: [Hier gehts zur Dropbox](https://drive.google.com/drive/folders/1ogdcPrEIAHTRSbThAFI2DiPNHOF2h869)

Nach dem Herunterladen muss man die Datensätze in den Ordner ```/data``` und kann sie dann entweder manuell entpacken oder man benutzt das Notebook ```/dataset_unpacking.ipynb```

Mit Hilfe des Notebooks ```/dataset_exploration.ipynb``` kann man Informationen über die
Datensätze gewinnen und Bilder visualisieren. Dokumentation dazu findet sich im Notebook selbst.

### Die virtuelle Umgebung installieren

Eine virtuelle Umgebung wird benötigt, um die verschiedenen Python Bibliotheken zu verwalten.
Welche Bibliotheken für das Projekt zu installieren sind, kann man der Datei ```/requirements.txt```
entnehmen.

Mit folgenden Befehlen kann man die virtuelle Umgebung mit samt aller benötigten Pakete installieren.

```
# Create virtual env
python3 -m venv env

# Install requirements
pip install -r requirements.txt
```

Die virtuelle Umgebung enthält den Kernel zum Ausführen der Jupyter Notebooks, deshalb muss man darauf achten, den Richtigen auszuwählen. Welcher Kernel gerade aktiv ist, sieht man ganz rechts in der oberen Leiste.

<img width="272" alt="Screenshot_2022-01-02_at_11 02 44" src="https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25354977/f16ac0a4-8533-41e8-91cc-d07309a99c02">

Oder alternativ mit der Tastenkombination ```ctrl + shift + P``` gefolgt von der Eingabe
Notebook: Select Kernel.

Seit kurzem bietet Visual Studio Code die Möglichkeit, Jupyter Notebook innerhalb des Editors auszuführen.

##### Das Evaluations-Tool installieren

In der Dropbox (Hier)[https://drive.google.com/drive/folders/1ogdcPrEIAHTRSbThAFI2DiPNHOF2h869]
liegt eine zip Datei mit dem Namen ```review_object_detection_metrics-main.zip```. Diese Datei muss heruntergeladen werden und im Ordner des Repository ```R2K-ObjectDetection``` ausgepackt und abgelegt werden.

Anschließend startet man den Terminal und aktiviert die virtuelle Umgebung mit dem Befehl:

```
source env/bin/activate
```

Nun muss man vom Terminal aus in den Ordner  ```review_object_detection_metrics-main.zip``` navigieren und kann dort die Installation starten. Dazu dienen folgende Befehle:

```
cd review_object_detection_metrics-main 

python3 setup.py install
``` 

Wenn die Installation erfolgreich abgelaufen ist, kann man den Ordner review_object_detection_metrics-main löschen. Das Package zur Evaluierung ist nun in der virtuellen Umgebung vorhanden.

### Arbeiten mit Jupyter Notebooks

Jupyter Notebooks sind webbasierte Dokumente, die abwechselnd Abschnitte (auch Zellen genannt) von Text und Code beinhalten können.

Mit der Tastenkombination ctrl + shift + P gefolgt von der Eingabe _Jupyter: Create new Jupyter Notebook_ kann man ein neues Notebook erstellen.

Befindet man sich in einem Notebook, zeigt Visual Studio Code in der Leiste am oberen Rand des Bildschirms die wichtigsten Funktionen an. Die folgende Abbildung zeigt diese: Eine Code Zelle hinzufügen, eine Text Zelle hinzufügen und mit der Auswahl _Run All_ kann man alle Zellen mit einem Klick ausführen.

<img width="266" alt="Screenshot_2022-01-02_at_16 21 05" src="https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25354977/b9ea5856-373a-4bd4-aca7-e566c1094e91">

An dieser Stelle besonders erwähnenswert ist, der _Variables Explorer_. Dieser lässt einen während der Laufzeit die Werte alle Variablen einsehen.

<img width="141" alt="Screenshot_2022-01-02_at_16 23 15" src="https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25354977/4e844138-7cd4-4789-bcea-4a2d7087f652">


Nützlich zum Debugging: Vorausgesetzt man hat eine Code Zelle ausgewählt, kann man diese mit der Taste ```F10``` Zeile für Zeile ausführen. 

### Weights & Biases

Weight & Biases (W&B) ist eine Plattform zum Tracken von Machine Learning Experimenten.
Dies setzt einen Account auf der Webseite [wandb.ai](www.wandb.ai) voraus. Der Account für private Anwender ist kostenlos. 

#### Einbinden in das Projekt

Zur Einbindung von W&B reichen die folgenden Code-Zeilen aus ```/training/_evaluation.ipynb} 
und ein Callback (Funktion die nach jeder Trainingsepoche aufgerufen wird in ```/directory/resources/util.py``` aus.

```
wandb.login()

# Send params to wandb
run = wandb.init(project='tj-object-detection',
                 config={
                    'number_of_images': dataset_info['number_of_images'],
                    'number_of_annotations': dataset_info['number_of_annotations'],
                    'number_of_train_samples': dataset_info['number_of_train_images'],
                    'number_of_test_samples': dataset_info['number_of_test_images'],
                    'batch_size': BATCH_SIZE,
                    'epochs': EPOCHS,
                    'learning_rate': LEARNING_RATE,
                    'early_stopping': True,
                    'image_size': IMAGE_SIZE,
                    'model_grid_shape': MODEL_GRID_SHAPE
                })
config = wandb.config

wandb.log(eval_results)
```

Hier die Einbindung Callback-Funktion in der Liste callbacks, welche in der train()-Funktion ```/directory/resources/util.py``` zu finden ist:


#### Die Webseite benutzen

Die Webseite ist in zwei Bereiche aufgeteilt. Ein Bereich ist die 
_Project Page_. Dort findet man eine Übersicht aller seiner Trainingsdurchläufe 
und kann diese miteinander vergleichen. Wählt man einen einzelnen Trainingsdurchlauf aus,
gelangt man auf die _Run Page_. Hier sieht man die _Loss-Kurve_ und die
Werte der Evaluation. 

Wählt man auf der _Run Page_ im Menü ganz links den Punkt *Files* aus,
findet man die gespeicherte Modell Datei (.h5). Diese Datei wird im Roboterprogramm
in den Ordner ```/Config/NeuralNets/Playersdeeptector``` abgelegt und die Endung der
Datei von .h5 auf .hdf5 umbenannt. Anschließend kann man das Modell im Modul PlayersDeeptector
laden und benutzen.

## Datenvorverarbeitung

Man benötigt eine Menge an Daten, um eine Objekterkennung zu implementieren. 
In unserem Falle sind diese Daten Bilder, welche aus der oberen Kamera des NAOs
stammen und eine Auflösung von 640x480 Pixel haben.
Im Rahmen des Vorverarbeitungsprozesses werden diese Bilder herunterskaliert und
die Farben werden Schwarz-Weiß umgewandelt.

Zu jedem Bild existiert eine Annotation in Form von Bounding Boxes, die jedes
Objekt auf dem Bild umranden.

<img width="298" alt="Screenshot_2022-01-02_at_16 33 00" src="https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25354977/b1e5e91f-029a-4f0f-ab6e-f2e76fae14cd">

Im Folgenden wird erklärt, wie man mit Bounding Boxes arbeitet, 
gefolgt von einer Erläuterung der gesamten Vorverarbeitungspipeline.

### Bounding Boxes

Wie bereits beschrieben, sind Bounding Boxes viereckige Boxen, die Objekte umranden.
Die Koordinaten der Box werden in der Literatur in verschiedenen Formaten angegeben, 
sodass schnell Verwirrung entstehen kann.

Es gilt zunächst zwei Hauptkonventionen zu unterscheiden:

- Die Angabe von zwei Punkten (oben links, unten rechts)
- Die Angabe eines Punktes (Mittelpunkt) mit Höhe und Breite der Box

Folgende Grafik zeigt die genannten Punkte:

<img width="320" alt="Screenshot_2022-01-02_at_16 35 40" src="https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25354977/d54d0f9d-aa8f-4d13-a864-f1f210e7c846">

Zum Umrechnen gelten folgende Formeln:

- cx = (xmin + xmax) * 0.5
- cy = (ymin + ymax) * 0.5
- width = xmax - x_min
- height = ymax - ymin

In manchen Formaten sind die Koordinaten der Punkte normalisiert (durch Breite und Höhe 
des Bildes geteilt). Dies muss man beim Umrechnen zusätzlich beachten.

Außer den Koordinaten einer Bounding Box beinhaltet eine Annotation ebenfalls eine 
_class_id_, welche die Art des Objektes angibt. Die Ziffer Eins steht für 
Roboter und Zwei für den Ball


### TFRecords 

TFRecords sind ein spezielles Datei-Format von Tensorflow. Es dient dazu, Bilder und
ihre Annotationen als Sequenz von Binärzahlen zu speichern. Dadurch wird das Laden und
Bearbeiten der Daten effizienter.

#### TFRecords schreiben

Zum Schreiben muss man die Bilder und Annotationen zunächst konvertieren. Dazu existieren
vorgefertigte Funktionen, die direkt aus der Keras Anleitung übernommen wurden. 
URL: [Link](https://keras.io/examples/keras_recipes/creating_tfrecords/)

Diese Funktionen kann man in der Datei ```/resources/tfrecords_util.py``` finden.

Die create\_example() Funktion erstellt aus den konvertierten Werten ein 
TFExample, welches letztendlich in ein TFRecords umgewandelt wird.

Dazu dient folgender Code Ausschnitt aus ```/data_preprocessing.ipynb```.
Bevor die TFRecords geschrieben werden, werden die Bilder auf eine Größe von 160x120 Pixel
verkleinert und die Farbe in Graufstufe umgewandelt.

```
   with tf.io.TFRecordWriter(
        tfrecords_dir + "/file_%.2i-%i.tfrec" % (tfrec_num, len(samples))
    ) as writer:
        for i, sample in enumerate(samples):
            image_path = sample[0]
            
            with tf.io.gfile.GFile(os.path.normpath(image_path), 'rb') as file:
                encoded_png = file.read()
            
            encoded_png_io = io.BytesIO(encoded_png)
            image = Image.open(encoded_png_io)
            
            image = image.convert('L')
            resized_image = image.resize(params.dataset.image.size)
    
            imb_byte_arr = io.BytesIO()
            resized_image.save(imb_byte_arr, format='PNG')
            
            resized_encoded_image : bytes = imb_byte_arr.getvalue()
    
            example = create_example(resized_encoded_image, sample)
            writer.write(example.SerializeToString())
    
            progbar.update(i+1)
```

Es werden immer 1024 Bilder in einen TFRecord geschrieben, solange bis alle Bilder
verarbeitet wurden. Der letzte TFRecord enthält meist einen Restwert, da die Gesamtzahl
der Bilder nicht durch 1024 teilbar ist.

#### TFRecords lesen und visualisieren

Zum Lesen müssen die TFRecords geparsed werden. Dafür existiert die Funktion
parse_tfrecord(), zu finden in ```/resources/tfrecords\_util.py```.
Der folgende Code Ausschnitt dient zum Visualisieren der ersten zehn Bilder aus einem
TFRecord Datensatz

```
dataset = tf.data.TFRecordDataset('data/new_tfrecords/file_00-1024.tfrec')
dataset = dataset.map(parse_tfrecord_fn, num_parallel_calls=tf.data.experimental.AUTOTUNE)
dataset = dataset.map(lambda x,y: (x, preprocess_true_boxes(y, MODEL_GRID_SHAPE))).batch(1)

for img, lbl in dataset.take(10):
    
    true_bboxes = postprocess_dataset_labels(lbl, IMAGE_SIZE)
    ax = plot_image_with_grid(tf.squeeze(img), IMAGE_SIZE, MODEL_GRID_SHAPE)
    plot_bbox_list(ax, true_bboxes)
```

Die Funktionen preprocess_true_boxes() und postprocess_true_boxes()
im Code genauer erklärt. Die Funktion preprocess_true_boxes() zusätzlich in Abschnitt über das Laden von Datensätzen

### Die Vorverarbeitungspipeline

Die Pipeline besteht aus:

- Einlesen der einzelnen Annotationen
- Erstellen einer \textit{csv}-Datei mit den gesamten Annotationen eines Datensatzes
- Aufteilen der Daten in Trainingset und Testset
- Schreiben von TFRecords

Die Annotationen liegen meist in Form von csv oder txt Dateien vor.

<img width="238" alt="Screenshot_2022-01-02_at_16 47 18" src="https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25354977/b1f1192d-9d92-4b39-b289-8674f0177273">


In der Tabelle kann man erkennen, dass jedes Objekt eine Zeile darstellt.
Das bedeutet, hat ein Bild mehrere Objekte, so gibt es mehrere Zeilen in der \textit{csv}-Datei.
Im Notebook \directory{/data\_preprocessing.ipynb} ist das Einlesen und Erstellen der \textit{csv}-Dateien
für den J-Net und den ImageTagger Datensatz dargestellt und wird hier an der Stelle nicht weiter erläutert. 

Wichtig ist allerdings die nachfolgende Stelle im Notebook:

```
jnet_csv = pd.read_csv('data/all_JNet_annotations.csv', index_col=0).fillna(0)
imageTagger_csv = pd.read_csv('data/all_ImageTagger_annotations.csv', index_col=0).fillna(0)
augmented_csv = pd.read_csv('data/all_Augmented_images.csv', index_col=0).fillna(0)

annotations_csv = pd.DataFrame()
annotations_csv = annotations_csv.append([imageTagger_csv, jnet_csv, augmented_csv])
```

Anschließend müssen die Annotationen eines Bildes gruppiert werden. Dadurch hat jedes Bild
genau eine Zeile in der csv Datei. Nun wird die Datei per Zufallsprinzip durcheinander
gewürfelt und daraufhin kann die Menge an Trainigs- und Testbilder bestimmt werden. Dies geschieht im 
Verhältnis 80 zu 20. Also 80% Trainingsdaten und 20% Testdaten.

Zum Schluss werden die TFRecords geschrieben, wie bereits im Abschnitt _TFRecords schreiben_ dargestellt.


-------------------------
## Trainieren des Modells

Nachdem man die TFRecords erstellt hat, kann man mit dem Trainieren des Modells
beginnen. Dazu müssen folgende Schritte vollzogen werden:

- Die TFRecords müssen geladen und vorbereitet werden
- Das Modell muss definiert und kompiliert werden
- Hyperparameter sollten überprüft werden
- Die Datensätze und das Modell werden der Funktion fit() übergeben

### Laden der Datensätze

Folgend dargestellt ist der Code zum Laden und Vorbereiten eines TFRecord Datensatzes.

```
    def get_dataset(tfrecord_path, batch_size, shuffle=True, data_augmentation=False):
    dataset = (
        tf.data.TFRecordDataset(tfrecord_path, num_parallel_reads=AUTOTUNE)
        .map(parse_tfrecord, num_parallel_calls=AUTOTUNE)
        .map(lambda x,y: (x, preprocess_true_boxes(y, params.model.grid.shape)))
        .batch(batch_size, drop_remainder=True)
        .prefetch(buffer_size=AUTOTUNE)
    )
    if shuffle:
        dataset = dataset.shuffle(buffer_size=512)
    
    return dataset
```

Wie man sieht, werden die TFRecords zunächst geladen und parsed. Anschließend wird die Funktion
preprocess_true_boxes auf den gesamten Datensatz angewandt. Diese Funktion erstellt einen
Tensor (Erklärung dazu im Notebook findet sich im Notebook ```/directory/training_evaluation.ipynb``` mit den Ground-Thruth Daten (den wahren Daten, der Wahrheit). Die Funktion preprocess_true_boxes ist in der Datei ```/resources/util.py``` ausführlich erklärt.

### Modell definieren und kompilieren

Die Definition des Modells geschieht in der Datei ```/model/model.py```, genauer in
der Funktion MultiNaoModell.

```
    def MultiNaoModel(img_size, layer_list):
    '''
    Input: Image ((img_size), 1) -> (160, 120, 1)
    Output: Feature Map -> Tensor shape (1, 8, 10, 2, 5)
    '''
    
    # Input layer
    input_image = Input(shape=(*img_size, 1))
    
    # Feature module + Scale module
    x = FeatureExtractor(input_image, layer_list)

    # Head of the model
    output = Conv2D(filters=(5 * 2), kernel_size=(1, 1), strides=(1,1), padding='same')(x)

    # Define input and output layer of model
    model = Model(inputs=input_image, outputs=output)

    return model
```

*Input* ist ein Bild der Größe 160x120x1. Die Eins am Ende steht für den Farbwert.
Ein Bild mit Farben hat den Wert Drei (Drei Farbkänale).

*Output* ist ein Tensor mit den Dimensionen 10x8x2x5. Die 10x8 stehen für das Grid (s. Abb. 6),
in welches das Bild eingeteilt wird. Die 2x5 für die beiden Anchor Boxes. Die Box an Index 0
steht für einen Roboter und die Box an Index 1 für den Ball. Das bedeutet, die Klasse des Objektes
wird nicht mehr explizit geschätzt, sondern kann am Index der beiden Anchor Boxes abgelesen werden.
Eine Vorhersage enthält immer fünf Werte:

```
Vorhersage = (xmin, ymin, xmax, ymax, confidence)
```

Für jede Zelle dieses Grids gibt das Model eine Vorhersage ab, ob und wo sich dort ein Objekt
befindet. Diese Vorhersage enthält die Koordinaten der Bounding Box und die Confidence,
eine Aussage über die Wahrscheinlichkeit der Vorhersage.

<img width="252" alt="Screenshot_2022-01-02_at_17 06 19" src="https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25354977/4e112611-dd69-43f1-97b2-1e9c86517620">


Im Programmcode werden die Vorhersagen anhand des Confidence Wertes gefiltert. Konkret bedeutet das, dass eine Vorhersage nur als Objekt wahrgenommen wird, wenn der Confidence Wert über
60 Prozent liegt. Die 60 Prozent Grenze ist nicht fest vorgegeben und kann verändert werden.
Nimmt man kleinere Werte, so steigert sich die Zahl der falsch positiven Vorhersagen.

### Die Loss Funktion

Während des Trainingsprozesses gibt die Loss-Funktion an, wie gut das Modell 
bereits an die Daten angepasst ist. In Abbildung 7 sieht man den typischen
Verlauf eines Trainingsdurchgangs. Anfangs ist der Wert für das Loss sehr hoch
und mit der Zeit nimmt dieser Wert ab.

Der Code zur Funktion findet sich in ```/model/model.py```. Im Grunde wird hier
Ground-Truth mit dem Output des Modells vergleichen und ein Fehlerwert berechnet.
Dies geschieht nach den Formeln:

<img width="290" alt="Screenshot_2022-01-02_at_17 09 09" src="https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25354977/f2dffdba-0781-4ace-98d8-cf46ffc5d300">


Mit der Formel 2.6 wird der Fehler der Lokalisation berechnet und mit Formel 2.7
der Fehler über die Größe der Bounding Box. 

Ebenso wird der Fehler der Klassifikation berechnet. Hier wird allerdings eine andere
Formel als der quadratische Fehler zur Berechnung benutzt. 

```
fl = 
SigmoidFocalCrossEntropy(reduction=tf.keras.losses.Reduction.NONE)

conf_loss = fl(conf_true, conf_pred)
conf_loss_sum = tf.reduce_sum(conf_loss) 
```

Wie man in sieht, benutzen wir ein Funktion mit dem Namen SigmoidFocalCrossEntropy.
Diese Loss-Funktion wurde speziell für Objekterkennung mit Datensätze, in denen eine Klasse unterrepräsentiert ist. In unseren Daten sind mehr Roboter als Bälle. In Zahlen ausgedrückt bedeutet das, auf insgesamt 28,781 Bildern sind 57,806 Roboter und 12,433 Bälle (ImageTagger + J-Net + Data Augmentation) annotiert.

### Hyperparamter überprüfen

Die Hyperparameter werden in der Datei \directory{/params.yaml} festgelegt.
Dort kann man die Größe der Bilder, das Verhältnis von Trainigs- und Testdaten festlegen und
darüber hinaus die für das Training wichtigsten Parameter setzen. Diese sind:

- Batch Size
- Epochs
- Early Stopping
- Learning Rate

Der Trainingsprozess des Modells geschieht in vielen Iterationen. Die \textit{Batch\_Size}
gibt an, wie viele Bilder dem Modell pro Iteration gezeigt werden.
Innerhalb einer \textit{Epoche} werden dem Modell alle Bilder aus den Trainingsdaten 
genau einmal gezeigt.
Wenn \textit{Early\_Stopping} den Wert True hat, so wird der Trainingsprozess unter Umständen
früher gestoppt. Genau dann, wenn bei mehreren aufeinanderfolgenden Epochen kein
signifikanter Unterschied im \textit{Loss} auftritt.
Die \textit{Learning\_Rate} gibt an, wie groß die Schritte beim Optimieren sind. Wenn die 
Schritte zu klein sind, so kann der Trainingsprozess unter Umständen viel zu lange dauern
und sind die Schritte zu groß, so kann es sein, dass das gesuchte Ziel nie erreicht wird,
da man über das Ziel hinausgeschossen ist.


#### Oft genutzte Einstellungen

- Batch Size: 8
- Epochs: 300
- Early Stopping: True
- Learning Rate: 0.01
- Test Split: 0.2
- Model Layers: ```[[1, 16], [2, 24], [3, 24], [4, 24], [4, 24]]```
- Grid Width: 10
- Grid Height: 8
- Image Width: 160
- Image Height: 120



### Anchor Boxes

Anchor Boxes können als Schablone für Objekte verstanden werden und dienen zum Einen der
schnelleren Schätzung von Bounding Boxen und zum Anderen kann das Modell mit Hilfe von Anchor Boxen mehrere Objekte pro Zelle finden. Im Code werden Anchor Boxes wie folgt definiert:

```
yolo_anchors = np.array([(0.1499, 0.3052), (0.0563, 0.0748)], np.float32)
```

Wir verwenden zwei Anchor Boxes, eine für Roboter und eine für den Ball.
Die beiden Werte der Box stehen für Höhe und Breite der Box. Das bedeutet die erste
Anchor Box hat eine Breite von 0.1499f und eine Höhe von 0.3052f und repräsentiert
einen Roboter. Die Werte der Anchor Boxes basieren auf dem Mittelwert der Höhe und Breite aller Boxen des jeweiligen Objektes. Ihre Berechnung findet sich im Notebook 
```/data_preprocessing.ipynb```.

Benutzt werden die Anchor Boxes in der Funktion ``activate_feature_map()```. Wie man sieht
ist die vorgesagte Höhe und Breite des Modells in wirklich ein Skalierungsfaktor für die
Anchor Boxes.

```
def activate_feature_map(feats, anchors):
    # Reshape the output tensor so that it matches feature map
    feats = tf.reshape(feats, [-1, 8, 10, 2, 5])

    # Confidence of prediction
    conf = tf.sigmoid(feats[..., 4:5])

    # Center of the box, relative to grid cell
    xy = tf.sigmoid(feats[..., 0:2])

    # width and height
    wh = tf.maximum(feats[..., 2:4], 0.0) * anchors

    return xy, wh, conf
```

**Wichtig**: Im PlayersDeeptector werden die Anchor Boxes im Konstruktor definiert. Das bedeutet, hier müssen die gleichen nchor Boxes angegeben werden, wie im Python Code zum Trainieren des Modells benutzt wurden.

### Overfitting vermeiden

Als \textit{Overfitting} bezeichnet man den Zeitpunkt, an dem das Modell in den Trainingsdaten
Merkmale gelernt hat, die in den Testdaten nicht vorkommen. Daraufhin sinkt das \textit{Loss}
für die Trainingsdaten weiter, während es für die Testdaten steigt. Dieser Punkt ist in einem
Machine Learning Projekt unvermeidbar.


<img width="359" alt="Screenshot_2022-01-02_at_17 16 36" src="https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25354977/837cc477-5d7f-45f9-af05-6b104221c7cb">


Wie man in Abbildung \ref{fig:overfitting} erkennen kann, tritt der Punkt des \textit{Overfitting}
in Epoche 32 auf. Ab diesem Zeitpunkt sinkt das \textit{Loss} für die Trainingsdaten
deutlich (blaue Kurve), während es für die Testdaten (orange Kurve) ansteigt. 

Es gibt drei Optimierungsmöglichkeiten, um Overfittung zu vermeiden.

- Mehr Daten benutzen
- Die Anzahl der Parameter im Modell reduzieren (Modell kleiner machen)
- Regularisierung benutzen

<img width="302" alt="Screenshot_2022-01-02_at_17 18 06" src="https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25354977/1c7fa74e-c3f2-41c8-8695-bd437c164540">

Abbildung 8 zeigt den Einfluss von Data Augmentation und der Verkleinerung des Modells. Wie man sieht, haben beide Techniken zusammen angewendet den größten Effekt.Von ursprünglich 24,000 Bildern, wurde die Anzahl durch Data Augmentation um 20% (5000 Bilder) erhöht. Der Zeitpunkt des Overfitting verlagert sich bei diesem Modell um ungefähr 16 Epochen nach hinten.

<img width="297" alt="Screenshot_2022-01-02_at_17 19 12" src="https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25354977/f7130d11-c273-45c0-8bc5-f77d4cd802e7">

Wie man sieht, hat eine Verkleinerung um 35 % des Modells nur einen kleinen Effekt 
auf die mAP.

------------
## Evaluation

Um die Vergleichbarkeit von Modellen für die Objekterkennung zu gewährleisten, ist es nötig, eine Metrik zu haben, welche die Güte eines einzelnen Modells beschreibt.
Das Training erfolgt mit dem Trainingsdatensatz. Um die Qualität des trainierten Modells zu validieren, wird es auf den Testdatensatz angewand, welcher Daten enthält, die das Modell zuvor nicht gesehen hat.

### Intersection over Union (IOU)

Um zu messen, ob eine Objekterkennung des Modells erfolgreich ist, wird die Metrik
Intersection over Union (IoU) genutzt. Sie gibt die Überlappung der vorhergesagten 
Box mit der Ground-Truth Box an.

<img width="299" alt="Screenshot_2022-01-02_at_17 39 01" src="https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25354977/05238772-0ecf-4540-8e77-d444fd94b252">


Abbildung 9 zeigt die IoU zwischen einer Ground-Truth Box in Grün
und einer vorhergesagten Box in Rot.
Das Ergebnis ist ein Wert zwischen 0 und 1. Je höher der Wert, desto höher die Überlappung
der beiden Boxen.

### Precision und Recall

Mit Hilfe der IoU lassen sich Objekterkennung nun in die folgenden Kategorien einteilen:

- **True Positive (TP)**: IoU > bestimmter Schwellwert
- **False Positive (FP)**: IoU < bestimmter Schwellwert

Darüber hinaus existieren noch die weiteren Fälle:

- **False Negative (FN)**: Eine Ground-Truth Box, die garnicht entdeckt wurde.
- **True Negative (TN)**: Ist nicht relevant. Betrachtet die erfolgreiche Vorhersage einer nicht existenten Ground-Truth Box.

Daraus folgt als Definition für Precision und Recall:


<img width="316" alt="Screenshot_2022-01-02_at_17 42 51" src="https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25354977/70d69622-564f-4595-9a51-3753f5747cba">


Eine hohe Precision deutet darauf hin, dass viele Vorhersagen korrekt getroffen wurden.
Ein hoher Recall Wert impliziert, dass die meisten Objekte gefunden wurden. Der Zusammenhang 
der beiden Werten lässt in einer Precision-Recall Kurve visuell zeigen.

<img width="263" alt="Screenshot_2022-01-02_at_17 44 00" src="https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25354977/5d7a2ac0-d7cc-4985-ab97-1002b7b2c991">


Am Anfang ist die Precision hoch, da noch wenige fehlerhafte Erkennungen vorliegen (niedrige FP). Viele Objekte wurden jedoch noch nicht erkannt (hohe FN), was zu einem niedrigem Recall
führt. Mit zunehmender Betrachtung weiterer Vorhersagen steigt der Recall, da mehr und mehr Objekte erkannt werden. Allerdings treten auch mehr Fehler auf, was zu einer Verringerung der Precision führt.

Eine Objekterkennung gilt als gut, wenn sie mit steigendem Recall trotzdem einen hohen Precision
Wert aufweisen kann. Dies bedeutet, dass ein großer Teil der Objekte erkannt wurde, ohne viele fehlerhafte Vorhersagen zu getätigt zu haben. 

### Mean Average Precision mAP

Durch die gezeigte Precision}-Recall Kurve lassen sich verschiedene Testergebnisse miteinander
vergleichen. Anstatt die Graphen zu vergleichen leitet man einen einzelnen numerischen Wert vom 
Verlauf des Graphen ab. Die durchschnittliche Precision über alle Recall Werte zwischen 0
und 1 kann als Indikator genutzt werden und entspricht der Fläche unter der Precision-Recall Kurve. Diesen Indikator nennt man Average Precision (AP).

Hat man nun eine Objekterkennung mit mehreren Klassen so nennt man die AP über alle Klassen hinweg, die Mean Average Precision.

### Implementierung im Code

Die Evaluation findet sich im Notebook ```/training_evaluation.ipynb```.
Zunächst muss der Testdatensatz erneut geladen werden und die Ground-Truth Annotations
müssen mit der Funktion postprocess_model_output() vorbereitet werden.

**Hier wichtig**: Die Batch_Size muss den Wert eins haben und der Parameter shuffle muss False sein.

```
# Get ground-truth annotatios
val_dataset = get_dataset(val_files, batch_size=1, shuffle=False)

annotations = get_dataset(val_files, batch_size=1, shuffle=False)
                            .map(lambda x,y: postprocess_dataset_labels(y, IMAGE_SIZE))
```

Anschließend werden die Anchor Boxen definiert, das Modell geladen und die \textit{predict} Funktion 
aufgerufen.

```
# Define anchors
yolo_anchors = np.array([(0.1499, 0.3052), (0.0563, 0.0748)], np.float32)

# Load model
model = tf.keras.models.load_model(MODEL_PATH, custom_objects={'loss': multi_nao_loss(yolo_anchors)})

# Make predictions on testset
predictions = model.predict(val_dataset)
```

Nachdem man nun die vorhergesagten und die Ground-Truth Boxen hat, müssen diese zunächst
formatiert werden und können dann zur Berechnung der mAP genutzt werden.

```
# Get ground truth and predicted boxes list
true_bboxes_list, pred_bboxes_list = format_predictions(annotations, predictions, nr_imgs=dataset_info['number_of_test_images'])

# Calculate mAP
eval_results = get_evaluation_summary(true_bboxes_list, pred_bboxes_list, ious, area_ranges)
```

Innerhalt der Funktion get_evaluation_summaray() wird das Python Package Coco zur Berechnung der
mAP benutzt. Diese Funktion liefert ein Python Dictionary, in dem die Ergebnisse der Berechnung 
enthalten sind. Das Dictionary kann direkt an W&B geloggt werden und wird auf der Run Page
des Trainingslauf angezeigt. Auf der Project Page können mehrere Durchläufe miteinander verglichen werden.


### Durchlaufzeit des Modells im Roboter messen

Mit Durchlaufzeit ist die Zeit gemeint, die das Modell benötigt um die Prediction für ein Bild zu berechnen. Das Roboter Programm läuft mit 30 Frames pro Sekunde, was bedeutet, für ein Frame sollte das Modell nicht länger als 33,3 ms Zeit benötigen. Da aber das Modell nicht das einzige Modul im Roboter ist, muss die tatsächliche Zeit viel niedriger sein. 

Um die Zeit zu messen, kann man das STOPWATCH Makro von B-Human benutzen. Im Playersperceptor sieht das dann so aus:

```
STOPWATCH("PlayersDeeptector:apply") rzweiConvModel.apply();`
```

Um sich die Zeiten im Simulator anzeigen zu lassen, muss man in der Konsole ```dr timing``` eingeben. Nun sollte es im Scene View meist ganz unten den Menüpunkt timing geben.

-------------
## Testkonzept

*Wichtig*: Für das Testen im Simulator oder der Schwankhalle ist es wichtig, die folgenden 
Zeilen in die .con Datei der ausgewählten Szene zu schreiben. Dadurch werden im Kamerabild des Roboter nicht die nachverarbeiteten Boxen angezeigt, sondern die unverarbeitete Ausgabe des Modells samt Confidence Wert, welcher für die Vergleichbarkeit der Tests wichtig ist.

```
mr PredictedLabelImage PlayersDeeptector Upper

vid upper representation:PredictedLabelImage:annotations
vid upper representation:PredictedLabelImage:info
```

Ebenso muss entweder in der ImageViews.con oder JPEGImageViews.con (eine von beiden wird
geladen) die folgenden Code Zeilen auskommentiert werden. Diese stehen für die nachverarbeiteten Boxen.

```
vid all representation:BallPercept:image
vid all representation:ObstaclesImagePercept:image
vid all representation:ObstaclesFieldPercept:image
```
### Testen im Simulator

Für das Testen eines neuen Modells, steht die Scene Test_R2K_ObjectDetection.ros2 zur Verfügung. Diese kann mit Start des Simulators geladen werden und enthält drei Roboter, sowie einen Ball. Dabei ist ein Roboter in Nahdistanz und ein Roboter (der Torhüter) in weiter Entfernung aufgestellt. Natürlich ist es möglich, die Positionen der Roboter und des Balls zu verändern.

In der Szene kann man über den Parameter View mit dem Parameter für die Confidence des 
Modells experimentieren.

Im Modul PlayersDeeptector wird in Zeile 40 angegeben, welches Modell geladen werden soll.


### Testen in der Schwankhalle

URL zur Testtabelle: 
[Link](https://docs.google.com/spreadsheets/d/1Jj9uXdouipOA4lZXFFKZkjE7YxelDZiYlfyUukl1tCI/edit#gid=635210703)

Das Testkonzept in der Schwankhalle prüft auf die Kategorien:

- Distanz
- Orientierung 
- Hintergrund
- Beleuchtung 

Ein Test muss immer nach dem Schema der Testtabelle geplant und durchgeführt werden.
Dazu einfach die Testtabelle um eine neue Zeile erweitern und in jeder Spalte das Passende eintragen.

In der Kategorie Distanz sind besonders die Bereiche von 0 cm bis zu einer Entfernung von
1,5 m interessant. Eine mittlere Distanz, also den Bereich von 1,5 m bis 3 m zu testen, bringt wenig
Erkenntnisse, da die meisten Trainingsdaten aus diesem Bereich stammen, sollte hier die Erkennung
gut funktionieren. Bei weiter entfernten Distanzen nimmt die Erkennungsleistung ab, was natürlich logisch ist
und auf die beschränkte Sichtweite des Roboters zurückzuführen ist.

In der Kategorie Orientierung ist die frontale Ansicht, also ein Winkel von 0 Grad, ebenfalls keine
Herausforderung für die Objekterkennung dar. Interessant sind hier die Winkel zwischen 45 Grad und 135 Grad,
sowie die Rückansicht (180 Grad).

In der Kategorie Beleuchtung kann man mit den Lampen verschiedene Situationen, wie beispielsweise Schlaglicht
oder wenig Licht, simulieren. Die Ergebnisse des ersten Live-Tests vom 26.11.2021 zeigen keinen großen 
Einfluss verschiedener Beleuchtungssituationen auf die Erkennungsleistung.

Bei der Kategorie Hintergrund stellen kontrastreiche Hintergründe auch keine Herausforderung dar. 
Hier sind alle Merkmale eines Roboters leicht zu erkennen. Ein gleichfarbiger Hintergrund ist ein 
großes Problem. Dies zeigte auch der erste Live-Test.

Um die Reproduzierbarkeit der Tests zu gewährleisten ist es wichtig, von beiden Repositories
(R2K-Objectdetection und r2k_robocup) den Branch und Commit anzugeben, sowie möglicherweise auch ein Tag. Zusätzlich kann während des Tests ein Log erstellt werden und anschließend als gezippter Datensatz auf der Dropbox hinterlegt werden. Der Dropbox Link kann daraufhin in der Testtabelle ergänzt werden.


# PlayersDeeptector (B-Human Code)

Der PlayersDeeptector ist ein Modul, welches mit Hilfe eines Convolutional Neural Network Roboter im Kamerabild der oberen Kamera lokalisiert.

Unser CNN kann multiple Objekte erkennen. 
In der Szene Test_R2K_ObjectDetection.con kann man das CNN testen.
Der aktuelle Stand (17.8) kann momentan nur Roboter erkennen.

Der aktuelle **PlayersDeeptector** kann nur Roboter erkennen. Der Output des CNN wird noch nicht auf Ball überprüft. Der **BallPerceptor** von B-Human ist noch aktiv.

Im Branch eperimental-objectdetection ist eine Version mit Anchor Boxes, die aber noch nicht so gut funktioniert.

---

## Übersicht

![Screenshot_from_2021-07-31_15-38-41](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25354977/d579f487-04b7-436b-9590-25827e402888)


---
Note: Zur Übersichtlichkeit wurden viele Representations weggelassen.

**Thumbnail** -> Das Bild was dem CNN letztlich übergen wird ist nur der Y-Channel des Thumbnails (Grayscaled Bild). Auflösung ist 160x120 Pixel.

**ObstaclesImagePercept** -> Die gefundenen Roboter in Bildkoordinaten. Hier auch ohne Lower End.

**ObstaclesFieldPercept** -> Die gefundenen Roboter in relativen Feldkoordinaten. Nur Roboter mit gefundenem Lower End.

**ObstaclesPerceptorData** -> Wenn in der oberen Kamera Roboter gefunden wurden, wird dies mit dieser Representation an die untere Kamera übermittelt und dort dann nach dem Lower End gesucht.

**PredictedLabelImage** -> Zum Visualisieren der BBoxen.

---

## Wie man das CNN anwendet

In PlayersDeeptector.h wird es deklariert.

```
std::unique_ptr<NeuralNetwork::Model> rzweiModel;
NeuralNetwork::CompiledNN rzweiConvModel;
```

### Model kompilieren

Dann wird im Konstruktur des PlayersDeeptector das Model geladen und kompiliert.

```
PlayersDeeptector::PlayersDeeptector()
{
  NeuralNetwork::CompilationSettings settings;
  settings.useExpApproxInSigmoid = false;
  settings.useExpApproxInTanh = false;
  
  // R-ZWEI code
  rzweiModel = std::make_unique<NeuralNetwork::Model>("NeuralNets/PlayersDeeptector/r2k_players_deeptector.hdf5");
  
  // Optionally, indicate which input tensors should be converted from unsigned chars to floats in the beginning.
  rzweiModel->setInputUInt8(0);

  rzweiConvModel.compile(*rzweiModel, settings);
  
  ASSERT(rzweiConvModel.numOfInputs() == 1); // Input is one grayscale image 160x120x1
  ASSERT(rzweiConvModel.input(0).rank() == 3);
  ASSERT(rzweiConvModel.input(0).dims(2) == 1); // because of grayscale, normally 3 rgb channels

  // This for Normalizing contrast and it seems to have a negative impact this is why it is not used in the moment
  //patchSize(0) = rzweiConvModel.input(0).dims(1); // width
	//patchSize(1) = rzweiConvModel.input(0).dims(0); // height

  ASSERT(rzweiConvModel.numOfOutputs() == 1); // Output is a tensor with volume 10x8x5 (for more info see wiki)
  ASSERT(rzweiConvModel.output(0).rank() == 3);
  ASSERT(rzweiConvModel.output(0).dims(2) == 5); // this is the feature vector containing x,y,width,height and confidence
  // End R-ZWEI code
}
```
 
Die Zeile ```rzweiModel->setInputUInt8(0);``` gibt an, dass der Input Tensor mit dem Index 0 als Tensor von unsigned char interpretiert werden soll.

Mit ```rzweiConvModel.compile(*rzweiModel, settings);``` wird das Model kompiliert.

### Struktur des Input

``` 
ASSERT(rzweiConvModel.numOfInputs() == 1);
ASSERT(rzweiConvModel.input(0).rank() == 3);
ASSERT(rzweiConvModel.input(0).dims(2) == 1);
```
Der Input fürs CNN ist genau ein Bild, welches immer 3 Dimensionen hat (Width * Height * Farbkanal). Wir benutzen ein Grayscaled Bild, welches nur den Y-Farbkanal hat und deswegen ist die 3. Dimension (dims(2)) = 1.


### Den Input an das Model übergeben

Die eigentliche Anwendung des CNN findet in der Methode ```void PlayersDeeptector::update(ObstaclesFieldPercept& theObstaclesFieldPercept)``` statt.

```
if(theCameraInfo.camera == CameraInfo::upper)
  {
    LabelImage labelImage;
    if(!rzweiConvModel.valid() || !theFieldBoundary.isValid || theThumbnail.imageY.height * theThumbnail.imageY.width == 0)
      return;
    memcpy(reinterpret_cast<unsigned char*>(rzweiConvModel.input(0).data()), theThumbnail.imageY[0], theThumbnail.imageY.width * theThumbnail.imageY.height * sizeof(unsigned char));
    //PatchUtilities::normalizeContrast<unsigned char>(reinterpret_cast<unsigned char*>(rzweiConvModel.input(0).data()), patchSize, 0.02f);
```

### Das CNN schätzen lassen

Dies geschieht mit dem Aufruf der apply() Funktion.

```
rzweiConvModel.apply();
```

### Struktur des Output

```
  ASSERT(rzweiConvModel.numOfOutputs() == 1); // Output is a tensor with volume 10x8x5
  ASSERT(rzweiConvModel.output(0).rank() == 3);
  ASSERT(rzweiConvModel.output(0).dims(2) == 5); // this is the feature vector containing x,y,width,height and confidence
```

Der Output ist ein Tensor mit den Dimensionen 10 * 8 * 5. Wie in folgender Grafik sehen kann (made by David).
 
![Screenshot_from_2021-08-16_19-12-12](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25354977/97f9848d-50bb-4bb3-b9e3-e4ef31543d4a)

Die 3. Dimension ist ein Feature Vektor der Länge 5 (Für jede Zelle des Rasters wird ein Feature Vektor geschätzt).

![Screenshot_from_2021-08-16_19-12-29](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25354977/4a51885b-7199-42b5-a2d8-d82ba95e86ae)


Der Feature Vektor enthält folgendes:

-> index[0] = X-Koordinate des Mittelpunktes der BBox

-> index[1] = Y-Koordinate des Mittelpunktes der BBox

-> index[2] = Width der BBox

-> index[3] = Height der BBox

-> index[4] = Confidence für ein gefundenes Objekt (wenn Schwellwert überschritten, dann wird BBox weiterverarbeitet)


### Den Output auslesen

Man hat nun also den 10x8x5 Tensor und looped mit einer verschachtelten for-Schleife in x-, sowie y-Richtung.

```
for(unsigned y = 0; y < rzweiConvModel.output(0).dims(0) ; y++)
      for(unsigned x = 0; x < rzweiConvModel.output(0).dims(1); x++)
      {

```

Als nächstes wird der Feature Vektor einer jeden Zelle des Rasters in eine brauchbare Datenstruktur gemapped werden. Hier eine Matrix (1row/5columns).

```
// Map feature vector into matrix 1x5
Eigen::Map<Eigen::Matrix<float, 1, 5, Eigen::RowMajor>> pred(rzweiConvModel.output(0).data() + (y * rzweiConvModel.output(0).dims(1) + x) * 5);

```

Die Matrix pred enthält nun den Feature Vector wie oben beschrieben.

Als nächstes muss man Aktivierungsfunktionen anwenden. In unserem Fall die Sigmoid Funktion.

```
pred(0) = 1.f / (1.f + expf(pred(0) * -1.f));
pred(1) = 1.f / (1.f + expf(pred(1) * -1.f));
pred(4) = 1.f / (1.f + expf(pred(4) * -1.f));
```

 
### Verarbeitung des CNN Outputs

#### Transformieren der lokalen Koordinaten

Die Werte des Feature Vektors, die wir innerhalb von pred gespeichert haben, müssen nun verarbeitet werden, denn jeder Feature Vektor ist auf eine Zelle des Rasters normalisiert.

Man muss diese lokalen Koordinaten in globale Pixelkoordinaten transformieren.

Dies geschieht mit der Formel:

![Screenshot_from_2021-08-17_08-52-25](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25354977/afe8e958-2dbf-48cb-9fa5-2529ee157847)


m x n -> steht für unser 10x8 Raster

i,j -> für den Index der Zellen

x -> pred(0)

y -> pred (1)

Man addiert den Index der Zelle, in der man sich gerade befindet zu den lokalen Koordinaten des Mittelpunktes der BBox (pred(0) = x, und pred(1) = y).

Anschließend muss man noch durch die Größe des Rasters teilen.

```
pred(0) = (x + pred(0)) * (theCameraInfo.width / rzweiConvModel.output(0).dims(1)); 

pred(1) = (y + pred(1)) * (theCameraInfo.height / rzweiConvModel.output(0).dims(0));
```

Der Output in pred(2) und pred(3) ist bereits relativ zum Bild, da die Width und Heigth der BBox größer als eine Zelle des Rasters sein kann.
Er muss lediglich skaliert werden.

```
pred(2) *= theCameraInfo.width / rzweiConvModel.output(0).dims(1);

pred(3) *= theCameraInfo.height / rzweiConvModel.output(0).dims(0);
```

#### Objekt gefunden

Wenn die Confidence in pred(4) einen bestimmten Threshold überschreitet, dann wurde ein Objekt gefunden.

Ausgehend von Width, Height und Mittelpunkt der BBox leiten wir die Punkte upperLeft und lowerRight ab.

Anschließend können wir auch den Abstand zur BBox berechnen. Dazu konstruieren wir mit dem Vektor point einen Punkt in der Mitte der unteren Kante der BBox. Dieser Vektor wird normiert und durch 1000 geteilt, da wir immer in mm rechnen.

```
// If confidence is higher threshold, we found a object
        if(pred(4) > objectThres)
        {
          LabelImage::Annotation box;

          // Get coordinates of BB based on the middlepoint x,y from prediction
          box.upperLeft = Vector2f(pred(0) - pred(2) / 2, pred(1) - pred(3) / 2);
          box.lowerRight = Vector2f(pred(0) + pred(2) / 2, pred(1) + pred(3) / 2);
          box.probability = pred(4);
          box.labelType = LabelImage::Annotation::Robot;
          box.distance = -1;
          box.measuredDistance = box.distance;

          // point is in the middle of the lower end of BB 
          // Transformation returns true if you can transform the casted int version into floating point version back
          Vector2f point = Vector2f((box.lowerRight.x() + box.upperLeft.x()) / 2, box.lowerRight.y());
          if(box.lowerRight.y() < theCameraInfo.height - 50 && Transformation::imageToRobot((Vector2i)point.cast<int>(), theCameraMatrix, theCameraInfo, point))
          {
            // We divide through 1000 because our world is in mm
            box.measuredDistance = point.norm() / 1000;
          }
    
          box.distance = box.measuredDistance;

          // getBoundarY() returns the y coordinate of the field boundary at the specified x coordiante in the current image.
          // This is simply a check if the point makes sense and in within the field boundary
          if(theFieldBoundary.getBoundaryY(static_cast<int>((box.lowerRight.x() + box.upperLeft.x()) / 2.f)) > box.lowerRight.y())
            continue;

          // Here we push back all found obstacles to the representation labelImage  
          labelImage.annotations.push_back(box);
        }
```

#### Non-Maximum Supression

Wenn ein Objekt erkannt wird, kann sich dieses natürlich über mehrere Zellen strecken. Dadurch kann es vorkommen, dass ein Objekt mehrmals erkannt wird. Wie man auf folgendem Bild (geklaut von David) sieht:

![Screenshot_from_2021-08-17_20-01-28](https://github.com/AK-Smart-Machines-HS-KL/R2K-SPL/assets/25354977/6dd574fe-3d13-4bf6-b5f0-16a26f0a6d88)

Zu diesem Zweck existiert der Non-Maximum Supression Algorithmus.

Vereinfachte Erklärung: Man sucht sich die BBox mit der höchsten Confidence und löscht alle anderen Boxen, die die ausgewählte BBox in hohem Maße überschneiden.

Im PlayersDeeptector findet das nach dem ```labelImage.annotations.push_back(box)``` statt.

```
labelImage.nonMaximumSuppression(0.3f);
labelImage.bigBoxSuppression();
``` 

Der Algorithmus ist allerdings auch in die Python Pipeline integriert, von daher ist fraglich ob das hier an der Stelle nochmal so einen rießen Unterschied macht (Nach augenscheinlichem Test, eher nicht. Muss noch getestet werden vorallem bei Überlappung von Robotern). Es wird wahrscheinlich aber auch nicht schaden, vorallem weil wir von wenigen gefundenen BBoxen sprechen (so im Schnitt vielleicht 2,3 Roboter und Ball).


## Links zum Thema CNN und ObjectDetection

Das Einführungsvideo des Kurses "MIT Introduction to Deep Learning 6.S191" gibt einen guten Einstieg zum Thema CNN

[MIT Introduction to Deep Learning 6.S191](https://www.youtube.com/watch?v=AjtX1N_VT9E&list=PLtBw6njQRU-rwp5__7C0oIVt26ZgjG9NI&index=3) 


Bei der Architektur unseres CNN und der Verarbeitung des Outputs folgen wir dem YOLO Algorithmus. Hier findest du das dazugehörige Paper:

[https://arxiv.org/abs/1506.02640](https://arxiv.org/abs/1506.02640)


Wenn du mehr über das Thema Non-Maximum Supression und Intersection over Union erfahren willst:

[https://learnopencv.com/non-maximum-suppression-theory-and-implementation-in-pytorch/](https://learnopencv.com/non-maximum-suppression-theory-and-implementation-in-pytorch/)