# Architecture Notebook

> **KI-Hinweis:** Grundlage dieses Architecture Notebooks ist ein gemeinsames Brainstorming des Teams. Darauf aufbauend wurde das Dokument mit Unterstützung von Claude (Anthropic) aufgebaut und ausformuliert. Auch die Abgleiche mit dem Code (Stand LCA und Stand 21.12.2026) wurden mit Claude erstellt.

## 1. Zweck

Dieses Dokument beschreibt die Philosophie, Entscheidungen, Einschränkungen, wesentlichen Elemente und übergreifenden Aspekte des Systems, die den Entwurf und die Implementierung des Raytracers „Photon“ prägen. Grundlage sind die Anforderungen der Projekteinführung und die Festlegungen des Teams im Wiki. Bei Widersprüchen haben die Anforderungen der Projekteinführung Vorrang.

Das Dokument ist die Referenz für Reviews: Weicht Code davon ab, wird entweder der Code angepasst oder die Entscheidung hier bewusst geändert. Es wird wie die übrige technische Dokumentation im GitHub Wiki gepflegt.

**Umsetzungsstand:** Das Dokument beschreibt die Zielarchitektur. Abgeglichen ist es mit dem Branch `dev` vom 21.12.2026 (Commit `73a06c9`). Klassen, die im Code noch nicht existieren, sind in den Diagrammen mit `<<geplant>>` und in den Klassenbeschreibungen (8.3) mit „(geplant)“ gekennzeichnet. Wo der Code bewusst noch vom Zielbild abweicht, steht ein Hinweis *Umsetzungsstand*.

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

**Entscheidung:** `Photon.Core` und `Photon.Application` referenzieren keine UI- oder Grafikbibliothek (Avalonia, OpenTK, SkiaSharp, WPF). Die CI prüft das bei jedem Pull Request. Wo plattformabhängige Dienste gebraucht werden, legen die unteren Schichten Schnittstellen fest, die `Photon.App` implementiert: `IImageExporter` liegt in `Photon.Core.Imaging`, weil er nur den `FrameBuffer` des Kerns braucht; Schnittstellen für Dienste der Oberfläche wie Dateidialoge kommen nach `Photon.Application.Platform`.

**Begründung:** Erfüllt die Anforderung an GUI-freie Applikationsklassen, ermöglicht Tests ohne Oberfläche und erlaubt später eine andere Oberfläche, z. B. eine Kommandozeile, ohne Änderungen an Core und Application. Die Schnittstellen kehren die Abhängigkeit um: Die Application-Schicht legt fest, was sie braucht, die Oberfläche liefert es.

### 5.3 MVVM mit ViewModels in Photon.Application

**Entscheidung:** Die Oberfläche folgt dem Muster Model-View-ViewModel. Views (`Photon.App.Views`) enthalten nur Darstellung und leiten Eingaben per Data Binding und Commands an ViewModels (`Photon.Application.ViewModels`) weiter. Die ViewModels nutzen die Services, prüfen Eingaben und halten den Zustand der Oberfläche. Als Hilfsbibliothek dient CommunityToolkit.Mvvm (`ObservableObject`, `RelayCommand`), die keine UI-Abhängigkeit hat.

Ausnahme ist die OpenGL-Vorschau: Das Zeichnen liegt im `ModelPreviewControl`, im `TriangleRenderer` und im `LightMarkerRenderer`, die Logik (Kamera bewegen, Lichtquellen platzieren) im `PreviewViewModel` (derzeit noch im `MainWindowViewModel`, siehe 8.2).

**Begründung:** Avalonia ist auf MVVM ausgelegt. Die Logik hinter Menüs und Dialogen wird testbar, und die Views bleiben dünn.

### 5.4 Sichtmodell nach Vorgabe

**Entscheidung:** Das Weltkoordinatensystem ist ein Rechtssystem mit +X nach rechts, +Y nach oben und +Z zum Betrachter. Die `Camera` setzt die vorgegebene Sichtdefinition um:

- Ein Sichtkoordinatensystem (u, v, w) mit Ursprung in der Bildmitte; u + 1 ist ein Pixel nach rechts, v + 1 ein Pixel nach oben. Alle Koordinatensysteme sind Rechtssysteme, w zeigt also zum Betrachter.
- Die Lage des Sichtkoordinatensystems im Weltkoordinatensystem als homogene 4×4-Matrix (`Matrix4x4`) mit Rotation, Verschiebung und Maßstab.
- Die Bildgröße in Pixeln.
- Das Projektionszentrum in Sichtkoordinaten. Es muss vor der Bildebene liegen (w > 0).

Der Primärstrahl für Pixel (x, y), gezählt von links oben, verläuft vom Projektionszentrum durch den Pixelmittelpunkt `(x + 0,5 − Breite/2, Höhe/2 − (y + 0,5), 0)`. Beide Punkte werden mit der Matrix in Weltkoordinaten umgerechnet.

Die Auflösung ist damit Teil der Sicht. Ändert der Anwender sie, passt die Anwendung Maßstab und Projektionszentrum so an, dass Bildausschnitt und Blickwinkel gleich bleiben. Die OpenGL-Vorschau leitet ihre Matrizen aus derselben `Camera` ab.

*Umsetzungsstand:* Die Anwendung erzeugt die `Camera` derzeit über `Camera.FrameBounds`: Die Kamera blickt immer auf die Mitte der Bounding Box des Modells; der Anwender wählt nur Drehung (`Quaternion`) und Zoom. Eine frei gewählte Lage und das Laden einer Sichtdatei folgen mit dem `ViewFileHandler` (Kapitel 9). Der allgemeine Konstruktor `Camera(viewToWorld, width, height, projectionCenter)` unterstützt die vollständige Sichtdefinition bereits.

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

**Entscheidung:** `Model` (mit Meshes und Materialien), `Lighting`, `Camera` und `RenderSettings` sind nach dem Erzeugen unveränderlich. Eine `Scene` bündelt den aktuellen Stand aus `Model`, `Lighting` und `Camera`. Jede Änderung erzeugt neue Instanzen; ein laufender Rendervorgang arbeitet mit der `Scene`, mit der er gestartet wurde. Die Beschleunigungsstruktur hängt nur vom `Model` ab; Ziel ist, sie nur neu aufzubauen, wenn ein anderes Modell geladen wird.

*Umsetzungsstand:* Der `RayTracer` erhält im Konstruktor einen `AccelerationStructureCreator` (z. B. `AccelerationStructureFactory.CreateBvh`) und baut damit zu Beginn **jedes** `Render`-Aufrufs eine neue Struktur auf. Die Aufbauzeit wird getrennt gemessen (`RenderStatistics`). Bei sehr großen Modellen kostet das spürbar Zeit (al26 mit 1,6 Mio. Dreiecken: etwa 7 s pro Rendervorgang, siehe `Dokumentation/Benchmark-Kacheln.md`). Ob die Struktur pro Modell zwischengespeichert wird, ist offen (Kapitel 9).

**Begründung:** Worker-Threads lesen gleichzeitig dieselben Daten. Sind diese unveränderlich, braucht es beim Lesen keine Sperren, und zwischen Oberfläche und Rendering kann keine Race Condition entstehen. Kamera und Lichtquellen ändern sich in der Vorschau ständig, die Geometrie selten; eine einmal aufgebaute BVH kann deshalb für viele Rendervorgänge wiederverwendet werden.

### 5.7 Bildberechnung

**Entscheidung:** Die Farbe an einem Trefferpunkt setzt sich so zusammen:

```
I = Ia·Kd                                              Hintergrundstrahlung
  + Summe über alle nicht verschatteten Lichtquellen:
        Il · (Kd·max(0, N·L) + Ks·max(0, R·V)^Ns)      Lambert + Phong
  + kr · I(Reflexionsstrahl)                            rekursiv
  + kt · I(Brechungsstrahl)                             rekursiv
```

