# Architecture Notebook

## 1. Zweck

Dieses Dokument beschreibt die Philosophie, Entscheidungen, Einschränkungen, wesentlichen Elemente und übergreifenden Aspekte des Systems, die den Entwurf und die Implementierung des Raytracers "Photon" prägen.

## 2. Architektonische Ziele

- **Modularität:** Strikte Trennung der Zuständigkeiten. Der Rendering-Core muss vollständig unabhängig von der Benutzeroberfläche und den Datei-I/O-Operationen sein.
- **Erweiterbarkeit:** Die Architektur muss es zukünftigen Teams ermöglichen, problemlos neue Rendering-Algorithmen, geometrische Primitive (z. B. Kugeln) und Materialeigenschaften hinzuzufügen, ohne die Kernlogik neu schreiben zu müssen
- **Performance:** Das System muss moderne CPU-Fähigkeiten durch Multithreading nutzen, um typische Demonstrationsszenen in etwa einer Minute zu berechnen.
- **Plattformunabhängigkeit:** Die Software muss reibungslos unter Windows, Linux und macOS laufen.

## 3. Annahmen und Abhängigkeiten

- **Sprache & Framework:** C# mit .NET Version 10.
- **UI Framework:** Ein plattformübergreifendes UI-Framework (z. B. Avalonia UI, noch zu entscheiden) wird verwendet, um sicherzustellen, dass die Anwendung auf allen Zielbetriebssystemen läuft.
-**3D-Vorschau:** Die Technik für die interaktive Vorschau ist noch offen.

## 4. Architekturrelevante Anforderungen

- **5-Schichten-Architektur:** Die Anwendung ist in fünf strikt getrennte Schichten unterteilt (UI, Application, Rendering, IO, Core). Der eigentliche Renderkern (Photon.Rendering) muss vollständig "headless" (ohne grafische Oberfläche) kompilierbar und testbar sein.
- **Abbrechbares Rendering:** Der Anwender muss in der Lage sein, einen laufenden Rendering-Vorgang jederzeit abzubrechen, ohne dass die Anwendung abstürzt.
- **Speicherverwaltung:** Das System muss 3D-Modelle mit großen Dreiecksanzahlen (geparst aus OBJ/MTL-Dateien) effizient handhaben können.
- **Räumliche Unterteilung:** Die Implementierung einer Beschleunigungsstruktur (z. B. BVH oder Octree) ist erforderlich.
- **Zuverlässigkeit:** Die Anwendung muss in jeder Situation stabil laufen. Dazu gehören konfliktfreier Zugriff bei mehreren Threads, Rechenfehler durch Gleitkomma-Arithmetik, die keine sichtbaren Bildfehler erzeugen dürfen, und das Erkennen und Melden von Fehlern in Eingabedaten.
- **Logging:** Vorgänge, Fehler und Performance beim Rendern müssen nachvollziehbar protokolliert werden.

## 5. Entscheidungen, Einschränkungen und Begründungen

### 5.1 Strikte Entkopplung von Core und UI

**Entscheidung:** Das Projekt `Photon.Core` wird keinerlei Referenzen zu UI-Bibliotheken enthalten. Die Datenübertragung erfolgt über Byte-Arrays oder reine Datenstrukturen.

**Begründung:** Stellt die vollständige Portabilität sicher, ermöglicht automatisierte Unit-Tests der Rendering-Mathematik und erlaubt es, den Raytracer zukünftig über eine Kommandozeile auszuführen.

### 5.2 Multithreading-Strategie

**Entscheidung:** Der Rendering-Prozess wird auf Pixel- oder Scanline-Ebene parallelisiert.
**Begründung:** Jeder Worker schreibt nur in seine eigenen Pixel bzw. Zeilen, dadurch sind beim Schreiben keine Sperren nötig. Die Scene wird vor dem Rendern fertig aufgebaut (`SceneBuilder`) und ist danach schreibgeschützt, die Threads lesen also nur. Der Abbruch kann zwischen den Zeilen geprüft werden.

### 5.3 Erweiterungspunkte über Interfaces

**Entscheidung:** Domänenobjekte wie Formen werden hinter Interfaces (z. B. IPrimitive) abstrahiert. Beleuchtungsmodelle werden über ILightingModel eingebunden.

**Begründung:** Erfüllt die Anforderung an die Erweiterbarkeit. Neue Primitive können durch die Implementierung von IPrimitive hinzugefügt werden, ohne die RayTracer-Logik zu verändern.

