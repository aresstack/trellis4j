# trellis4j

> **Status:** Machbarkeitsnotizen, noch kein Code. Stand: 29.12.2026.
> An diesem Projekt wird im Moment nicht weitergebaut. Dieses Dokument hält fest, was überlegt, geprüft und ausprobiert wurde, damit man später an der richtigen Stelle wieder einsteigen kann.

## Worum es geht

Die Idee: eine Java-Bibliothek unter MIT-Lizenz, die Microsofts Bild-zu-3D-Modell **TRELLIS.2** nutzbar macht. Der Name folgt dem üblichen Muster, also `trellis4j` mit der 4 für „for".

Die Fragen am Anfang waren:

- Wie realistisch ist eine Portierung nach Java?
- Hilft es, dass das Modell als Safetensors vorliegt und dass es in eigenen Projekten (AskAI, Ollama Manager) schon Berührung mit Safetensors und Ollama gab?
- Was ist mit den Abhängigkeiten, die nicht unter MIT stehen, sondern von NVIDIA kommen?
- ComfyUI hat diese Abhängigkeiten angeblich entfernt und das Modell unter Windows zum Laufen gebracht, steht aber unter GPL. Was heißt das für einen MIT-Adapter?
- Taugt GraalPy als Weg, oder besser der direkte Zugriff auf Windows-Schnittstellen wie DirectML über die Foreign Function & Memory API?

## Stand in Kürze

- Eine MIT-Bibliothek ist **realistisch als Stufenprojekt**. Eine vollständige Portierung in Java ist ein Projekt von mehreren Monaten.
- Der schwierige Teil sind die **Sparse-Convolutions** und das **Mesh-Postprocessing**. Safetensors und die Lizenzen sind es nicht.
- Entschieden: **zuerst nur die Form erzeugen, ohne Textur.** Damit verschwindet die NVIDIA-Lizenzfrage ganz, und ein großer Teil der Arbeit fällt weg.
- **GraalPy wurde auf dem Entwicklerrechner ausprobiert.** GraalPy selbst läuft unter Windows. Ein fertiges PyTorch gibt es dafür nicht, `pip` will es aus dem Quelltext bauen. Der Versuch wurde an dieser Stelle abgebrochen.
- Offen ist, welcher Weg weiterverfolgt wird. Die Kandidaten stehen unter „Offene Wege".

## Wo weitermachen

Wenn es weitergeht, sind das die nächsten sinnvollen Schritte, in dieser Reihenfolge:

1. **Grundsatzfrage klären:** Soll es am Ende ganz ohne Python und PyTorch laufen, oder reicht es, dass es aus Java heraus ohne separate Python-Installation funktioniert? Davon hängt ab, ob GraalPy nur Zwischenstation wäre oder das Ziel.
2. **Referenz aufsetzen:** Die Microsoft-Pipeline in normalem Python zum Laufen bringen, um Zwischenergebnisse zu haben, gegen die sich jede Java-Stufe prüfen lässt. Achtung bei der RTX 5080, siehe „Speicher und Grafikkarte".
3. **Stufe 1 als Machbarkeitstest in Java:** Safetensors-Reader, DINOv3 und Struktur-Flow über FFM, Ergebnis ein Voxelgitter aus einem Bild. Geschätzt ein bis drei Wochen. Danach ist klar, ob Tempo und Speicher tragen.
4. **Stufe 3 prüfen:** Die Sparse-Convolution des Form-Decoders. Sie entscheidet, ob sich der Rest lohnt.

## Herleitung

### 1. Was TRELLIS.2 ist

TRELLIS.2 ist ein Modell mit 4 Milliarden Parametern, das aus einem Bild ein 3D-Objekt erzeugt. Es arbeitet mit einer dünn besetzten Voxelstruktur namens O-Voxel, die Geometrie und Oberfläche zusammen beschreibt und auch offene Flächen und komplizierte Topologien abbilden kann. Ein Sparse-VAE verdichtet das um den Faktor 16 je Raumrichtung.

Microsoft nennt als Laufzeiten auf einer NVIDIA H100:

| Auflösung | Gesamt | Form + Material |
|---|---|---|
| 512³ | ca. 3 s | 2 s + 1 s |
| 1024³ | ca. 17 s | 10 s + 7 s |
| 1536³ | ca. 60 s | 35 s + 25 s |

Der Referenzcode ist offiziell nur unter Linux getestet. Er braucht das CUDA-Toolkit (empfohlen 12.4) und mehrere kompilierte Erweiterungen: flash-attention, FlexGEMM, O-Voxel, CuMesh, nvdiffrast und nvdiffrec.

