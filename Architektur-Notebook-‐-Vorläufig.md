# Architecture Notebook

> **KI-Hinweis:** Grundlage dieses Architecture Notebooks ist ein gemeinsames Brainstorming des Teams. Darauf aufbauend wurde das Dokument mit Unterstützung von Claude (Anthropic) aufgebaut und ausformuliert.

## 1. Zweck

Dieses Dokument beschreibt die Philosophie, Entscheidungen, Einschränkungen, wesentlichen Elemente und übergreifenden Aspekte des Systems, die den Entwurf und die Implementierung des Raytracers „Photon“ prägen. Grundlage sind die Anforderungen der Projekteinführung und die Festlegungen des Teams im Wiki. Bei Widersprüchen haben die Anforderungen der Projekteinführung Vorrang.

Das Dokument ist die Referenz für Reviews: Weicht Code davon ab, wird entweder der Code angepasst oder die Entscheidung hier bewusst geändert. Es wird wie die übrige technische Dokumentation im GitHub Wiki gepflegt.

## 2. Architektonische Ziele

- **Wartbarkeit:** Ein neues Team soll die Software später weiterentwickeln können. Dafür braucht es klare Schichten, dokumentierten Code und geschützte Erweiterungspunkte.
- **Modularität:** Strikte Trennung von Rendering-Core, Benutzeroberfläche, Import und Export. Alle Klassen außer der Oberfläche sind ohne GUI kompilierbar.
- **Erweiterbarkeit:** Neue Primitive (z. B. Kugeln), Materialien, Lichtquellen, Rendering-Verfahren, Beschleunigungsstrukturen und Dateiformate lassen sich ergänzen, ohne bestehende Logik neu zu schreiben.
- **Performance:** Die erste Version rechnet auf der CPU, nutzt alle Kerne und reduziert Schnittpunkttests durch eine Beschleunigungsstruktur, ohne den Speicherverbrauch aus den Augen zu verlieren. Ziel sind typische Demonstrationsszenen in etwa einer Minute. GPU-Beschleunigung ist eine mögliche spätere Erweiterung.
- **Zuverlässigkeit:** Die Anwendung läuft in jeder Situation stabil.
- **Plattformen:** Photon unterstützt Windows, Linux und macOS. Pflicht für die Abgabe ist ein unter Windows lauffähiges Programm.

## 3. Annahmen und Abhängigkeiten

| Bereich | Festlegung |
|---|---|
| Sprache und Laufzeit | C# mit .NET 10 LTS, SDK-Version über `global.json` fixiert |
| UI-Framework | Avalonia UI 12 |
| 3D-Vorschau | OpenGL 3.3+ (Core Profile) über OpenTK 4.9.4, eingebettet in die Avalonia-Oberfläche |
| Präsentationsmuster | MVVM mit CommunityToolkit.Mvvm (siehe 5.3) |
| Mathematik | `System.Numerics` (`Vector3`, `Matrix4x4`), einfache Genauigkeit (`float`) |
| Bildexport | SkiaSharp (siehe 5.11) |
| Tests | xUnit v3 |
| Eingabeformate | Wavefront OBJ/MTL für Modelle, gemeinsames Sichtdateiformat aller Gruppen (siehe 5.5) |
| Plattformen | Windows, Linux und macOS; Pflicht für die Abgabe ist Windows x64 (siehe 8.6) |
| Auslieferung | Self-contained Single-File-Anwendung pro Plattform |
| Zusammenarbeit | Git und GitHub; technische Dokumentation im GitHub Wiki, Planung mit GitHub Boards |

## 4. Architekturrelevante Anforderungen

| Anforderung | Umsetzung |
|---|---|
| OBJ/MTL-Modelle aus Dreiecken einlesen; nicht verarbeitbare Zeilen dürfen übersprungen werden | 5.10 |
| Freie Wahl der Sicht über ein Sichtkoordinatensystem (Ursprung in der Bildmitte, eine Einheit = ein Pixel), Rechtssysteme, Transformationen mit homogenen Matrizen | 5.4 |
| Weltkoordinaten als Rechtssystem: +X rechts, +Y oben, +Z zum Betrachter | 5.4 |
| Sichtdaten in einem Dateiformat ablegen, auf das sich alle Gruppen einigen | 5.5 |
| Szeneneinstellungen in einem standardisierten Format speichern | 5.5 |
| Punktförmige Lichtquellen frei platzieren | 5.5, 8.3 |
| 3D-Vorschau in Echtzeit für Objekte, Kamera und Lichtquellen, z. B. mit OpenGL | 5.4, 8.3 |
| Bildberechnung: Hintergrundstrahlung, diffuse (Lambert) und spiegelnde (Phong) Reflexion, Schattenstrahlen, Phong-Shading, rekursive Reflexions- und Brechungsstrahlen | 5.7 |
| Bild anzeigen und in gängigen Formaten speichern (Export mit SkiaSharp); die Bildberechnung bleibt unabhängig von der Grafikbibliothek | 5.11 |
| Menü für Modell-, Beleuchtungs- und Sichtdaten, Auflösung und Speichern; Standard-Dateidialoge | 5.3, 5.5 |
| Laufende Bildberechnung abbrechen | 5.9 |
| Optional: Fortschrittsanzeige mit sofortiger Anzeige berechneter Pixel; mehrere Bilder gleichzeitig | 5.8, 5.9 |
| Keine sichtbaren Bildfehler durch Gleitkomma-Rechenfehler | 5.12 |
| Keine Zugriffskonflikte zwischen Threads | 5.6, 5.8 |
| Fehler in Eingangsdaten und Einstellungen erkennen und melden | 5.14 |
| Beschleunigungsstruktur (z. B. BVH, Octree, kd-Baum) bei vertretbarem Speicherverbrauch | 5.13 |
| Typische Demonstrationsszenen in etwa einer Minute, durch Multithreading und BVH | 5.8, 5.13 |
| Zunächst CPU-basiert; GPU-Beschleunigung später als Erweiterung | 5.16 |
| Mindestens zwei Schichten; alle Applikationsklassen ohne GUI kompilierbar | 5.1, 5.2 |
| Objektorientierter Entwurf nach GRASP, GoF-Muster an geeigneten Stellen | 6 |
| Geschützte Erweiterungspunkte (andere Primitive, Transparenz und Brechung, Texturen) | 5.16 |
| Einheitliche Code-Richtlinien; Dokumentation aller Namensräume, Klassen, Attribute und Methoden | 5.17 |
| Unter Windows lauffähiges Programm (Pflicht); zusätzlich Linux und macOS | 8.6 |
| Abläufe, Fehler und Performance nachvollziehbar protokollieren | 5.15 |