- Das `ILightingModel` (umgesetzt durch `PhongLighting`) berechnet den lokalen Anteil einschließlich der Schattenstrahlen. Der `RayTracer` steuert die Rekursion für Reflexion und Brechung.
- Die Brechung folgt dem Snelliusschen Brechungsgesetz; bei Totalreflexion wird nur reflektiert. Ob ein Strahl in ein Objekt eintritt oder es verlässt, ergibt sich aus dem Vorzeichen von N·D.
- Die Rekursion endet bei der maximalen Tiefe aus `RenderSettings` oder wenn der Beitrag eines Strahls unter einer Schwelle liegt.
- Phong-Shading: Die Normale am Trefferpunkt wird über baryzentrische Koordinaten aus den Eckpunktnormalen des Dreiecks interpoliert.
- Die Koeffizienten stammen aus der MTL-Datei: `Kd`, `Ks`, `Ns` (Phong-Exponent), `d` (Deckkraft, Transparenz kt = 1 − d) und `Ni` (Brechungsindex). Wie der Reflexionsanteil kr aus MTL abgeleitet wird, ist noch offen (Kapitel 9).
- Die Hintergrundstrahlung wird mit `Kd` statt mit `Ka` gewichtet. `Ka` wird eingelesen, aber nicht verwendet: Blender schreibt für jedes Material `Ka 1 1 1`, wodurch alle Flächen denselben grauen Grundton bekämen und dunkle Farben verblassen würden.
- Die Normale wird zur Seite des Betrachters gedreht, damit auch Rückseiten und Dreiecke mit umgekehrter Eckpunktreihenfolge beleuchtet werden.
- *Umsetzungsstand:* `PhongLighting` berechnet Hintergrundstrahlung, Lambert, Phong und Schattenstrahlen und begrenzt das Ergebnis auf [0, 1]. Die Rekursion für Reflexion und Brechung fehlt noch; `RenderSettings.MaxDepth` ist angelegt, wird aber noch nicht ausgewertet. Mit der Rekursion muss die Begrenzung an das Ende der Rekursion wandern. `Material.Reflectivity` existiert, der `ObjMtlImporter` belegt sie aber noch nicht aus der MTL-Datei (Kapitel 9). Die Hintergrundstrahlung setzt das `MainWindowViewModel` bis zur Beleuchtungsdatei fest auf 0,15.

**Begründung:** Die Trennung von lokaler Beleuchtung (Strategy) und Rekursion hält beide Teile austauschbar und einzeln testbar. Reflexion und Brechung gehören zur Mindestanforderung und werden deshalb von Anfang an eingeplant, nicht erst als Erweiterung.

### 5.8 Multithreading und Live-Anzeige

**Entscheidung:**

- Der `FrameBuffer` teilt das Bild in rechteckige Kacheln (`Tile`), standardmäßig 16 × 16 Pixel (`FrameBuffer.DefaultTileSize`). Kacheln am rechten und unteren Rand sind kleiner, wenn die Bildgröße kein Vielfaches der Kachelgröße ist.
- Der `RayTracer` verteilt die Kacheln mit `Parallel.For` auf die Kerne. Jede Kachel wird von genau einem Worker berechnet, der nur in seine eigenen Pixel schreibt.
- Ist eine Kachel fertig, markiert der Worker sie mit `FrameBuffer.MarkTileCompleted`. `Interlocked.Exchange` macht dabei alle Pixel der Kachel sichtbar, bevor die Markierung sichtbar wird, und zählt fertige Kacheln und Pixel mit. Die Anzeige kopiert nur fertige Kacheln.
- Wie viele Kerne rechnen, legt `RenderSettings.MaxDegreeOfParallelism` fest. Die Anwendung lässt einen Kern frei, weil der Timer für die Live-Anzeige ebenfalls im Thread-Pool läuft und sonst erst nach dem Rendern zum Zug käme.
- Zustand, der pro Thread veränderlich sein muss (z. B. ein Zufallsgenerator für späteres Supersampling), ist thread-lokal.