Die Gewichte liegen als `microsoft/TRELLIS.2-4B` auf Hugging Face. Der Struktur-Decoder stammt aus dem älteren `microsoft/TRELLIS-image-large`.

### 2. Lizenzen

| Bestandteil | Lizenz | Kommerziell nutzbar |
|---|---|---|
| TRELLIS.2, Code und Gewichte | MIT | ja |
| FlexGEMM (Sparse-Convolution) | MIT | ja |
| CuMesh (Mesh-Operationen) | MIT | ja |
| O-Voxel | MIT | ja |
| BiRefNet (Hintergrund entfernen) | MIT | ja |
| DINOv3 von Meta (Bild-Konditionierung) | eigene DINOv3-Lizenz | ja, aber nicht MIT |
| nvdiffrast | NVIDIA Source Code License | nein, nur nicht-kommerziell |
| nvdiffrec | NVIDIA Source Code License | nein, nur nicht-kommerziell |

Folgerungen:

- nvdiffrast und nvdiffrec werden nur für die UV-Rasterisierung und das Backen der PBR-Texturen gebraucht. **Die reine Formgenerierung kommt ohne sie aus.**
- DINOv3 bleibt als einziger Nicht-MIT-Teil. Der eigene Code kann trotzdem MIT sein, die Gewichte lädt der Nutzer selbst. Für die DINOv3-Modelle braucht man eine Zugriffsfreigabe.
- **ComfyUI** führt TRELLIS.2 seit Version 0.34.0 nativ aus, ohne kompilierte CUDA-Erweiterungen und ohne die nicht-kommerziellen Abhängigkeiten. Das 3D-Postprocessing wurde dort in PyTorch und SciPy neu geschrieben.
- ComfyUI steht unter GPL. Wer dessen Code nach Java übersetzt, erzeugt ein abgeleitetes Werk, das ebenfalls GPL wäre. Für MIT muss man vom Microsoft-Original und dem Paper ausgehen und den Ersatz für die NVIDIA-Teile selbst schreiben. ComfyUI als getrennten Prozess über HTTP anzusprechen gilt üblicherweise als unproblematisch.

Das ist keine Rechtsberatung, sondern der Stand der Recherche.

### 3. Safetensors und Ollama

Safetensors ist ein einfaches Format: 8 Byte Header-Länge, ein JSON-Header, danach die rohen Tensordaten. In Java lässt sich das mit `MemorySegment` direkt in den Speicher abbilden. Ein Reader ist Arbeit für ein bis zwei Tage.

Die frühere Berührung mit Safetensors und Ollama hilft hier vermutlich nicht. Ollama führt nach bisherigem Wissen nur Sprachmodell-Architekturen aus, keinen Sparse-Flow-Transformer mit 3D-VAE. Was genau in AskAI oder im Ollama Manager dazu existiert, wurde nicht nachgesehen.

Nützlicher als Vorarbeit ist das eigene Projekt `win-directml-java`, in dem DirectML bereits über FFM angesprochen wird.

### 4. Wie Java an die Grafikkarte kommt

**Foreign Function & Memory API (FFM).** In Java 21 noch Preview, ab Java 22 final, in Java 25 also ohne Preview-Flag nutzbar. Darüber lassen sich native Schnittstellen direkt aufrufen. Zwei Ziele kommen in Frage:

- DirectML direkt. Wird nach bisherigem Wissen nur noch gepflegt und nicht mehr weiterentwickelt. Das wurde nicht nachgeschlagen.
- ONNX Runtime über dessen C-API (MIT-Lizenz), mit DirectML oder CUDA als Rechen-Backend.

**GraalPy.** Zuerst wurde GraalPy pauschal ausgeschlossen. Das war zu schnell geurteilt und wurde danach nachgeprüft:

- PyTorch läuft laut Oracle auf GraalPy für viele Anwendungsfälle. Die Unterstützung nativer Erweiterungen gilt als experimentell.
- Die fertigen Wheels von PyPI für normales Python sind nicht nutzbar, Pakete müssen eigens für GraalPy gebaut sein.
- Die Windows-Unterstützung ist experimentell.
- Native Erweiterungen laufen als normale native Binaries. Aus PyTorch wird also kein Java, es müsste samt CUDA mit ausgeliefert werden.
- Pro JVM kann nur ein GraalPy-Kontext native Module nutzen.
- Die kompilierten Erweiterungen der Referenz bleiben auch mit GraalPy ein Thema. flash-attention lässt sich durch die eingebaute Attention von PyTorch ersetzen. Für die Sparse-Convolution kennt der Code drei Backends (FlexGEMM, spconv, torchsparse), alle kompiliert. Man bräuchte eine eigene Variante in reinem PyTorch.