## 5. Entscheidungen, Einschränkungen und Begründungen

### 5.1 Drei Projekte, fünf logische Schichten

**Entscheidung:** Die Anwendung besteht aus drei Projekten:

- `Photon.Core`: Datenmodell, Rendering und Dateiformate, ohne GUI.
- `Photon.Application`: ViewModels und Services, die den Ablauf steuern, ohne GUI.
- `Photon.App`: Avalonia-Oberfläche, OpenGL-Vorschau und Programmstart.

Die fünf logischen Schichten verteilen sich so: UI in `Photon.App`, Application in `Photon.Application`, Rendering, IO und Datenmodell als Namespaces in `Photon.Core`. Abhängigkeiten zeigen nur nach unten (Regeln in 7.2).

**Begründung:** Gefordert ist, dass alle Applikationsklassen ohne GUI kompilierbar sind. Dazu gehören auch die Klassen, die den Ablauf steuern; sie dürfen deshalb nicht im Avalonia-Projekt liegen. Ein eigenes Projekt macht diese Grenze für Compiler und CI sichtbar und erlaubt Unit-Tests der ViewModels ohne Oberfläche. Rendering, IO und Datenmodell als getrennte Projekte würden Build, Tests und CI aufwendiger machen, ohne eine Anforderung besser zu erfüllen; diese Grenzen sichern Namespaces und Reviews.

### 5.2 Strikte Entkopplung von der GUI

**Entscheidung:** `Photon.Core` und `Photon.Application` referenzieren keine UI- oder Grafikbibliothek (Avalonia, OpenTK, SkiaSharp, WPF). Die CI prüft das bei jedem Pull Request. Wo die Application-Schicht plattformabhängige Dienste braucht (Dateidialoge, Bildexport), definiert sie Schnittstellen in `Photon.Application.Platform`, die `Photon.App` implementiert.

**Begründung:** Erfüllt die Anforderung an GUI-freie Applikationsklassen, ermöglicht Tests ohne Oberfläche und erlaubt später eine andere Oberfläche, z. B. eine Kommandozeile, ohne Änderungen an Core und Application. Die Schnittstellen kehren die Abhängigkeit um: Die Application-Schicht legt fest, was sie braucht, die Oberfläche liefert es.

### 5.3 MVVM mit ViewModels in Photon.Application

**Entscheidung:** Die Oberfläche folgt dem Muster Model-View-ViewModel. Views (`Photon.App.Views`) enthalten nur Darstellung und leiten Eingaben per Data Binding und Commands an ViewModels (`Photon.Application.ViewModels`) weiter. Die ViewModels nutzen die Services, prüfen Eingaben und halten den Zustand der Oberfläche. Als Hilfsbibliothek dient CommunityToolkit.Mvvm (`ObservableObject`, `RelayCommand`), die keine UI-Abhängigkeit hat.

Ausnahme ist die OpenGL-Vorschau: Das Zeichnen liegt im Code-Behind der `PreviewView`, die Logik (Kamera bewegen, Lichtquellen platzieren) im `PreviewViewModel`.

**Begründung:** Avalonia ist auf MVVM ausgelegt. Die Logik hinter Menüs und Dialogen wird testbar, und die Views bleiben dünn.

### 5.4 Sichtmodell nach Vorgabe

**Entscheidung:** Das Weltkoordinatensystem ist ein Rechtssystem mit +X nach rechts, +Y nach oben und +Z zum Betrachter. Die `Camera` setzt die vorgegebene Sichtdefinition um:

- Ein Sichtkoordinatensystem (u, v, w) mit Ursprung in der Bildmitte; u + 1 ist ein Pixel nach rechts, v + 1 ein Pixel nach oben. Alle Koordinatensysteme sind Rechtssysteme, w zeigt also zum Betrachter.
- Die Lage des Sichtkoordinatensystems im Weltkoordinatensystem als homogene 4×4-Matrix (`Matrix4x4`) mit Rotation, Verschiebung und Maßstab.
- Die Bildgröße in Pixeln.
- Das Projektionszentrum in Sichtkoordinaten. Es muss vor der Bildebene liegen (w > 0).

Der Primärstrahl für Pixel (x, y), gezählt von links oben, verläuft vom Projektionszentrum durch den Pixelmittelpunkt `(x + 0,5 − Breite/2, Höhe/2 − (y + 0,5), 0)`. Beide Punkte werden mit der Matrix in Weltkoordinaten umgerechnet.

Die Auflösung ist damit Teil der Sicht. Ändert der Anwender sie, passt die Anwendung Maßstab und Projektionszentrum so an, dass Bildausschnitt und Blickwinkel gleich bleiben. Die OpenGL-Vorschau leitet ihre Matrizen aus derselben `Camera` ab.

**Einschränkung:** `System.Numerics` rechnet mit Zeilenvektoren (v · M), die übliche Schreibweise in Lehrbüchern mit Spaltenvektoren (M · v). Beim Übertragen von Formeln kehrt sich die Reihenfolge verketteter Matrizen um.

**Begründung:** Die Sichtdefinition ist für alle Gruppen gleich vorgegeben und Grundlage des gemeinsamen Sichtdateiformats. Weil Vorschau und Raytracer dieselbe Sichtdefinition verwenden, zeigt die Vorschau genau den Bildausschnitt, der gerendert wird.

### 5.5 Getrennte Modell-, Beleuchtungs- und Sichtdaten

**Entscheidung:** Eine Szene besteht aus drei Teilen, die getrennt geladen und gespeichert werden, wie es die Anforderungen an das Menü vorsehen:

| Teil | Klasse | Datei | Zuständige Klasse |
|---|---|---|---|
| Modell | `Model` | OBJ/MTL (nur lesen) | `ObjMtlImporter` |
| Beleuchtung | `Lighting` | Beleuchtungsdatei | `LightingFileHandler` |
| Sicht | `Camera` | Sichtdatei im gemeinsamen Format aller Gruppen | `ViewFileHandler` |

Jedes Dateiformat kennt genau eine Klasse. Lichtquellen und Kamera lassen sich zusätzlich in der Vorschau verändern; das erzeugt neue `Lighting`- bzw. `Camera`-Instanzen.

**Begründung:** Modell, Beleuchtung und Sicht lassen sich unabhängig kombinieren, z. B. dieselbe Beleuchtung für verschiedene Modelle. Das gemeinsame Sichtdateiformat wird zwischen den Gruppen abgestimmt und kann sich dabei noch ändern; weil nur `ViewFileHandler` es kennt, bleibt eine Änderung auf diese Klasse beschränkt.

### 5.6 Unveränderliche Daten während des Renderns

