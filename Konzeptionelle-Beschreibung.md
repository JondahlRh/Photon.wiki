# Konzeptionelle Beschreibung des Ansatzes

Diese Seite gibt einen kompakten Überblick darüber, wie Photon aufgebaut ist und warum. Details stehen im [Architecture Notebook](Architecture-Notebook) und in den einzelnen ADRs.

## Grundidee

Photon ist ein Raytracer für Dreiecksmodelle in C#/.NET. Ein Modell wird aus OBJ/MTL-Dateien geladen, in einer OpenGL-Vorschau ausgerichtet und beleuchtet und anschließend per Raytracing in ein Bild gerechnet, das als PNG gespeichert werden kann.

Der Ablauf in einem Satz:
**OBJ/MTL-Import → unveränderliche Szene (Modell, Licht, Sicht) → BVH → Raytracing auf der CPU → FrameBuffer → Anzeige und Export**

## Designziele

| Ziel | Was das für uns heißt |
|---|---|
| **Trennung von Kern und Oberfläche** | Der Raytracing-Kern (`Photon.Core`) kennt keine GUI und kompiliert ohne Avalonia. Die Oberfläche ist austauschbar. |
| **Performance** | Auch große Modelle sollen in vertretbarer Zeit rendern. Deshalb gibt es eine Beschleunigungsstruktur, kompakte Datenlayouts und paralleles Rendern. |
| **Korrektheit und Nebenläufigkeit** | Mehrere Threads dürfen gleichzeitig rendern, ohne dass Sperren nötig sind oder sich Daten unbemerkt ändern. |
| **Erweiterbarkeit** | Neue Rendering-Verfahren, Beleuchtungsmodelle, Beschleunigungsstrukturen oder Bildformate kommen über Schnittstellen hinzu, ohne bestehenden Code umzubauen. |
| **Bedienbarkeit** | Rendern läuft im Hintergrund, zeigt den Fortschritt und lässt sich abbrechen. Die Oberfläche bleibt dabei bedienbar. |

## Architektur im Überblick

Photon ist in drei Schichten aufgeteilt. Abhängigkeiten zeigen nur von oben nach unten:

- **`Photon.App`:** Avalonia-Oberfläche, OpenGL-Vorschau und Implementierungen plattformabhängiger Dienste (z. B. Bildexport mit SkiaSharp)
- **`Photon.Application`:** ViewModels (MVVM), Ablaufsteuerung und Rendervorgänge
- **`Photon.Core`:** Datenmodell (Szene, Geometrie, Material, Licht, Kamera), Import und Export (`InputOutput`) sowie Rendering

Details: Architecture Notebook, Kapitel 7 (Schichten) und 8 (Klassen).

## Wichtige Entscheidungen

### `float` statt `double`
Alle Geometrie- und Farbberechnungen nutzen `float`. Das halbiert den Speicherbedarf der Modelldaten, passt direkt zu OpenGL und zu `System.Numerics` und hält den Weg zu einem späteren GPU-Renderer offen, der ebenfalls mit `float` rechnet. Den Nachteil, die geringere Genauigkeit, fangen wir gezielt ab, etwa durch den Versatz von Schattenstrahlen entlang der Normalen (Notebook 5.12).
→ [ADR-XXX: float statt double](LINK)

### Unveränderliche Szene
Ein geladenes Modell und die Szene, in der es liegt, werden nach dem Aufbau nicht mehr verändert. Ein `ModelBuilder` sammelt beim Import alle Daten und erzeugt am Ende mit `Build()` ein unveränderliches `Model`. Ändert der Anwender Kamera oder Licht, entsteht eine neue Instanz statt einer Änderung an der alten. Dadurch können beliebig viele Threads gleichzeitig auf die Szene zugreifen, ohne dass Sperren nötig sind. Ein laufender Rendervorgang sieht immer einen konsistenten Stand.
→ [ADR-XXX: Unveränderliche Szene](LINK) · Notebook Kapitel 5

### BVH als Beschleunigungsstruktur
Statt jeden Strahl gegen alle Dreiecke zu testen, ordnet eine Bounding Volume Hierarchy (BVH) die Dreiecke in verschachtelte Hüllquader. Große leere Bereiche werden so sofort übersprungen, und der Aufwand pro Strahl sinkt von linear auf etwa logarithmisch in der Anzahl der Dreiecke. Die BVH liegt in flachen Arrays, damit der Speicherzugriff schnell bleibt. Hinter der Schnittstelle `IAccelerationStructure` lässt sie sich austauschen. `BruteForceAccelerationStructure` dient als Referenz für Tests und Performance-Vergleiche.
→ [ADR-XXX: BVH](LINK) · Notebook 5.6 und 5.13

### Weitere Entscheidungen
- **Avalonia als UI-Framework**, plattformübergreifend und mit MVVM → [ADR-XXX](LINK)
- **Rendern im Hintergrund mit Abbruch** über `Task` und `CancellationToken`; der Fortschritt wird zeilenweise im `FrameBuffer` sichtbar → [ADR-XXX](LINK)
- **Phong-Beleuchtung mit Schattenstrahlen** hinter `ILightingModel`, damit weitere Beleuchtungsmodelle ergänzt werden können → [ADR-XXX](LINK)

## Besonderheiten

- **Erweiterungspunkte über Schnittstellen:** `IRenderer` (z. B. ein späterer GPU-Renderer), `ILightingModel`, `IAccelerationStructure` und `IImageExporter`.
- **Gemeinsame Vertex-Daten:** Ein `Mesh` speichert Eckpunkte und Normalen in gemeinsamen Arrays, und Dreiecke verweisen nur über Indizes darauf. Das spart Speicher bei großen Modellen.
- **Robuster Import:** Unbekannte Zeilen in OBJ/MTL-Dateien werden übersprungen und als Warnung protokolliert, statt den Import abzubrechen.
- **Farbmanagement:** Gerechnet wird in linearen Farbwerten; erst beim Export rechnet `SrgbConverter` in sRGB um.

## Weiterführend

- [Architecture Notebook](Architecture-Notebook): vollständige Architektur, Diagramme und Mechanismen
- ADRs: [Übersicht](LINK)
- [Architektur – Schichten](Architektur-‐-Schichten)