Daraus wurde ein kurzer Versuch abgeleitet, siehe „Der GraalPy-Versuch".

### 5. Die Pipeline in Stufen

| Stufe | Inhalt | Einschätzung |
|---|---|---|
| 1 | DINOv3, Struktur-Flow, Struktur-Decoder (dichte Standard-Operationen) | Gut machbar, liefert ein Voxelgitter |
| 2 | Form-Flow, später Textur-Flow (Transformer über Sparse-Tokens) | Machbar, aber die Token-Zahl schwankt, statische Graphen passen schlecht dazu |
| 3 | Sparse-Conv-VAE-Decoder | Der harte Kern |
| 4 | O-Voxel zu Mesh, Vereinfachung, GLB-Export | Viel Code, vermutlich reicht die CPU |
| 5 | UV-Unwrap und Textur-Baking | Eigener Ersatz für nvdiffrast nötig |

Anmerkungen zu den Stufen:

- **Stufe 1:** Der Struktur-Decoder erwartet einen Tensor der Form `[B, 8, 16, 16, 16]`. Für ihn gibt es bereits einen Export nach ONNX und TensorRT von dritter Seite.
- **Stufe 3:** FlexGEMM ist eine Sparse-Convolution auf Triton-Basis. In Java müsste man die Nachbarschaftstabellen selbst bauen und die Rechnung als Gather, Matrixmultiplikation und Scatter ausdrücken. Ob das auf DirectML schnell genug läuft, ist ungeprüft und das größte Risiko des ganzen Vorhabens.
- **Stufe 4:** Die Mesh-Extraktion ist Dual Contouring. Jeder Voxel trägt einen Dual-Vertex, benachbarte Voxel werden über die geschnittenen Kanten verbunden. Im Referenzcode (`flexible_dual_grid_to_mesh`) sieht diese Richtung nach reinen Tensor-Operationen aus, soweit der gesehene Ausschnitt reicht. Die Gegenrichtung (Mesh zu O-Voxel) nutzt eine kompilierte CPU-Erweiterung, wird für die Generierung aber nicht gebraucht.
- **Stufe 5:** Das Baking könnte ein eigener Direct3D-Renderer übernehmen.

Einstiegspunkte im Referenzcode, soweit aus der Dateiliste ersichtlich: `trellis2/models/sparse_structure_flow.py`, `sparse_structure_vae.py`, `structured_latent_flow.py`, `sc_vaes/sparse_unet_vae.py` sowie `trellis2/modules/sparse/conv/` mit den drei Conv-Backends.

### 6. Entscheidung: zuerst nur die Form

Texturen bleiben vorerst außen vor. Dadurch fällt weg:

- der Textur-Flow und der Textur-Decoder, also ein ganzes Teilmodell weniger im Speicher,
- UV-Unwrap und Textur-Baking, damit auch nvdiffrast und nvdiffrec,
- der größte Teil des GLB-Exports, übrig bleiben Positionen und Dreiecke.

Es bleiben die Stufen 1 bis 4. Der harte Kern, der Sparse-Conv-Decoder für die Form, ist unverändert da.

Ein Punkt kommt hinzu: Die Rohmeshes sind sehr groß. Gemessen wurden von dritter Seite rund 4,2 Millionen Dreiecke bei 512, 14,7 Millionen bei 1024 und 35,2 Millionen bei 1536. Die Referenz reduziert das mit CuMesh auf der Grafikkarte. Für eine Spiel-Engine braucht es eine eigene Vereinfachung in Java.

Grob geschätzt fällt durch den Verzicht auf Texturen ein Drittel bis die Hälfte der Arbeit weg.

### 7. Speicher und Grafikkarte

- NVIDIA nennt für den Windows-Workflow 24 GB Grafikspeicher als empfohlenes Minimum.
- Ein Community-Fork hat es auf Karten mit 8 GB gebracht, auch mit 1024³ Voxeln.
- Mit den 16 GB der RTX 5080 geht es also, wenn die Teilmodelle nacheinander geladen werden.
- Auf dem Python-Weg gibt es bei dieser Kartengeneration einen Haken: Den vorgebauten CUDA-Erweiterungen (CuMesh, nvdiffrast) fehlt ein Build für Blackwell, der Decoder bleibt dann hängen. Es gibt dafür einen Community-Fix.

## Der GraalPy-Versuch

Durchgeführt am 29.12.2026 auf dem Windows-Entwicklerrechner, im Terminal der IntelliJ.