**Entscheidung:** `Model` (mit Meshes und Materialien), `Lighting`, `Camera` und `RenderSettings` sind nach dem Erzeugen unveränderlich. Eine `Scene` bündelt den aktuellen Stand aus `Model`, `Lighting` und `Camera`. Jede Änderung erzeugt neue Instanzen; ein laufender Rendervorgang arbeitet mit der `Scene`, mit der er gestartet wurde. Die `Bvh` gehört zu einem `Model` und wird nur neu aufgebaut, wenn ein anderes Modell geladen wird.

**Begründung:** Worker-Threads lesen gleichzeitig dieselben Daten. Sind diese unveränderlich, braucht es beim Lesen keine Sperren, und zwischen Oberfläche und Rendering kann keine Race Condition entstehen. Kamera und Lichtquellen ändern sich in der Vorschau ständig, die Geometrie selten; die aufwendig aufgebaute BVH bleibt bei diesen Änderungen erhalten.

### 5.7 Bildberechnung

**Entscheidung:** Die Farbe an einem Trefferpunkt setzt sich so zusammen:

```
I = Ia·Ka                                              Hintergrundstrahlung
  + Summe über alle nicht verschatteten Lichtquellen:
        Il · (Kd·max(0, N·L) + Ks·max(0, R·V)^Ns)      Lambert + Phong
  + kr · I(Reflexionsstrahl)                            rekursiv
  + kt · I(Brechungsstrahl)                             rekursiv
```

- Das `ILightingModel` (umgesetzt durch `PhongLighting`) berechnet den lokalen Anteil einschließlich der Schattenstrahlen. Der `RayTracer` steuert die Rekursion für Reflexion und Brechung.
- Die Brechung folgt dem Snelliusschen Brechungsgesetz; bei Totalreflexion wird nur reflektiert. Ob ein Strahl in ein Objekt eintritt oder es verlässt, ergibt sich aus dem Vorzeichen von N·D.
- Die Rekursion endet bei der maximalen Tiefe aus `RenderSettings` oder wenn der Beitrag eines Strahls unter einer Schwelle liegt.
- Phong-Shading: Die Normale am Trefferpunkt wird über baryzentrische Koordinaten aus den Eckpunktnormalen des Dreiecks interpoliert.
- Die Koeffizienten stammen aus der MTL-Datei: `Ka`, `Kd`, `Ks`, `Ns` (Phong-Exponent), `d` (Deckkraft, Transparenz kt = 1 − d) und `Ni` (Brechungsindex). Wie der Reflexionsanteil kr aus MTL abgeleitet wird, ist noch offen (Kapitel 9).

**Begründung:** Die Trennung von lokaler Beleuchtung (Strategy) und Rekursion hält beide Teile austauschbar und einzeln testbar. Reflexion und Brechung gehören zur Mindestanforderung und werden deshalb von Anfang an eingeplant, nicht erst als Erweiterung.

### 5.8 Multithreading und Live-Anzeige

**Entscheidung:** Der `RayTracer` verteilt die Bildzeilen mit `Parallel.For` auf die verfügbaren Kerne. Jede Zeile wird von genau einem Worker berechnet, der nur in seine eigenen Pixel im `FrameBuffer` schreibt. Ist eine Zeile fertig, markiert der Worker sie im `FrameBuffer` als fertig (Volatile-Schreibzugriff). Die Anzeige liest nur fertige Zeilen. Zustand, der pro Thread veränderlich sein muss (z. B. ein Zufallsgenerator für späteres Supersampling), ist thread-lokal.

**Begründung:** Zeilen sind fein genug für eine gleichmäßige Auslastung (ein Full-HD-Bild hat 1080 Zeilen), und der Verwaltungsaufwand bleibt gering. Durch die Markierung zeigt die Oberfläche berechnete Pixel ohne Verzögerung an, ohne je eine halb geschriebene Zeile zu lesen; Sperren sind dafür nicht nötig. Kacheln (Tiles) wären für den Cache günstiger und lassen sich später einführen, ohne die Schnittstelle zu ändern.

### 5.9 Abbruch, Fortschritt und mehrere Rendervorgänge

**Entscheidung:**

- Jeder Rendervorgang ist ein `RenderJob` mit eigener `Scene`, eigenen `RenderSettings`, eigenem `FrameBuffer`, eigener `CancellationTokenSource` und einem Status (läuft, fertig, abgebrochen, Fehler). Mehrere Jobs können gleichzeitig laufen und werden in eigenen Fenstern angezeigt.
- Der `RenderService` kennt das Rendering-Verfahren nur über das Interface `IRenderer`, das der `RayTracer` umsetzt. `Render(...)` ist synchron und rechnet intern parallel. Der `RenderService` startet den Aufruf mit `Task.Run`, damit der UI-Thread frei bleibt.
- Abgebrochen wird über das `CancellationToken`, das vor jeder Zeile geprüft wird. Ein Abbruch endet, wie in .NET üblich, mit einer `OperationCanceledException`; der Job erhält den Status „abgebrochen“, nicht „Fehler“. Das bis dahin berechnete Teilbild bleibt erhalten.
- Der Fortschritt ergibt sich aus der Zahl fertiger Zeilen im `FrameBuffer`. Das `RenderViewModel` liest Fortschritt und neue Zeilen in festem Takt, z. B. alle 100 ms mit `PeriodicTimer`.

**Begründung:** Der Kern kennt die Oberfläche nicht und braucht keinen eigenen Mechanismus für Fortschrittsmeldungen; die Anzeige holt sich den Stand in ihrem eigenen Takt und wird nicht mit Nachrichten überflutet. Da jeder Job seine Daten selbst besitzt, ist die optionale Anforderung „mehrere Bilder gleichzeitig“ ohne Umbau möglich. Eine synchrone Kern-API ist einfacher zu testen.

### 5.10 Import von OBJ/MTL

**Entscheidung:**

- Der `ObjMtlImporter` liest Dateien zeilenweise als Stream. In OBJ-Dateien verarbeitet er `v`, `vn`, `f`, `g`, `o`, `mtllib` und `usemtl`, in MTL-Dateien `newmtl`, `Ka`, `Kd`, `Ks`, `Ns`, `d`, `Ni` und `illum`.
- Nicht unterstützte Zeilen werden übersprungen, was ausdrücklich erlaubt ist, und je Schlüsselwort einmal als Warnung gemeldet.
- `f`-Zeilen mit mehr als drei Eckpunkten werden fächerförmig in Dreiecke zerlegt. Unterstützt werden die Indexformen `v`, `v/vt`, `v//vn` und `v/vt/vn` sowie negative (relative) Indizes.
- Fehlen Normalen (`vn`), berechnet der `ModelBuilder` Eckpunktnormalen aus den angrenzenden Dreiecken. Die Beispieldatei Teapot enthält keine Normalen.
- Jeder Wechsel mit `usemtl` beginnt ein neues `Mesh`; ein `Mesh` hat genau ein `Material`.