Weitere vorgesehene Erweiterungspunkte:

- **Transparenz und Brechung:** Das `Material` enthält später zusätzliche Eigenschaften, die Berechnung kommt in den `RayTracer`.
- **Texturen:** Das Material und das `Triangle` werden später um Texturkoordinaten bzw. eine Textur ergänzt, der Kern bleibt gleich.
- **Beschleunigungsstrukturen:** Über `IAccelerationStructure` kann das `Bvh` z. B. durch einen Octree ersetzt werden.
- **Weitere Lichtarten:** Über `ILightSource` können später weitere Lichtquellen ergänzt werden.
- **Weitere Formate:** Neue Import- und Exportformate kommen als zusätzliche Klassen in `Photon.IO`.

### 5.4 Abbruch und Fortschritt

**Entscheidung:** Das Rendering läuft asynchron, damit die Oberfläche nicht blockiert. Der Abbruch erfolgt über ein `CancellationToken`, der Fortschritt wird über `IProgress` an die UI gemeldet.

**Begründung:** Der Core kennt die UI nicht und meldet Fortschritt trotzdem. Beide Mechanismen gehören zum Standard von .NET. Bei einem Abbruch wird der bis dahin berechnete Bildteil behalten.

## 6. Architektonische Sichten

### 6.1 Logische Sicht

Das System ist in fünf Hauptpakete unterteilt, um die Modularität und Entkopplung zu gewährleisten:

- `Photon.UI`: Enthält die Benutzeroberfläche, Views (RenderView) und die interaktive 3D-Vorschau.
- `Photon.Application`: Fungiert als Vermittler (Orchestrierung) und steuert den Ablauf über Services (RenderService, SceneService), damit die UI nicht direkt mit der Logik kommuniziert.
- `Photon.Rendering`: Der isolierte, "headless" kompilierbare Kern. Enthält die Engine (RayTracer), Beschleunigungsstrukturen (Bvh) und Beleuchtungsmodelle (PhongLighting).
- `Photon.IO`: Kümmert sich um Dateioperationen wie den Import (ObjMtlImporter) und Export (ImageExporter).
- `Photon.Core`: Enthält ausschließlich reine Datenstrukturen (Szenengraph, Geometrie, Materialien), auf die andere Schichten zugreifen.

```mermaid
flowchart TD
    UI["Photon.UI"]
    APP["Photon.Application"]
    REND["Photon.Rendering\n(Renderkern ohne GUI kompilierbar)"]
    IO["Photon.IO"]
    CORE["Photon.Core"]

    UI -.-> APP
    APP -.-> REND
    APP -.-> IO
    REND -.-> CORE
    IO -.-> CORE
```

### 6.2 Domänensicht (Core)

Die reinen Daten der 3D-Welt liegen in der Scene (Photon.Core), welche IPrimitive-Objekte (wie Triangle gebündelt in Mesh) und Lichtquellen (wie PointLight) aggregiert. Die eigentliche Rendering-Logik (Photon.Rendering) ist davon getrennt: Der RayTracer nutzt die Daten aus dem Core und eine Camera, um Strahlen (Rays) in die Beschleunigungsstruktur zu senden und Farben basierend auf Material-Eigenschaften im FrameBuffer zu speichern.

```mermaid
classDiagram
    namespace Photon_UI {
        class MainWindow
        class RenderView
        class 3DPreview
    }

    namespace Photon_Application {
        class RenderService
        class SceneService
    }

    namespace Photon_Rendering {
        class RayTracer
        class ILightingModel { <<interface>> }
        class PhongLighting
        class IAccelerationStructure { <<interface>> }
        class Bvh
        class FrameBuffer
    }

    namespace Photon_IO {
        class ImageExporter
        class ObjMtlImporter
        class SceneFileHandler
    }

    namespace Photon_Core {
        class Scene
        class IPrimitive { <<interface>> }
        class Mesh
        class Triangle
        class Material
        class Camera
        class PointLight
    }

    %% UI to App
    MainWindow *-- RenderView
    MainWindow *-- 3DPreview
    RenderView --> RenderService
    3DPreview --> SceneService

    %% App to Rendering / IO
    RenderService --> RayTracer
    RenderService --> ImageExporter
    SceneService --> SceneFileHandler

    %% Rendering
    RayTracer --> ILightingModel
    RayTracer --> IAccelerationStructure
    RayTracer --> FrameBuffer
    ILightingModel <|.. PhongLighting
    IAccelerationStructure <|.. Bvh
    Bvh o-- IPrimitive

    %% IO Dependencies
    ImageExporter ..> FrameBuffer : reads
    ObjMtlImporter ..> Mesh : creates
    SceneFileHandler --> Scene

    %% Core Data
    Scene *-- Mesh
    Scene *-- Camera
    Scene *-- PointLight
    Mesh *-- Triangle
    IPrimitive <|.. Triangle
    IPrimitive --> Material
```
### 6.2.1 Klassenbeschreibungen