**Geplant waren drei Prüfungen:** Lässt sich `torch` installieren und importieren? Sieht es die Grafikkarte? Läuft DINOv3 plus Struktur-Flow durch?

**Vorabprüfung ohne Download:**

- Aktuell ist GraalPy 25.6.5 mit Python 3.13, veröffentlicht am 24.11.2026.
- Oracle hat einen neuen Paketindex mit vielen vorgebauten Paketen. Dort gibt es unter anderem `safetensors`, `transformers`, `tokenizers`, `numpy` und `scipy`, aber **kein `torch`**.
- `onnxruntime` liegt dort nur für GraalOS vor, nicht für Windows.

**Ablauf:**

1. `graalpy3.13-community-25.6.5-windows-amd64.zip` von den GitHub-Releases von `oracle/graalpython` geladen (124 380 076 Byte). Die SHA-256-Prüfsumme stimmt mit der Veröffentlichung überein.
2. Entpackt nach `%USERPROFILE%\.graalpy\`. `graalpy.exe --version` meldet `GraalPy 3.13.14 (GraalVM CE Native 25.6.5.1)`.
3. Virtuelle Umgebung `venv-trellis` angelegt. `pip` ist Version 26.1.2.
4. `pip install --dry-run --no-cache-dir -v torch` ausgeführt.

**Ergebnis von Schritt 4:**

- `pip` sucht auf PyPI und im älteren GraalPy-Index `https://www.graalvm.org/python/wheels/`.
- Es findet kein passendes Wheel für `torch`.
- Stattdessen versucht es, `pytorch-v2.10.0.tar.gz` von GitHub zu laden, also den Quelltext von PyTorch 2.10.0, um ihn selbst zu bauen.
- Dieser Download lief mehrfach in einen Lese-Timeout bei github.com und wurde dann von Hand gestoppt.

**Bewertung:** GraalPy läuft unter Windows. PyTorch gibt es dafür nicht fertig. Übrig bleibt nur der Bau aus dem Quelltext. Der braucht die Visual-Studio-Build-Tools, für die Grafikkarte zusätzlich das CUDA-Toolkit, und dauert Stunden. Ob Oracles Anpassungen den Bau unter Windows mit CUDA abdecken, ist nicht belegt. Unmöglich ist es damit nicht bewiesen, aber es ist kein kurzer Versuch mehr. Die Prüfungen zwei und drei wurden nicht mehr erreicht.

## Der Rechner zum Zeitpunkt des Versuchs

- Grafikkarte: NVIDIA GeForce RTX 5080, 16 303 MiB, Treiber 610.88, CUDA-Laufzeit 13.3. Im Leerlauf waren 5,7 GB belegt.
- Java: Standard im Terminal ist Java 8. Installiert sind außerdem Zulu 11, 17 und 21 sowie OpenJDK 26.0.1. Ein GraalVM-JDK ist nicht vorhanden.
- Python: 3.12.10 aus dem Windows-Store, dazu `uv`. Kein pyenv, kein conda.

## Offene Wege

Diese Wege wurden besprochen oder sind bei der Recherche aufgefallen. Keiner ist bisher entschieden.

**A. Java zuerst (bisheriger Vorschlag).**
Safetensors-Reader und Stufe 1 in Java über FFM, Rechnen auf DirectML oder ONNX Runtime. Als Vergleich dient die Microsoft-Pipeline in normalem Python. Vorteil: am Ende kein Python und kein PyTorch. Risiko: die Sparse-Convolution in Stufe 3.

**B. PyTorch mit GraalPy aus dem Quelltext bauen.**
Zuerst prüfen, ob die Build-Tools vorhanden sind, dann ohne CUDA bauen, um zu sehen, ob es überhaupt durchläuft. Vorteil: Die Microsoft-Pipeline liefe fast unverändert in der JVM, einzelne Stufen ließen sich später durch Java ersetzen. Nachteil: hoher Zeitaufwand, ungewisser Ausgang, PyTorch und CUDA müssten trotzdem mit ausgeliefert werden.

**C. Reiner Adapter.**
Eine Java-API unter MIT, dahinter ein getrennter Prozess, der die eigentliche Arbeit macht. Kandidaten für diesen Prozess: ComfyUI über dessen HTTP-Schnittstelle, die Microsoft-Referenz in Python als Hilfsprozess, oder ein gehosteter Endpunkt (NVIDIA führt TRELLIS.2 als Endpunkt in seinem Modellkatalog). Das ist keine Portierung, liefert aber in Tagen eine stabile Java-Schnittstelle, hinter der man die Umsetzung später austauschen kann.