**Begründung:** Deckt die bereitgestellten Beispieldateien und gängige Exporte ab. Die Eckpunktnormalen sind Voraussetzung für Phong-Shading.

### 5.11 Bildanzeige und -export

**Entscheidung:** Der Kern liefert nur den `FrameBuffer` mit linearen Farbwerten. Das `RenderWindow` zeigt ihn über ein `WriteableBitmap` von Avalonia an. Gespeichert wird über `IImageExporter`; die Implementierung `SkiaImageExporter` in `Photon.App` kodiert das Bild mit SkiaSharp als PNG oder JPEG. Vor der Umwandlung in 8 Bit pro Kanal werden die Farbwerte auf [0, 1] begrenzt.

`Photon.App` referenziert SkiaSharp ausdrücklich, und zwar in der Version, die Avalonia mitbringt (derzeit 3.119.4).

**Begründung:** Für Anzeige und Speicherung dürfen die Funktionen der Grafikbibliothek genutzt werden, die Bildberechnung muss aber davon unabhängig bleiben. SkiaSharp ist für den Bildexport festgelegt und wird von Avalonia ohnehin verwendet; es kommt also keine weitere Bibliothek hinzu. Mit der Version von Avalonia gibt es keine zwei SkiaSharp-Versionen nebeneinander. Weitere Formate sind neue Implementierungen von `IImageExporter`.

### 5.12 Gleitkomma-Robustheit

**Entscheidung:**

- Gerechnet wird mit `float` und `System.Numerics`.
- Gleitkommazahlen werden nie mit `==` verglichen, sondern über `FloatComparison.NearlyEqual` mit der Toleranz `FloatComparison.Epsilon`.
- Sekundärstrahlen (Schatten, Reflexion, Brechung) starten über `Ray.CreateOffset` leicht versetzt von der Oberfläche, um Selbstschnitte (Ray Acne) zu vermeiden. Versetzt wird entlang der geometrischen Normalen des Dreiecks, bei Brechung zur Innenseite. Die interpolierte Normale dient nur der Beleuchtung.
- Schnittpunkttests akzeptieren nur Treffer mit einem Abstand größer als Epsilon.
- Interpolierte Normalen werden nach der Interpolation neu normiert.

**Begründung:** Kleine Rechenfehler dürfen keine sichtbaren Bildstörungen erzeugen. Die interpolierte Normale kann an Kanten unter die Oberfläche zeigen; ein Versatz entlang dieser Normalen würde Schattenartefakte erzeugen. `float` halbiert den Speicherbedarf gegenüber `double`, und `System.Numerics` nutzt SIMD. Die Regeln stehen auch im Style Guide und in der Review-Checkliste in `CONTRIBUTING.md`.

### 5.13 Beschleunigung und Speicher

**Entscheidung:**

- Als Beschleunigungsstruktur dient eine `Bvh` (Bounding Volume Hierarchy) hinter `IAccelerationStructure`. Ein Strahl testet nur Dreiecke in Boxen, die er schneidet; bei Schattenstrahlen endet die Suche beim ersten Treffer.
- Die `Bvh` speichert ihre Knoten in einem flachen Array und verweist über Indizes auf die Primitive.
- Ein `Mesh` speichert Eckpunkte und Normalen in gemeinsamen Arrays; ein `Triangle` verweist über drei Indizes darauf.

**Begründung:** Die Zahl der Schnittpunktberechnungen soll sinken, ohne dass der Speicherverbrauch aus dem Blick gerät. Indizierte Speicherung vermeidet Kopien gemeinsamer Eckpunkte. Flache Arrays reduzieren die Zahl der Objekte, entlasten den Garbage Collector und verbessern die Cache-Nutzung.

### 5.14 Fehlerbehandlung

**Entscheidung:**

- **Eingabedateien** (OBJ, MTL, Sicht- und Beleuchtungsdatei):
  - Nicht behebbare Fehler (Datei fehlt, ungültige Zahl, Index außerhalb des gültigen Bereichs) führen zu einer `InputFileException` mit Dateiname und Zeile. Der Ladevorgang wird abgebrochen, der bisherige Stand bleibt erhalten.
  - Behebbare Probleme (unbekanntes Schlüsselwort, fehlende MTL-Datei, unbekanntes Material) werden als Warnungen gesammelt. Fehlende Materialien ersetzt ein Standardmaterial.
- **Einstellungen:** Die ViewModels prüfen Eingaben wie Auflösung, Kameralage oder Lichtposition und zeigen Fehler direkt am Eingabefeld an (`INotifyDataErrorInfo`). Die Konstruktoren im Kern prüfen zusätzlich und werfen eine `ArgumentException`, z. B. bei einem `Ray` mit Nullvektor als Richtung oder einer `Camera` mit dem Projektionszentrum hinter der Bildebene.
- **Rendering:** Eine Exception in einem Worker beendet den Job mit Status „Fehler“. Der `RenderService` protokolliert sie, die Oberfläche zeigt eine Meldung, die Anwendung läuft weiter.
- **Letzte Instanz:** `Photon.App` protokolliert unbehandelte Exceptions zentral.

**Begründung:** Fehler in Eingangsdaten und Einstellungen müssen erkannt und verständlich gemeldet werden. Die Unterscheidung zwischen Fehler und Warnung lädt so viel wie möglich und informiert trotzdem vollständig.

### 5.15 Logging

**Entscheidung:** `Photon.Core` und `Photon.Application` protokollieren über `ILogger` aus `Microsoft.Extensions.Logging.Abstractions`. Klassen, denen kein Logger übergeben wird, verwenden `NullLogger`, damit Tests nichts konfigurieren müssen. Wohin geschrieben wird, legt `Photon.App` beim Start fest. Nach jedem Rendervorgang werden Kennzahlen protokolliert: Auflösung, Anzahl der Dreiecke, Aufbauzeit der BVH, Renderdauer und Strahlen pro Sekunde. Innerhalb der Pixelschleife wird nicht geloggt.

**Begründung:** Abläufe, Fehler und Performance werden nachvollziehbar, ohne dass Core und Application von einer konkreten Logging-Bibliothek abhängen. Die Kennzahlen machen Performance-Änderungen zwischen Versionen messbar.

### 5.16 Erweiterungspunkte

**Entscheidung:** Austauschbare Teile liegen hinter Interfaces; der `RayTracer` kennt nur die Interfaces, nie die konkreten Klassen.