**Begründung:** Durch die Markierung zeigt die Oberfläche berechnete Pixel ohne Verzögerung an, ohne je eine halb geschriebene Kachel zu lesen; Sperren sind dafür nicht nötig. Die Kachelgröße wurde gemessen (#240, `Dokumentation/Benchmark-Kacheln.md`): 16 × 16 war beim großen Modell al26 rund 9 % schneller als Zeilen und bei kleinen Modellen etwa gleichauf. Große Kacheln (ab 64 × 64) sind deutlich langsamer, weil sich die Arbeit dann ungleich auf die Kerne verteilt. Zeilen bleiben als Sonderfall möglich (Kacheln mit Bildbreite × 1 Pixel).

### 5.9 Abbruch, Fortschritt und mehrere Rendervorgänge

**Entscheidung:**

- Jeder Rendervorgang ist ein `RenderJob` (`Photon.Application.Services`) mit eigener `Scene`, eigenen `RenderSettings`, eigenem `FrameBuffer`, eigener `CancellationTokenSource` und einem `RenderJobStatus` (`Created`, `Running`, `Completed`, `Cancelled`, `Failed`). Ein Job kann nur einmal gestartet werden.
- Zu jedem Job gehört genau ein `RenderViewModel` und ein `RenderWindow`. Mehrere Jobs können gleichzeitig laufen. Nach dem Start leert das Hauptfenster die Szene, damit der Anwender schon das nächste Modell vorbereiten kann; über „Szene bearbeiten“ im Renderfenster wird der Stand zum Startzeitpunkt (`SceneSnapshot`) wiederhergestellt.
- Der Job kennt das Rendering-Verfahren nur über das Interface `IRenderer`, das der `RayTracer` umsetzt. `Render(...)` ist synchron, rechnet intern parallel und liefert `RenderStatistics`. `RenderJob.RunAsync` startet den Aufruf mit `Task.Run`, damit der UI-Thread frei bleibt.
- Abgebrochen wird über das `CancellationToken`: `Parallel.For` startet danach keine neuen Kacheln mehr, und laufende Kacheln prüfen es vor jeder Pixelzeile. Ein Abbruch endet, wie in .NET üblich, mit einer `OperationCanceledException`; der Job erhält den Status „abgebrochen“, nicht „Fehler“. Das bis dahin berechnete Teilbild bleibt sichtbar. Schließt der Anwender das Renderfenster während des Renderns, wird der Job ebenfalls abgebrochen.
- Der Fortschritt ergibt sich aus der Zahl fertiger Pixel im `FrameBuffer`. Das `RenderViewModel` liest Fortschritt, Laufzeit und neue Kacheln alle 100 ms mit `PeriodicTimer` und meldet sie über das Ereignis `FrameUpdated` an das `RenderWindow`.
- *Umsetzungsstand:* Einen `RenderService` gibt es noch nicht. Das `MainWindowViewModel` erzeugt das `RenderViewModel` (und damit den `RenderJob`) selbst und protokolliert die Kennzahlen.

**Begründung:** Der Kern kennt die Oberfläche nicht und braucht keinen eigenen Mechanismus für Fortschrittsmeldungen; die Anzeige holt sich den Stand in ihrem eigenen Takt und wird nicht mit Nachrichten überflutet. Da jeder Job seine Daten selbst besitzt, ist die optionale Anforderung „mehrere Bilder gleichzeitig“ ohne Umbau möglich. Eine synchrone Kern-API ist einfacher zu testen.

### 5.10 Import von OBJ/MTL

**Entscheidung:**

- Der `ObjMtlImporter` liest Dateien zeilenweise als Stream. In OBJ-Dateien verarbeitet er `v`, `vn`, `f`, `g`, `o`, `mtllib` und `usemtl`, in MTL-Dateien `newmtl`, `Ka`, `Kd`, `Ks`, `Ns`, `d`, `Ni` und `illum`.
- Nicht unterstützte Zeilen werden übersprungen, was ausdrücklich erlaubt ist, und je Schlüsselwort einmal als Warnung gemeldet.
- `f`-Zeilen mit mehr als drei Eckpunkten werden fächerförmig in Dreiecke zerlegt. Unterstützt werden die Indexformen `v`, `v/vt`, `v//vn` und `v/vt/vn` sowie negative (relative) Indizes.
- Fehlen Normalen (`vn`), berechnet der `ModelBuilder` Eckpunktnormalen aus den angrenzenden Dreiecken, gewichtet nach Fläche und über Materialgrenzen hinweg, damit dort keine Kante sichtbar wird. Die Beispieldatei Teapot enthält keine Normalen.
- Eine `vn`-Zeile mit Nullvektor führt nicht zum Abbruch, sondern zu einer Warnung. Der Importer registriert einen Platzhalter (`ModelBuilder.AddPlaceholderNormal`), damit die Indizes späterer Normalen gültig bleiben; Ecken, die darauf verweisen, erhalten die berechnete Eckpunktnormale.
- Jeder Wechsel mit `usemtl` beginnt ein neues `Mesh`; ein `Mesh` hat genau ein `Material`.

**Begründung:** Deckt die bereitgestellten Beispieldateien und gängige Exporte ab. Die Eckpunktnormalen sind Voraussetzung für Phong-Shading.

### 5.11 Bildanzeige und -export

**Entscheidung:** Der Kern liefert nur den `FrameBuffer` mit linearen Farbwerten. Das `RenderWindow` zeigt ihn über ein `WriteableBitmap` von Avalonia an; `FrameBufferBitmap.CopyCompletedTiles` kopiert dabei nur Kacheln, die seit der letzten Aktualisierung fertig geworden sind. Gespeichert werden kann nur ein vollständig berechnetes Bild. Gespeichert wird über `IImageExporter` (in `Photon.Core.Imaging`); die Implementierung `SkiaImageExporter` in `Photon.App.Platform.Skia` kodiert das Bild mit SkiaSharp als PNG. Für Anzeige und Export rechnet der `SrgbConverter` die linearen Farbwerte in 8 Bit pro Kanal um: Er begrenzt sie auf [0, 1] und wendet die sRGB-Kodierung an, damit das Bild auf dem Bildschirm und in der Datei gleich hell erscheint. *Umsetzungsstand:* JPEG ist noch nicht umgesetzt.

`Photon.App` referenziert SkiaSharp ausdrücklich, und zwar in der Version, die Avalonia mitbringt (derzeit 3.119.4).

**Begründung:** Für Anzeige und Speicherung dürfen die Funktionen der Grafikbibliothek genutzt werden, die Bildberechnung muss aber davon unabhängig bleiben. SkiaSharp ist für den Bildexport festgelegt und wird von Avalonia ohnehin verwendet; es kommt also keine weitere Bibliothek hinzu. Mit der Version von Avalonia gibt es keine zwei SkiaSharp-Versionen nebeneinander. Weitere Formate erweitern `IImageExporter`, das bisher nur `ExportPngAsync` anbietet.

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
- Ein `Mesh` speichert Eckpunkte und Normalen in gemeinsamen Arrays; ein `MeshTriangle` verweist über drei Indizes darauf.
- `BruteForceAccelerationStructure` testet jedes Primitive einzeln. Sie dient als Referenz, um die Ergebnisse der `Bvh` in Tests zu prüfen und ihre Beschleunigung zu messen.

**Begründung:** Die Zahl der Schnittpunktberechnungen soll sinken, ohne dass der Speicherverbrauch aus dem Blick gerät. Indizierte Speicherung vermeidet Kopien gemeinsamer Eckpunkte. Flache Arrays reduzieren die Zahl der Objekte, entlasten den Garbage Collector und verbessern die Cache-Nutzung.

### 5.14 Fehlerbehandlung

**Entscheidung:**

- **Eingabedateien** (OBJ, MTL, Sicht- und Beleuchtungsdatei):
  - Nicht behebbare Fehler (Datei fehlt, ungültige Zahl, Index außerhalb des gültigen Bereichs) führen zu einer `InputFileException` mit Dateiname und Zeile (*Umsetzungsstand:* der `ObjMtlImporter` wirft derzeit eine `FormatException`, deren Meldung Dateiname und Zeile enthält). Der Ladevorgang wird abgebrochen, der bisherige Stand bleibt erhalten.
  - Behebbare Probleme (unbekanntes Schlüsselwort, fehlende MTL-Datei, unbekanntes Material) werden als Warnungen gesammelt. Fehlende Materialien ersetzt ein Standardmaterial.
- **Einstellungen:** Die ViewModels prüfen Eingaben wie Auflösung, Kameralage oder Lichtposition und zeigen Fehler direkt am Eingabefeld an (`INotifyDataErrorInfo`). Die Konstruktoren im Kern prüfen zusätzlich und werfen eine `ArgumentException`, z. B. bei einem `Ray` mit Nullvektor als Richtung oder einer `Camera` mit dem Projektionszentrum hinter der Bildebene.
- **Rendering:** Eine Exception in einem Worker beendet den Job mit Status „Fehler“. `Parallel.For` sammelt die Exceptions aller Worker; der `RayTracer` wirft die erste davon weiter, damit Aufrufer dieselben Exception-Typen sehen wie bei einem einzelnen Thread. Der Fehler wird protokolliert (derzeit im `MainWindowViewModel`, später im `RenderService`), das Renderfenster zeigt „Render failed.“, die Anwendung läuft weiter.
- **Letzte Instanz:** `Photon.App` protokolliert unbehandelte Exceptions zentral.

**Begründung:** Fehler in Eingangsdaten und Einstellungen müssen erkannt und verständlich gemeldet werden. Die Unterscheidung zwischen Fehler und Warnung lädt so viel wie möglich und informiert trotzdem vollständig.

### 5.15 Logging

**Entscheidung:** `Photon.Core` und `Photon.Application` protokollieren über `ILogger` aus `Microsoft.Extensions.Logging.Abstractions`. Klassen, denen kein Logger übergeben wird, verwenden `NullLogger`, damit Tests nichts konfigurieren müssen. Wohin geschrieben wird, legt `Photon.App` beim Start fest: `LoggingSetup` schreibt auf die Konsole und über den `FileLoggerProvider` in eine Logdatei. Nach jedem Rendervorgang werden die `RenderStatistics` protokolliert, die der `IRenderer` zurückgibt: Auflösung, Anzahl der Dreiecke, Aufbauzeit der Beschleunigungsstruktur, Renderdauer und Strahlen pro Sekunde (bisher nur Primärstrahlen, also ein Strahl pro Pixel). Innerhalb der Pixelschleife wird nicht geloggt.

**Begründung:** Abläufe, Fehler und Performance werden nachvollziehbar, ohne dass Core und Application von einer konkreten Logging-Bibliothek abhängen. Die Kennzahlen machen Performance-Änderungen zwischen Versionen messbar.

### 5.16 Erweiterungspunkte

**Entscheidung:** Austauschbare Teile liegen hinter Interfaces; der `RayTracer` kennt nur die Interfaces, nie die konkreten Klassen.

| Erweiterung | Erweiterungspunkt | Was sich ändert |
|---|---|---|
| Andere Rendering-Verfahren (z. B. GPU-Beschleunigung, Path Tracing) | `IRenderer` | Neue Klasse neben `RayTracer`. Ein GPU-Renderer kommt in ein eigenes Projekt, damit `Photon.Core` frei von Grafikbibliotheken bleibt. |
| Andere Primitive (z. B. Kugel) | `IPrimitive` | Neue Klasse mit Schnittpunkttest und Bounding Box |
| Weitere Lichtarten (z. B. Flächenlicht) | `ILightSource` | Neue Klasse neben `PointLight` |
| Neue Materialien und Beleuchtungsmodelle | `Material`, `ILightingModel` | Neue Materialeigenschaften, neue Klasse neben `PhongLighting` |
| Andere Beschleunigungsstruktur (z. B. Octree, kd-Baum) | `IAccelerationStructure`, `AccelerationStructureCreator` | Neue Klasse neben `Bvh` und eine Methode in `AccelerationStructureFactory`, die dem `RayTracer` übergeben wird |
| Texturen | `Material`, `Mesh` | Texturkoordinaten (`vt`) im `Mesh`, Textur im `Material`, Anzeige auch in der Vorschau |
| Weitere Bildformate | `IImageExporter` | Neue Methode in `IImageExporter` und ihre Umsetzung in `SkiaImageExporter` (`Photon.App`) |
| Weitere Modellformate | `Photon.Core.InputOutput` | Neue Importer-Klasse, die einen `ModelBuilder` befüllt |
| Andere Oberfläche (z. B. Kommandozeile) | `Photon.Application` | Neues Projekt nutzt die Services direkt |

Transparenz und Brechung sind kein Erweiterungspunkt, sondern von Anfang an Teil der Bildberechnung (5.7).

**Begründung:** Neue Varianten kommen als neue Klassen hinzu, die bestehende Logik bleibt unverändert (Protected Variations, siehe 6.1).

### 5.17 Dokumentation im Code

**Entscheidung:**

- Alle Klassen, Methoden, Eigenschaften und Felder erhalten XML-Kommentare, auch private.
- Der Compiler prüft mit CS1591 nur öffentliche Elemente; kein Projekt unterdrückt diese Warnung. Alle übrigen Elemente prüft StyleCop.Analyzers in den Projekten unter `Software/Quellen/src/` mit den Regeln SA1600 bis SA1602 und den Optionen `documentPrivateElements` und `documentPrivateFields` in `stylecop.json`. Alle anderen StyleCop-Regeln sind abgeschaltet, weil CSharpier und die Namensregeln in `.editorconfig` Formatierung und Benennung schon abdecken.
- C# kennt keine XML-Kommentare für Namespaces. Jeder Namespace erhält deshalb eine Datei `NamespaceDoc.cs` mit einer statischen Klasse `NamespaceDoc`, deren Kommentar den Namespace beschreibt (Konvention von Sandcastle).

**Begründung:** Gefordert ist die Dokumentation aller Namensräume, Klassen, Attribute und Methoden. Eine Prüfung im Build verhindert, dass Lücken erst bei der Abgabe auffallen.

**Einschränkung:** Der Style Guide und das KI-Template im Wiki verlangen XML-Kommentare bisher nur für öffentliche bzw. interne Elemente und müssen entsprechend angepasst werden.

## 6. Entwurfsprinzipien und Muster

Der Entwurf folgt den GRASP-Prinzipien und setzt GoF-Muster an geeigneten Stellen ein.

### 6.1 GRASP

| Prinzip | Umsetzung |
|---|---|
| Information Expert | Jedes `IPrimitive` berechnet seinen Schnittpunkt und seine Bounding Box selbst; die `Camera` erzeugt ihre Primärstrahlen. |
| Creator | Der `ModelBuilder` erzeugt das `Model`, das `RenderViewModel` seinen `RenderJob`, der `FrameBuffer` seine `Tile`s; alle haben die dafür nötigen Daten. |
| Controller | Die ViewModels nehmen die Ereignisse der Oberfläche entgegen und delegieren an die Services. |
| Low Coupling, High Cohesion | Drei Projekte und fünf Schichten mit klaren Abhängigkeitsregeln (Kapitel 7); der `RayTracer` kennt nur Interfaces. |
| Polymorphism | `IRenderer`, `IPrimitive`, `ILightSource`, `ILightingModel`, `IAccelerationStructure`, `IImageExporter` |
| Pure Fabrication | `Bvh`, `ObjMtlImporter`, `AccelerationStructureFactory` und `RenderJob` (geplant auch `ViewFileHandler` und `RenderService`) sind keine Begriffe der Fachdomäne, sondern technische Klassen für Kohäsion und Wiederverwendung. |
| Indirection | Plattform-Schnittstellen (z. B. `IImageExporter`) zwischen den unteren Schichten und Avalonia bzw. SkiaSharp; ViewModels zwischen Views und Services |
| Protected Variations | Interfaces an allen Erweiterungspunkten (5.16); das gemeinsame Sichtdateiformat ist in einer Klasse gekapselt (5.5). |

### 6.2 GoF-Muster

| Muster | Einsatz |
|---|---|
| Strategy | `IRenderer` mit `RayTracer`, `ILightingModel` mit `PhongLighting`, `IAccelerationStructure` mit `Bvh` und `BruteForceAccelerationStructure` |
| Factory Method | `AccelerationStructureFactory.CreateBvh` und `.CreateBruteForce` werden dem `RayTracer` als `AccelerationStructureCreator` übergeben; er erzeugt damit die Struktur, ohne die konkrete Klasse zu kennen |
| Builder | `ModelBuilder` baut das unveränderliche `Model` schrittweise auf und prüft es in `Build()` |
| Adapter | `SkiaImageExporter` passt SkiaSharp an `IImageExporter` an; geplant: `AvaloniaFileDialogService` für die Dateidialoge von Avalonia |
| Facade | geplant: `RenderService` und `SceneService` bieten den ViewModels eine einfache Schnittstelle zu Rendering und IO |
| Command | Menüaktionen als `ICommand` (`RelayCommand`) in den ViewModels |
| Observer | Data Binding über `INotifyPropertyChanged` zwischen ViewModels und Views; Ereignisse `RenderStarted` (`MainWindowViewModel`) sowie `FrameUpdated`, `EditSceneRequested` und `CloseRequested` (`RenderViewModel`); geplant: der `SceneService` meldet Änderungen der Szene |
| Memento | `SceneSnapshot` hält den Stand der Szene beim Start eines Rendervorgangs, damit er über „Szene bearbeiten“ wiederhergestellt werden kann |

## 7. Schichten und Abhängigkeitsregeln

### 7.1 Logische Sicht

```mermaid
flowchart TD
    subgraph APP["Photon.App (Avalonia, OpenTK)"]
        UI["UI<br/>Photon.App.Views, .Imaging, .Logging, .Platform.OpenGL, .Platform.Skia"]
    end

    subgraph APPL["Photon.Application (ohne GUI)"]
        SVC["Application<br/>Photon.Application.ViewModels, .Services, .Platform"]
    end

    subgraph CORE["Photon.Core (ohne GUI)"]
        REND["Rendering<br/>Photon.Core.Rendering"]
        IO["IO<br/>Photon.Core.InputOutput"]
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
| UI | `Photon.App` | `Photon.App.Views`, `.Imaging`, `.Logging`, `.Platform.OpenGL`, `.Platform.Skia` | Fenster, Menüs, OpenGL-Vorschau, Bildanzeige, Logging-Ausgabe; Implementierungen der Plattform-Schnittstellen |
| Application | `Photon.Application` | `Photon.Application.ViewModels`, `.Services`, `.Platform` (geplant) | Zustand der Oberfläche, Ablaufsteuerung, Rendervorgänge, Schnittstellen zu Plattformdiensten |
| Rendering | `Photon.Core` | `Photon.Core.Rendering` | Raytracing, Schattenstrahlen, Beleuchtungsmodelle, Beschleunigungsstrukturen |
| IO | `Photon.Core` | `Photon.Core.InputOutput` | Lesen und Schreiben von Modell-, Beleuchtungs- und Sichtdateien |
| Datenmodell | `Photon.Core` | `Photon.Core.Scenes`, `.Imaging`, `.Mathematics` | Szene, Geometrie, Materialien, Licht, Kamera, Bildpuffer, Farbumrechnung, Schnittstelle für den Bildexport, mathematische Grundbausteine |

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
        class RenderStatistics
        class IAccelerationStructure {
            <<interface>>
        }
        class AccelerationStructureFactory
        class Bvh
        class BruteForceAccelerationStructure
        class ShadowRays {
            <<static>>
        }
        class ILightingModel {
            <<interface>>
        }
        class PhongLighting
    }

    namespace Core_InputOutput {
        class ObjMtlImporter
        class ImportResult
        class LightingFileHandler {
            <<geplant>>
        }
        class ViewFileHandler {
            <<geplant>>
        }
    }

    namespace Core_Scenes {
        class Scene
        class Model
        class ModelBuilder
        class Mesh
        class MeshTriangle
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
        class LightSample
        class Camera
    }

    namespace Core_Imaging {
        class FrameBuffer
        class Tile
        class IImageExporter {
            <<interface>>
        }
        class SrgbConverter {
            <<static>>
        }
    }

    namespace Core_Mathematics {
        class Ray
        class Aabb
        class FloatComparison {
            <<static>>
        }
    }

    %% Rendering
    IRenderer <|.. RayTracer
    RayTracer ..> Scene : liest
    RayTracer --> IAccelerationStructure
    RayTracer --> ILightingModel
    RayTracer ..> RenderSettings
    RayTracer ..> FrameBuffer : schreibt Kacheln
    RayTracer ..> RenderStatistics : liefert
    RayTracer ..> AccelerationStructureFactory : erzeugt Struktur über
    AccelerationStructureFactory ..> Bvh : erstellt
    AccelerationStructureFactory ..> BruteForceAccelerationStructure : erstellt
    IAccelerationStructure <|.. Bvh
    IAccelerationStructure <|.. BruteForceAccelerationStructure
    Bvh o-- IPrimitive
    ILightingModel <|.. PhongLighting
    PhongLighting ..> Lighting
    PhongLighting ..> ShadowRays
    ShadowRays ..> IAccelerationStructure : Verdeckung prüfen
    ShadowRays ..> LightSample

    %% IO
    ObjMtlImporter ..> ModelBuilder : befüllt
    ObjMtlImporter ..> ImportResult : liefert
    ImportResult --> Model
    LightingFileHandler ..> Lighting : liest und schreibt
    ViewFileHandler ..> Camera : liest und schreibt

    %% Datenmodell
    Scene o-- Model
    Scene o-- Lighting
    Scene o-- Camera
    ModelBuilder ..> Model : erstellt
    Model *-- Mesh
    Model o-- IPrimitive
    Mesh *-- MeshTriangle
    Mesh --> Material
    IPrimitive <|.. MeshTriangle
    IPrimitive ..> HitInfo : liefert
    IPrimitive ..> Aabb
    HitInfo --> Material
    Lighting *-- ILightSource
    ILightSource <|.. PointLight
    ILightSource ..> LightSample : liefert
    Camera ..> Ray : erzeugt
    FrameBuffer ..> Tile : teilt Bild auf in
    IImageExporter ..> FrameBuffer : speichert
```

### 8.2 Klassensicht Photon.Application und Photon.App

```mermaid
classDiagram
    namespace App_Views {
        class MainWindow
        class ModelPreviewControl
        class RenderWindow
    }

    namespace App_Imaging {
        class FrameBufferBitmap {
            <<static>>
        }
    }

    namespace App_Platform {
        class SkiaImageExporter
        class AvaloniaFileDialogService {
            <<geplant>>
        }
        class TriangleRenderer
        class LightMarkerRenderer
        class AvaloniaGlBinding
    }

    namespace Application_ViewModels {
        class MainWindowViewModel
        class LightViewModel
        class SceneSnapshot
        class RenderViewModel
        class PreviewViewModel {
            <<geplant>>
        }
    }

    namespace Application_Services {
        class RenderJob
        class RenderJobStatus {
            <<enumeration>>
        }
        class SceneService {
            <<geplant>>
        }
        class RenderService {
            <<geplant>>
        }
    }

    namespace Application_Platform {
        class IFileDialogService {
            <<geplant interface>>
        }
    }

    namespace Core_Auszug {
        class Scene
        class Model
        class PointLight
        class IRenderer {
            <<interface>>
        }
        class FrameBuffer
        class IImageExporter {
            <<interface>>
        }
        class SrgbConverter
        class ObjMtlImporter
        class LightingFileHandler
        class ViewFileHandler
    }

    %% Views und ViewModels
    MainWindow *-- ModelPreviewControl
    MainWindow ..> MainWindowViewModel : bindet
    MainWindow ..> RenderWindow : öffnet bei RenderStarted
    ModelPreviewControl --> TriangleRenderer : zeichnet Modell
    ModelPreviewControl --> LightMarkerRenderer : zeichnet Lichtquellen
    TriangleRenderer ..> Model : liest Meshes
    TriangleRenderer ..> AvaloniaGlBinding
    LightMarkerRenderer ..> PointLight
    ModelPreviewControl ..> PreviewViewModel : bindet
    RenderWindow ..> RenderViewModel : bindet
    RenderWindow ..> FrameBufferBitmap
    FrameBufferBitmap ..> FrameBuffer : kopiert fertige Kacheln
    FrameBufferBitmap ..> SrgbConverter

    MainWindowViewModel *-- LightViewModel
    LightViewModel ..> PointLight : erzeugt
    MainWindowViewModel ..> SceneSnapshot : erzeugt und stellt wieder her
    MainWindowViewModel ..> ObjMtlImporter : Übergang, später über SceneService
    MainWindowViewModel ..> RenderViewModel : erzeugt
    MainWindowViewModel --> IRenderer
    MainWindowViewModel --> SceneService
    MainWindowViewModel --> RenderService
    MainWindowViewModel --> IFileDialogService
    PreviewViewModel --> SceneService
    RenderViewModel *-- RenderJob
    RenderViewModel --> IImageExporter : PNG speichern
    RenderViewModel --> IFileDialogService

    %% Services
    RenderJob --> Scene
    RenderJob *-- FrameBuffer
    RenderJob --> RenderJobStatus
    RenderJob ..> IRenderer : startet mit Task.Run
    SceneService --> Scene : aktueller Stand
    SceneService ..> ObjMtlImporter
    SceneService ..> LightingFileHandler
    SceneService ..> ViewFileHandler
    RenderService --> SceneService
    RenderService ..> RenderViewModel : erzeugt

    %% Plattform
    IImageExporter <|.. SkiaImageExporter
    SkiaImageExporter ..> SrgbConverter
    IFileDialogService <|.. AvaloniaFileDialogService
```

**Übergangsstand:** Solange `SceneService` und `RenderService` noch nicht existieren, ruft das `MainWindowViewModel` den `ObjMtlImporter` direkt auf, erzeugt die `Scene` (Kamera über `Camera.FrameBounds`) und für jeden Rendervorgang ein `RenderViewModel`. Kamera und Lichtquellen steuert ebenfalls das `MainWindowViewModel` (zusammen mit den `LightViewModel`s) statt eines eigenen `PreviewViewModel`. Die Dateidialoge öffnen die Views selbst über den `StorageProvider` von Avalonia: das `MainWindow` zum Laden des Modells, das `RenderWindow` zum Speichern des Bildes. Das `MainWindow` erzeugt außerdem den `SkiaImageExporter` beim Start. Mit den Services, dem `PreviewViewModel` und `IFileDialogService` wandern diese Aufgaben an die im Diagramm gezeigten Stellen.

### 8.3 Klassenbeschreibungen

**Photon.App**

- **MainWindow:** Hauptfenster mit Menü (Modell, Beleuchtung und Sicht laden oder speichern, Auflösung wählen, Rendern) und eingebetteter Vorschau. Öffnet bei jedem `RenderStarted`-Ereignis ein `RenderWindow` für das neue `RenderViewModel`. *Umsetzungsstand:* Geladen wird bisher nur das Modell.
- **ModelPreviewControl:** Avalonia-Control für die Vorschau mit OpenGL 3.3 (Core Profile, eigene Shader) über OpenTK. Zeichnet das Modell über den `TriangleRenderer` und die Lichtquellen als Symbole über den `LightMarkerRenderer`, durch die Render-Kamera. Maus- und Tastatureingaben gehen an das `PreviewViewModel` (derzeit an das `MainWindowViewModel`). Geplant: eine freie Beobachteransicht, in der auch die Kamera als Sichtpyramide zu sehen ist.
- **TriangleRenderer:** Lädt die Meshes eines `Model` mit ihren Materialfarben in OpenGL-Puffer und zeichnet sie für das `ModelPreviewControl`.
- **LightMarkerRenderer:** Zeichnet jede punktförmige Lichtquelle als kleines Symbol in die OpenGL-Vorschau.
- **AvaloniaGlBinding:** Stellt OpenTK die OpenGL-Funktionen aus dem OpenGL-Kontext von Avalonia bereit.
- **FrameBufferBitmap:** Legt ein passendes `WriteableBitmap` von Avalonia an und kopiert fertige Kacheln eines `FrameBuffer` über den `SrgbConverter` hinein. Merkt sich, welche Kacheln schon kopiert wurden.
- **LoggingSetup und FileLoggerProvider:** Legen beim Start fest, wohin protokolliert wird (Konsole und Logdatei). Der `FileLoggerProvider` schreibt thread-sicher in die Logdatei.
- **RenderWindow:** Zeigt einen Rendervorgang: das Bild mit allen fertigen Kacheln, Fortschritt und Laufzeit sowie Schaltflächen zum Abbrechen, Speichern als PNG, „Szene bearbeiten“ und Schließen. Besitzt sein `RenderViewModel`: Wird das Fenster geschlossen, bricht ein laufender Rendervorgang ab.
- **SkiaImageExporter:** Implementiert `IImageExporter` und kodiert einen `FrameBuffer` mit SkiaSharp als PNG (Farbwerte über den `SrgbConverter`).
- **AvaloniaFileDialogService** (geplant): Implementiert `IFileDialogService` mit den Standard-Dateidialogen von Avalonia.

**Photon.Application**

- **MainWindowViewModel:** Stellt die Menüaktionen als Commands bereit, prüft Eingaben wie die Auflösung und startet Rendervorgänge: Es erzeugt die `Scene`, ein `RenderViewModel` und einen `SceneSnapshot`, meldet `RenderStarted` und leert danach die Szene für das nächste Modell. Hält derzeit auch die Kamera (drehen, zoomen, zurücksetzen) und die Lichtquellen (hinzufügen, entfernen, verschieben) und protokolliert die `RenderStatistics` (siehe Übergangsstand in 8.2).
- **LightViewModel:** Eingabewerte für eine punktförmige Lichtquelle (Position, Intensität). Prüft sie und erzeugt daraus ein unveränderliches `PointLight`.
- **SceneSnapshot:** Unveränderlicher Stand der Szene beim Start eines Rendervorgangs: Modell und Pfad, Kameradrehung und Zoom, Auflösung und Kopien der Lichtquellen. Damit stellt „Szene bearbeiten“ im Renderfenster diesen Stand im Hauptfenster wieder her.
- **PreviewViewModel** (geplant): Setzt Kamerabewegungen und das Platzieren von Lichtquellen in neue `Camera`- bzw. `Lighting`-Instanzen um.
- **RenderViewModel:** Erzeugt und besitzt genau einen `RenderJob`. Liest alle 100 ms Fortschritt und Laufzeit und meldet neue Kacheln über `FrameUpdated`. Bietet Abbrechen, Speichern als PNG (nur für fertige Bilder), „Szene bearbeiten“ und Schließen an.
- **SceneService** (geplant): Hält die aktuelle `Scene`, lädt und speichert Modell, Beleuchtung und Sicht über die IO-Schicht und meldet Änderungen.
- **RenderService** (geplant): Erzeugt Rendervorgänge aus dem aktuellen Stand, verwaltet die Beschleunigungsstruktur pro Modell und protokolliert die Kennzahlen.
- **RenderJob und RenderJobStatus:** Ein Rendervorgang mit seiner `Scene`, seinen `RenderSettings`, seinem `FrameBuffer`, seiner `CancellationTokenSource`, seinem Status und nach dem Ende seinen `RenderStatistics`. `RunAsync` startet den `IRenderer` einmalig mit `Task.Run`.
- **IFileDialogService** (geplant): Schnittstelle für Dateidialoge, die `Photon.App` implementiert.

**Photon.Core.Rendering**

- **IRenderer:** Schnittstelle für Rendering-Verfahren. Der `RayTracer` ist die erste Umsetzung; spätere Verfahren wie ein GPU-Renderer setzen dasselbe Interface um.
- **RayTracer:** Der Kernalgorithmus. Erzeugt für jedes Pixel über die `Camera` einen Primärstrahl, sucht den nächsten Treffer in der `IAccelerationStructure`, lässt den lokalen Anteil vom `ILightingModel` berechnen und verfolgt Reflexions- und Brechungsstrahlen rekursiv. Schreibt die Ergebnisse zeilenweise in den `FrameBuffer`. Verteilt die Kacheln des `FrameBuffer` mit `Parallel.For` auf die Kerne und baut zu Beginn die Beschleunigungsstruktur über den übergebenen `AccelerationStructureCreator` auf. Liefert `RenderStatistics`. *Umsetzungsstand:* Primärstrahlen, Trefferberechnung, lokale Beleuchtung über `PhongLighting` und paralleles Rendern in Kacheln sind umgesetzt; die Rekursion für Reflexion und Brechung folgt.
- **RenderSettings:** Hintergrundfarbe für Strahlen ohne Treffer, maximale Rekursionstiefe (`MaxDepth`, noch nicht ausgewertet) und Zahl der Kerne (`MaxDegreeOfParallelism`, −1 für alle). Geplant: Schwelle für den Abbruch der Rekursion.
- **RenderStatistics:** Kennzahlen eines Rendervorgangs: Auflösung, Zahl der Dreiecke, Aufbauzeit der Beschleunigungsstruktur, Renderdauer, Zahl der Strahlen und daraus Strahlen pro Sekunde.
- **AccelerationStructureFactory und AccelerationStructureCreator:** Der Delegate `AccelerationStructureCreator` beschreibt, wie aus einer `Scene` eine `IAccelerationStructure` entsteht. Die Factory liefert passende Methoden für `Bvh` und `BruteForceAccelerationStructure`; die Anwendung übergibt dem `RayTracer` `CreateBvh`.
- **IAccelerationStructure und Bvh:** Finden den nächsten Treffer eines Strahls bzw. prüfen, ob ein Schattenstrahl verdeckt ist, ohne jedes Primitive einzeln zu testen. Große leere Bereiche werden dabei sofort übersprungen. Die `Bvh` teilt beim Aufbau entlang der Achse mit der größten Ausdehnung der Mittelpunkte und speichert höchstens vier Primitive pro Blatt.
- **BruteForceAccelerationStructure:** Testet jedes Primitive einzeln. Referenz für Tests und Performance-Vergleiche mit der `Bvh`.
- **ShadowRays:** Prüft mit einem Schattenstrahl, ob eine Lichtquelle einen Trefferpunkt erreicht. Der Strahl startet entlang der geometrischen Normalen versetzt, auf der Seite der Lichtquelle (siehe 5.12).
- **ILightingModel und PhongLighting:** Berechnen die Farbe am Trefferpunkt aus Hintergrundstrahlung, diffuser und spiegelnder Reflexion aller nicht verschatteten Lichtquellen (siehe 5.7). Der `RayTracer` erhält das Beleuchtungsmodell im Konstruktor; ohne Angabe verwendet er `PhongLighting`.

**Photon.Core.InputOutput**

- **ObjMtlImporter:** Liest OBJ- und MTL-Dateien zeilenweise, befüllt einen `ModelBuilder` und sammelt Warnungen.
- **ImportResult:** Ergebnis eines Imports: das `Model` und die Warnungen zu behebbaren Problemen.
- **LightingFileHandler** (geplant): Liest und schreibt die Beleuchtungsdatei.
- **ViewFileHandler** (geplant): Liest und schreibt die Sichtdatei im gemeinsamen Format aller Gruppen. Einzige Klasse, die dieses Format kennt.

**Datenmodell (Photon.Core.Scenes, .Imaging, .Mathematics)**

- **Scene:** Unveränderlicher Stand aus `Model`, `Lighting` und `Camera`, mit dem gerendert wird.
- **Model und ModelBuilder:** Das `Model` enthält die Meshes und als flache Liste alle trefferbaren Primitive (die Dreiecke aller Meshes und später eigenständige Primitive wie Kugeln). Der `ModelBuilder` sammelt die Daten beim Import, berechnet fehlende Eckpunktnormalen (auch für Platzhalter-Normalen, siehe 5.10) und erzeugt mit `Build()` das unveränderliche `Model`. Eine Fläche übergibt der Importer als Liste von `FaceCorner`s (Index des Eckpunkts und optional der Normalen).
- **Mesh und MeshTriangle:** Ein `Mesh` hat gemeinsame Arrays für Eckpunkte und Normalen und genau ein `Material`. Ein `MeshTriangle` verweist über drei Indizes auf seine Eckpunkte und interpoliert die Normale am Trefferpunkt.
- **IPrimitive:** Gemeinsame Schnittstelle für alles, was ein Strahl treffen kann. Liefert eine Bounding Box (`Aabb`) und den Schnittpunkt mit einem Strahl (`HitInfo`).
- **Material:** Koeffizienten aus der MTL-Datei: `Ka`, `Kd`, `Ks`, `Ns`, Transparenz und Brechungsindex sowie der Reflexionsanteil.
- **HitInfo:** Ergebnis eines Treffers: Abstand, Trefferpunkt, geometrische Normale, interpolierte Normale und Material.
- **Lighting, ILightSource und PointLight:** `Lighting` enthält die Hintergrundstrahlung und die Lichtquellen. `PointLight` ist eine punktförmige Lichtquelle mit Position und Intensität.
- **LightSample:** Das Licht, das von einer Lichtquelle an einem Punkt ankommt: Richtung, Abstand und Intensität. Wird von `ILightSource.Illuminate` geliefert.
- **Camera:** Sichtdefinition (siehe 5.4). Erzeugt die Primärstrahlen. `Camera.FrameBounds` erzeugt eine Kamera, die eine Bounding Box mit etwas Rand vollständig zeigt, aus Drehung und Zoom.
- **FrameBuffer:** Bildpuffer mit einem linearen Farbwert pro Pixel. Teilt das Bild in Kacheln auf, führt eine Markierung pro fertiger Kachel und berechnet daraus den Fortschritt.
- **Tile:** Rechteckiger Bildausschnitt (Position, Breite, Höhe), den ein Worker am Stück berechnet.
- **IImageExporter:** Schnittstelle zum Speichern eines `FrameBuffer` als Bilddatei (bisher PNG). Liegt im Kern, damit ViewModels ohne GUI-Bibliothek speichern können; die Umsetzung liefert `Photon.App`.
- **SrgbConverter:** Rechnet einen linearen Farbwert in einen 8-Bit-sRGB-Wert um. Wird von Anzeige und Export gemeinsam verwendet.
- **Ray, Aabb, FloatComparison, VectorMath:** Mathematische Grundbausteine: Strahl, achsenparallele Bounding Box, Gleitkommavergleich mit Toleranz und Prüfungen für Vektoren (z. B. endlich, nahezu null).

### 8.4 Prozesssicht: Rendern

Der Anwender startet das Rendering über das Menü. Für den Rendervorgang entstehen ein `RenderViewModel` mit eigenem `RenderJob` und ein eigenes `RenderWindow`. Der `RayTracer` rechnet im Hintergrund; das Fenster zeigt dabei fertige Kacheln an. Der Anwender kann jederzeit abbrechen und währenddessen im Hauptfenster schon die nächste Szene vorbereiten.

*Umsetzungsstand:* Das Diagramm zeigt den Ablauf im Code. Mit dem geplanten `RenderService` übernimmt dieser das Erzeugen der Rendervorgänge und das Protokollieren vom `MainWindowViewModel`.

```mermaid
sequenceDiagram
    actor User as Anwender
    participant MW as MainWindow (UI-Thread)
    participant MVM as MainWindowViewModel
    participant RW as RenderWindow
    participant RVM as RenderViewModel
    participant JOB as RenderJob
    participant RT as RayTracer
    participant W as Worker-Threads

    User->>MW: Menü: Rendern
    MW->>MVM: StartRenderCommand
    MVM->>MVM: Scene (Camera.FrameBounds) und SceneSnapshot erzeugen
    MVM->>RVM: new RenderViewModel(Scene, RenderSettings, RayTracer, Exporter)
    RVM->>JOB: new RenderJob (FrameBuffer, CancellationTokenSource)
    MVM-->>MW: RenderStarted
    MW->>RW: RenderWindow öffnen
    MVM->>MVM: Szene leeren
    MVM->>RVM: RunAsync()
    RVM->>JOB: RunAsync(RayTracer)
    JOB-)RT: Task.Run(Render)
    RT->>RT: Beschleunigungsstruktur über AccelerationStructureCreator aufbauen

    par Berechnung
        loop jede Kachel, verteilt über Parallel.For
            RT->>W: Kachel zuweisen
            W->>W: pro Pixelzeile Token prüfen, Strahlen verfolgen, Kachel als fertig markieren
        end
    and Live-Anzeige
        loop alle 100 ms, solange der Job läuft
            RVM->>RVM: Fortschritt und Laufzeit lesen
            RVM-->>RW: FrameUpdated
            RW->>RW: neue fertige Kacheln ins Bitmap kopieren
        end
    end

    opt Anwender bricht ab oder schließt das Fenster
        User->>RW: Abbrechen
        RW->>RVM: CancelCommand
        RVM->>JOB: Cancel()
        Note over W: Keine neuen Kacheln mehr, laufende Kacheln enden an der nächsten Pixelzeile
    end

    alt fertig
        RT-->>JOB: RenderStatistics
        JOB-->>RVM: Status Completed
        RVM-->>MVM: RenderStatistics
        MVM->>MVM: Kennzahlen protokollieren
    else abgebrochen
        RT-->>JOB: OperationCanceledException
        JOB-->>RVM: Status Cancelled, Teilbild bleibt sichtbar
    else Fehler
        RT-->>JOB: Exception
        JOB-->>RVM: Status Failed
        RVM-->>MVM: Exception
        MVM->>MVM: Fehler protokollieren
    end
    RVM-->>RW: Endstatus anzeigen, Speichern möglich, falls fertig
```

### 8.5 Prozesssicht: Modell laden

Der Import läuft im Hintergrund, damit große Modelle die Oberfläche nicht blockieren. Das neue Modell ersetzt das alte erst, wenn der Import erfolgreich war. Beleuchtungs- und Sichtdateien werden nach demselben Muster geladen.

*Umsetzungsstand:* Solange es den `SceneService` noch nicht gibt, ruft das `MainWindowViewModel` den `ObjMtlImporter` direkt mit `Task.Run` auf; die Datei wählt das `MainWindow` über den `StorageProvider`. Statt einer `InputFileException` kommt eine `FormatException` (siehe 5.14).

```mermaid
sequenceDiagram
    actor User as Anwender
    participant V as MainWindow (UI-Thread)
    participant VM as MainWindowViewModel
    participant SS as SceneService
    participant IMP as ObjMtlImporter
    participant MB as ModelBuilder

    User->>V: Menü: Modell laden
    V->>VM: LoadModelCommand
    VM->>VM: Datei über IFileDialogService wählen
    VM->>SS: LoadModelAsync(Pfad)
    SS-)IMP: Task.Run(Load(Pfad))
    IMP->>MB: neuen ModelBuilder anlegen

    loop jede Zeile der OBJ-Datei
        IMP->>IMP: Zeile parsen und prüfen, Unbekanntes überspringen
        IMP->>MB: Eckpunkte, Flächen (FaceCorner), Materialien hinzufügen
    end

    alt Import erfolgreich
        IMP->>MB: Build()
        MB-->>IMP: Model (unveränderlich, Eckpunktnormalen berechnet)
        IMP-->>SS: ImportResult (Model, Warnungen)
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

Der Quellcode liegt nach der vorgegebenen Repository-Struktur unter `Software/Quellen/` (Projekte in `src/`, Tests in `tests/`).

| Projekt | Inhalt | Abhängigkeiten |
|---|---|---|
| `Software/Quellen/src/Photon.Core` | Datenmodell, Rendering, IO | nur .NET und `Microsoft.Extensions.Logging.Abstractions` |
| `Software/Quellen/src/Photon.Application` | ViewModels, Services, Plattform-Schnittstellen | `Photon.Core`, CommunityToolkit.Mvvm, `Microsoft.Extensions.Logging.Abstractions` |
| `Software/Quellen/src/Photon.App` | Views, OpenGL-Vorschau, Bildanzeige, Logging-Ausgabe, Plattform-Implementierungen, Programmstart | `Photon.Application`, `Photon.Core`, Avalonia, OpenTK, SkiaSharp, `Microsoft.Extensions.Logging` (mit Konsolenausgabe) |
| `Software/Quellen/tests/Photon.Core.Tests` | Unit-Tests des Kerns; die Ordner spiegeln die Namespaces | `Photon.Core`, xUnit |
| `Software/Quellen/tests/Photon.Application.Tests` | Unit-Tests der ViewModels und Services ohne GUI | `Photon.Application`, xUnit |
| `Software/Quellen/tests/Photon.App.Tests` | Tests der Oberfläche ohne Fenster (z. B. Bildumwandlung, PNG-Export) und ein Referenzbild-Test, der eine Beispielszene rendert und als PNG zur Sichtprüfung ablegt | `Photon.App`, xUnit, Avalonia.Headless |
| `Software/Quellen/tools/Photon.Benchmarks` | Kommandozeilenprogramm für Performance-Messungen (z. B. Kachelgrößen, BVH gegen Brute Force); Ergebnisse unter `Dokumentation/Benchmark/`, Bericht über `scripts/generate_benchmark_report.sh` | `Photon.Core` |

Die Projekte unter `Software/Quellen/src/` binden zusätzlich StyleCop.Analyzers als Analyse-Werkzeug ein (5.17).

Ausgeliefert wird `Photon.App` als self-contained Single-File-Anwendung pro Plattform; beim Anwender ist keine .NET-Installation nötig. Unterstützt werden Windows, Linux und macOS, Pflicht für die Abgabe ist `win-x64`. Der Release-Workflow baut derzeit `win-x64` und `linux-x64`; `osx-arm64` ist vorbereitet, aber deaktiviert.

**Hinweis zum Namen `Photon.Application`:** Weil `Photon.App` dieses Projekt referenziert, findet der Compiler beim Namen `Application` im Namespace `Photon` zuerst den Namespace `Photon.Application` und erst danach `Avalonia.Application` aus den `using`-Direktiven. In `App.axaml.cs` muss die Basisklasse deshalb als `Avalonia.Application` geschrieben werden.

## 9. Offene Punkte

| Thema | Offene Frage |
|---|---|
| Sichtdateiformat | Mit allen Gruppen abstimmen. Dabei klären, ob auch Lichtquellen in das gemeinsame Format gehören. |
| Beleuchtungsdatei | Format festlegen, falls sie nicht Teil des gemeinsamen Formats wird (z. B. JSON). |
| MTL-Abbildung | Aus welchen MTL-Werten ergibt sich der Reflexionsanteil kr (z. B. `Ks` bei `illum` ≥ 3)? Wie wird `Ns = 0` behandelt? (Entschieden ist bereits: Hintergrundstrahlung mit `Kd` statt `Ka`, siehe 5.7.) Die Beispieldatei Teapot enthält diesen Wert; als Phong-Exponent würde er die ganze Fläche mit Glanzlicht überziehen. |
| Harte Kanten | Smoothing Groups (`s`) auswerten oder alle Kanten glätten? |
| Performance-Ziel | Referenzszene, Auflösung und Referenzrechner für das Ziel „etwa eine Minute“ festlegen. Mit `Photon.Benchmarks` gibt es inzwischen ein Messwerkzeug; bisher wurde nur auf einem Rechner mit sehr großem Cache gemessen (`Dokumentation/Benchmark-Kacheln.md`). |
| BVH pro Modell | Die Beschleunigungsstruktur wird bei jedem Rendervorgang neu und auf einem Kern aufgebaut (5.6), bei al26 etwa 7 s. Zwischenspeichern pro `Model` (z. B. im geplanten `RenderService`) oder den Aufbau parallelisieren? |
| Freie Sicht | Die Kamera kann bisher nur um die Modellmitte gedreht und gezoomt werden (`Camera.FrameBounds`). Wie wird eine frei gewählte Lage in der Oberfläche eingegeben, und wann kommt der `ViewFileHandler`? |
| Toter Code | Der Namespace `Photon.Core.Geometry` (doppelt zu `Photon.Core.Scenes`), `Photon.Core.Mathematics.Triangle` und die Eigenschaft `MainWindowViewModel.PreviewTriangle` werden nicht mehr verwendet und können entfernt werden. Ebenso werden `SamplesPerPixel` und `MaxRecursionDepth` im `MainWindowViewModel` nur protokolliert, aber nicht an `RenderSettings` übergeben. |
| macOS | Die CI läuft bisher nur unter Linux, und der Release-Build für `osx-arm64` ist deaktiviert (macOS-Runner kosten auf privaten Repos die zehnfachen Minuten). OpenGL 3.3 ist unter macOS verfügbar, gilt dort aber als veraltet. Das OpenGL-Control in Avalonia früh auf macOS testen und klären, ob der Release-Build aktiviert oder macOS vor jedem Release manuell getestet wird. |
| Namespace-Regeln | Die Regeln aus 7.2 innerhalb von `Photon.Core` automatisch prüfen (z. B. mit einem ArchUnitNET-Test) oder weiter nur im Review? |