**D. GraalPy auf Linux.**
Unter Linux ist GraalPy deutlich besser unterstützt als unter Windows. Ob es dort ein PyTorch mit CUDA gibt, wurde nicht geprüft. Der Rechner hätte dafür WSL oder ein zweites System nötig.

**E. GraalPy nur für die Teile ohne PyTorch.**
Safetensors lesen, Vor- und Nachbereitung in Python mit Paketen aus Oracles Index, die Tensor-Rechnung in Java. Ob diese Pakete für Windows vorliegen, wurde nicht geprüft.

**F. Fertige Exporte nutzen.**
Für den Struktur-Decoder gibt es einen ONNX-Export von dritter Seite. Es gibt außerdem GGUF-Fassungen der Gewichte für ComfyUI und eine Desktop-Anwendung, die TRELLIS.2 mit einer eigenen Windows-Umsetzung ausliefert. Was davon unter welcher Lizenz wiederverwendbar ist, wurde nicht geprüft.

**G. Anderes Modell.**
Pixal3D baut auf dem Rückgrat von TRELLIS.2 auf, teilt dessen VAEs und die DINOv3-Konditionierung und liefert laut ComfyUI in der Regel bessere Ergebnisse, weil das erzeugte Mesh genauer zum Eingabebild passt. Wer die TRELLIS.2-Bausteine portiert hat, hätte einen Großteil davon schon. Die Lizenz von Pixal3D wurde nicht geprüft.

## Nicht geprüft

- Ob Ollama Modelle dieser Art wirklich nicht ausführen kann. Das ist eine Annahme aus dem Gedächtnis.
- Ob DirectML tatsächlich nur noch gepflegt wird.
- Ob die Sparse-Convolution auf DirectML schnell genug ist.
- Ob auf dem Rechner die Visual-Studio-Build-Tools und ein CUDA-Toolkit installiert sind.
- Was in AskAI und im Ollama Manager zu Safetensors schon vorhanden ist.
- Ob der GPL-Abstand bei einem Adapter über HTTP im Einzelfall reicht. Dazu bräuchte es eine juristische Einschätzung.

## Was vom Versuch auf dem Rechner liegt

Alles unter `%USERPROFILE%\.graalpy\`:

- `graalpy3.13-community-25.6.5-windows-amd64.zip`
- `graalpy-community3.13-25.6.5.1-windows-amd64\` (das entpackte GraalPy)
- `venv-trellis\` (die virtuelle Umgebung, ohne installierte Pakete)
- `pip-torch-dryrun.log` und `pip-torch-dryrun.log.err`

Der Ordner kann gefahrlos gelöscht werden. Für Weg B oder E wäre er wiederverwendbar.

## Quellen

- TRELLIS.2, Code und Beschreibung: https://github.com/microsoft/TRELLIS.2
- TRELLIS.2, Projektseite: https://microsoft.github.io/TRELLIS.2
- TRELLIS.2, Paper: https://arxiv.org/abs/2512.14692
- TRELLIS.2-4B, Gewichte: https://huggingface.co/microsoft/TRELLIS.2-4B
- ComfyUI, native Integration und Lizenzlage: https://blog.comfy.org/p/trellis2-and-pixal3d-are-now-native
- Lizenztabelle und Meshgrößen (StableGen-Wiki): https://github.com/sakalond/StableGen/wiki/TRELLIS.2-mesh-generation
- ComfyUI-Wrapper mit Windows-Wheels: https://github.com/visualbruno/ComfyUI-Trellis2
- Fork für Karten mit 8 GB: https://github.com/IgorAherne/TRELLIS.2-stableprojectorz
- NVIDIA GenAI Creator Toolkit, Modul 08 (Speicherbedarf, Blackwell): https://github.com/NVIDIA/NVIDIA-GenAI-Creator-Toolkit
- ONNX- und TensorRT-Export des Struktur-Decoders: https://github.com/ls-ads/modelpnt-trellis-image-large
- TRELLIS.2 als Endpunkt bei NVIDIA: https://build.nvidia.com/microsoft/trellis.2
- GraalPy, Quelltext und Releases: https://github.com/oracle/graalpython
- GraalPy, native Erweiterungen: https://www.graalvm.org/jdk23/reference-manual/python/Native-Extensions/
- GraalPy, Paketkompatibilität: https://graalvm.org/python/compatibility
- GraalVM 25.6, Versionshinweise: https://www.graalvm.org/release-notes/25.6/
- Oracles Paketindex für GraalPy: https://gds.oracle.com/repositories/pypi/public-release/