| Erweiterung | Erweiterungspunkt | Was sich ändert |
|---|---|---|
| Andere Rendering-Verfahren (z. B. GPU-Beschleunigung, Path Tracing) | `IRenderer` | Neue Klasse neben `RayTracer`. Ein GPU-Renderer kommt in ein eigenes Projekt, damit `Photon.Core` frei von Grafikbibliotheken bleibt. |
| Andere Primitive (z. B. Kugel) | `IPrimitive` | Neue Klasse mit Schnittpunkttest und Bounding Box |
| Weitere Lichtarten (z. B. Flächenlicht) | `ILightSource` | Neue Klasse neben `PointLight` |
| Neue Materialien und Beleuchtungsmodelle | `Material`, `ILightingModel` | Neue Materialeigenschaften, neue Klasse neben `PhongLighting` |
| Andere Beschleunigungsstruktur (z. B. Octree, kd-Baum) | `IAccelerationStructure` | Neue Klasse neben `Bvh` |
| Texturen | `Material`, `Mesh` | Texturkoordinaten (`vt`) im `Mesh`, Textur im `Material`, Anzeige auch in der Vorschau |
| Weitere Bildformate | `IImageExporter` | Neue Implementierung in `Photon.App` |
| Weitere Modellformate | `Photon.Core.IO` | Neue Importer-Klasse, die einen `ModelBuilder` befüllt |
| Andere Oberfläche (z. B. Kommandozeile) | `Photon.Application` | Neues Projekt nutzt die Services direkt |

Transparenz und Brechung sind kein Erweiterungspunkt, sondern von Anfang an Teil der Bildberechnung (5.7).

**Begründung:** Neue Varianten kommen als neue Klassen hinzu, die bestehende Logik bleibt unverändert (Protected Variations, siehe 6.1).

### 5.17 Dokumentation im Code

**Entscheidung:**

- Alle Klassen, Methoden, Eigenschaften und Felder erhalten XML-Kommentare, auch private.
- Der Compiler prüft mit CS1591 nur öffentliche Elemente; kein Projekt unterdrückt diese Warnung. Alle übrigen Elemente prüft StyleCop.Analyzers in den Projekten unter `src/` mit den Regeln SA1600 bis SA1602 und den Optionen `documentPrivateElements` und `documentPrivateFields` in `stylecop.json`. Alle anderen StyleCop-Regeln sind abgeschaltet, weil CSharpier und die Namensregeln in `.editorconfig` Formatierung und Benennung schon abdecken.
- C# kennt keine XML-Kommentare für Namespaces. Jeder Namespace erhält deshalb eine Datei `NamespaceDoc.cs` mit einer statischen Klasse `NamespaceDoc`, deren Kommentar den Namespace beschreibt (Konvention von Sandcastle).

**Begründung:** Gefordert ist die Dokumentation aller Namensräume, Klassen, Attribute und Methoden. Eine Prüfung im Build verhindert, dass Lücken erst bei der Abgabe auffallen.

**Einschränkung:** Der Style Guide und das KI-Template im Wiki verlangen XML-Kommentare bisher nur für öffentliche bzw. interne Elemente und müssen entsprechend angepasst werden.

## 6. Entwurfsprinzipien und Muster

Der Entwurf folgt den GRASP-Prinzipien und setzt GoF-Muster an geeigneten Stellen ein.

### 6.1 GRASP

| Prinzip | Umsetzung |
|---|---|
| Information Expert | Jedes `IPrimitive` berechnet seinen Schnittpunkt und seine Bounding Box selbst; die `Camera` erzeugt ihre Primärstrahlen. |
| Creator | Der `ModelBuilder` erzeugt das `Model`, der `RenderService` den `RenderJob`; beide haben die dafür nötigen Daten. |
| Controller | Die ViewModels nehmen die Ereignisse der Oberfläche entgegen und delegieren an die Services. |
| Low Coupling, High Cohesion | Drei Projekte und fünf Schichten mit klaren Abhängigkeitsregeln (Kapitel 7); der `RayTracer` kennt nur Interfaces. |
| Polymorphism | `IRenderer`, `IPrimitive`, `ILightSource`, `ILightingModel`, `IAccelerationStructure`, `IImageExporter` |
| Pure Fabrication | `Bvh`, `ObjMtlImporter`, `ViewFileHandler` und `RenderService` sind keine Begriffe der Fachdomäne, sondern technische Klassen für Kohäsion und Wiederverwendung. |
| Indirection | Plattform-Schnittstellen zwischen Application und Avalonia; ViewModels zwischen Views und Services |
| Protected Variations | Interfaces an allen Erweiterungspunkten (5.16); das gemeinsame Sichtdateiformat ist in einer Klasse gekapselt (5.5). |

### 6.2 GoF-Muster

| Muster | Einsatz |
|---|---|
| Strategy | `IRenderer` mit `RayTracer`, `ILightingModel` mit `PhongLighting`, `IAccelerationStructure` mit `Bvh` |
| Builder | `ModelBuilder` baut das unveränderliche `Model` schrittweise auf und prüft es in `Build()` |
| Adapter | `SkiaImageExporter` und `AvaloniaFileDialogService` passen SkiaSharp bzw. Avalonia an die Plattform-Schnittstellen an |
| Facade | `RenderService` und `SceneService` bieten den ViewModels eine einfache Schnittstelle zu Rendering und IO |
| Command | Menüaktionen als `ICommand` (`RelayCommand`) in den ViewModels |
| Observer | Data Binding über `INotifyPropertyChanged` zwischen ViewModels und Views; der `SceneService` meldet Änderungen der Szene |

## 7. Schichten und Abhängigkeitsregeln

### 7.1 Logische Sicht

```mermaid
flowchart TD
    subgraph APP["Photon.App (Avalonia, OpenTK)"]
        UI["UI<br/>Photon.App.Views, .Platform"]
    end

    subgraph APPL["Photon.Application (ohne GUI)"]
        SVC["Application<br/>Photon.Application.ViewModels, .Services, .Platform"]
    end

    subgraph CORE["Photon.Core (ohne GUI)"]
        REND["Rendering<br/>Photon.Core.Rendering"]
        IO["IO<br/>Photon.Core.IO"]
        MODEL["Datenmodell<br/>Photon.Core.Scenes, .Imaging, .Mathematics"]
    end

    UI --> SVC
    UI -. "nur lesend" .-> MODEL
    SVC --> REND
    SVC --> IO
    SVC --> MODEL
    REND --> MODEL
    IO --> MODEL
```