* **RenderService & SceneService:** Orchestrieren als Vermittler den Ablauf zwischen der UI und den funktionalen Schichten. Sie halten die Benutzeroberfläche frei von jeglicher Rendering- oder Dateilogik.
* **RayTracer:** Der Kernalgorithmus in `Photon.Rendering`. Fordert Strahlen an, prüft Treffer in der Beschleunigungsstruktur und delegiert die Farbberechnung an das Beleuchtungsmodell.
* **ILightingModel & PhongLighting:** Kapseln die mathematischen Formeln zur Licht- und Schattenberechnung. Dadurch können später leicht andere Berechnungsarten hinzugefügt werden, ohne den RayTracer zu ändern.
* **IAccelerationStructure & Bvh:** Strukturieren die Geometrie im Raum, sodass ein Lichtstrahl nicht jedes einzelne Polygon prüfen muss, sondern große leere Bereiche sofort überspringen kann.
* **FrameBuffer:** Der digitale Zwischenspeicher, in den der `RayTracer` die berechneten Pixelwerte schreibt, bevor sie exportiert werden.
* **ImageExporter, ObjMtlImporter, SceneFileHandler:** Die Datei-Schnittstellen in `Photon.IO`. Sie wandeln externe 3D-Dateien in nutzbare Objekte um und schreiben das fertige Bild aus dem `FrameBuffer` auf die Festplatte.
* **Scene:** Der zentrale Container der Core-Schicht, der alle physischen Elemente für den Rendering-Vorgang bündelt.
* **IPrimitive:** Die gemeinsame Schnittstelle für alle Objekte in der Szene, die von einem Lichtstrahl getroffen werden können.
* **Mesh & Triangle:** Ein `Mesh` ist ein fertiges 3D-Modell, das intern aus vielen kleinen Basis-Primitiven (`Triangle`) zusammengesetzt ist.
* **Material:** Enthält die Parameter, die bestimmen, wie eine Oberfläche auf Licht reagiert.
* **Camera:** Definiert die Position des Betrachters, das Sichtfeld und generiert die initialen Lichtstrahlen durch die Bildebene.
* **PointLight:** Eine einfache Lichtquelle in der Szene, die zur Beleuchtungsberechnung genutzt wird.

### 6.3 Prozesssicht (Rendering und Threads)

Die UI startet das Rendering über den RenderService und wird nicht blockiert. Der RenderService leitet den Befehl an den RayTracer weiter, welcher die Pixelzeilen auf mehrere Worker-Threads verteilt und nach jeder Zeile den Fortschritt an den Service zurückmeldet. Der Service reicht diese Updates an die UI durch. Der Anwender kann den Vorgang über die UI jederzeit abbrechen (mittels CancellationToken).

```mermaid
sequenceDiagram
    participant UI as UI-Thread (Photon.UI)
    participant RS as RenderService (Photon.Application)
    participant R as RayTracer (Photon.Rendering)
    participant W as Worker-Threads
    
    UI->>RS: Render() starten
    RS->>R: Render-Prozess initiieren
    R-->>RS: Task (kehrt sofort zurück)
    RS-->>UI: Task (kehrt sofort zurück)
    
    loop pro Pixelzeile
        R->>W: Zeile zuweisen
        W-->>R: Zeile fertig
        R-->>RS: Fortschritt melden
        RS-->>UI: Fortschritt an UI weitergeben
    end
    
    opt Anwender bricht ab
        UI->>RS: Abbruch anfordern
        RS->>R: CancellationToken triggern
        R->>W: Abbruch (Token prüfen)
    end
    
    R-->>RS: Ergebnis (Bild im FrameBuffer, Fehler oder Abbruch)
    RS-->>UI: Status-Benachrichtigung (Fertig / Abgebrochen)
```