| Schicht | Projekt | Namespaces | Zuständigkeit |
|---|---|---|---|
| UI | `Photon.App` | `Photon.App.Views`, `Photon.App.Platform` | Fenster, Menüs, OpenGL-Vorschau, Bildanzeige; Implementierungen der Plattform-Schnittstellen |
| Application | `Photon.Application` | `Photon.Application.ViewModels`, `.Services`, `.Platform` | Zustand der Oberfläche, Ablaufsteuerung, Rendervorgänge, Schnittstellen zu Plattformdiensten |
| Rendering | `Photon.Core` | `Photon.Core.Rendering` | Raytracing, Beleuchtungsmodelle, Beschleunigungsstrukturen |
| IO | `Photon.Core` | `Photon.Core.IO` | Lesen und Schreiben von Modell-, Beleuchtungs- und Sichtdateien |
| Datenmodell | `Photon.Core` | `Photon.Core.Scenes`, `.Imaging`, `.Mathematics` | Szene, Geometrie, Materialien, Licht, Kamera, Bildpuffer, mathematische Grundbausteine |

### 7.2 Abhängigkeitsregeln

| Schicht | darf verwenden | darf nicht verwenden |
|---|---|---|
| UI | Application; Datenmodell nur lesend (z. B. Meshes für die Vorschau, `FrameBuffer` für die Anzeige) | Rendering, IO |
| Application | Rendering, IO, Datenmodell | UI, GUI-Bibliotheken |
| Rendering | Datenmodell | IO, Application, UI |
| IO | Datenmodell | Rendering, Application, UI |
| Datenmodell | nur .NET | alle anderen Schichten |

Innerhalb des Datenmodells hängt `Mathematics` von nichts ab; `Scenes` und `Imaging` verwenden nur `Mathematics`.

Die Grenzen zwischen den Projekten sichern die Projektreferenzen und die CI (`scripts/check-architecture.sh`). Die Regeln zwischen den Namespaces in `Photon.Core` werden im Review geprüft.

## 8. Architektonische Sichten

### 8.1 Klassensicht Photon.Core

```mermaid
classDiagram
    namespace Core_Rendering {
        class IRenderer {
            <<interface>>
        }
        class RayTracer
        class RenderSettings
        class IAccelerationStructure {
            <<interface>>
        }
        class Bvh
        class ILightingModel {
            <<interface>>
        }
        class PhongLighting
    }

    namespace Core_IO {
        class ObjMtlImporter
        class LightingFileHandler
        class ViewFileHandler
    }

    namespace Core_Scenes {
        class Scene
        class Model
        class ModelBuilder
        class Mesh
        class Triangle
        class IPrimitive {
            <<interface>>
        }
        class Material
        class HitInfo
        class Lighting
        class ILightSource {
            <<interface>>
        }
        class PointLight
        class Camera
    }

    namespace Core_Imaging {
        class FrameBuffer
    }

    namespace Core_Mathematics {
        class Ray
        class Aabb
    }

    %% Rendering
    IRenderer <|.. RayTracer
    RayTracer ..> Scene : liest
    RayTracer --> IAccelerationStructure
    RayTracer --> ILightingModel
    RayTracer ..> RenderSettings
    RayTracer ..> FrameBuffer : schreibt
    IAccelerationStructure <|.. Bvh
    Bvh o-- IPrimitive
    ILightingModel <|.. PhongLighting
    PhongLighting ..> Lighting
    PhongLighting ..> IAccelerationStructure : Schattenstrahlen

    %% IO
    ObjMtlImporter ..> ModelBuilder : befüllt
    LightingFileHandler ..> Lighting : liest und schreibt
    ViewFileHandler ..> Camera : liest und schreibt

    %% Datenmodell
    Scene o-- Model
    Scene o-- Lighting
    Scene o-- Camera
    ModelBuilder ..> Model : erstellt
    Model *-- Mesh
    Model o-- IPrimitive
    Mesh *-- Triangle
    Mesh --> Material
    IPrimitive <|.. Triangle
    IPrimitive ..> HitInfo : liefert
    IPrimitive ..> Aabb
    HitInfo --> Material
    Lighting *-- ILightSource
    ILightSource <|.. PointLight
    Camera ..> Ray : erzeugt
```

### 8.2 Klassensicht Photon.Application und Photon.App

```mermaid
classDiagram
    namespace App_Views {
        class MainWindow
        class PreviewView
        class RenderWindow
    }

    namespace App_Platform {
        class SkiaImageExporter
        class AvaloniaFileDialogService
    }

    namespace Application_ViewModels {
        class MainViewModel
        class PreviewViewModel
        class RenderViewModel
    }

    namespace Application_Services {
        class SceneService
        class RenderService
        class RenderJob
    }

    namespace Application_Platform {
        class IImageExporter {
            <<interface>>
        }
        class IFileDialogService {
            <<interface>>
        }
    }

    namespace Core_Auszug {
        class Scene
        class IRenderer {
            <<interface>>
        }
        class FrameBuffer
        class ObjMtlImporter
        class LightingFileHandler
        class ViewFileHandler
    }

    %% Views und ViewModels
    MainWindow *-- PreviewView
    MainWindow ..> MainViewModel : bindet
    PreviewView ..> PreviewViewModel : bindet
    RenderWindow ..> RenderViewModel : bindet
    RenderWindow ..> FrameBuffer : zeigt fertige Zeilen

    MainViewModel --> SceneService
    MainViewModel --> RenderService
    MainViewModel --> IFileDialogService
    MainViewModel ..> RenderViewModel : erzeugt
    PreviewViewModel --> SceneService
    RenderViewModel --> RenderJob
    RenderViewModel --> IImageExporter
    RenderViewModel --> IFileDialogService

    %% Services
    SceneService --> Scene : aktueller Stand
    SceneService ..> ObjMtlImporter
    SceneService ..> LightingFileHandler
    SceneService ..> ViewFileHandler
    RenderService --> SceneService
    RenderService ..> RenderJob : erzeugt
    RenderService ..> IRenderer : startet
    RenderJob --> FrameBuffer

    %% Plattform
    IImageExporter <|.. SkiaImageExporter
    IFileDialogService <|.. AvaloniaFileDialogService
```

### 8.3 Klassenbeschreibungen

**Photon.App**

- **MainWindow:** Hauptfenster mit Menü (Modell, Beleuchtung und Sicht laden oder speichern, Auflösung wählen, Rendern) und eingebetteter Vorschau. Öffnet für jedes neue `RenderViewModel` ein `RenderWindow`.
- **PreviewView:** Vorschau mit OpenGL 3.3 (Core Profile, eigene Shader) über OpenTK. Zeichnet das Modell und die Lichtquellen als Symbole, standardmäßig durch die Render-Kamera; optional in einer freien Beobachteransicht, in der auch die Kamera als Sichtpyramide zu sehen ist. Maus- und Tastatureingaben gehen an das `PreviewViewModel`.
- **RenderWindow:** Zeigt einen Rendervorgang: das Bild mit allen fertigen Zeilen, den Fortschritt sowie Schaltflächen zum Abbrechen und Speichern.
- **SkiaImageExporter:** Implementiert `IImageExporter` und kodiert einen `FrameBuffer` mit SkiaSharp als PNG oder JPEG.
- **AvaloniaFileDialogService:** Implementiert `IFileDialogService` mit den Standard-Dateidialogen von Avalonia.

**Photon.Application**

- **MainViewModel:** Stellt die Menüaktionen als Commands bereit, prüft Eingaben wie die Auflösung und startet Rendervorgänge.
- **PreviewViewModel:** Setzt Kamerabewegungen und das Platzieren von Lichtquellen in neue `Camera`- bzw. `Lighting`-Instanzen um.
- **RenderViewModel:** Gehört zu genau einem `RenderJob`. Liest alle 100 ms Fortschritt und neue Zeilen, bietet Abbrechen und Speichern an.
- **SceneService:** Hält die aktuelle `Scene`, lädt und speichert Modell, Beleuchtung und Sicht über die IO-Schicht und meldet Änderungen.
- **RenderService:** Erzeugt `RenderJob`s aus dem aktuellen Stand, baut die `Bvh` einmal pro Modell auf, startet den `IRenderer` im Hintergrund und protokolliert die Kennzahlen.
- **RenderJob:** Ein Rendervorgang mit seiner `Scene`, seinen `RenderSettings`, seinem `FrameBuffer`, seiner `CancellationTokenSource`, seinem Status und seinen Kennzahlen.
- **IImageExporter, IFileDialogService:** Schnittstellen zu plattformabhängigen Diensten, die `Photon.App` implementiert.

**Photon.Core.Rendering**

- **IRenderer:** Schnittstelle für Rendering-Verfahren. Der `RayTracer` ist die erste Umsetzung; spätere Verfahren wie ein GPU-Renderer setzen dasselbe Interface um.
- **RayTracer:** Der Kernalgorithmus. Erzeugt für jedes Pixel über die `Camera` einen Primärstrahl, sucht den nächsten Treffer in der `IAccelerationStructure`, lässt den lokalen Anteil vom `ILightingModel` berechnen und verfolgt Reflexions- und Brechungsstrahlen rekursiv. Schreibt die Ergebnisse zeilenweise in den `FrameBuffer`.
- **RenderSettings:** Maximale Rekursionstiefe, Schwelle für den Abbruch der Rekursion, Hintergrundfarbe für Strahlen ohne Treffer.
- **IAccelerationStructure und Bvh:** Finden den nächsten Treffer eines Strahls bzw. prüfen, ob ein Schattenstrahl verdeckt ist, ohne jedes Primitive einzeln zu testen. Große leere Bereiche werden dabei sofort übersprungen.
- **ILightingModel und PhongLighting:** Berechnen die Farbe am Trefferpunkt aus Hintergrundstrahlung, diffuser und spiegelnder Reflexion aller nicht verschatteten Lichtquellen.

**Photon.Core.IO**

- **ObjMtlImporter:** Liest OBJ- und MTL-Dateien zeilenweise, befüllt einen `ModelBuilder` und sammelt Warnungen.
- **LightingFileHandler:** Liest und schreibt die Beleuchtungsdatei.
- **ViewFileHandler:** Liest und schreibt die Sichtdatei im gemeinsamen Format aller Gruppen. Einzige Klasse, die dieses Format kennt.

**Datenmodell (Photon.Core.Scenes, .Imaging, .Mathematics)**

- **Scene:** Unveränderlicher Stand aus `Model`, `Lighting` und `Camera`, mit dem gerendert wird.
- **Model und ModelBuilder:** Das `Model` enthält die Meshes und als flache Liste alle trefferbaren Primitive (die Dreiecke aller Meshes und später eigenständige Primitive wie Kugeln). Der `ModelBuilder` sammelt die Daten beim Import, berechnet fehlende Eckpunktnormalen und erzeugt mit `Build()` das unveränderliche `Model`.
- **Mesh und Triangle:** Ein `Mesh` hat gemeinsame Arrays für Eckpunkte und Normalen und genau ein `Material`. Ein `Triangle` verweist über drei Indizes auf seine Eckpunkte und interpoliert die Normale am Trefferpunkt.
- **IPrimitive:** Gemeinsame Schnittstelle für alles, was ein Strahl treffen kann. Liefert eine Bounding Box (`Aabb`) und den Schnittpunkt mit einem Strahl (`HitInfo`).
- **Material:** Koeffizienten aus der MTL-Datei: `Ka`, `Kd`, `Ks`, `Ns`, Transparenz und Brechungsindex sowie der Reflexionsanteil.
- **HitInfo:** Ergebnis eines Treffers: Abstand, Trefferpunkt, geometrische Normale, interpolierte Normale und Material.
- **Lighting, ILightSource und PointLight:** `Lighting` enthält die Hintergrundstrahlung und die Lichtquellen. `PointLight` ist eine punktförmige Lichtquelle mit Position und Intensität.
- **Camera:** Sichtdefinition (siehe 5.4). Erzeugt die Primärstrahlen.
- **FrameBuffer:** Bildpuffer mit einem linearen Farbwert pro Pixel und einer Markierung pro fertiger Zeile.
- **Ray, Aabb, FloatComparison:** Mathematische Grundbausteine: Strahl, achsenparallele Bounding Box und Gleitkommavergleich mit Toleranz.

### 8.4 Prozesssicht: Rendern

Der Anwender startet das Rendering über das Menü. Der `RenderService` legt einen `RenderJob` an und führt den `RayTracer` im Hintergrund aus. Parallel dazu zeigt das `RenderWindow` fertige Zeilen an. Der Anwender kann jederzeit abbrechen.

```mermaid
sequenceDiagram
    actor User as Anwender
    participant V as Views (UI-Thread)
    participant VM as ViewModels
    participant RS as RenderService
    participant RT as IRenderer (RayTracer)
    participant W as Worker-Threads

    User->>V: Menü: Rendern
    V->>VM: RenderCommand
    VM->>RS: Start(Einstellungen)
    RS->>RS: RenderJob mit aktueller Szene, FrameBuffer und CancellationTokenSource anlegen
    RS->>RS: BVH aufbauen, falls für dieses Modell noch keine existiert
    RS-)RT: Task.Run(Render)
    RS-->>VM: RenderJob
    VM-->>V: RenderWindow für den Job öffnen

    par Berechnung
        loop jede Bildzeile, verteilt über Parallel.For
            RT->>W: Zeile zuweisen
            W->>W: Token prüfen, Strahlen verfolgen, Zeile schreiben und als fertig markieren
        end
    and Live-Anzeige
        loop alle 100 ms, solange der Job läuft
            VM->>VM: Fortschritt und neue fertige Zeilen lesen
            VM-->>V: Bild und Fortschritt aktualisieren
        end
    end

    opt Anwender bricht ab
        User->>V: Abbrechen
        V->>VM: CancelCommand
        VM->>RS: Job abbrechen
        RS->>RS: CancellationTokenSource.Cancel()
        Note over W: Keine neuen Zeilen mehr, laufende Zeilen werden beendet
    end

    alt fertig
        RT-->>RS: Rückkehr, FrameBuffer vollständig
        RS->>RS: Status fertig, Kennzahlen protokollieren
    else abgebrochen
        RT-->>RS: OperationCanceledException
        RS->>RS: Status abgebrochen, Teilbild bleibt erhalten
    else Fehler
        RT-->>RS: Exception
        RS->>RS: Status Fehler, Exception protokollieren
    end
    VM-->>V: Endstatus anzeigen, Speichern möglich
```

### 8.5 Prozesssicht: Modell laden

Der Import läuft im Hintergrund, damit große Modelle die Oberfläche nicht blockieren. Das neue Modell ersetzt das alte erst, wenn der Import erfolgreich war. Beleuchtungs- und Sichtdateien werden nach demselben Muster geladen.

```mermaid
sequenceDiagram
    actor User as Anwender
    participant V as MainWindow (UI-Thread)
    participant VM as MainViewModel
    participant SS as SceneService
    participant IMP as ObjMtlImporter
    participant MB as ModelBuilder

    User->>V: Menü: Modell laden
    V->>VM: LoadModelCommand
    VM->>VM: Datei über IFileDialogService wählen
    VM->>SS: LoadModelAsync(Pfad)
    SS->>MB: neuen ModelBuilder anlegen
    SS-)IMP: Task.Run(Import(Pfad, ModelBuilder))

    loop jede Zeile der OBJ-Datei
        IMP->>IMP: Zeile parsen und prüfen, Unbekanntes überspringen
        IMP->>MB: Eckpunkte, Dreiecke, Materialien hinzufügen
    end

    alt Import erfolgreich
        IMP-->>SS: Warnungen
        SS->>MB: Build()
        MB-->>SS: Model (unveränderlich, Eckpunktnormalen berechnet)
        SS->>SS: Warnungen protokollieren, Modell in der Szene ersetzen
        SS-->>VM: neue Szene, Warnungen
        VM-->>V: Vorschau aktualisieren, Warnungen anzeigen
    else nicht behebbarer Fehler
        IMP-->>SS: InputFileException (Datei, Zeile)
        SS->>SS: Fehler protokollieren, bisheriges Modell behalten
        SS-->>VM: Fehler
        VM-->>V: Fehlermeldung anzeigen
    end
```

### 8.6 Implementierungs- und Verteilungssicht

| Projekt | Inhalt | Abhängigkeiten |
|---|---|---|
| `src/Photon.Core` | Datenmodell, Rendering, IO | nur .NET und `Microsoft.Extensions.Logging.Abstractions` |
| `src/Photon.Application` | ViewModels, Services, Plattform-Schnittstellen | `Photon.Core`, CommunityToolkit.Mvvm, `Microsoft.Extensions.Logging.Abstractions` |
| `src/Photon.App` | Views, OpenGL-Vorschau, Plattform-Implementierungen, Programmstart | `Photon.Application`, `Photon.Core`, Avalonia, OpenTK, SkiaSharp |
| `tests/Photon.Core.Tests` | Unit-Tests des Kerns; die Ordner spiegeln die Namespaces | `Photon.Core`, xUnit |
| `tests/Photon.Application.Tests` | Unit-Tests der ViewModels und Services ohne GUI | `Photon.Application`, xUnit |

Die Projekte unter `src/` binden zusätzlich StyleCop.Analyzers als Analyse-Werkzeug ein (5.17).

Ausgeliefert wird `Photon.App` als self-contained Single-File-Anwendung pro Plattform; beim Anwender ist keine .NET-Installation nötig. Unterstützt werden Windows, Linux und macOS, Pflicht für die Abgabe ist `win-x64`. Der Release-Workflow baut derzeit `win-x64` und `linux-x64`; `osx-arm64` ist vorbereitet, aber deaktiviert.

**Hinweis zum Namen `Photon.Application`:** Weil `Photon.App` dieses Projekt referenziert, findet der Compiler beim Namen `Application` im Namespace `Photon` zuerst den Namespace `Photon.Application` und erst danach `Avalonia.Application` aus den `using`-Direktiven. In `App.axaml.cs` muss die Basisklasse deshalb als `Avalonia.Application` geschrieben werden.

## 9. Offene Punkte

| Thema | Offene Frage |
|---|---|
| Repo-Struktur | Das Planungs-Excelsheet gibt eine Repository-Struktur vor. Mit `src/` und `tests/` abgleichen und das Repo bei Bedarf anpassen. |
| Sichtdateiformat | Mit allen Gruppen abstimmen. Dabei klären, ob auch Lichtquellen in das gemeinsame Format gehören. |
| Beleuchtungsdatei | Format festlegen, falls sie nicht Teil des gemeinsamen Formats wird (z. B. JSON). |
| MTL-Abbildung | Aus welchen MTL-Werten ergibt sich der Reflexionsanteil kr (z. B. `Ks` bei `illum` ≥ 3)? Wie wird `Ns = 0` behandelt? Die Beispieldatei Teapot enthält diesen Wert; als Phong-Exponent würde er die ganze Fläche mit Glanzlicht überziehen. |
| Harte Kanten | Smoothing Groups (`s`) auswerten oder alle Kanten glätten? |
| Pakete | `Microsoft.Extensions.Logging.Abstractions`, CommunityToolkit.Mvvm und StyleCop.Analyzers im Team freigeben (`CONTRIBUTING.md`) und den Ausgabekanal für das Logging wählen. |
| Performance-Ziel | Referenzszene, Auflösung und Referenzrechner für das Ziel „etwa eine Minute“ festlegen. |
| macOS | Die CI läuft bisher nur unter Linux, und der Release-Build für `osx-arm64` ist deaktiviert (macOS-Runner kosten auf privaten Repos die zehnfachen Minuten). OpenGL 3.3 ist unter macOS verfügbar, gilt dort aber als veraltet. Das OpenGL-Control in Avalonia früh auf macOS testen und klären, ob der Release-Build aktiviert oder macOS vor jedem Release manuell getestet wird. |
| Namespace-Regeln | Die Regeln aus 7.2 innerhalb von `Photon.Core` automatisch prüfen (z. B. mit einem ArchUnitNET-Test) oder weiter nur im Review? |
